# Design

## Context

See `proposal.md` - Why. Live state on node1 at design time:

- `vps-los` Deployment runs one `verge-mihomo` container on image `metacubexd-server:cv2.5.10-v0.2.0` (mihomo `v1.19.34`) with a static VPS REALITY config from Secret `vps-los-config`. `vps-los-svc` publishes mixed `31789` and controller `31990`.
- `metacubexd` Deployment is `replicas=0`; its Service still publishes dashboard `31080`, API `31090`, and mixed `31788`. The on-disk manifest is stale: it declares PV hostPath `/mnt/metacubexd-cv` and mixed NodePort `31789`, while the live PV is `/mnt/metacubexd-data` and the live mixed NodePort is `31788`.
- The PVC contains three profiles: `vps-home` (local, 1 proxy, 384 rules), `wj-kc` (local, 38 proxies, managed by `subscription-sync`), and `kuaimao` (remote, 18 proxies). `profiles/state.json` marks `kuaimao` active; `subscription-state.json` marks `wj-kc` as the primary managed profile.
- `vps-home` is byte-identical to `/root/hehg/metacubexd/vps-norm.yaml`, carries the same `CLASH_SECRET`, `mixed-port: 7890`, `allow-lan: true`, `bind-address: '*'`, `external-controller: 0.0.0.0:9090`, and the `31080` CORS origin. It is 19 bytes smaller than the live vps-los config because it lacks `proxies[0].reality-opts.support-x25519mlkem768: true`.
- `vps-home`, `wj-kc`, and `kuaimao` all pass `verge-mihomo -t` on the v0.2.0 kernel.
- The `31080` UI already ships a Profiles page with list, create, import-from-URL, and activate actions. No UI work is needed for profile-level switching.
- The `subscription-sync` sidecar normalizes subscription profiles with `CLASH_SECRET`, CORS, mixed port, LAN binding, and TUN disabled; it never activates a non-subscription profile and only re-activates the active profile when its normalized content changes.
- The runtime contract remains bridge-only, single-replica, and PVC-backed; no `hostNetwork`, `NET_ADMIN`, `privileged`, or `/dev/net/tun`.

## Goals / Non-Goals

**Goals:**

- Make the `31080` Profiles page the single switch between `vps-los` (static VPS) and `wj-kc` (subscription).
- Keep NodePort `31789` as the stable client-facing mixed proxy; keep `31788` as a compatibility alias.
- Preserve the subscription sidecar's six-hour refresh, validation, last-good retention, and dashboard sovereignty.
- Cut over with a testable pre-stage phase and a documented rollback that retains the PVC and the vps-los workload definition.
- Leave no secret, token, or subscription URL in logs, verification output, or planning artifacts.

**Non-Goals:**

- Instant, no-reload switching at the proxy-group level. That would require a provider-based merged config and a different sync model.
- Changing the control agent, dashboard UI, or `Import from URL` behavior.
- Deleting the `kuaimao` remote profile or its stored URL in this change.
- Multi-node scheduling, high availability, TUN, or a new image build.
- Changing the Clash Verge desktop application.

## Decisions

### 1. One `metacubexd` runtime; `vps-los` becomes a profile

Use the existing `metacubexd` Deployment as the only proxy runtime. Scale `vps-los` to zero and keep its manifest and Secret for rollback. The VPS mode is the local `vps-los` profile inside the PVC, not a separate kernel.

Why: one kernel, one dashboard, one egress port, and the sidecar stays intact. The dashboard already supports profile activation and persistence.

Alternatives: dual kernels with a dashboard backend switch (does not actually merge the experience) and a provider-based merged config with a select group (bigger rework, loses sidecar normalization).

### 2. Run image `metacubexd-server:cv2.5.10-v0.2.0` for both containers

Pin both the `metacubexd` and `subscription-sync` containers to the v0.2.0 image, which bundles mihomo `v1.19.34`. Set `EXPECTED_VERSION=v1.19.34`; keep the subscription UA at `mihomo/1.19.33` to preserve the provider's current profile flavor.

Why: the VPS profile uses the REALITY ML-KEM option, which the older v1.19.33 kernel does not provide. The image already exists and is imported into the node's `k8s.io` containerd namespace.

Alternatives: rebuild v0.1.1 with the new kernel (unnecessary) or drop the ML-KEM option (changes live VPS behavior).

### 3. Profile set: `vps-los`, `wj-kc`, and inactive `kuaimao`

Rename the local `vps-home` profile to `vps-los`. Keep `wj-kc` as the sidecar-managed subscription profile. Leave `kuaimao` present but inactive; do not delete it in this change.

Why: the names match the two modes the operator wants to switch between. The local profile is never touched by the sidecar, and dashboard renames of `wj-kc` survive content updates because the sidecar writes content only.

Alternatives: keep `vps-home` (ambiguous), rename `wj-kc` in the manifest (more churn), or delete `kuaimao` (destructive and outside the chosen scope).

### 4. The PVC profile is the VPS source of truth

Patch the existing `vps-los` profile in place: add `support-x25519mlkem768: true` and keep its existing `CLASH_SECRET`, CORS, mixed port, LAN binding, and TUN-disabled settings. Do not regenerate the profile from the live `vps-los-config` Secret, whose `secret` is a different random value. Keep that Secret only for rollback.

Why: the existing profile is already byte-identical to `vps-norm.yaml` except for the ML-KEM flag; a one-field patch is the smallest safe change. Using the live Secret would import the wrong API secret and require re-normalization.

Alternatives: import the live Secret and rewrite `secret`/CORS (more steps and more risk), or keep the standalone vps-los workload (dual-kernel design).

### 5. Canonical `31789`, compatibility `31788`

Make `metacubexd-svc` own mixed NodePort `31789`. Publish a second Service port `7891 -> targetPort 7890` on NodePort `31788` as a compatibility alias. Remove `vps-los-svc` to free `31789`; keep the `vps-los` Deployment scaled to zero.

Why: clients already use `31789` for the VPS proxy and `31788` for the old metacubexd mixed port; both keep working. The alias uses a distinct service port to avoid duplicate Service port definitions.

Alternatives: only `31789` (breaks `31788` clients), only `31788` (does not match the requested canonical port), or repointing `vps-los-svc` at the metacubexd pod (misleading ownership).

### 6. Reconcile manifest drift without re-applying the PV

Update `/root/hehg/metacubexd/metacubexd.yaml` to the live PV path `/mnt/metacubexd-data`, the v0.2.0 image, `EXPECTED_VERSION=v1.19.34`, and the new Service ports. Apply only the Deployment and Service; do not apply a PV hostPath change, because a bound PV's `hostPath` is immutable and the live PVC must stay bound.

Why: the current file would either fail on the PV or claim a conflicting NodePort if applied blindly.

Alternatives: recreate the PV/PVC (data risk) or leave the file stale (future applies remain dangerous).

### 7. Pre-stage before cutting the canonical port

Cut over in three phases:

1. **Pre-stage:** apply the updated Deployment/Service with mixed still on `31788`, while `vps-los` continues on `31789`. Activate `vps-los` through the control API immediately after the control API is healthy. Verify dashboard, API version, both profiles, and `31788` egress.
2. **Port cutover:** scale `vps-los` to zero, remove `vps-los-svc`, add `31789` to `metacubexd-svc`, and verify `31789` egress through the active `vps-los` mode.
3. **Mode selection:** switch to `wj-kc` on the `31080` Profiles page when desired and verify the subscription egress; switch back to `vps-los` to confirm reversibility.

Why: the dashboard and profile activation are proven before the client-facing port moves; the only unavoidable interruption is the port swap.

Alternatives: a single direct cutover (harder to isolate failures) or a permanent dual-port split (not a merge).

### 8. Activate `vps-los` at cutover

Set the active profile to `vps-los` during pre-stage, before any client traffic moves to the merged runtime.

Why: it preserves the current VPS egress and avoids surprising existing clients with a subscription exit. The operator can switch to `wj-kc` on the dashboard after verification.

Alternatives: activate `wj-kc` immediately (changes egress during cutover) or leave `kuaimao` active (raw remote, no CORS, wrong profile).

### 9. Keep subscription URL management in the sidecar

Do not promote the dashboard `Import from URL` path. Subscription changes continue through `subscriptions.json` and the `subscription-sync.sh add/remove` helpers, which fetch through the local kernel, normalize, and validate before upserting a local profile.

Why: raw remote profiles lack the deployment `secret`, CORS, and normalization; activating them is the documented failure mode. A UI-managed URL flow would require control-agent/UI changes and a separate security review.

Alternatives: enhance the UI to write the managed manifest (separate change) or activate raw remote profiles (rejected).

### 10. Verification is part of the cutover

Do not treat `kubectl apply` as success. Verify:

- `31080/api/control/health` returns healthy and the Profiles page lists both modes;
- `31090/version` returns `v1.19.34` with the correct secret;
- `31789` and `31788` return `204` from `https://www.gstatic.com/generate_204`;
- the VPS mode's exit IP matches the VPS node and the subscription mode's exit IP differs;
- `subscription-sync.sh check` passes and the sidecar logs show a successful sync;
- the active profile after restart is still `vps-los` or the last dashboard-selected mode;
- no URL, token, or secret appears in output.

### 11. Keep the existing resource envelope, monitor memory

Keep the current `metacubexd` limits (1 CPU / 512Mi) and `vps-los` limits as the rollback baseline. If the merged pod shows OOM kills, raise the `metacubexd` memory limit before changing the architecture.

Why: the previous two-container metacubexd ran within this envelope; the merged pod adds the kernel workload that vps-los already ran under 512Mi.

### 12. Security handling for stored subscription state

`profiles/index.json` contains a remote subscription URL for `kuaimao`. Do not print it, commit it, or include it in verification output. Leaving `kuaimao` inactive keeps the current behavior; deleting it and its stored URL is a follow-up decision, not part of this change.

## Risks / Trade-offs

- [NodePort `31789` conflict during cutover] → Free it by scaling vps-los to zero and removing `vps-los-svc` before adding `31789` to `metacubexd-svc`; keep only one Service owner.
- [Dashboard starts on `kuaimao`] → Activate `vps-los` through the control API as soon as health is ready; verify the active profile before moving `31789`.
- [VPS profile missing ML-KEM] → Patch the profile and validate with `verge-mihomo -t` before activation.
- [v0.1.1 kernel cannot run the VPS profile] → Pin both containers to v0.2.0 and set `EXPECTED_VERSION=v1.19.34`.
- [Stale manifest breaks a future apply] → Update the PV path, image, and Service ports in the file; apply only Deployment/Service.
- [Sidecar steals the active mode] → Its policy re-activates only the active managed profile; verify `vps-los` stays active after a sync.
- [VPS unavailable while in VPS mode] → Switch to `wj-kc` on `31080`; the sidecar keeps the last good subscription profile even if a fetch fails.
- [Sidecar fetch depends on the kernel] → If the kernel is down, the sync fails and retries; the last good profiles remain on the PVC.
- [Mode switch briefly interrupts connections] → Accepted for profile-level switching; the dashboard stays up and the kernel reload is seconds.
- [Memory pressure from dashboard + kernel + sidecar] → Raise the memory limit if OOM kills appear; do not add a second kernel.
- [CORS origin is tied to `192.168.1.114:31080`] → Keep the existing LAN origin; add another origin only if the access URL changes.
- [Stored remote URL in `profiles/index.json`] → Do not print or commit it; consider removing `kuaimao` in a follow-up.

## Migration Plan

1. Snapshot the live `metacubexd` Deployment, `vps-los` Deployment/Service, `metacubexd-svc`, PV/PVC, and profile state. Keep the v0.2.0 image and `vps-los-config` Secret.
2. Patch the `vps-home` profile to add `support-x25519mlkem768: true`, rename it to `vps-los`, and validate it with the v0.2.0 kernel.
3. Update the `metacubexd` manifest: v0.2.0 image for both containers, `EXPECTED_VERSION=v1.19.34`, PV path `/mnt/metacubexd-data`, mixed `31789`, compatibility `31788` on service port `7891`, and the existing dashboard/API ports.
4. Pre-stage: apply the Deployment and Service, wait for `2/2 Running`, activate `vps-los`, and verify dashboard/API/`31788` egress. Leave vps-los running on `31789`.
5. Cut over: scale `vps-los` to zero, delete `vps-los-svc`, add `31789` to `metacubexd-svc`, and verify `31789` egress through `vps-los`.
6. Switch to `wj-kc` on the `31080` Profiles page, verify subscription egress and sidecar health, then switch back to `vps-los` to confirm the switch is reversible.
7. Update `/root/hehg/metacubexd/README.md` for the new path, image tag, ports, and mode-switch procedure.
8. Rollback: scale `metacubexd` to zero, remove `31789` from its Service, re-create `vps-los-svc`, scale `vps-los` to one, and verify `31789`. The PVC and profiles remain intact.

## Open Questions

- Whether to delete the `kuaimao` remote profile and its stored URL after the merged runtime is stable. Leaving it inactive is sufficient for this change.
- Whether a future change should add an explicit "proxy mode" selector on the dashboard home page instead of using the Profiles page. The Profiles page satisfies Plan A.
