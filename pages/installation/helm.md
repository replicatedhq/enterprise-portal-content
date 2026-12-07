---
title: Existing Cluster (Helm)
visible_when:
  entitlements:
    - isHelmInstallEnabled
---

# Existing Cluster (Helm)

Install your application on a Kubernetes cluster using Helm charts. Read the docs or select your deployment preferences.

## Requirements

Review the following prerequisites before installing.

- Kubernetes cluster v1.26 or later
- Helm 3.x installed on your workstation
- kubectl configured with cluster access

## Choose an installation

<PendingInstallSelector method="helm" />

<NewInstall method="helm" />

<InstanceName method="helm" />

## Configuration

Customize the options below. The install commands will update automatically based on your selections.

<KubernetesDistribution />
<NetworkAvailability installType="helm" />
<RegistryAccess />
<VersionSelector installType="helm" />

## Install

<Note>
The commands below are personalized to your selected installation. If you switch installations or rename your instance, the commands will update automatically.
</Note>

<HelmInstallAssets />

## Post-Install

<Note>
After installation, verify that all pods are running with `kubectl get pods` before proceeding to post-installation configuration.
</Note>

See the post-installation documentation for next steps including configuring TLS, setting up backups, and connecting to your identity provider.
