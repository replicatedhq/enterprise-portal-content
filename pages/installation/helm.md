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

- Kubernetes cluster
- Helm 3.x installed on your workstation
- kubectl configured with cluster access

## Start or resume an installation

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

## After you install

Check that all pods are running with `kubectl get pods -n <namespace>`, using the namespace you installed into.

{{#if vendorNote}}
Note for the vendor, hidden from customers. Nothing sets `vendorNote`, so this
block never shows. Replace this whole block, including its first and last
lines, with how your customers reach your application: its address, how to
sign in the first time, and anything else they do next.
{{/if}}
