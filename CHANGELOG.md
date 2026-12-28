# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `aggregator.persistentConfigsStorage.enabled` (default `true`). Set it to `false` to stop mounting the `persistent-configs` PVC: `/var/configs` becomes an emptyDir (volume `configs-scratch`) and the ClickHouse volume is unchanged. The claim template and the existing PVC stay, so this is a plain `helm upgrade` that restarts the aggregator pod and can be reverted with `helm rollback`
- `aggregator.persistentConfigsStorage.removeClaimTemplate` (default `false`). Together with `enabled: false`, drops the `persistent-configs` claim template from the aggregator StatefulSet. On an existing release this needs `kubectl delete statefulset --cascade=orphan` before `helm upgrade`, because volumeClaimTemplates are immutable
- `NOTES.txt` prints next steps when `aggregator.persistentConfigsStorage.enabled` is `false`, linking to [docs/persistent-configs-storage.md](docs/persistent-configs-storage.md) for rollback, claim template removal, and PVC cleanup. These settings are not yet supported in Kubecost 3.3 and are targeted for a future release
- `mcp.extraEnv` and `mcp.fullImageName` pass additional environment variables to, and override the image of, the MCP server (#4954)
- The MCP server now trusts the custom CAs configured through `global.updateCaTrust` (#4954). This adds an init container to the MCP pod that pulls `global.updateCaTrust.initImage`. That image does not follow `global.imageRegistry`, so installs that mirror images must also set `global.updateCaTrust.initImage.registry`
- `networkCosts.existingSecret` mounts an existing Secret with the keys `storage.yaml` and/or `nat-gateway.yaml`, for use with a secret store such as External Secrets, Vault or the Secrets Store CSI driver. The chart then renders no `network-costs-secret`, and `global.federatedStorage` is not used for network costs. It cannot be combined with `networkCosts.storageConfig` or `networkCosts.natGatewayConfig`
- The chart fails with a clear message when `saml.apiMasterKey` and `saml.apiMasterKeySecret`, or `oidc.apiMasterKey` and `oidc.apiMasterKeySecret`, are both set

### Changed

- SMTP requires TLS (port 465, or STARTTLS on any other port), in Kubecost versions that include the cost-model change that adds `SMTP_ALLOW_INSECURE`. A mail server that offers neither no longer receives the SMTP password or the message, and alert, budget and report email to it fails with an error that names the fix. Before this, the aggregator fell back to clear text. To keep sending to such a server, set `kubecostProductConfigs.smtp.allowInsecure: true` (default `false`), which sets `SMTP_ALLOW_INSECURE=true` on the aggregator and prints a warning in `NOTES.txt`. The aggregator logs a warning at start and on every plaintext connection. A config with `"secure": true` always requires TLS
- The aggregator reads its ConfigMaps once at startup from volumes mounted at `/var/configs/configmaps/<name>`, instead of watching them through the Kubernetes API. `helm upgrade` restarts it when they change. A ConfigMap edited outside Helm takes effect at the next aggregator restart
- `kubecostProductConfigs.labelMappingConfigs`, `sharedOverhead`, `sharedNamespaces`, `sharedLabelNames`, `sharedLabelValues` and `shareTenancyCosts` no longer have defaults in `values.yaml`, so they're managed in the UI. Setting any of them makes all of them read-only in the UI
- Bump the `mcp-kubecost` subchart to 0.18.2 (#4954). `mcp.image.registry` is now honored instead of always being overridden by `global.imageRegistry`
- SMTP configuration through `kubecostProductConfigs.smtp` is available in all editions. Kubecost's built-in email service stops working on 2026-11-30 (#4945)

### Fixed

- When `saml.enabled` or `oidc.enabled` is true, the new `aggregator.networkPolicy` (default on) restricts the aggregator's unauthenticated port 9008 to this release's forecasting and MCP pods, so any other 9008 caller must be added to `aggregator.networkPolicy.extraAllowedFrom`
- The aggregator and cloud-cost `update-ca-trust` init containers now run `global.updateCaTrust.initImage` (default `registry.access.redhat.com/ubi9/ubi-minimal:latest`) instead of the cost-model image, which no longer ships `update-ca-trust`. Installs that mirror images must also set `global.updateCaTrust.initImage.registry` (#4991)
- The aggregator now mounts the SMTP secret when `kubecostProductConfigs.smtp.config` is set, so an inline SMTP config takes effect. Before, only `smtp.secretname` was mounted (#4945)
- Bump network costs image to v0.19.4 to remove CVEs, no code changes (#4877)
- Network costs `additionalSecurityContext` now overrides `securityContext` defaults instead of being ignored (#4825)
- Bump kubecost-modeling image to v0.2.3 (#4884) to fix forecasting run rate calculation
- Cluster Controller Service Accounts now work with a custom name (#4842)
- When `saml.apiMasterKeySecret` or `oidc.apiMasterKeySecret` is set, the chart no longer renders an empty `kubecost-master-api-key` Secret. It only creates that Secret when `apiMasterKey` is set inline

### Removed

- The `helm-values-<release>` ConfigMap and its mount at `/var/configs/values` in the aggregator. The aggregator no longer serves Helm values through the `/helmValues` API, and the bug report no longer includes them. Helm deletes the ConfigMap on upgrade (KCM-7511)
- The `SMTP_CONFIGMAP_NAME`, `BUDGETS_CONFIGMAP_NAME`, `API_CONFIGMAP_NAME` and `INGESTION_CONFIGMAP_NAME` aggregator environment variables. A renamed ConfigMap is mounted at the same path, so the aggregator no longer needs its name
- The `kubecost` Role no longer grants access to ConfigMaps and Secrets. The aggregator, cloud-cost and frontend run as its service account, and none of them calls those APIs now. It keeps `list` on pods
- The Turbonomic integration and `global.integrations.turbonomic`. Setting `global.integrations.turbonomic.enabled: true` now fails with a removal message. Helm deletes the `kubecost-integrations-turbonomic` Secret on upgrade

## [3.3.0] - 2026-09-21

> Initial changelog entry — history prior to this release is not captured here.
> See [GitHub releases](https://github.com/kubecost/kubecost/releases) for full history before this file was introduced.
