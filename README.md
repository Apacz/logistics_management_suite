# Logistics Management Suite (Draft Package)

Draft package combining three core operations modules:

- WMS (Warehouse Management)
- MES (Manufacturing Execution)
- SCM (Supply Chain Management)

This package is prepared as a starter bundle for logistics personas:
Logistics Manager, Logistics Coordinator, and Speditor.

## SCM module — pilot baseline (locked)

### 1) SCM operating model (locked now)
This is the baseline operating contract for SCM pilot readiness.

Implementation artifact: `apps/logistics_management_suite/src/module_bundle.json` contains `SCM.operating_model` as the system-of-record config for lifecycle, queue ownership, RACI, and SLA targets.

**Canonical shipment lifecycle + exception states**
- **Lifecycle states:** `draft` -> `booked` -> `in_transit` -> `arrived_at_hub` -> `out_for_delivery` -> `delivered` -> `closed`.
- **Terminal/non-happy-path states:** `cancelled`, `returned`, `lost`.
- **Exception states (queue-driven):** `eta_drift`, `customs_hold`, `capacity_miss`, `documentation_block`, `handover_delay`.
- **State transition rule:** each exception must attach to one active lifecycle state and include `opened_at`, `owner`, `severity`, `next_review_at`, and `resolution_code`.

**Exception queue ownership model**
- **Planner queue:** network imbalance, capacity miss, booking replan, chronic ETA drift.
- **Coordinator queue:** customs/documentation holds, handover readiness, carrier communication follow-up.
- **Operations lead queue:** severe disruptions, repeated SLA breach, cross-team blocker removal, executive escalation.
- **RACI default:** planner/coordinator are **Responsible**, operations lead is **Accountable** on escalated items, support teams are **Consulted**, customer-facing roles are **Informed**.

**Standard SLA targets (initial baseline)**
- **ETA drift triage:** acknowledge in **15 minutes**; mitigation plan in **60 minutes**.
- **Hold resolution:** first action in **30 minutes**; owner-confirmed path-to-clear in **4 hours**.
- **Booking replan time:** alternative booking proposal in **45 minutes**; confirmed replan in **2 hours**.
- **Escalation trigger:** auto-escalate to operations lead at **80% of SLA clock** or on repeated breach within 7 days.

### 2) Integration contracts (locked for pilot scale)
Integration contracts are now codified in `SCM.integration_contracts` inside `apps/logistics_management_suite/src/module_bundle.json` and are required before scaling automation.

**Event contract parity (`shipment`, `booking`, `slot`, `tracking`)**
- Publish a shared schema version (e.g., `scm.contract.v1`) and enforce it across all four payload families.
- Standardize envelope fields: `event_id`, `event_type`, `event_version`, `occurred_at`, `producer`, `correlation_id`.
- Require domain keys in every payload: `shipment_id`, `booking_id` (if applicable), `lane_id`, `facility_id`, `carrier_id`.
- Enforce milestone parity so all payloads consistently represent `planned_at`, `actual_at`, `eta`, and `status_reason`.
- Add a compatibility matrix documenting required/optional fields and deprecation windows by event type.

**Adapter mapping specs (ERP/TMS/WMS sync)**
- Define source-of-truth ownership by field (ERP financial + master data, TMS movement planning, WMS execution milestones).
- Ship field mapping tables per adapter: `source_field` -> `scm_field`, transform rules, units/timezone normalization, and null handling.
- Include code/value translation maps (carrier codes, location codes, unit-of-measure, status enums).
- Document conflict resolution precedence when two systems send divergent updates to the same business key.
- Add interface test fixtures for each adapter covering create/update/cancel and late-arriving correction events.

**Idempotency + replay behavior (all SCM ingestion actions)**
- Use deterministic idempotency keys (`event_id` or hashed business key + version) for every ingest endpoint/consumer.
- Enforce dedupe retention windows and define expected behavior for duplicate, out-of-order, and stale events.
- Add replay controls: `replay_from`, `replay_to`, `dry_run`, and lane/system scope filters.
- Guarantee safe replay semantics (no double side effects) with explicit upsert vs append-only rules per entity.
- Record replay/audit telemetry: who triggered replay, event range, affected records, success/failure counts, and rollback path.

### 3) Raise SCM automation coverage (next)
- Add auto-mitigation playbooks for delays, customs blocks, and slot overbooking.
- Add escalation policies with severity thresholds and owner routing.
- Add KPI workflow outputs for OTIF, dwell time, and rebooking rate.

### 4) Harden observability and controls (after)
- Add per-lane health dashboards (events lag, automation success rate, queue depth).
- Add audit traces for policy decisions and manual overrides.
- Add data quality checks for missing milestones and stale ETAs.

### 5) Go-live readiness (after)
- Create UAT scenario packs for happy path + disruption path.
- Run pilot with one port lane and one warehouse lane.
- Publish release checklist (rollout, rollback, support handoff).

## Pilot hardening evidence artifacts

- `apps/logistics_management_suite/pilot_hardening_evidence.md` — reliability proof baseline (SLOs + incident readiness), pilot gate policy, and required evidence exports.
- `apps/logistics_management_suite/pilot_acceptance_matrix.json` — full E2E acceptance matrix mapped to public promises, including canonical WMS+MES+SCM+Store flow and replay/idempotency checks; this is the gate-threshold source of truth.
- `apps/logistics_management_suite/package_install_uninstall_rollback_rehearsal.md` — package/install readiness checklist with entitlement gates and install/uninstall/rollback rehearsal evidence requirements.
- `apps/logistics_management_suite/operator_runbook.md` — operator runbook for exception handling, fallback modes, support boundaries, escalation, and pilot-lane policy.
- `apps/logistics_management_suite/go_live_checklist.md` — go-live checklist covering rollout readiness, rollback readiness, and support handoff.
