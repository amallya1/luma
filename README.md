# Luma

![Luma icon](./docs/icon.jpeg)

Luma is an onboarding platform for spinning up static customer applications in Kubernetes. It uses one reusable nginx Helm chart and application-specific overrides managed through Argo CD.



## High level context

![Context diagram](./docs/luma.drawio.png)

# Flow

Customer creates an onboarding issue with app-name on GitHub Issues
- GitHub Actions creates app overrirdes
- Operations approves the request via issue comment
- Application specific values.yaml, application.yaml and index.html are generated in seperate folder
- App is onbaorded to ArgoCD using kubectl apply command using apply_application job
- Argo CD syncs the Helm chart to Kubernetes
- Application runs inside Minikube

## Directory Structure

```text
luma/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── Namespace.yaml
│   ├── Deployment.yaml
│   ├── Service.yaml
│   ├── ConfigMap.yaml
│   └── Ingress.yaml
├── applications/
│   └── <app-name>/
│       ├── application.yaml
│       ├── values.yaml
│       └── index.html
└── files/
```

## Application Overrides

Luma generates an application folder under `applications`, for example `applications/bowser/values.yaml`.

## Sample Application

```yaml
appName: bowser
appPath: /bowser
app_deployment_name: bowser-nginx
customer1_config_map: bowser-config
replicaCount: 3
```

The override controls the application name and URL path.

## Prerequisites

- Kubernetes or Minikube
- Helm 3
- Argo CD
- nginx Ingress Controller
- A GitHub repository containing this chart

