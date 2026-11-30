# Spec Delta

## Purpose

Provide one headless proxy runtime whose active egress mode can be selected on the dashboard between a static VPS profile and a subscription-managed profile, without changing the client-facing proxy port.

## ADDED Requirements

### Requirement: Single kernel and canonical endpoint

The deployment SHALL run exactly one mihomo kernel and SHALL serve both proxy modes through the canonical mixed-proxy NodePort `31789`, the dashboard NodePort `31080`, and the mihomo API NodePort `31090`.

#### Scenario: Canonical endpoint survives a mode switch

- **WHEN** the operator switches the active mode between the VPS profile and the subscription profile
- **THEN** clients using `31789` continue to reach the same kernel and exit through the newly selected mode

#### Scenario: Compatibility alias

- **WHEN** a client uses NodePort `31788` while the compatibility alias is published
- **THEN** it reaches the same mixed proxy as `31789`

### Requirement: Selectable proxy modes

The dashboard SHALL expose at least two activatable modes: `vps-los` as a local static VPS profile and `wj-kc` as a subscription-managed profile. Activating a mode SHALL persist the selection and reload the kernel with that profile.

#### Scenario: Switch to VPS mode

- **WHEN** the operator activates `vps-los` on the `31080` Profiles page
- **THEN** the kernel runs the VPS profile and `31789` egresses through the static VPS node

#### Scenario: Switch to subscription mode

- **WHEN** the operator activates `wj-kc` on the `31080` Profiles page
- **THEN** the kernel runs the subscription profile and `31789` egresses through the subscription nodes

#### Scenario: Selection persists across restart

- **WHEN** the pod is recreated after a mode was activated
- **THEN** the same mode becomes active again without operator intervention

### Requirement: Mode profile invariants

Every activatable mode profile MUST carry the deployment control-plane settings: `external-controller: 0.0.0.0:9090`, the deployment `CLASH_SECRET`, `mixed-port: 7890`, `allow-lan: true`, `bind-address: '*'`, TUN disabled, and the dashboard origin in `external-controller-cors.allow-origins`. The VPS profile MUST also preserve the REALITY `support-x25519mlkem768: true` option.

#### Scenario: VPS profile is normalized

- **WHEN** `vps-los` is activated
- **THEN** the active configuration contains every control-plane invariant and the REALITY ML-KEM option

#### Scenario: Subscription profile is normalized

- **WHEN** the sidecar writes `wj-kc`
- **THEN** the stored profile contains every control-plane invariant

#### Scenario: Invalid candidate is rejected

- **WHEN** a candidate profile fails kernel validation
- **THEN** the previously active profile remains active and the kernel is not started with the invalid content

### Requirement: Kernel version compatibility

The runtime MUST use a mihomo kernel that accepts the VPS REALITY profile and SHALL report its version through the dashboard and the mihomo API. The subscription sidecar's expected version MUST match the running kernel.

#### Scenario: Kernel reports the required version

- **WHEN** the runtime is healthy
- **THEN** the mihomo API reports `v1.19.34`

#### Scenario: VPS profile validates

- **WHEN** the VPS profile is validated with the runtime kernel
- **THEN** validation succeeds

### Requirement: Subscription sync isolation

The subscription sidecar SHALL refresh subscription-managed profiles only. It MUST NOT activate a non-subscription profile and MUST NOT replace a dashboard-selected mode. A failed fetch MUST leave the last good subscription content in place.

#### Scenario: Active VPS mode is not stolen

- **WHEN** `vps-los` is active and the sidecar refreshes `wj-kc`
- **THEN** `vps-los` remains active

#### Scenario: Subscription fetch fails

- **WHEN** the sidecar cannot fetch or validate a subscription
- **THEN** the last good `wj-kc` content remains and the failure is logged without exposing the URL

#### Scenario: Active subscription content changes

- **WHEN** `wj-kc` is active and its normalized content changes
- **THEN** the sidecar re-activates `wj-kc`

### Requirement: Port ownership and rollback path

The cutover MUST free NodePort `31789` from the standalone `vps-los` Service before the unified runtime claims it. The previous `vps-los` Deployment, its configuration Secret, and the persistent volume MUST be retained so the operator can restore the prior workload without losing profile data.

#### Scenario: Cutover frees the canonical port

- **WHEN** the `vps-los` workload is scaled to zero and its Service is removed
- **THEN** the unified runtime can bind `31789`

#### Scenario: Only one owner for the canonical port

- **WHEN** both workloads exist during a transition
- **THEN** only one Service owns NodePort `31789`

#### Scenario: Rollback restores the prior workload

- **WHEN** the operator rolls back
- **THEN** the `vps-los` workload can serve `31789` again and the persistent volume still contains the profiles

### Requirement: Mode visibility and credential boundary

The dashboard SHALL list both modes and identify the active mode. The control API and mihomo API MUST reject requests without their configured credentials. Subscription URLs, tokens, and the mihomo secret MUST NOT appear in dashboard mode names, logs, or verification output.

#### Scenario: Dashboard lists both modes

- **WHEN** the operator opens the `31080` Profiles page
- **THEN** `vps-los` and `wj-kc` are listed and the active mode is identifiable

#### Scenario: Unauthenticated request is rejected

- **WHEN** a caller omits the control token or mihomo secret
- **THEN** the corresponding API rejects the request

#### Scenario: Raw remote profile stays inactive

- **WHEN** the existing `kuaimao` remote profile is present
- **THEN** it remains inactive and is not selected by the runtime or the sidecar
