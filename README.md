# EKS Docker Helm Deployment

A portfolio-ready sample project demonstrating how to containerize a Node.js application with Docker, publish the image to Amazon ECR, and deploy it to Amazon EKS using Kubernetes and Helm.

## Architecture

```text
Developer
   |
   | git push
   v
GitHub Repository
   |
   v
GitHub Actions (CI/CD + AWS OIDC)
   |
   +----> Build Docker image
   |          |
   |          v
   |       Amazon ECR
   |
   +----> Update kubeconfig
              |
              v
          Amazon EKS
              |
          Helm Release
              |
        Kubernetes Deployment
           /          \
        Pod 1        Pod 2
              |
       Kubernetes Service
              |
       AWS Load Balancer
```

## Repository structure

```text
app/                    Node.js demo application and Dockerfile
docker/                 Local Docker Compose configuration
kubernetes/             Raw Kubernetes manifests for learning
helm/eks-app/           Reusable Helm chart
.github/workflows/      GitHub Actions deployment workflow
screenshots/            Add your real deployment screenshots here
```

## Prerequisites

- Docker
- kubectl
- Helm 3
- AWS CLI v2
- An AWS account with permissions to use ECR and EKS
- An existing EKS cluster and an ECR repository

## 1. Run locally with Node.js

```bash
cd app
npm start
```

Open `http://localhost:3000`. Health endpoints: `/health` and `/ready`.

## 2. Build and run with Docker

From the repository root:

```bash
docker build -t eks-docker-helm-demo:1.0.0 ./app
docker run --rm -p 3000:3000 eks-docker-helm-demo:1.0.0
```

Or use Docker Compose:

```bash
docker compose -f docker/docker-compose.yml up --build
```

Open `http://localhost:3000`.

## 3. Push the image to Amazon ECR

Replace the placeholders with your real AWS region, account ID and ECR repository.

```bash
aws sts get-caller-identity
aws ecr create-repository --repository-name eks-docker-helm-demo --region <AWS_REGION>
aws ecr get-login-password --region <AWS_REGION> | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com
docker tag eks-docker-helm-demo:1.0.0 <ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/eks-docker-helm-demo:1.0.0
docker push <ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/eks-docker-helm-demo:1.0.0
```

## 4. Connect kubectl to EKS

```bash
aws eks update-kubeconfig --region <AWS_REGION> --name <EKS_CLUSTER_NAME>
kubectl get nodes
```

## 5. Deploy using the Helm chart

First validate the chart:

```bash
helm lint ./helm/eks-app
helm template eks-demo ./helm/eks-app
```

Deploy using your ECR image:

```bash
helm upgrade --install eks-demo ./helm/eks-app \
  --namespace eks-demo \
  --create-namespace \
  --set image.repository=<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/eks-docker-helm-demo \
  --set image.tag=1.0.0 \
  --wait
```

Check the deployment:

```bash
kubectl get pods -n eks-demo
kubectl get svc -n eks-demo
kubectl rollout status deployment/eks-demo-eks-app -n eks-demo
```

When the AWS Load Balancer address appears:

```bash
kubectl get svc eks-demo-eks-app -n eks-demo
```

Open the external address in a browser.

## 6. Optional: deploy raw Kubernetes manifests

Update the image in `kubernetes/deployment.yaml` to your ECR image, then run:

```bash
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
kubectl get all -n eks-demo
```

Use either the raw manifests or Helm for a deployment; the Helm release is the primary path in this project.

## 7. GitHub Actions CI/CD setup

The workflow at `.github/workflows/deploy-to-eks.yml` builds and pushes an image, then deploys it using Helm after a push to `main`.

Configure these GitHub repository settings:

**Repository variables**
- `AWS_REGION`: AWS region, for example `ap-south-1`
- `ECR_REPOSITORY`: `eks-docker-helm-demo`
- `EKS_CLUSTER_NAME`: your EKS cluster name

**Repository secret**
- `AWS_ROLE_ARN`: IAM role ARN trusted for GitHub Actions OIDC

The IAM role must trust the GitHub OIDC provider and have the minimum permissions required for ECR push and EKS access. The role's Kubernetes identity must also be authorized to deploy into the `eks-demo` namespace. Do not store AWS access keys in the repository.

The workflow assumes the EKS cluster and ECR repository already exist. It does not create AWS infrastructure.

## Troubleshooting

| Symptom | Checks |
|---|---|
| `ImagePullBackOff` | Verify image URI/tag, ECR permissions and worker-node pull access |
| `CrashLoopBackOff` | Run `kubectl logs <pod> -n eks-demo` and inspect probes |
| Service has no external address | Check AWS Load Balancer provisioning, subnet tags and events |
| `kubectl` access denied | Check AWS identity and EKS access entry / RBAC permissions |
| Helm release fails | Run `helm status eks-demo -n eks-demo` and `kubectl describe` |

## Cleanup

```bash
helm uninstall eks-demo -n eks-demo
kubectl delete namespace eks-demo
```

Delete the ECR repository and AWS resources separately when no longer needed. AWS resources such as EKS clusters and load balancers may incur charges.

## Screenshots

Add genuine screenshots of:
1. Successful Docker build and container response
2. ECR image tag
3. EKS nodes ready
4. Helm release deployed
5. Kubernetes pods and LoadBalancer service
6. Application open in a browser

Do not add fabricated screenshots or claim a cloud deployment succeeded until you have run it.

## What this project demonstrates

- Docker image creation and container execution
- Kubernetes Deployment, Service, probes and resource requests/limits
- Helm chart structure and configurable values
- Amazon ECR and Amazon EKS deployment flow
- GitHub Actions CI/CD using AWS OIDC
- Basic rollout verification and troubleshooting

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
