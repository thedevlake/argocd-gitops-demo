# ArgoCD GitOps Deployment Lab

A hands-on Kubernetes GitOps project demonstrating automated application deployment and continuous reconciliation using Argo CD, Kubernetes and kind.

## Overview

This project explores how GitOps can be used to manage Kubernetes application deployments declaratively.

The objective is to build a local Kubernetes environment, deploy Argo CD, connect it to a Git repository and configure automated synchronization between the desired application state stored in Git and the actual state running in Kubernetes.

The project will demonstrate how a change to a Kubernetes manifest in Git can automatically trigger an update to a running application without manually applying the configuration to the cluster.

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Commit and Push| B[GitHub Repository]
    B -->|Detect configuration changes| C[Argo CD]
    C -->|Reconcile desired state| D[Kubernetes Cluster]
    D --> E[Nginx Deployment]
    E --> F[Application Pods]
    G[kind] -->|Provides local cluster| D
```

## Technology Stack

| Technology        | Purpose                                  |
| ----------------- | ---------------------------------------- |
| Kubernetes        | Container orchestration                  |
| kind              | Local Kubernetes cluster                 |
| Argo CD           | GitOps continuous delivery               |
| Docker / OrbStack | Container runtime                        |
| kubectl           | Kubernetes cluster management            |
| Git & GitHub      | Version control and configuration source |

## Implementation Roadmap

- [ ] Set up a local Kubernetes cluster using kind.
- [ ] Install and configure Argo CD.
- [ ] Create Kubernetes Deployment and Service manifests for Nginx.
- [ ] Connect Argo CD to the GitHub repository.
- [ ] Configure automated synchronization.
- [ ] Demonstrate automated replica scaling through Git commits.
- [ ] Document the architecture, setup process and troubleshooting steps.

## Key Learning Objectives

- Understand declarative Kubernetes resource management.
- Understand GitOps principles and continuous reconciliation.
- Explore Argo CD architecture and application synchronization.
- Understand the relationship between desired and actual cluster state.
- Practise Kubernetes deployment troubleshooting.
- Build a reproducible GitOps workflow.

## Project Status

**In Progress** — Environment preparation and initial repository setup.

## Documentation

The complete setup guide, including installation instructions, commands and troubleshooting notes, will be maintained in [`docs/local-argocd-setup.md`](docs/local-argocd-setup.md).
