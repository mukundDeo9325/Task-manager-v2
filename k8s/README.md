# CloudTask Manager V2 — AWS EKS Deployment

Step-by-step lab guide: React + Nginx frontend, Node.js/Express backend, private Amazon RDS MySQL, Kubernetes ClusterIP Services and path-based NGINX Ingress. No Helm required.

> This reproduces the working lab reported on 11 December 2026. Ingress NGINX was retired in March 2026 and no longer receives security fixes. Use this legacy controller only in an isolated, short-lived lab; for new production deployments use a maintained controller such as AWS Load Balancer Controller. The app has no authentication, and its existing RDS TLS configuration does not verify the server certificate. Do not expose sensitive data. AWS resources incur charges.

## 1. Prerequisites

Use a Linux management machine with AWS CLI, eksctl, kubectl, Git and Docker installed, working AWS credentials and permissions to provision EKS, EC2, IAM, CloudFormation and RDS. Docker Hub repositories must be public for these manifests (or configure imagePullSecrets).

```bash
aws --version
aws sts get-caller-identity
eksctl version
kubectl version --client
git --version
docker --version
docker info
```

Set variables in your Bash shell. Re-export them if you start a new session.

```bash
export AWS_REGION=ap-northeast-1
export CLUSTER=eks-cloud-devops
export DOCKER_USERNAME=mukunddeo9325
export DB_INSTANCE=database-1
export DB_USER=admin
```

## 2. Create EKS cluster

Skip creation if the cluster already exists. Confirm that the requested Kubernetes version and instance type are available in the region at deployment time.

```bash
eksctl create cluster --name eks-cloud-devops --region ap-northeast-1 --version 1.36 --nodegroup-name linux-nodes --node-type c7i-flex.large --nodes 1
aws eks update-kubeconfig --name "$CLUSTER" --region "$AWS_REGION"
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

Wait for the worker node to be Ready and system pods to be healthy.

## 3. Clone repository

```bash
git clone https://github.com/mukundDeo9325/Task-manager-v2.git
cd Task-manager-v2
ls -la
ls -l k8s/
```

Run the remaining commands from this directory unless otherwise stated.

## 4. Build and push Docker images

The EKS worker is x86-64. The frontend Ingress-specific Nginx configuration serves static assets; Ingress routes API requests directly to the backend.

```bash
docker build --platform linux/amd64 --build-arg NGINX_CONFIG=nginx.ingress.conf -t "$DOCKER_USERNAME/task-manager-frontend:v2" ./frontend
docker build --platform linux/amd64 -t "$DOCKER_USERNAME/task-manager-backend:v2" ./backend
docker images
docker login -u "$DOCKER_USERNAME"
docker push "$DOCKER_USERNAME/task-manager-frontend:v2"
docker push "$DOCKER_USERNAME/task-manager-backend:v2"
```

For future code changes prefer a new immutable tag and update the Deployment images accordingly.

## 5. Create private RDS MySQL

Find the EKS VPC and actual worker security groups:

```bash
aws eks describe-cluster --name "$CLUSTER" --region "$AWS_REGION" --query 'cluster.resourcesVpcConfig.vpcId' --output text
aws ec2 describe-instances --region "$AWS_REGION" --filters "Name=tag:eks:cluster-name,Values=$CLUSTER" 'Name=instance-state-name,Values=running' --query 'Reservations[].Instances[].{Instance:InstanceId,Groups:SecurityGroups}' --output json
```

In AWS Console, select Tokyo (ap-northeast-1), then RDS > Create database.

| Setting | Value |
|---|---|
| Creation method | Standard create |
| Engine | MySQL |
| Template | Sandbox or Dev/Test |
| Identifier | database-1 |
| Master username | admin |
| Password | Self-managed strong password |
| Instance | db.t4g.micro if available |
| Storage | 20 GiB gp3 |
| Availability | Single-AZ |
| VPC | Same VPC as EKS |
| DB subnet group | Subnets in at least two AZs in that VPC |
| Public access | No |
| Security group | Dedicated RDS SG |
| Port | 3306 |
| Initial database | Leave blank; initialize using SQL below |

In the RDS security group, allow inbound MySQL/Aurora TCP 3306 from the EKS worker security group (or actual pod security group if using security groups for pods). Do not allow 0.0.0.0/0. Ensure source egress permits the connection.

```bash
aws rds wait db-instance-available --db-instance-identifier "$DB_INSTANCE" --region "$AWS_REGION"
export DB_HOST=$(aws rds describe-db-instances --db-instance-identifier "$DB_INSTANCE" --region "$AWS_REGION" --query 'DBInstances[0].Endpoint.Address' --output text)
echo "$DB_HOST"
```

Previous lab endpoint: `database-1.crc62qcawgig.ap-northeast-1.rds.amazonaws.com`. Use the newly discovered endpoint, not the old one.

## 6. Test and initialize database

```bash
kubectl run mysql-client --image=mysql:8.4 --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/mysql-client --timeout=300s
kubectl exec -it mysql-client -- mysql -h "$DB_HOST" -u "$DB_USER" -p
```

Enter the RDS password at the prompt.

```sql
SHOW DATABASES;
exit;
```

Copy and execute the project's SQL script:

```bash
kubectl cp db/init.sql mysql-client:/tmp/init.sql
kubectl exec -it mysql-client -- sh -c 'mysql -h "$1" -u "$2" -p < /tmp/init.sql' sh "$DB_HOST" "$DB_USER"
kubectl exec -it mysql-client -- mysql -h "$DB_HOST" -u "$DB_USER" -p
```

```sql
USE taskmanager;
SHOW TABLES;
SELECT id,title,status,priority FROM tasks;
exit;
```

The script creates `taskmanager`, the `tasks` table and three starter tasks if the table is empty. Keep the client pod temporarily for troubleshooting.

## 7. Namespace, ConfigMap and Secret

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl get configmap task-config -n task-manager -o yaml
```

The ConfigMap sets NODE_ENV=production, PORT=5000, DB_PORT=3306, DB_NAME=taskmanager and DB_SSL=true.

```bash
read -r -s -p 'Enter RDS password: ' DB_PASSWORD; echo
kubectl create secret generic task-db -n task-manager --from-literal=DB_HOST="$DB_HOST" --from-literal=DB_USER="$DB_USER" --from-literal=DB_PASSWORD="$DB_PASSWORD" --dry-run=client -o yaml | kubectl apply -f -
unset DB_PASSWORD
kubectl get configmap,secret -n task-manager
```

Never commit credentials or apply secret.example.yaml unchanged. Kubernetes Secrets are not inherently encrypted merely because their values are base64 encoded. Use a dedicated limited database user and proper secret management for production.

## 8. Deploy backend

```bash
sed -i "s|YOUR_REGISTRY|$DOCKER_USERNAME|g" k8s/backend-deployment.yaml
grep image: k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl rollout status deployment/backend -n task-manager --timeout=300s
kubectl get deploy,pods,svc -n task-manager
kubectl logs deployment/backend -n task-manager
```

Expected: backend 1/1 Ready, ClusterIP port 5000. Keep one backend replica during initialization to avoid concurrent sample-data seeding.

```bash
kubectl run api-test -n task-manager --image=curlimages/curl --restart=Never --rm -it -- curl -fsS http://backend:5000/api/tasks
```

Expect JSON task records. Do not proceed if the API fails; see troubleshooting below.

## 9. Deploy frontend

```bash
sed -i "s|YOUR_REGISTRY|$DOCKER_USERNAME|g" k8s/frontend-deployment.yaml
grep image: k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
kubectl rollout status deployment/frontend -n task-manager --timeout=300s
kubectl get deploy,pods,svc -n task-manager
```

Expected: frontend 2/2 Ready, backend 1/1 Ready; frontend ClusterIP port 80, backend ClusterIP port 5000.

## 10. NGINX Ingress Controller (legacy lab, no Helm)

Check whether the controller already exists:

```bash
kubectl get ingressclass
kubectl get all -n ingress-nginx
```

If already installed and healthy, skip installation. The following installation command was supplied by the user for this lab. It uses the upstream `main` branch rather than a pinned release, so future availability and compatibility are not guaranteed. Review the manifest before applying. Ingress NGINX is retired; use a maintained controller for production.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx --timeout=300s
kubectl get pods,svc -n ingress-nginx
kubectl get ingressclass
```

Wait for the controller LoadBalancer Service to receive an external AWS hostname. No Helm, separate AWS Load Balancer Controller, IRSA administrator role or cert-manager is required for the legacy setup used in the successful session. AWS must still be able to provision the Service load balancer.

## 11. Create path-based Ingress

The existing `k8s/ingress.yaml` has the same routing as the successful lab's manually created `task-ingress.yaml` (only the resource name differs). Apply only one of these manifests to avoid conflicting rules.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: task-manager
  namespace: task-manager
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend
                port:
                  number: 5000
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get ingress -n task-manager
kubectl describe ingress task-manager -n task-manager
```

No rewrite annotation is needed because the backend expects `/api/tasks`.

## 12. Access and test application

```bash
export INGRESS_HOST=$(kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "http://$INGRESS_HOST/"
curl -fsS "http://$INGRESS_HOST/api/tasks"
curl -I "http://$INGRESS_HOST/"
```

If the hostname is empty, wait for AWS provisioning and repeat. Open the printed URL in a browser. Create, edit, filter, complete and delete a test task; refresh to verify persistence.

```text
Browser -> AWS Load Balancer -> NGINX Ingress Controller
                                  |-- /     -> frontend:80 -> React/Nginx pods
                                  |-- /api  -> backend:5000 -> Express pod -> RDS:3306
```

## 13. Troubleshooting

### Backend Running but 0/1 Ready; Access denied for user admin

This was the actual error encountered in the original lab. MySQL responding with Access denied means the network path works; check credentials before changing security groups.

```bash
kubectl logs deployment/backend -n task-manager
kubectl exec -it mysql-client -- mysql -h "$DB_HOST" -u "$DB_USER" -p
```

If login succeeds, exit MySQL and recreate/update the Secret with the same password:

```bash
read -r -s -p 'Enter correct RDS password: ' DB_PASSWORD; echo
kubectl create secret generic task-db -n task-manager --from-literal=DB_HOST="$DB_HOST" --from-literal=DB_USER="$DB_USER" --from-literal=DB_PASSWORD="$DB_PASSWORD" --dry-run=client -o yaml | kubectl apply -f -
unset DB_PASSWORD
kubectl rollout restart deployment/backend -n task-manager
kubectl rollout status deployment/backend -n task-manager --timeout=300s
kubectl logs deployment/backend -n task-manager
```

If direct MySQL login fails, verify the RDS master username/password or reset the password through RDS. If the client pod expired, recreate it using step 6.

### API connection refused or Ingress 503

```bash
kubectl get pods,svc -n task-manager
kubectl get endpointslices -n task-manager
kubectl describe deployment backend -n task-manager
kubectl logs deployment/backend -n task-manager
```

Check backend readiness, Service selectors and port 5000. The backend starts listening only after database initialization succeeds.

### Frontend Service missing

This was also observed in the original session. A running Deployment does not automatically create a Service.

```bash
kubectl apply -f k8s/frontend-service.yaml
kubectl get svc -n task-manager
```

### ImagePullBackOff / wrong architecture

```bash
kubectl get events -n task-manager --sort-by=.lastTimestamp
kubectl describe pods -n task-manager
```

Check image names, tags, registry visibility and linux/amd64 build architecture. For private repositories configure imagePullSecrets.

### RDS timeout

Verify VPC, subnet routes, network ACLs, RDS endpoint, inbound TCP 3306 and actual source security group. Retest using the MySQL client pod.

### Ingress 404 or no external address

```bash
kubectl get ingress -A
kubectl get ingressclass
kubectl get svc -n ingress-nginx
kubectl logs deployment/ingress-nginx-controller -n ingress-nginx --tail=100
kubectl describe svc ingress-nginx-controller -n ingress-nginx
```

Use `ingress`, not `ingrss`. Check the nginx class, path rules, controller readiness and AWS load balancer provisioning. Do not rewrite `/api` to `/`.

## 14. Cleanup (avoid AWS charges)

Delete the temporary client after testing:

```bash
kubectl delete pod mysql-client --ignore-not-found
```

The following commands are destructive. Back up data first. Only delete resources dedicated to this lab; do not delete a shared controller or cluster.

```bash
kubectl delete namespace task-manager
kubectl delete -f ingress-nginx-aws.yaml
```

If the controller was installed using another manifest, use that original manifest instead. Wait for the AWS load balancer to be deleted before deleting the cluster. If RDS was created in the EKS-managed VPC, remove RDS and any dedicated DB subnet group/security group before deleting the cluster to avoid VPC deletion failures.

To delete RDS while retaining a final snapshot (snapshot storage may incur charges):

```bash
aws rds delete-db-instance --db-instance-identifier "$DB_INSTANCE" --region "$AWS_REGION" --final-db-snapshot-identifier "task-manager-final-$(date +%Y%m%d%H%M%S)"
aws rds wait db-instance-deleted --db-instance-identifier "$DB_INSTANCE" --region "$AWS_REGION"
```

Disable deletion protection first if enabled. Remove dedicated RDS networking resources if they block VPC cleanup, then:

```bash
eksctl delete cluster --name "$CLUSTER" --region "$AWS_REGION" --wait
```

Check AWS Console for remaining load balancers, EBS volumes, NAT gateways, Elastic IPs, RDS snapshots and CloudFormation stacks. Remove only unwanted lab resources. Stop or terminate a separate management EC2 instance when no longer needed.

## References

- Project: https://github.com/mukundDeo9325/Task-manager-v2
- EKS: https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html
- Kubernetes Ingress: https://kubernetes.io/docs/concepts/services-networking/ingress/
- Maintained AWS controller alternative: https://docs.aws.amazon.com/eks/latest/userguide/lbc-manifest.html
