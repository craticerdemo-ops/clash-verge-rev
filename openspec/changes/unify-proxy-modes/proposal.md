# Proposal

## Why

node1 currently has two mutually exclusive proxy paths: `vps-los` serves a static VPS REALITY profile on NodePort `31789`, while the `metacubexd` subscription proxy (dashboard `31080`, API `31090`, mixed `31788`) is scaled to zero. An operator cannot switch between the VPS mode and the subscription mode from one page; choosing a mode means changing ports or workloads. The PVC already contains a valid `vps-home` profile matching the vps-los configuration, so the missing piece is one kernel with both modes selectable on the `31080` dashboard.

## What Changes

- Re-enable the `metacubexd` Deployment as the single proxy runtime on node1: one replica, `metacubexd` plus the `subscription-sync` sidecar, image `metacubexd-server:cv2.5.10-v0.2.0` (mihomo `v1.19.34`).
- Publish one canonical mixed-proxy endpoint on NodePort `31789`; keep `31788` as a compatibility alias for existing clients. Dashboard stays on `31080`, mihomo API on `31090`.
- Preserve both proxy modes as switchable local profiles:
  - `vps-los`: the static VPS REALITY profile, normalized to the deployment `CLASH_SECRET`, dashboard CORS, `mixed-port: 7890`, `allow-lan: true`, `bind-address: '*'`, and the REALITY `support-x25519mlkem768: true` flag.
  - `wj-kc`: the existing subscription-managed profile, refreshed by the `subscription-sync` sidecar every six hours.
- Switch modes on the `31080` Profiles page. Activating a profile persists the selection and reloads the kernel with that profile; the dashboard remains available during the reload.
- Retire the standalone `vps-los` workload: scale the Deployment to zero, remove `vps-los-svc` to free `31789`, and keep the Deployment, Secret, and image for rollback.
- Fix the live-vs-manifest drift: use the actual PV path `/mnt/metacubexd-data`, make `31789` the canonical mixed NodePort, and set `EXPECTED_VERSION=v1.19.34`.
- Leave the existing raw remote profile `kuaimao` inactive; do not delete it in this change. Subscription URL changes remain sidecar-managed; the dashboard `Import from URL` path is not promoted to a supported activation path.
- **BREAKING**: the standalone `vps-los` workload and its controller NodePort `31990` are retired. The proxy endpoint remains `31789`, so client proxy configuration does not change.

## Capabilities

### New Capabilities

- `deployment/proxy-mode-switch`: one headless proxy runtime with two selectable modes (static VPS profile and subscription profile), switched from the `31080` dashboard, with a stable `31789` egress, shared credential/CORS invariants, and a retained rollback path.

### Modified Capabilities

- None. The existing headless-proxy and subscription-sync artifacts live in prior changes and are not present under `openspec/specs/`.

## Impact

- node1 Kubernetes objects: `metacubexd` Deployment and Service, `vps-los` Deployment and Service, the `metacubexd-pv-claim`/`metacubexd-pv-volume` pair, and the `vps-los-config` Secret.
- Persistent data: `/mnt/metacubexd-data/profiles` (add `vps-los` mode, keep `wj-kc`, keep `kuaimao` inactive), `active.yaml`, and `subscription-sync/` state.
- Image: `metacubexd-server:cv2.5.10-v0.2.0` must stay imported in the node's `k8s.io` containerd namespace; no registry pull.
- Ports: canonical mixed `31789`, compatibility mixed `31788`, dashboard `31080`, mihomo API `31090`; vps-los controller `31990` retired.
- No Clash Verge Rust/TypeScript changes, no new dependencies, no control-agent/UI changes, and no `hostNetwork`, `NET_ADMIN`, `privileged`, or `/dev/net/tun`.
- Subscription URLs and tokens remain secrets; the `vps-los-config` Secret and `.env`/PVC files stay out of logs, artifacts, and commits.
