# Kubernetes deployment

This deployment runs the API Gateway and four internal services on Kubernetes.
MongoDB is external: set `MONGODB_URI` to a MongoDB Atlas connection string.
There is deliberately no MongoDB Deployment, StatefulSet, or Service in these
manifests.

## 1. Build images locally with Minikube

Run these commands from the repository root (`HouseHold-Management-System`):

```powershell
minikube start
minikube addons enable ingress
minikube docker-env --shell powershell | Invoke-Expression
docker build -t household/api-gateway:1.0 .\api-gateway
docker build -t household/registration-service:1.0 .\registration-service
docker build -t household/login-service:1.0 .\login-service
docker build -t household/household-service:1.0 .\household-service
docker build -t household/chore-service:1.0 .\chore-service
```

For a remote cluster, push the same image names to a registry and change the
image names in `deployment.yaml`.

## 2. Configure secrets and deploy

Copy `k8s\secret-template.yaml` to `k8s\secret.yaml`, replace every
placeholder (including the one-time Admin account), and keep the resulting
file private:

```powershell
Copy-Item .\k8s\secret-template.yaml .\k8s\secret.yaml
kubectl apply -f .\k8s\namespace.yaml
kubectl apply -f .\k8s\secret.yaml
kubectl apply -f .\k8s\configmap.yaml
kubectl apply -f .\k8s\pvc.yaml
kubectl apply -f .\k8s\deployment.yaml
kubectl apply -f .\k8s\services.yaml
kubectl apply -f .\k8s\ingress.yaml
kubectl -n household wait --for=condition=available deployments --all --timeout=180s
kubectl -n household wait --for=condition=available deployment/api-gateway --timeout=180s
kubectl apply -f .\k8s\admin-seed-job.yaml
kubectl -n household wait --for=condition=complete job/household-admin-seed --timeout=120s
kubectl -n household logs job/household-admin-seed
kubectl -n household delete job household-admin-seed
```

The seed Job creates the Admin account once in MongoDB Atlas and is then
deleted so the long-running application returns to seven Pods. Keep the
credentials in the uncommitted `k8s\secret.yaml`.

The gateway is the only public service. Registration and login are public
*routes* through the gateway; their Kubernetes Services remain `ClusterIP`.
Household and chore routes additionally require the JWT enforced by the
gateway.

## 3. Fanout DNS

Create a Fanout DNS record for the domain you control:

| Record | Value |
|---|---|
| `household.aupp.com` | the Minikube/EC2 ingress public IP or hostname |

Use the same hostname in `k8s\ingress.yaml` and wait for DNS propagation:

```powershell
minikube ip
kubectl -n ingress-nginx get svc ingress-nginx-controller
kubectl -n household get ingress household-gateway
curl http://household.aupp.com/health
```

`household.aupp.com` is an example hostname. Before deployment, replace it
with a hostname under a domain your team is authorized to manage, both in the
Ingress YAML and in the Fanout DNS record. Do not claim the DNS requirement is
complete until that real record resolves to the cluster ingress.

For an EC2 cluster, point Fanout DNS to the EC2 public IP or an Elastic Load
Balancer address and open only ports 80/443. Do not publish ports 3000-3004.

## 4. Verify routing and the shared volume

```powershell
kubectl -n household get pods,svc,ingress
$pod = kubectl -n household get pods -l app=api-gateway -o jsonpath='{.items[0].metadata.name}'
kubectl -n household exec $pod -c api-gateway -- sh -c "tail -n 20 /var/log/household/gateway.log"
kubectl -n household logs $pod -c log-reader --tail=20
```

Send a gateway request before running the log commands. The `api-gateway`
container writes stdout/stderr to
`/var/log/household/gateway.log`. The `log-reader` sidecar reads that same
PVC-backed volume. Both Gateway replicas mount the same claim. The claim uses
Minikube's `standard` StorageClass and `ReadWriteOnce`, which is suitable for
this single-node Minikube cluster. For a multi-node cluster, use a storage
provisioner that supports `ReadWriteMany` if the Pods may run on different
nodes.
