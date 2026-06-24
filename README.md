# Helm Release Automation

## Project Overview

This project demonstrates Helm-based application deployment and release management in Kubernetes.

The objective of this project was to learn how Helm simplifies Kubernetes application deployment, upgrades, rollbacks, configuration management, and environment-specific deployments.

Instead of manually managing multiple Kubernetes YAML files, Helm was used to package, template, version, and deploy applications consistently across different environments.

---

## Learning Objectives

Through this project I learned:

* Helm installation and configuration
* Helm repositories
* Helm charts
* Helm releases
* Helm upgrades
* Helm rollbacks
* Helm templating
* Helm values files
* Multi-environment deployments
* Helm packaging
* Helm troubleshooting

---

## Technologies Used

### Kubernetes

* Kubernetes v1.29.15
* kubeadm
* containerd

### Operating System

* Rocky Linux

### Virtualization

* Oracle VirtualBox

### DevOps Tools

* Helm v3
* Git
* GitHub

---

## Architecture

Developer
→ Helm Chart
→ Helm Release
→ Kubernetes API
→ Deployment
→ ReplicaSet
→ Pods
→ Service
→ Application

---

## Repository Structure

helm-release-automation/

├── charts/

│   └── sample-app/

├── environments/

│   ├── dev-values.yaml

│   ├── uat-values.yaml

│   └── prod-values.yaml

├── docs/

├── screenshots/

├── scripts/

└── README.md

---

## Helm Concepts Implemented

### Helm Repository

Added Bitnami Helm Repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### Helm Chart Deployment

```bash
helm install nginx-demo bitnami/nginx
```

### Helm Upgrade

```bash
helm upgrade nginx-demo bitnami/nginx \
--set service.type=NodePort
```

### Helm Rollback

```bash
helm rollback nginx-demo 1
```

### Helm History

```bash
helm history nginx-demo
```

### Helm Manifest Inspection

```bash
helm get manifest nginx-demo
```

---

## Custom Helm Chart Development

Created a custom Helm chart:

```bash
helm create sample-app
```

Generated components:

* Chart.yaml
* values.yaml
* deployment.yaml
* service.yaml
* ingress.yaml
* _helpers.tpl

---

## Environment-Based Deployments

### Development

```yaml
replicaCount: 1

service:
  type: ClusterIP
```

### UAT

```yaml
replicaCount: 2

service:
  type: NodePort
```

### Production

```yaml
replicaCount: 3

service:
  type: LoadBalancer
```

---

## Helm Template Rendering

Render manifests without deployment:

```bash
helm template sample-app-dev .
```

Benefits:

* Validate templates
* Debug charts
* Preview generated manifests

---

## Helm Packaging

Validate chart:

```bash
helm lint .
```

Package chart:

```bash
helm package .
```

Generated package:

```text
sample-app-0.1.0.tgz
```

---

## Troubleshooting

### Readiness Probe Failure

Issue:

Readiness probe failed during application startup.

Resolution:

Waited for application initialization and verified readiness probe success.

### Resource Quota Evaluation Timeout

Issue:

Installation failed with resource quota evaluation timeout.

Investigation performed:

* Checked ResourceQuota
* Checked Cluster Health
* Checked Nodes
* Checked Helm Releases

Result:

Cluster remained healthy and issue appeared to be temporary.

---

## Skills Gained

### Kubernetes

* Deployments
* ReplicaSets
* Services
* Readiness Probes

### Helm

* Chart Development
* Chart Packaging
* Release Management
* Upgrades
* Rollbacks
* Template Rendering
* Multi-Environment Configuration

### DevOps

* Deployment Automation
* Configuration Management
* Troubleshooting
* Infrastructure as Code Principles

---

## Future Enhancements

* GitHub Actions Integration
* ArgoCD Integration
* GitOps Workflow
* Helm Chart Repository
* Security Hardening
* Monitoring Integration

---

## Project Outcome

Successfully implemented the complete Helm lifecycle including installation, deployment, upgrades, rollbacks, chart development, environment-specific configurations, packaging, and troubleshooting in a Kubernetes environment.

