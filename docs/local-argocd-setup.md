# Local Kubernetes GitOps with Argo CD

This guide documents how to provision a local Kubernetes cluster using kind, install Argo CD, deploy an Nginx application from GitHub, and demonstrate automated GitOps synchronization.

## 1. Architecture

The project uses Git as the source of truth for Kubernetes configuration.

```text
        Developer
            |
            | Git commit & push
            v
       GitHub Repository
       (main branch)
            |
            | Repository polling
            v
          Argo CD
            |
            | Reconciliation
            v
      Local Kubernetes
         (kind)
            |
            v
       Nginx Deployment
            |
            v
         Nginx Pods
```

### Components

| Component | Purpose                                     |
| --------- | ------------------------------------------- |
| OrbStack  | Docker-compatible local container runtime   |
| kind      | Creates a local Kubernetes cluster          |
| kubectl   | Interacts with the Kubernetes API           |
| Argo CD   | Implements GitOps continuous delivery       |
| GitHub    | Stores the desired Kubernetes configuration |
| Nginx     | Example application deployed to Kubernetes  |

## 2. Prerequisites

Install and configure:

- Docker-compatible container runtime (OrbStack was used).
- kubectl
- kind
- Git
- GitHub account

Verify the installations:

```bash
docker version
kubectl version --client
kind version
git --version
```

## 3. Create the Kubernetes cluster

The cluster uses two nodes: one control-plane node and one worker node.

Two nodes were selected to keep local resource consumption manageable.

Create the cluster:

```bash
kind create cluster \
  --config kind/cluster-config.yaml \
  --wait 5m
```

Verify the active context:

```bash
kubectl config current-context
```

Expected context:

```text
kind-argocd-lab
```

Verify the nodes:

```bash
kubectl get nodes -o wide
```

Both nodes should report `Ready`.

The cluster used Kubernetes v1.34.11.

> Important: Verify the current Kubernetes context before applying manifests. This project targets the local kind cluster, not an AWS EKS cluster.

## 4. Install Argo CD

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD using its official installation manifest:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Check the Argo CD components:

```bash
kubectl get pods -n argocd
```

Wait until the Argo CD pods are running and ready.

## 5. Access the Argo CD dashboard

Forward the Argo CD server service to your local machine:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Keep this terminal running.

Open:

https://localhost:8080

The browser may display a certificate warning because this is a local development setup.

### Retrieve the initial admin password

In another terminal:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Log in with:

- Username: `admin`
- Password: the value returned by the command

Do not commit the password or other credentials to Git.

## 6. Deploy the Nginx application

The application manifests are stored in the `kubernetes/` directory.

### Deployment

The Deployment defines the desired number of Nginx Pods and the container image.

File: `kubernetes/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx
  labels:
    app: nginx

spec:
  replicas: 1

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
```

### Service

The Service provides a stable internal endpoint and routes traffic to Pods matching the `app: nginx` label.

File: `kubernetes/service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

## 7. Connect Argo CD to GitHub

The Argo CD Application resource tells Argo CD which repository to monitor and where to deploy its manifests.

File: `argocd/application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: nginx
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/thedevlake/argocd-gitops-demo.git
    targetRevision: main
    path: kubernetes

  destination:
    server: https://kubernetes.default.svc
    namespace: default

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Synchronization settings

- `automated`: Argo CD automatically synchronizes detected Git changes.
- `prune: true`: Resources removed from Git can be removed from the cluster.
- `selfHeal: true`: Argo CD corrects live configuration drift.

Apply the Application resource:

```bash
kubectl apply -f argocd/application.yaml
```

Check its status:

```bash
kubectl get applications -n argocd
```

Expected initial status:

```text
NAME    SYNC STATUS   HEALTH STATUS
nginx   Synced        Healthy
```

## 8. Verify the deployment

Inspect the Deployment, Pods, and Service:

```bash
kubectl get deployment,pods,svc -n default
```

The initial Deployment should have one ready replica.

### Test the Nginx application

Forward the Nginx Service to local port 8081:

```bash
kubectl port-forward svc/nginx 8081:80 -n default
```

Keep this terminal running.

In another terminal:

```bash
curl http://localhost:8081
```

A successful response contains:

```html
<h1>Welcome to nginx!</h1>
```

The two port-forwards serve different purposes:

| Local address    | Destination       |
| ---------------- | ----------------- |
| `localhost:8080` | Argo CD dashboard |
| `localhost:8081` | Nginx application |

## 9. Demonstrate GitOps synchronization

The GitOps experiment demonstrates how a change in Git automatically updates the running Kubernetes application.

### Step 1: Change the desired replica count

Open:

`kubernetes/deployment.yaml`

Change:

```yaml
replicas: 1
```

To:

```yaml
replicas: 3
```

### Step 2: Commit and push the change

```bash
git add kubernetes/deployment.yaml

git commit -m "feat: scale nginx deployment to three replicas"

git push origin main
```

### Step 3: Refresh Argo CD if necessary

Argo CD periodically checks the repository for changes.

If the latest revision has not appeared, use Refresh or Hard Refresh in the Argo CD dashboard.

Automatic synchronization is enabled, so manually synchronizing the application is not necessary for this demonstration.

### Step 4: Verify synchronization

Check Argo CD:

```bash
kubectl get applications -n argocd
```

Check Kubernetes:

```bash
kubectl get deployment,pods -n default
```

Expected Deployment state:

```text
deployment.apps/nginx   3/3   3   3
```

Three Nginx Pods should be running and ready.

The demonstrated workflow is:

1. Change the desired state in Git.
2. Commit and push to GitHub.
3. Argo CD detects the updated revision.
4. Argo CD synchronizes the application.
5. Kubernetes creates the additional Pods.
6. The live cluster matches the desired state in Git.

No manual `kubectl scale` command is required.

## 10. Troubleshooting

### kubectl is targeting the wrong cluster

Check the current context:

```bash
kubectl config current-context
```

Expected:

```text
kind-argocd-lab
```

### Argo CD pods are not ready

Inspect the pods:

```bash
kubectl get pods -n argocd
```

Inspect a specific pod:

```bash
kubectl describe pod <pod-name> -n argocd
```

### Cannot connect to localhost:8081

Ensure the Nginx port-forward is running:

```bash
kubectl port-forward svc/nginx 8081:80 -n default
```

The Argo CD port-forward on 8080 does not expose Nginx.

### Argo CD has not detected a Git change

Refresh the application in the dashboard and inspect its synchronization status.

Check the observed revision and synchronization history if the application does not update.

### Nginx Pods are not becoming ready

Inspect the Deployment and Pods:

```bash
kubectl describe deployment nginx -n default
kubectl get pods -n default
kubectl describe pod <pod-name> -n default
```

## 11. Cleanup

When the demonstration is complete, delete the local kind cluster:

```bash
kind delete cluster --name argocd-lab
```

This removes the local cluster and its deployed resources.

It does not delete the GitHub repository.

---

## Project repository

https://github.com/thedevlake/argocd-gitops-demo
