# Event Streams operator

The Event Streams operator installs, configures, and manages instances of Event Streams on your Kubernetes cluster.

Built on Apache Kafka®, [Event Streams](https://ibm.github.io/event-automation/es/about/overview/) is a high-throughput, fault-tolerant, event streaming platform that helps you build intelligent, responsive, event-driven applications.

This chart deploys the Event Streams operator. The Custom Resource Definitions (CRDs) are in the chart's `crds/` directory.

## Prerequisites

- The `kubectl` and `helm` command-line tools, configured to connect to your cluster.
- A Kubernetes cluster that meets the documented [container platform requirements](https://ibm.github.io/event-automation/support/matrix/#event-streams).
- A namespace for the operator.
- A storage class that supports block storage.
- An entitlement key stored as a pull secret named `ibm-entitlement-key` (or set `imagePullSecrets`).

For full requirements, see the [Event Streams installation documentation](https://ibm.github.io/event-automation/es/installing/installing-on-kubernetes/).

**Note:** Do not use this chart on clusters that have other Cloud Pak for Integration components installed.

## Installing the chart

```bash
helm install <release-name> ibm-eventstreams-operator-<chart-version>.tgz \
    -n <namespace> \
    --set watchAnyNamespace=<true|false>
```

Helm installs the CRDs on first install only.

## Upgrading the chart

`helm upgrade` does not upgrade CRDs. Apply the CRDs from the new chart manually, then run the upgrade
and set `previousVersion` to the app version you are upgrading from:

```bash
kubectl apply -f <extract-dir>/ibm-eventstreams-operator/crds/
helm upgrade <release-name> ibm-eventstreams-operator-<chart-version>.tgz \
    -n <namespace> \
    --set previousVersion=<previous-version>
```

## Configuration

The chart is based on the Strimzi cluster operator chart, so its values follow the
[Strimzi chart configuration](https://strimzi.io/docs/operators/latest/deploying.html#deploying-cluster-operator-helm-chart-str).
Commonly used values:

- `watchAnyNamespace` (default `false`): manage Event Streams instances in all namespaces.
- `watchNamespaces` (default `[]`): additional namespaces to watch.
- `imagePullSecrets` (default `ibm-entitlement-key`): name of the image pull secret.
- `createGlobalResources` (default `true`): create cluster-scoped resources such as ClusterRoles.

## Uninstalling the chart

```bash
helm uninstall <release-name> -n <namespace>
```

Helm does not remove CRDs. Deleting a CRD deletes all of its custom resources.

## Documentation

- [Event Streams documentation](https://ibm.github.io/event-automation/es/)
- [Sample configurations](https://github.com/IBM/ibm-event-automation/tree/main/event-streams/cr-examples/eventstreams/kubernetes) for Kubernetes platforms other than OpenShift
