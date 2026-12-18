# IBM Usage Metering Helm Chart

## Overview

A Helm chart for IBM Usage Metering installation. IBM products can integrate with Usage Metering Service (UMS) to capture two types of product usage metrics: contractual metrics for compliance purposes, and adoption metrics for various scenarios related to usage analysis.

## Installation

### Fresh Installation

```bash
# Install cluster-scoped resources
helm install ibm-usage-metering-cluster-scoped <ibm-usage-metering-cluster-scoped-chart> 

# Install IBM Usage Metering
helm install ibm-usage-metering <ibm-usage-metering-chart>  \
  --namespace <target-namespace> \
  --create-namespace
```

### Migration from OLM

For migration from OLM-based deployment, see [helm-migration/README.md](../helm-migration/README.md).

## Configuration

### Main Chart Parameters (ibm-usage-metering Helm chart)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.licenseAccept` | Accept IBM license agreement | `true` |
| `global.imagePullPrefix` | Image registry prefix | `icr.io` |
| `global.imagePullSecret` | Image pull secret name | `ibm-entitlement-key` |
| `global.operatorNamespace` | Namespace where the operator is installed | `""` |
| `global.instanceNamespace` | Namespace where the IBM Usage Metering instance is created | `""` |
| `ibmUsageMetering.spec` | Custom IBM Usage Metering resource specification | `{}` |
| `ibmUsageMetering.imageRegistryNamespaceOperator` | Operator image registry namespace | `cpopen` |
| `ibmUsageMetering.imageRegistryNamespaceOperand` | Operand image registry namespace | `cpopen/cpfs` |
| `ibmUsageMetering.enableRoutes` | Enable OpenShift routes | `true` |
| `ibmUsageMetering.createRBAC` | Create RBAC resources required by the chart | `true` |

### Cluster-Scoped Chart Parameters (ibm-usage-metering-cluster-scoped Helm chart)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.instanceNamespace` | Namespace where the IBM Usage Metering instance is created | `""` |
| `ibmUsageMetering.executionMode` | Execution mode (`standard` or `processor_capacity_enabled`) | `standard` |
| `ibmUsageMetering.createRBAC` | Create RBAC resources required by the chart | `true` |
| `ibmUsageMetering.operand.serviceAccount.name` | Custom service account name for operand | `ibm-usage-metering-instance` |
| `ibmUsageMetering.features.nodeCpuCappingEnabled` | Enable node CPU capping RBAC rules | `true` |
| `ibmUsageMetering.features.kubeRBACAuthEnabled` | Enable Kubernetes RBAC authentication rules | `false` |
| `ibmUsageMetering.features.grouping.chargeback.enabled` | Enable chargeback (cost allocation) reporting. When true, grants `get`/`list` on `namespaces` cluster-wide. Chargeback always uses namespace grouping. | `false` |
| `ibmUsageMetering.features.grouping.chargeback.labelKey` | Namespace label key for chargeback groups. When not set, License Service applies its own default (`ibm-chargeback-group`). | `""` (unset) |
| `ibmUsageMetering.features.nssEnabled` | Enable namespace scope, so that License Service reads only the watched namespaces. Set to `false` to make License Service read pods, deployments, and `IBMLicensingDefinitions` in all namespaces. | `true` |

## Uninstalling

```bash
helm uninstall ibm-usage-metering --namespace <target-namespace>
helm uninstall ibm-usage-metering-cluster-scoped
```

## Documentation

- [IBM Usage Metering Service](https://ibm.biz/usage_metering_service)
