# Logistics Suite Pilot Operator Runbook

Date: 2026-05-27
Scope: Controlled pilot execution for WMS + MES + SCM + Store

## 1) Support boundaries

### In-scope support (pilot)
- SCM event ingest and tracking parity for `shipment`, `booking`, `slot`, and `tracking`.
- Exception queue routing for `eta_drift`, `customs_hold`, `capacity_miss`, `documentation_block`, `handover_delay`.
- Guided package lifecycle operations (install, uninstall, rollback rehearsal path).
- Canonical end-to-end pilot flow: Store -> WMS -> MES -> SCM -> delivery proof/reconciliation.

### Out-of-scope support (pilot)
- Multi-region/multi-tenant mass rollout without guided onboarding.
- Custom connector changes outside approved adapter mapping specs.
- 24/7 guaranteed response outside agreed pilot support window.

## 2) Exception handling procedure

1. Detect event from alert, dashboard, or queue threshold breach.
2. Classify severity (P1/P2/P3) and impacted lane(s).
3. Assign owner by queue model:
   - Planner: network imbalance, booking replan, chronic ETA drift.
   - Coordinator: customs/docs holds, handover readiness, carrier follow-up.
   - Operations Lead: severe disruption, repeated SLA breaches, cross-team blockers.
4. Start SLA clock and record evidence (`opened_at`, `owner`, `severity`, `next_review_at`, `resolution_code`).
5. Execute mitigation playbook:
   - Retry ingest with idempotency key validation,
   - quarantine stale/out-of-order events,
   - lane-level fallback mode if required.
6. Escalate at 80% SLA clock or repeated breach within 7 days.
7. Close incident with resolution code and post-incident notes.

## 3) Fallback modes

- **Mode F1: Ingest-safe mode**
  - Stop non-critical automations, keep ingest + dedupe active.
  - Route exceptions to manual triage queue.
- **Mode F2: Lane isolation mode**
  - Isolate one affected lane (port or warehouse), continue unaffected lanes.
  - Freeze risky auto-replans; require coordinator approval.
- **Mode F3: Manual control mode**
  - Temporarily disable automated exception remediations.
  - Operate via manual owner updates until contract parity is restored.
- **Recovery exit criteria**
  - Error rate below alert threshold for 60 minutes,
  - replay dry-run + execute completed without duplicate side effects,
  - operations lead approves return to normal mode.

## 4) Communication and support handoff

- P1: notify Operations Lead + Support Lead + pilot partner contact within 15 minutes.
- P2: notify Coordinator + Support Lead within 30 minutes.
- Shift handoff packet must include:
  - open incidents and SLA clocks,
  - lane status (port/warehouse),
  - replay jobs in-flight,
  - next review timestamps,
  - partner-facing communication status.

## 5) Pilot lane policy (first execution)

Pilot must start with exactly:
- one **port lane**,
- one **warehouse lane**.

Expansion criteria:
- Two consecutive acceptance cycles pass,
- no unresolved P1 incidents,
- install/uninstall/rollback rehearsal evidence complete.
