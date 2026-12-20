# goit-devops-gitops
## GitOps Workflow

This repository manages the desired Kubernetes deployment
configuration for the GoIT DevOps Django application.

Jenkins builds Docker images using Kaniko, publishes them
to Amazon ECR and updates the Helm image tag in this repository.

Argo CD monitors the main branch and automatically synchronizes
the application with the Amazon EKS cluster.

## Configuration

| Parameter | Value |
|---|---|
| Branch | main |
| Helm chart | charts/django-app |
| Namespace | django |
| Application | django-app |
| Registry | Amazon ECR |
| Minimum replicas | 2 |
| Maximum replicas | 6 |
| CPU threshold | 70% |

## Validation

    helm lint charts/django-app
    helm template django-app charts/django-app --namespace django

## Security

Credentials are managed separately through Kubernetes Secrets
and Jenkins credentials.
