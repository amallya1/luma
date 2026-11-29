# Luma

![Luma icon](./docs/icon.jpeg)

Luma is an onboarding platform for spinning up static customer applications in Kubernetes. It uses one reusable nginx Helm chart and application-specific overrides managed through Argo CD.

## Architecture
<Insert Image>

## Directory  Structure
'''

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
'''

## Application Overrides

Luma generates an application folder under applications. eg: applications/bowser/values.yaml
  
## Sample Application
applications/bowser/values.yaml
        appName: bowser
        appPath: /bowser
        app_deployment_name: bowser-nginx
        customer1_config_map: bowser-config
        replicaCount: 3

The override file controls the application name, URL prefix

## Prerequisites

- Kubernetes or Minikube
- Helm 3
- Argo CD
- nginx Ingress Controller
- A GitHub repository containing this chart
    
