---
title: Linux (Embedded Cluster)
visible_when:
  entitlements:
    - isEmbeddedClusterDownloadEnabled
---

# Linux (Embedded Cluster)

Install your application on a Linux server using Embedded Cluster. Read the docs or select your deployment preferences.

## Requirements

Confirm the target host meets these minimums before installing:

- 2 CPU cores
- On x86 hosts, a CPU that supports x86-64-v2
- 2 GB of memory
- 40 GiB of disk space for the data directory, less than 80% full
- Root or sudo access
- Inbound TCP port 30000 (the default) from your browser to the host. You finish setup in the browser at the URL the installer prints. If the port is not reachable, use an SSH tunnel, for example `ssh -L 30000:HOST_IP:30000 USER@HOST`, and open the URL with `localhost` as the host.

The installer checks CPU, memory, and disk space before it installs and stops if the host does not meet them. The application may need more than these minimums.

## Start or resume an installation

<PendingInstallSelector method="linux" />

<NewInstall method="linux" />

<InstanceName method="linux" />

## Configuration

Customize the options below. The install commands will update automatically based on your selections.

<NetworkAvailability installType="linux" />
<VersionSelector installType="linux" />

## Install

<Warning>
The install command must be run as root or with sudo. Running without elevated privileges will cause the installation to fail.
</Warning>

SSH into your target machine and run the following command.

<Note>
The commands below are personalized to your selected installation. If you switch installations or rename your instance, the commands will update automatically.
</Note>

<LinuxInstallAssets />

## After you install

The installer prints a URL. Open it in your browser to finish setup. Bookmark it. You use the same URL to manage the application: apply updates, check status, and change configuration.

{{#if vendorNote}}
Note for the vendor, hidden from customers. Nothing sets `vendorNote`, so this
block never shows. Replace this whole block, including its first and last
lines, with how your customers reach your application: its address, how to
sign in the first time, and anything else they do next.
{{/if}}
