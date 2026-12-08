# poc2-gitops

GitOps repository for POC-2. ArgoCD watches this repo and deploys what it describes to the EKS cluster.

```
charts/
└── sample-app/            Helm chart for the sample app
    ├── Chart.yaml
    ├── values.yaml        image repository + tag, replicas, ALB Ingress settings
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml   creates a public ALB through the AWS Load Balancer Controller
```

## How changes flow

1. Jenkins builds and scans a new image, pushes it to Amazon ECR, then updates `image.tag` in `values.yaml` here.
2. ArgoCD sees the new commit and syncs the Helm release in the cluster.
3. No one runs `kubectl apply` or `helm upgrade` by hand: Git is the source of truth.

## Before destroying the infrastructure

Delete the ArgoCD Application (or the Ingress) first, so the AWS Load Balancer Controller removes the app's ALB. Otherwise `terraform destroy` cannot delete the VPC.
