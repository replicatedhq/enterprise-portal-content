---
id: 2026-12-07-install-page-requirements
title: Corrected Linux and Helm install page requirements
published_at: 2026-12-07T18:00:00Z
impact: recommended
summary: "The default Linux page now lists the Embedded Cluster installer's minimum host requirements and no longer shows a kubectl and port 8800 check. The default Helm page no longer requires a StorageClass or a minimum Kubernetes version."
affects:
  - installation
---

The default Linux (Embedded Cluster) install page listed 4 CPUs, 8GB RAM, a 40GB disk, and specific operating systems, and ended with a `kubectl get pods -A` and `https://$(hostname):8800` check. Those are not the requirements the Embedded Cluster installer checks, `kubectl` is not on the host's path after an Embedded Cluster install, and the Admin Console does not run on port 8800.

The Linux page now lists the minimums the installer checks before it installs: 2 CPU cores, a CPU that supports x86-64-v2 on x86 hosts, 2 GB of memory, and 40 GiB of disk space for the data directory. It tells the customer to open the Admin Console URL the installer prints at the end of the install.

The default Helm install page listed a StorageClass as a requirement and told customers that the install fails without a default StorageClass. That is only true for applications that create persistent volume claims, so the requirement and tip are removed. The page also required Kubernetes v1.26 or later. The Kubernetes versions a Helm install supports depend on your chart, so the page no longer names a version.

**Review your install pages.** These minimums are the installer's, not your application's. If your application needs more CPU, memory, or disk, needs a StorageClass on Helm installs, or supports only some Kubernetes versions, add that to the Requirements section of `pages/installation/linux.md` or `pages/installation/helm.md`.

## Apply this update to your repo

Your content repo was created from the Enterprise Portal template repository, not forked from it. Add the template as `upstream` if it is not already there, fetch, then take the pages from this update's template commit. If you have customized the install pages, edit the Requirements and Verify Installation sections of your existing pages instead of replacing the files.

### 1. Set up the upstream remote (one-time)

```shell
git remote add upstream https://github.com/replicatedhq/enterprise-portal-content.git
```

### 2. Fetch the latest template changes

```shell
git fetch upstream
```

The commands below use this update's template commit, `dbbebd1816e406e759312862e8f29e598b912277`.

### 3. Compare your pages

```shell
git diff HEAD dbbebd1816e406e759312862e8f29e598b912277 -- pages/installation/linux.md pages/installation/helm.md
```

### 4. Take the new pages

If you have not customized the install pages:

```shell
git checkout dbbebd1816e406e759312862e8f29e598b912277 -- pages/installation/linux.md pages/installation/helm.md
```

If you keep customized pages, replace the Linux Requirements list with your application's requirements (at least the installer minimums above), delete the `<CommandBlock>` under Verify Installation, remove the StorageClass line and tip from the Helm page unless your application needs them, and replace "Kubernetes cluster v1.26 or later" with the Kubernetes versions your application supports.

### 5. Review, preview, commit, and push

```shell
git diff HEAD
replicated enterprise-portal preview . --app <your-app-slug>
git add pages/installation/linux.md pages/installation/helm.md
git commit -m "Adopt Enterprise Portal template update: install page requirements"
git push
```

> **Note:** Replace `<your-app-slug>` with your app's slug. If you maintain version branches, apply and push this update on each branch where customers should see it.
