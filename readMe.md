# Slot Deployments with Helm

**Scale one Helm chart into many services — without duplicating templates**

This repository demonstrates a slot-based Helm deployment pattern that allows you to deploy multiple independent services from a single Helm chart, driven entirely by values files.

The chart remains static. All variability (services, replicas, images, enablement) lives in `values.yaml`.

## Why Slot Deployments?

In real-world Helm usage, teams often start with one service per chart. Over time, this leads to:

*   **Chart duplication**
*   **Copy-pasted templates**
*   **Difficult upgrades**
*   **Inconsistent configurations**

Slot deployments solve this by treating services as data. With this pattern:

1.  One chart can deploy many services.
2.  Services can be added or removed without touching templates.
3.  Upgrades remain predictable and safe.
4.  Platform-style reuse becomes possible.

> **Core Principle:** The chart describes *how* to deploy one service. The values file decides *how many* services exist.

## Repository Structure

```text
slot-helm-demo/
└── slot-platform/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── slot-deployment.yaml
        ├── slot-service.yaml
        └── slot-configmap.yaml
```
### Requirements
Kubernetes (local or remote)

Helm v3+

kubectl

Tested with Docker Desktop Kubernetes.

### Quick Start
1. Create the demo project

``` bash
mkdir slot-helm-demo && cd slot-helm-demo
helm create slot-platform
cd slot-platform
```

2. Clean default templates

```bash
rm -rf templates/*
mkdir -p templates
# Note: Replace the templates with the slot-based templates from this repository.
```
3. Render the chart (optional but recommended)

Before installing, render the manifests locally to catch YAML or templating errors early:

```bash
helm template slots ./slot-platform -n demo-slots
```
4. Install the chart

```bash
kubectl create ns demo-slots
helm upgrade --install slots ./slot-platform -n demo-slots
```
5. Verify deployment

```bash
kubectl get pods -n demo-slots
kubectl get svc -n demo-slots
```
You should see one Deployment (and optional Service) per configured slot.


### Slot Configuration

Services are defined declaratively in values.yaml.

Example slot list

```Yaml
slotDeploymentList:
  - webapi
  - worker
  - redis
  - postgres
  - prometheus
```
Each entry corresponds to a slot, rendered using the same templates.

Proving the Slot Concept

Disable an existing service (Prometheus)

Update your values.yaml:

```Yaml
prometheus:
  enabled: false
```
No template changes required.
Add a new service (MailHog)
Update your values.yaml:
```Yaml
mailhog:
  enabled: true
  port: 8025
  image:
    repository: mailhog/mailhog
    tag: "v1.0.1"
  create:
    service: true
    config: false
```
Apply the change:
```bash
helm upgrade --install slots ./slot-platform -n demo-slots
```
Verify:
```bash
kubectl get pods -n demo-slots | grep -i mailhog
kubectl get pods -n demo-slots | grep -i prometheus || true
MailHog appears. Prometheus disappears. The chart remains untouched.
```

## Key Takeaways

Design Pattern: Slot deployment is a Helm chart design pattern.

Efficiency: It enables platform-style reuse without complexity.

Scalability: It dramatically reduces chart duplication and scales cleanly as services grow.