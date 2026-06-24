# Helm Release Automation Architecture

## Objective

The objective of this project is to learn and implement Helm-based application deployment and release management in Kubernetes.

## Components

### Kubernetes Cluster

* Kubernetes v1.29.15
* kubeadm-based cluster
* 1 Control Plane Node
* 1 Worker Node

### Helm

Helm is used as the package manager for Kubernetes.

Responsibilities:

* Package Kubernetes applications
* Manage releases
* Perform upgrades
* Perform rollbacks
* Manage environment-specific configurations

### Sample Application

* NGINX-based application
* Deployed using a custom Helm chart

### Environment Configuration

Separate values files are maintained for:

* Development
* UAT
* Production

This allows the same chart to be deployed differently across environments.

## Architecture Flow

Developer
↓
Helm Chart
↓
Helm Release
↓
Kubernetes API Server
↓
Deployment
↓
Pods
↓
Service
↓
Application

