# Kubernetes deployment

Assumes a working Kubernetes cluster, installed Ingress controller (class `nginx` in this example), a reachable MySQL/RDS database named `taskmanager`, and a container registry. Use your installed controller's actual class; no rewrite is needed. For public production use add TLS and authentication; the existing API has no authentication. Existing backend TLS configuration encrypts but does not verify the RDS certificate; configure CA verification before production.

## Build and push

```sh
export REGISTRY=your-dockerhub-username
 docker build --build-arg NGINX_CONFIG=nginx.ingress.conf -t "$REGISTRY/task-manager-frontend:v2" frontend
 docker build -t "$REGISTRY/task-manager-backend:v2" backend
 docker push "$REGISTRY/task-manager-frontend:v2"
 docker push "$REGISTRY/task-manager-backend:v2"
```

Replace `YOUR_REGISTRY` in both deployment YAML files with your registry. Private registries need imagePullSecrets. The default frontend build still supports Docker Compose; the ingress build serves static assets only.

## Deploy

```sh
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl -n task-manager create secret generic task-db --from-literal=DB_HOST=YOUR_RDS_ENDPOINT --from-literal=DB_USER=YOUR_DB_USER --from-literal=DB_PASSWORD=YOUR_DB_PASSWORD
kubectl apply -f k8s/frontend-deployment.yaml -f k8s/backend-deployment.yaml -f k8s/frontend-service.yaml -f k8s/backend-service.yaml -f k8s/ingress.yaml
kubectl -n task-manager get pods,svc,ingress
kubectl -n task-manager rollout status deployment/backend
kubectl -n task-manager rollout status deployment/frontend
```

Use the Ingress controller's reachable address. Check `curl http://INGRESS_ADDRESS/api/tasks` and open `http://INGRESS_ADDRESS/`. Allow TCP 3306 from the backend's actual network/security group to RDS. Do not apply the example Secret unchanged or commit real credentials. The backend creates the tasks table but requires the database to exist. Backend starts with one replica to avoid concurrent starter-task seeding in the existing code; scale after initialization (existing seeding can recur when the table is empty). Frontend starts with two replicas. For a controller other than nginx, adapt ingressClassName and controller-specific requirements. No cluster or registry deployment was performed here.
