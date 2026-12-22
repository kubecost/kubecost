# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `cloudCost.serviceAccount.create`, `name` and `annotations`. Cloud cost now runs under its own service account (`<release>-cloud-cost`), so a cloud role for billing access (IRSA, GKE Workload Identity, Azure Workload Identity) is not shared with the aggregator and frontend. When `cloudCost.serviceAccount.annotations` is empty it uses `serviceAccount.annotations`, so the annotation carries over. An IAM trust policy that names the shared service account in its `sub` condition must also allow `system:serviceaccount:<namespace>:<release>-cloud-cost`, or set `cloudCost.serviceAccount.create: false` to keep the shared account. `cloudCost.serviceAccountName` is deprecated but still honored.
- `aggregator.persistentConfigsStorage.enabled` (default `true`). Set it to `false` to stop mounting the `persistent-configs` PVC: `/var/configs` becomes an emptyDir (volume `configs-scratch`) and the ClickHouse volume is unchanged. The claim template and the existing PVC stay, so this is a plain `helm upgrade` that restarts the aggregator pod and can be reverted with `helm rollback`
- `aggregator.persistentConfigsStorage.removeClaimTemplate` (default `false`). Together with `enabled: false`, drops the `persistent-configs` claim template from the aggregator StatefulSet. On an existing release this needs `kubectl delete statefulset --cascade=orphan` before `helm upgrade`, because volumeClaimTemplates are immutable
- `NOTES.txt` prints next steps when `aggregator.persistentConfigsStorage.enabled` is `false`, linking to [docs/persistent-configs-storage.md](docs/persistent-configs-storage.md) for rollback, claim template removal, and PVC cleanup. These settings are not yet supported in Kubecost 3.3 and are targeted for a future release
- `mcp.extraEnv` and `mcp.fullImageName` pass additional environment variables to, and override the image of, the MCP server (#4954)
- The MCP server now trusts the custom CAs configured through `global.updateCaTrust` (#4954). This adds an init container to the MCP pod that pulls `global.updateCaTrust.initImage`. That image does not follow `global.imageRegistry`, so installs that mirror images must also set `global.updateCaTrust.initImage.registry`

### Changed

- `clusterController.rbac.namespaceTurndown` now defaults to `false`, so the cluster controller no longer has permission to delete namespaces unless you set it to `true`. Set it to `true` before upgrading if you use the namespace turndown action.
- The cluster controller no longer mounts a key Secret at `/var/keys` or sets `GOOGLE_APPLICATION_CREDENTIALS` unless `clusterController.secretName` is set. If you created the `cluster-controller-service-key` Secret, set `clusterController.secretName: cluster-controller-service-key`.
- The cluster controller ClusterRole no longer grants `list` on namespaces or resourcequotas, which it does not use.
- The cloud-cost, frontend and local-store pods no longer mount a Kubernetes API token (`automountServiceAccountToken: false`). None of them calls the Kubernetes API.
- The cloud integration and federated storage examples in `values.yaml`, `examples/federatedStorage` and the 3.x migration message now use workload identity (`AWSServiceAccount`, `GCPWorkloadIdentity`, `AzureDefaultCredential`, `aws_sdk_auth: true`) instead of access keys. The key-based authorizers still work.
- The aggregator reads its ConfigMaps once at startup from volumes mounted at `/var/configs/configmaps/<name>`, instead of watching them through the Kubernetes API. `helm upgrade` restarts it when they change. A ConfigMap edited outside Helm takes effect at the next aggregator restart
- `kubecostProductConfigs.labelMappingConfigs`, `sharedOverhead`, `sharedNamespaces`, `sharedLabelNames`, `sharedLabelValues` and `shareTenancyCosts` no longer have defaults in `values.yaml`, so they're managed in the UI. Setting any of them makes all of them read-only in the UI
- Bump the `mcp-kubecost` subchart to 0.18.2 (#4954). `mcp.image.registry` is now honored instead of always being overridden by `global.imageRegistry`
- SMTP configuration through `kubecostProductConfigs.smtp` is available in all editions. Kubecost's built-in email service stops working on 2026-11-30 (#4945)

### Fixed

- The aggregator and cloud-cost `update-ca-trust` init containers now run `global.updateCaTrust.initImage` (default `registry.access.redhat.com/ubi9/ubi-minimal:latest`) instead of the cost-model image, which no longer ships `update-ca-trust`. Installs that mirror images must also set `global.updateCaTrust.initImage.registry` (#4991)
- The aggregator now mounts the SMTP secret when `kubecostProductConfigs.smtp.config` is set, so an inline SMTP config takes effect. Before, only `smtp.secretname` was mounted (#4945)
- Bump network costs image to v0.19.4 to remove CVEs, no code changes (#4877)
- Network costs `additionalSecurityContext` now overrides `securityContext` defaults instead of being ignored (#4825)
- Bump kubecost-modeling image to v0.2.3 (#4884) to fix forecasting run rate calculation
- Cluster Controller Service Accounts now work with a custom name (#4842)

### Removed

- The `helm-values-<release>` ConfigMap and its mount at `/var/configs/values` in the aggregator. The aggregator no longer serves Helm values through the `/helmValues` API, and the bug report no longer includes them. Helm deletes the ConfigMap on upgrade (KCM-7511)
- The `SMTP_CONFIGMAP_NAME`, `BUDGETS_CONFIGMAP_NAME`, `API_CONFIGMAP_NAME` and `INGESTION_CONFIGMAP_NAME` aggregator environment variables. A renamed ConfigMap is mounted at the same path, so the aggregator no longer needs its name
- The `kubecost` Role no longer grants access to ConfigMaps and Secrets. The aggregator, cloud-cost and frontend run as its service account, and none of them calls those APIs now. It keeps `list` on pods

## [3.3.0] - 2026-09-21

> Initial changelog entry — history prior to this release is not captured here.
> See [GitHub releases](https://github.com/kubecost/kubecost/releases) for full history before this file was introduced.
