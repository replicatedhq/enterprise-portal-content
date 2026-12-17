---
id: 2026-12-16-home-quick-links-and-kurl-install
title: Home page Quick Links by install type and kURL install steps
published_at: 2026-12-21T18:00:00Z
impact: recommended
summary: "The default home page shows one Quick Links list with an install link for each install type the license has, and lists kURL and KOTS existing cluster under Available Features. The default kURL install page now has install steps and shows for kURL customers without air gap."
affects:
  - home
  - installation
  - kurl
  - navigation
---

The default home page had two Quick Links tabs, **Linux** and **Helm**, and showed both to every customer. An Embedded Cluster customer saw a Helm tab, and a Helm customer saw the Linux tab open first with no install link in it. There was no install link for kURL or KOTS existing cluster, and Available Features did not list them.

Quick Links is now one list with no tabs. It shows an install link for each install type the license has, then Release History, Instances & Updates, Support Bundles, and FAQ. Each install link uses the same entitlement as the page it points to and the same title as the sidebar:

```md
{{#if entitlements.isEmbeddedClusterDownloadEnabled}}
- [Linux (Embedded Cluster)](installation/linux)
{{/if}}
{{#if entitlements.isKurlInstallEnabled}}
- [Linux (kURL)](installation/kurl)
{{/if}}
{{#if entitlements.isHelmInstallEnabled}}
- [Existing Cluster (Helm)](installation/helm)
{{/if}}
{{#if entitlements.isKotsInstallEnabled}}
- [Existing Cluster (KOTS)](installation/kots)
{{/if}}
- [Release History](installation/release-history)
- [Instances & Updates](updates/instances)
- [Support Bundles](support/bundles)
- [FAQ](support/faq)
```

Available Features has two new lines, **Linux (kURL)** behind `entitlements.isKurlInstallEnabled` and **Existing Cluster (KOTS)** behind `entitlements.isKotsInstallEnabled`.

The default kURL install page had only Download License and Download Assets, and it showed only when the license had both kURL and air gap. A kURL customer without air gap had no kURL install page. The page now has the same parts as the other install pages: choose or create an installation, name the instance, choose network availability and version, then numbered install steps. `<KurlInstallAssets />` shows the steps for the selected network: one install command for online and proxy, and a download step plus an install step for air gap. `<NetworkAvailability installType="kurl" />` hides the air gap choice when the license does not have air gap.

`visible_when` for the kURL page now lists only `isKurlInstallEnabled`, in both the page front matter and `toc.yaml`.

**If you customized these files.** If your home page links to the kURL install page, change the `visible_when` on that page and in `toc.yaml` in the same commit, or a kURL customer without air gap gets a link to a page they cannot open. If your kURL page keeps `<KurlDownloadAssets />`, remove it when you add `<KurlInstallAssets />`. The air gap steps from `<KurlInstallAssets />` already include the same downloads, so keeping both shows them twice. To keep only the optional CLI downloads in their own section, use `<KurlDownloadAssets cliOnly={true} />`.

## Apply this update to your repo

Your content repo was created from the Enterprise Portal template repository, not forked from it. Add the template as `upstream` if it is not already there, fetch, then take the files from this update's template commit. If you have customized `pages/home.md`, `pages/installation/kurl.md`, or `toc.yaml`, copy the changes into your files instead of replacing them.

### 1. Set up the upstream remote (one-time)

```shell
git remote add upstream https://github.com/replicatedhq/enterprise-portal-content.git
```

### 2. Fetch the latest template changes

```shell
git fetch upstream
```

The commands below use this update's template commit, `859f06cb7e1a02f7a351ab7c9c797d05001c8c5d`.

### 3. Compare your files

```shell
git diff HEAD 859f06cb7e1a02f7a351ab7c9c797d05001c8c5d -- pages/home.md pages/installation/kurl.md toc.yaml
```

### 4. Take the new files, or copy the changes

If you have not customized these files:

```shell
git checkout 859f06cb7e1a02f7a351ab7c9c797d05001c8c5d -- pages/home.md pages/installation/kurl.md toc.yaml
```

If you keep customized files:

- In `pages/home.md`, replace the Quick Links block with the list above, and add the kURL and KOTS lines to Available Features. Depending on when your repo was created, that block is `<Tabs groupId="install-method">` or `<OptionSelector ... storageKey="install-method">`.
- In `pages/installation/kurl.md`, remove `isAirgapSupported` from `visible_when`. Replace the Download License and Download Assets sections with the Requirements, Choose an installation, Configuration, Install, and Verify Installation sections from the template page.
- In `toc.yaml`, remove `isAirgapSupported` from the `visible_when` of the entry for `pages/installation/kurl.md`.

### 5. Review, preview, commit, and push

```shell
git diff HEAD
replicated enterprise-portal preview . --app <your-app-slug>
git add pages/home.md pages/installation/kurl.md toc.yaml
git commit -m "Adopt Enterprise Portal template update: home page Quick Links and kURL install steps"
git push
```

> **Note:** Replace `<your-app-slug>` with your app's slug. If you maintain version branches, apply and push this update on each branch where customers should see it.
