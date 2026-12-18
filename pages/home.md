---
title: Documentation
---

# Documentation

Welcome to your personalized documentation portal. The navigation and content are customized based on your license entitlements.

## Available Features

Your installation includes access to the following features:

{{#if entitlements.isEmbeddedClusterDownloadEnabled}}
- **Linux (Embedded Cluster):** Install on a Linux server using Embedded Cluster
{{/if}}
{{#if entitlements.isKurlInstallEnabled}}
- **Linux (kURL):** Install on a Linux server using kURL
{{/if}}
{{#if entitlements.isHelmInstallEnabled}}
- **Helm Installation:** Deploy to existing Kubernetes clusters using Helm charts
{{/if}}
{{#if entitlements.isKotsInstallEnabled}}
- **Existing Cluster (KOTS):** Deploy to existing Kubernetes clusters using the KOTS Admin Console
{{/if}}
{{#if entitlements.isAirgapSupported}}
- **Air Gap Support:** Install in disconnected environments
{{/if}}

<UpdatesCard />

## Getting Started

<Tip title="New to this portal?">
Start with the Installation Guide for your deployment method. The configuration selectors on each installation page will generate customized commands for your environment.
</Tip>

Use the sidebar navigation on the left to explore available documentation sections. We recommend starting with:

1. **Installation Guide** — Follow step-by-step installation instructions for your deployment method
2. **Instances & Updates** — Review deployed instances and manage application updates
3. **Support Bundles** — Generate diagnostic bundles for troubleshooting

## Quick Links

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
