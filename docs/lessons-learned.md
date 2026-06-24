# Lessons Learned

## Helm Concepts Learned

* Helm Repository
* Helm Chart
* Helm Release
* Helm Install
* Helm Upgrade
* Helm Rollback
* Helm History
* Helm Template Rendering
* Helm Packaging
* Helm Linting

## Kubernetes Concepts Reinforced

* Deployments
* Services
* ReplicaSets
* Readiness Probes
* Resource Management

## Troubleshooting Performed

### Readiness Probe Failure

Observed temporary readiness probe failures during NGINX startup.

Root Cause:
Application initialization delay.

Resolution:
Waited for application startup and verified probe success.

### Resource Quota Evaluation Timeout

Observed installation failure while installing a packaged chart.

Investigated:

* ResourceQuota
* Admission Controllers
* Cluster Health
* Node Status

Result:
Cluster remained healthy and issue appeared to be transient.

