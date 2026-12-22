# Argo CD GitOps Repository for Kubernetes Cluster

This repository implements GitOps practices for managing Kubernetes clusters using Argo CD.

## Repository Structure

```
.
├── applications/          # Application manifests (per-cluster)
├── infrastructure/        # Cluster-wide infrastructure (namespaces, RBAC, etc.)
├── gitops/                # Optional: cluster resources or GitOps tooling
├── README.md
└── .gitignore
```

## Getting Started

1. **Install Argo CD** in your cluster (if not already installed)
2. **Add this repository** as a Git source in Argo CD
3. **Sync applications** to deploy your workloads
4. **Commit changes** to Git to trigger syncs (GitOps principle)

## Key Principles Applied

- **Declarative**: All desired state is defined in Git
- **Version Control**: Git is the single source of truth
- **Automated Sync**: Argo CD continuously syncs cluster state to match Git
- **Separation of Concerns**: Cluster infrastructure vs. application manifests

## Directory Structure

### applications/
- Contains application manifests for workloads (Deployments, Services, etc.)
- Organized by cluster or environment (e.g., `argocd-main`, `prod`, `dev`)

### infrastructure/
- Cluster-wide resources (namespaces, RBAC, CRDs)
- Cluster configuration (e.g., `cluster-config.yaml`)

### gitops/
- Optional: tools or scripts for GitOps operations

## Example Application Manifest

See `applications/argocd-main` for a sample Argo CD application manifest.