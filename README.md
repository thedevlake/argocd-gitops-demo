# Argo CD GitOps Deployment Lab

A hands-on Kubernetes GitOps project demonstrating declarative application deployment, automated synchronization, and continuous reconciliation using Argo CD, Kubernetes, and kind.

## Overview

This project demonstrates how GitOps can be used to manage Kubernetes application deployments.

A local Kubernetes cluster is provisioned using kind, and Argo CD is installed to continuously monitor a GitHub repository containing Kubernetes manifests.

Argo CD compares the desired state stored in Git with the live state of the Kubernetes cluster and reconciles differences through automated synchronization.

The project uses Nginx as a sample application to demonstrate how a change to a Kubernetes manifest can trigger an update to a running application without manually applying the updated configuration to Kubernetes.

## Project Screenshot

![Argo CD showing a healthy and synced Nginx application with three running replicas](screenshots/argocd-gitops-three-replicas.png)

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Commit and Push| B[GitHub Repository]
    B -->|Repository polling| C[Argo CD]
    C -->|Automated reconciliation| D[Local Kubernetes Cluster]
    D --> E[Nginx Deployment]
    E --> F[Nginx Pods]
    G[kind] -->|Provisions| D
```

### How it works

1. Kubernetes manifests are maintained in GitHub.
2. Argo CD monitors the configured repository and branch.
3. When a change is detected, Argo CD compares the desired configuration with the live cluster state.
4. Automated synchronization applies the required changes.
5. Kubernetes reconciles the Deployment and maintains the requested number of Pods.

## Technology Stack

| Technology     | Purpose                                       |
| -------------- | --------------------------------------------- |
| Kubernetes     | Container orchestration                       |
| kind           | Local Kubernetes cluster                      |
| Argo CD        | GitOps continuous delivery and reconciliation |
| OrbStack       | Docker-compatible container runtime           |
| kubectl        | Kubernetes cluster management                 |
| Git and GitHub | Version control and desired-state management  |
| Nginx          | Sample application                            |

## Implementation

### 1. Local Kubernetes environment

- Provisioned a two-node Kubernetes cluster using kind.
- Configured one control-plane node and one worker node.
- Verified both nodes reached the `Ready` state.

### 2. Argo CD installation

- Installed Argo CD in a dedicated `argocd` namespace.
- Accessed the Argo CD dashboard through Kubernetes port-forwarding.
- Verified that the Argo CD components were running.

### 3. Application deployment

Created Kubernetes manifests for:

- **Deployment:** Defines the Nginx container and desired replica count.
- **Service:** Exposes Nginx internally through a stable ClusterIP endpoint.

Connected Argo CD to this repository using an Argo CD Application resource.

### 4. Automated synchronization

Configured the Argo CD Application with:

- Automated synchronization.
- Pruning of resources removed from Git.
- Self-healing to correct manual changes to live resources.

### 5. GitOps scaling demonstration

Demonstrated Git-driven application scaling:

| Stage              | Desired replicas | Running replicas |
| ------------------ | ---------------: | ---------------: |
| Initial deployment |                1 |                1 |
| After Git change   |                3 |                3 |

The experiment:

1. Changed `replicas: 1` to `replicas: 3` in `kubernetes/deployment.yaml`.
2. Committed and pushed the change to GitHub.
3. Refreshed the Argo CD application to retrieve the latest repository revision.
4. Argo CD automatically synchronized the updated configuration.
5. Kubernetes created two additional Nginx Pods.

**Verified result:** Argo CD reported the application as `Synced` and `Healthy`, and Kubernetes reported all three Nginx replicas as ready and running.

No manual `kubectl scale` command was used.

## Repository Structure

```text
argocd-gitops-demo/
├── argocd/
│   └── application.yaml
├── docs/
│   └── local-argocd-setup.md
├── kind/
│   └── cluster-config.yaml
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
└── README.md
```

## Getting Started

### Prerequisites

- Docker-compatible container runtime
- kind
- kubectl
- Git

### Quick setup

Clone the repository:

```bash
git clone https://github.com/thedevlake/argocd-gitops-demo.git
cd argocd-gitops-demo
```

Create the local cluster:

```bash
kind create cluster --config kind/cluster-config.yaml --wait 5m
```

Install Argo CD:

```bash
kubectl create namespace argocd

kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Deploy the Argo CD Application:

```bash
kubectl apply -f argocd/application.yaml
```

For the complete installation, dashboard access, verification, GitOps demonstration, troubleshooting, and cleanup instructions, see the [Local Argo CD Setup Guide](docs/local-argocd-setup.md).

## Key Concepts Demonstrated

- Declarative Kubernetes configuration.
- Git as the source of truth.
- GitOps continuous reconciliation.
- Argo CD Application management.
- Automated synchronization.
- Kubernetes Deployments and Services.
- Replica scaling through Git commits.
- Self-healing and pruning.

## Project Status

**Core implementation completed.**

The local Kubernetes environment, Argo CD installation, Nginx deployment, automated synchronization, and Git-driven replica scaling demonstration have been successfully verified.

## Repository

[GitHub — argocd-gitops-demo](https://github.com/thedevlake/argocd-gitops-demo)
