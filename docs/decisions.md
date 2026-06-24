# Design Decisions

## Why Helm?

Managing multiple Kubernetes YAML files manually becomes difficult as applications grow.

Helm provides:

* Version control for releases
* Reusable templates
* Environment-specific configuration
* Rollback capability

## Why Environment Values Files?

Instead of maintaining separate deployment manifests for each environment, environment-specific values files were used.

Benefits:

* Reduced duplication
* Easier maintenance
* Consistent deployments

## Why Use a Custom Chart?

The project started with a Bitnami NGINX chart to understand Helm concepts and later moved to a custom chart to understand Helm templating and chart development.

