# Tasks

## 1. Snapshot and preflight

- [x] 1.1 Create a timestamped backup directory on node1 and copy `metacubexd.yaml`, `vps-los-deploy.yaml`, `vps-los-svc.yaml`, the live `metacubexd`/`vps-los` Deployment and Service YAML, and `profiles/state.json`; verify every copied file exists and is non-empty.
- [x] 1.2 Record the live topology in a review note without secrets: `31789` owned by `vps-los-svc`, `31788` by `metacubexd-svc`, `metacubexd` replicas `0`, active profile `kuaimao`, sidecar primary `wj-kc`; verify the note matches `kubectl get svc/deploy` and the profile list.
- [x] 1.3 Verify `metacubexd-server:cv2.5.10-v0.2.0` is present in `crictl images` and `verge-mihomo -v` reports `v1.19.34`; verify `vps-home`, `wj-kc`, and `kuaimao` each pass `verge-mihomo -t` on that kernel.
- [x] 1.4 Verify `vps-home` is byte-identical to `/root/hehg/metacubexd/vps-norm.yaml` and differs from the live vps-los config only by the API `secret` and the missing `support-x25519mlkem768` flag; record the evidence without printing either secret.

## 2. Manifest reconciliation and pre-stage on 31788

- [x] 2.1 Update `/root/hehg/metacubexd/metacubexd.yaml`: both containers use `metacubexd-server:cv2.5.10-v0.2.0`, `EXPECTED_VERSION=v1.19.34`, PV path `/mnt/metacubexd-data`, dashboard `31080`, API `31090`, and mixed still `31788` for pre-stage; verify `kubectl apply --dry-run=client -f metacubexd.yaml -o yaml >/dev/null` exits 0 and grep shows the new image, version, and path.
- [x] 2.2 Apply only the Deployment and Service from the updated manifest (do not apply the PV or PVC); verify `kubectl rollout status` completes, the Pod is `2/2 Running`, `http://127.0.0.1:31080/api/control/health` returns healthy, `31090/version` reports `v1.19.34`, and the control API profiles list returns all three profiles.
- [x] 2.3 Verify the PVC remains bound and still points at `/mnt/metacubexd-data`, and that no PV/PVC field changed; verify the profiles directory still contains the same profile files.

## 3. Prepare and activate the VPS mode

- [x] 3.1 Fetch the `vps-home` profile content through the control API into a mode-600 temporary file; verify the file contains one proxy and the expected VPS node name, and confirm no token or secret is printed.
- [x] 3.2 Patch the temporary profile with `proxies[0].reality-opts.support-x25519mlkem768: true`, then run `verge-mihomo -t` with the v0.2.0 kernel and the PVC GeoIP data; verify validation exits 0 and the flag reads back as `true`.
- [x] 3.3 Write the patched content back to the same profile id without changing its type, then rename the profile to `vps-los` through the control API or the `31080` Profiles editor; verify the list shows `vps-los` with the original id.
- [x] 3.4 Verify the `vps-los` profile invariants without printing the secret: the secret hash matches `CLASH_SECRET`, CORS contains `http://192.168.1.114:31080`, `mixed-port` is `7890`, `allow-lan` is `true`, `bind-address` is `*`, and TUN is not enabled.
- [x] 3.5 Activate `vps-los`; verify the active profile is `vps-los`, `31090/version` reports `v1.19.34`, `31788` returns `204` from `https://www.gstatic.com/generate_204`, and the exit IP matches the recorded VPS node.
- [x] 3.6 Verify `wj-kc` still exists, `kuaimao` is inactive, and the sidecar logs show no activation steal after `vps-los` became active.

## 4. Canonical port cutover to 31789

- [x] 4.1 Scale the `vps-los` Deployment to zero and verify no ready pod remains; record the start of the `31789` maintenance window.
- [x] 4.2 Delete `vps-los-svc` and verify NodePort `31789` is free; keep the saved Service YAML for rollback.
- [x] 4.3 Update `metacubexd-svc` to publish mixed `31789` and a compatibility alias `7891 -> targetPort 7890` on `31788`; apply and verify `kubectl get svc metacubexd-svc` shows both NodePorts.
- [x] 4.4 Verify `31789` returns `204` from `https://www.gstatic.com/generate_204` and its exit IP matches the VPS node, and verify `31788` still returns `204`.
- [x] 4.5 Open `http://192.168.1.114:31080`, open Profiles, and verify `vps-los` is active and `wj-kc` is inactive with no CORS or API errors; record the maintenance-window end.

## 5. Switch-mode acceptance

- [x] 5.1 Activate `wj-kc` on the `31080` Profiles page or through the control API; verify it becomes active, `31789` returns `204`, and its exit IP differs from the VPS node.
- [x] 5.2 Run `subscription-sync.sh check` and inspect the sidecar logs; verify the check reports OK, the sidecar does not steal the active mode, and no URL or token is printed.
- [x] 5.3 Activate `vps-los` again; verify it becomes active and `31789` exits through the VPS node, proving the switch is reversible in both directions.
- [x] 5.4 Restart the Pod with `kubectl rollout restart deployment/metacubexd` and verify the last active mode (`vps-los`) is restored, the Pod is `2/2 Running`, health is OK, and `31789` returns `204`.

## 6. Documentation and rollback readiness

- [x] 6.1 Update `/root/hehg/metacubexd/README.md` for the v0.2.0 image, `v1.19.34`, PV `/mnt/metacubexd-data`, canonical `31789`, compatibility `31788`, the `vps-los`/`wj-kc` switch procedure, inactive `kuaimao`, and the rollback steps; verify grep shows the new values and no stale canonical `/mnt/metacubexd-cv` reference.
- [x] 6.2 Verify the rollback prerequisites exist: saved `vps-los` Deployment and Service YAML, `vps-los-config` Secret, and the v0.2.0 image; verify the saved YAML parses with `kubectl apply --dry-run=client` and record the exact rollback commands without executing them.
- [x] 6.3 Verify no host-level scheduler or service was added for this change: `systemctl is-active metacubexd-subscription-sync.timer` and `is-enabled` remain inactive/not-found, and no new cron entry exists.

## 7. Final integration checks

- [x] 7.1 Verify both modes one final time from a clean browser session: `31080` loads, Profiles lists `vps-los` and `wj-kc`, activation changes the `31789` exit IP, and `31090/version` remains `v1.19.34`.
- [x] 7.2 Verify credential boundaries: unauthenticated `31080/api/control/profiles` and `31090/version` return authorization failures, while authenticated calls succeed; verify no URL, token, or secret appears in the verification output.
- [x] 7.3 Verify runtime stability for at least 10 minutes: the Pod remains `2/2 Running`, no OOM or crash-loop restarts, the sidecar completes or cleanly retries, and `31789` keeps returning `204`.
- [x] 7.4 Verify the deployment remains bridge-only: no `hostNetwork`, `privileged`, `NET_ADMIN`, or `/dev/net/tun`, and the active profiles keep TUN disabled.

## Workflow follow-up

- Archive this change after the project's review requirements are satisfied.
- Consider deleting the `kuaimao` remote profile and its stored URL in a separate change.
- Consider a dashboard home-page mode toggle in a separate change if the Profiles page is not prominent enough.
