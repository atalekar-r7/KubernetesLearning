# Kubernetes Mongo + Mongo-Express (POC)

This is a small **POC project** I made to understand **Kubernetes**.

Kubernetes is used for **container orchestration**—it helps keep containers running (self-healing), makes deployments repeatable, and manages networking between components.

In this repo, I deploy:
- **MongoDB**: the database where data is stored
- **Mongo Express**: a simple **web UI** to interact with MongoDB

---

## What’s inside

Kubernetes manifests included in this project:

- `mongo-secret.yaml`
  - Stores sensitive credentials (MongoDB root username/password) as a **Kubernetes Secret**.
- `mongo.yaml`
  - Creates the **MongoDB Deployment** (pod)
  - Creates a **ClusterIP Service** (`mongodb-service`) so other pods can reach MongoDB internally.
- `mongo-configmap.yaml`
  - Stores non-sensitive configuration (MongoDB service name / URL) in a **ConfigMap**.
- `mongo-express.yaml`
  - Creates the **Mongo Express Deployment** (pod)
  - Creates a **Service** for Mongo Express and exposes it via `type: LoadBalancer`.

---

## How it works (conceptually)

### 1) Secret → MongoDB Deployment
To start a MongoDB container, we must provide credentials like username and password.

- The credentials are stored in `mongo-secret.yaml`.
- In `mongo.yaml`, the MongoDB container reads them using `env.valueFrom.secretKeyRef`:
  - `MONGO_INITDB_ROOT_USERNAME`
  - `MONGO_INITDB_ROOT_PASSWORD`

### 2) MongoDB Service
In the same file (`mongo.yaml`) there is a Service named `mongodb-service`.

- It selects MongoDB pods using labels (`app: mongodb`)
- It enables stable internal DNS/service discovery inside the cluster

### 3) ConfigMap → Mongo Express Deployment
Mongo Express needs:
- MongoDB admin username/password (sensitive) → from **Secret**
- MongoDB server URL (non-sensitive) → from **ConfigMap**

- The URL is stored in `mongo-configmap.yaml`.
- In `mongo-express.yaml`, Mongo Express reads it using `env.valueFrom.configMapKeyRef`.

### 4) Mongo Express Service (external access)
`mongo-express.yaml` exposes Mongo Express using a Service:
- `type: LoadBalancer`
- `nodePort: 30000`

In Minikube, `LoadBalancer` is simulated; the easiest way to open it is:
- `minikube service mongo-express-service`

---

## Prerequisites

- `kubectl` installed
- `minikube` installed
- Docker (or another Minikube driver) working

Check tools:

```bash
kubectl version --client
minikube version
```

---

## Run it locally (Minikube)

From the folder where these YAML files exist:

```bash
cd "./kubernetes"
```

Start Minikube:

```bash
minikube start
```

Apply manifests in sequence (recommended):

```bash
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo.yaml
kubectl apply -f mongo-configmap.yaml
kubectl apply -f mongo-express.yaml
```

Verify everything is running:

```bash
kubectl get all
kubectl get pods
kubectl get svc
```

---

## Open Mongo Express UI

Run:

```bash
minikube service mongo-express-service
```

This will open (or print) a URL in your browser.

Login credentials:
- Username: `admin`
- Password: `pass`

> Note: These are Mongo Express basic-auth defaults if you don’t explicitly configure `ME_CONFIG_BASICAUTH_USERNAME` and `ME_CONFIG_BASICAUTH_PASSWORD`.

---

## Useful commands

### See logs

```bash
kubectl logs deploy/mongodb
kubectl logs deploy/mongo-express
```

### Port-forward (optional alternative)
If you don’t want to use `minikube service`, you can port-forward:

```bash
kubectl port-forward svc/mongo-express-service 8081:8081
```

Then open:
- http://localhost:8081

---

## Cleanup

Delete everything created by these manifests:

```bash
kubectl delete -f mongo-express.yaml
kubectl delete -f mongo-configmap.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-secret.yaml
```

Stop Minikube:

```bash
minikube stop
```

---

## Notes / Troubleshooting

- If pods are not starting, check:
  - `kubectl describe pod <pod-name>`
  - `kubectl logs <pod-name>`
- If the Mongo Express page doesn’t open, confirm the service exists:
  - `kubectl get svc mongo-express-service`
- On Minikube, `type: LoadBalancer` usually requires using:
  - `minikube service <service-name>`
  - (or `minikube tunnel` in some setups)

---

## Learning goals

This POC helped me understand:
- Deployments and Pods
- Services (internal and external exposure)
- Using Secrets for sensitive values
- Using ConfigMaps for non-sensitive configuration
- Basic workflow: apply → verify → access → troubleshoot
