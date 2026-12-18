---
id: 2026-12-16-home-quick-links-and-kurl-install
title: Home page Quick Links, kURL install steps, and After you install sections
published_at: 2026-12-21T18:00:00Z
impact: recommended
summary: "The default home page shows one Quick Links list with an install link for each install type the license has, and lists kURL and KOTS existing cluster under Available Features. The default kURL install page now has install steps and shows for kURL customers without air gap. Every install page ends with an After you install section, the Linux page lists the browser port, and the Choose an installation heading is now Start or resume an installation."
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

Each of the four install pages now ends with an **After you install** section:

- **Linux (Embedded Cluster):** open the URL the installer prints to finish setup and manage the application. This replaces Verify Installation and Post-Install. The old text said the URL is printed at the end of the install, which is not true for every Embedded Cluster version, and pointed to post-installation documentation that the template does not have.
- **Existing Cluster (Helm):** check that the pods are running. This replaces Post-Install, which pointed to the same missing documentation.
- **Existing Cluster (KOTS):** use the Admin Console to manage the application, with the command to reopen it. This section is new.
- **Linux (kURL):** open the Admin Console URL the installer prints, upload the license, and deploy.

The Linux page's Requirements now list inbound TCP port 30000 (the default) from the customer's browser to the host, or an SSH tunnel. The customer finishes setup in the browser, and cloud hosts often block the port by default.

The **Choose an installation** heading on all four install pages is now **Start or resume an installation**.

**Add your own final steps.** The After you install text is generic. It does not say how to reach your application. Add that to each install page you ship: the application's address, how to sign in the first time, and anything else your customers do next. Each section ends with a note that says this, inside `{{#if vendorNote}}`. Nothing sets `vendorNote`, so customers never see the note. Replace the whole block, including the `{{#if vendorNote}}` and `{{/if}}` lines, with your own text.

**If you customized these files.** If your home page links to the kURL install page, change the `visible_when` on that page and in `toc.yaml` in the same commit, or a kURL customer without air gap gets a link to a page they cannot open. If your kURL page keeps `<KurlDownloadAssets />`, remove it when you add `<KurlInstallAssets />`. The air gap steps from `<KurlInstallAssets />` already include the same downloads, so keeping both shows them twice.

## Apply this update to your repo

Your content repo was created from the Enterprise Portal template repository, not forked from it. Add the template as `upstream` if it is not already there, fetch, then take the files from this update's template commit. If you have customized any of the files below, copy the changes into your files instead of replacing them.

### 1. Set up the upstream remote (one-time)

```shell
git remote add upstream https://github.com/replicatedhq/enterprise-portal-content.git
```

### 2. Fetch the latest template changes

```shell
git fetch upstream
```

The commands below use this update's template commit, `c533ba7fed8b26980662ef55133514311cc5fdf5`.

### 3. Compare your files

```shell
git diff HEAD c533ba7fed8b26980662ef55133514311cc5fdf5 -- pages/home.md pages/installation/linux.md pages/installation/helm.md pages/installation/kots.md pages/installation/kurl.md
git diff HEAD c533ba7fed8b26980662ef55133514311cc5fdf5 -- toc.yaml
```

### 4. Take the new files, or copy the changes

If you have not customized these files:

```shell
git checkout c533ba7fed8b26980662ef55133514311cc5fdf5 -- pages/home.md pages/installation/linux.md pages/installation/helm.md pages/installation/kots.md pages/installation/kurl.md
```

If you keep customized files:

- In `pages/home.md`, replace the Quick Links block with the list above, and add the kURL and KOTS lines to Available Features. Depending on when your repo was created, that block is `<Tabs groupId="install-method">` or `<OptionSelector ... storageKey="install-method">`.
- In `pages/installation/kurl.md`, remove `isAirgapSupported` from `visible_when`. Replace the Download License and Download Assets sections with the Requirements, Start or resume an installation, Configuration, Install, and After you install sections from the template page.
- In `pages/installation/linux.md`, add the port 30000 line to Requirements, and replace the Verify Installation and Post-Install sections with the After you install section from the template page.
- In `pages/installation/helm.md`, replace the Post-Install section with the After you install section from the template page.
- In `pages/installation/kots.md`, add the After you install section from the template page at the end.
- In all four install pages, rename the `## Choose an installation` heading to `## Start or resume an installation`.

In both cases, edit `toc.yaml` by hand: remove `isAirgapSupported` from the `visible_when` of the entry for `pages/installation/kurl.md`. Do not check out the template's `toc.yaml`. It can list pages that your repo does not have, and those show as Page Not Found.

### 5. Review, preview, commit, and push

```shell
git diff HEAD
replicated enterprise-portal preview . --app <your-app-slug>
git add pages/home.md pages/installation/linux.md pages/installation/helm.md pages/installation/kots.md pages/installation/kurl.md toc.yaml
git commit -m "Adopt Enterprise Portal template update: home page Quick Links and install pages"
git push
```

> **Note:** Replace `<your-app-slug>` with your app's slug. If you maintain version branches, apply and push this update on each branch where customers should see it.
