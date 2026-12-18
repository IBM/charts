# IBM DevOps Loop

IBM DevOps Loop is a cloud-based continuous integration platform built on modern, cloud-native technologies that enables product teams to plan, code, test, and deploy the applications and also provides a holistic view of the progress in the DevOps cycle. Loop is built to install on IBM® Red Hat OpenShift & K8s platforms.

This is the short README for the Helm chart. The full installation guide and the upgrade runbook are inside the chart, with the install and operations tooling.

## Before you install

- An available Kubernetes or OpenShift cluster.
- [Helm](https://helm.sh/docs/intro/install/) 3.17 or later in the Helm 3 stream, or Helm 4.x.
- Valid public certificates issued by trusted certificate authorities.
- An entitlement key for the IBM Entitled Registry, and an `imagePullSecret` in every namespace you install into. The full guide shows the command.
- Read [Installation of DevOps Loop](https://www.ibm.com/docs/en/devops-loop/3.0.1?topic=administration-installation-devops-loop) for the required settings.

## Install

Fetch and extract the chart:

```bash
helm repo add ibm-helm https://raw.githubusercontent.com/IBM/charts/master/repo/ibm-helm --force-update
helm pull --untar ibm-helm/ibm-devops-loop --version <chart-version>
```

Then use the installer for your platform. You do not edit it. Copy the example settings file, fill in your values, and run the installer with it. The installer needs the license acceptance, the domain, the license server and a password seed, and stops before changing anything if one is missing. Mail server settings are optional and are not checked. Keep your copy outside the chart folder, because files inside the chart folder are stored in the Helm release.

```bash
cp ibm-devops-loop/scripts/loop-install.env.example ~/loop-install.env
bash ibm-devops-loop/scripts/IBM-loop-K8s-install.sh --config ~/loop-install.env
```

- Kubernetes: `ibm-devops-loop/scripts/IBM-loop-K8s-install.sh`
- OpenShift: `ibm-devops-loop/scripts/IBM-loop-OCP-install.sh`

`--print-settings` shows the values an installer will use (secrets hidden) and `--help` lists every setting. A setting given as an environment variable for one run overrides the file, for example `NAMESPACE=loop-test bash ... --config ~/loop-install.env`.

By default the installer uses the extracted chart in `./ibm-devops-loop`. Set `ROOT_DIR` to use another directory.

## Upgrading from an earlier 3.0.x release

<!-- Remove this section after 3.0.3. -->

- **Installers are no longer edited.** A routine upgrade is `helm upgrade --reset-then-reuse-values` and needs no settings file; see the full guide. If you run the installer (a new install, Helm 4, or adding Harbor), first copy your values from your old edited installer into a settings file (at least `NAMESPACE`, `HELM_NAME`, `DOMAIN`, `PASSWORD_SEED` and your storage classes) and check them with `--print-settings`. A `NAMESPACE` or `HELM_NAME` left out of the settings file falls back to `devops-loop` without an error, which could create a second install. An empty value (`NAMESPACE=`) is used as empty, so do not leave either one blank.
- **Installer copies pasted from an earlier README are no longer supported.** Run next to the extracted chart, they stop with `ERROR: MongoDB helper not found` before changing anything. Use the installer in `scripts/` with a settings file; do not set `ROOT_DIR` to get past that message.
- **Other tools** (backup and restore, observability, storage, demo) are packaged in `charts/loop-tools/scripts/`. `scripts/README.md` lists what is where.

## What is in this chart

| Where | What |
|---|---|
| `charts/loop-tools/docs/README.md` | Full installation guide: storage, Harbor, object storage, TLS, OpenShift, backup, uninstall |
| `charts/loop-tools/docs/UPGRADE-AND-OBJECT-STORAGE-MIGRATION.md` | Upgrade and object-storage migration runbook |
| `charts/loop-tools/scripts/` | Installers and helpers, `backup-restore`, `airgap`, `harbor`, `demo`, `AWS`, `GKE`, observability and storage-intelligence setup |

The tools are packaged in the chart but are not part of the Helm release. Their files are not executable in the archive; run them with `bash`. `scripts/` holds the installers, `airgap/airgap.sh` and the AWS and GKE setup scripts; every other tool is in `charts/loop-tools/scripts/`.
