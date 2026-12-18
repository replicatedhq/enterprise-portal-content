---
title: Linux (kURL)
visible_when:
  entitlements:
    - isKurlInstallEnabled
---

# Linux (kURL)

Provision a new embedded Kubernetes cluster on a Linux server with the kURL
installer and deploy your application into it. Select your network availability
below. The install steps update to match.

## Requirements

- A Linux server with root or sudo access

## Start or resume an installation

<PendingInstallSelector method="kurl" />

<NewInstall method="kurl" />

<InstanceName method="kurl" />

## Configuration

Customize the options below. The install steps will update automatically based
on your selections.

<NetworkAvailability installType="kurl" />
<VersionSelector installType="kurl" />

## Install

<Warning>
The install command must be run as root or with sudo. Running without elevated privileges will cause the installation to fail.
</Warning>

<InstallStep stepNumber={1} title="Download your license">

<LicenseDownload />

</InstallStep>

<Note>
The steps below are personalized to your selected installation. If you switch
installations or rename your instance, the steps will update automatically.
</Note>

<KurlInstallAssets stepNumber={2} />

## After you install

When the installer finishes, it prints the Admin Console URL and password. Open
the URL in your browser and upload the license you downloaded in step 1.{{#if entitlements.isAirgapSupported}} For
an air gap install, also upload the application air gap bundle.{{/if}} Complete
configuration and preflight checks, then deploy.

Bookmark the Admin Console URL. You use it to manage the application: apply
updates, check status, and change configuration.

{{#if vendorNote}}
Note for the vendor, hidden from customers. Nothing sets `vendorNote`, so this
block never shows. Replace this whole block, including its first and last
lines, with how your customers reach your application: its address, how to
sign in the first time, and anything else they do next.
{{/if}}
