# Luma

![Luma icon](./docs/icon.jpeg)

Luma is an onboarding platform for spinning up static customer applications in Kubernetes. It uses one reusable nginx Helm chart and application-specific overrides managed through Argo CD.

A github issue needs to be created to be created to speofic the app name. The app is also used as a url path, \<app-name>. 
![Github Issue to get a new app name](./docs/issue-template-screenshot.png)

## High level context

![Context diagram](./docs/luma.drawio.png)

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

