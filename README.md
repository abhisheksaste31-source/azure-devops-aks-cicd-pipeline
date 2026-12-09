# 🚀 Azure DevOps CI/CD Pipeline with AKS & ACR

![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-CI%2FCD-0078D7?logo=azuredevops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-AKS-326CE5?logo=kubernetes&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Web%20Server-009639?logo=nginx&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Container%20Registry-0078D4)

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD pipeline that builds a containerized HTML web application, publishes its Docker image to Azure Container Registry (ACR), and deploys it to Azure Kubernetes Service (AKS) using Azure DevOps Pipelines.

The pipeline is triggered by changes to the `main` branch. Kubernetes runs two application replicas and exposes the application through a LoadBalancer service.

## 🏗️ Architecture Diagram

![Azure DevOps CI/CD to AKS Architecture](Architucture/Azure%20DevOps%20CI_CD%20to%20AKS%20Architecture.png)

> The Docker image is built and pushed to ACR during the Build stage. The Deploy stage applies the Kubernetes manifest to AKS, where nodes pull the image from ACR.

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| GitHub | Source code management |
| Azure DevOps Pipelines | CI/CD automation |
| Docker | Application containerization |
| Azure Container Registry (ACR) | Private container image storage |
| Azure Kubernetes Service (AKS) | Container orchestration |
| Kubernetes YAML | Declarative deployment and service configuration |
| NGINX | Static web server |
| HTML & CSS | Web application |

## ✨ Key Features

- Automatic pipeline trigger on pushes to `main`.
- Multi-stage YAML pipeline with Build and Deploy stages.
- Docker image build and push using `Docker@2`.
- Automated Kubernetes deployment using `KubernetesManifest@1`.
- Two application replicas managed by a Kubernetes Deployment.
- Public application access through a LoadBalancer service on port 80.
- Azure DevOps service connections for registry and cluster access.

## 🔄 CI/CD Workflow

1. The developer pushes application changes to GitHub.
2. Azure DevOps triggers the pipeline for the `main` branch.
3. The Build stage builds the Docker image using `nginx:alpine` and pushes `demo-app:latest` to ACR.
4. After a successful Build stage, the Deploy stage applies `k8s-deployment.yaml` to AKS.
5. AKS pulls the container image from ACR and manages the application pods.
6. Users access the application through the external IP of `demo-service`.

## 📂 Repository Structure

```text
.
├── Architucture/
│   └── Azure DevOps CI_CD to AKS Architecture.png
├── Dockerfile
├── index.html
├── azure-pipelines.yml
├── k8s-deployment.yaml
├── manifests/
│   ├── deployment.yml
│   └── service.yml
└── README.md
```

The active pipeline uses `k8s-deployment.yaml`. The separate files in `manifests/` are alternative manifests with different resource and image names; they are not used by the current pipeline.

## ⚙️ Prerequisites

- Azure subscription with an ACR registry and an AKS cluster.
- Azure DevOps organization and project connected to the GitHub repository.
- An available agent in the `Default` agent pool with Docker support.
- Docker Registry and Kubernetes service connections authorized for the pipeline.
- AKS identity authorized to pull images from ACR (for example, `AcrPull` for a standard non-ABAC registry).
- Azure CLI and kubectl for deployment verification.

## 🚀 Deployment Guide

### 1. Configure Azure resources

Create or select an ACR registry and an AKS cluster. Configure AKS image-pull access to the registry. For a standard non-ABAC registry, the following command can be used by an authorized Azure administrator:

```bash
az aks update --resource-group <resource-group> --name <aks-name> --attach-acr <acr-name>
```

### 2. Configure Azure DevOps service connections

Navigate to **Project settings → Service connections** and configure the following connections (or update the YAML to match your own names):

| Connection | Current configuration |
| --- | --- |
| Docker Registry | `reyadevopsacr` |
| Kubernetes | `reyaaks-default` |
| Agent pool | `Default` |
| ACR login server | `reyadevopsacr1.azurecr.io` |

Ensure the Docker Registry connection targets the same ACR login server referenced by the Kubernetes manifest.

### 3. Create and run the pipeline

In Azure DevOps, select **Pipelines → New pipeline → GitHub → Existing Azure Pipelines YAML file**. Select `/azure-pipelines.yml`, authorize the required connections, and run the pipeline.

### 4. Verify the deployment

```bash
az aks get-credentials --resource-group <resource-group> --name <aks-name>
kubectl get deployments
kubectl get pods -o wide
kubectl get svc demo-service
kubectl rollout status deployment/demo-app
```

Once the service receives an external IP and the pods are ready, open `http://<EXTERNAL-IP>` in a browser.

## 🐳 Docker Configuration

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html
EXPOSE 80
```

To test the application locally:

```bash
docker build -t demo-app:local .
docker run --rm -p 8080:80 demo-app:local
```

Open `http://localhost:8080`.

## ☸️ Kubernetes Configuration

| Setting | Value |
| --- | --- |
| Deployment | `demo-app` |
| Replicas | 2 |
| Container image | `reyadevopsacr1.azurecr.io/demo-app:latest` |
| Container port | 80 |
| Service | `demo-service` |
| Service type | LoadBalancer |
| Service / target port | 80 / 80 |

## 🔍 Troubleshooting

| Issue | Checks |
| --- | --- |
| `ImagePullBackOff` | Verify image name, tag, registry permissions and network access. |
| Pipeline queued | Check agent availability in the `Default` pool. |
| Build or deployment authorization failure | Verify service connection permissions and targets. |
| External IP pending | Check service events and Azure load balancer provisioning. |
| Old application after a new build | Check image tags and deployment rollout; reusing `latest` may not trigger a new rollout. |

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl describe svc demo-service
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 📈 Future Improvements

- Replace the mutable `latest` tag with a unique build ID in both pipeline stages and the deployed image reference for reliable rollouts and rollback.
- Add readiness and liveness probes, resource requests and limits.
- Integrate image vulnerability scanning and automated tests.
- Add Azure Monitor and application monitoring.
- Configure HTTPS, ingress and least-privilege access for production use.

These are proposed improvements, not features implemented in the current repository.

## 🧹 Cleanup

To remove the application resources from the configured Kubernetes namespace:

```bash
kubectl delete -f k8s-deployment.yaml
```

AKS, ACR and other Azure infrastructure may continue to incur charges. Delete unused dedicated lab resources after verifying that they are not shared with other projects.

## 🎯 Learning Outcomes

This project provides hands-on experience with Azure DevOps YAML pipelines, Docker image management, private container registries, Kubernetes deployments, service connections and cloud-native application delivery.

## 👨‍💻 Author

**Abhishek Saste** — Cloud & DevOps Enthusiast

[GitHub](https://github.com/abhisheksaste31-source) · [LinkedIn](https://www.linkedin.com/in/abhisheksaste/) · [Portfolio](https://abhisheksaste31-source.github.io/)

---

⭐ If you find this project useful, consider starring the repository.
