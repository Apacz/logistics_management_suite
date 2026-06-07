# SCM Pilot Hardening Evidence Pack (WMS + MES + SCM + Store)

Date: 2026-05-27
Owner: Logistics Platform + Ops Reliability
Status: pilot_evidence_baseline_locked

## 1) Reliability proof (SLOs + incident readiness)

### 1.1 SLO baseline (pilot)
- **SCM tracking ingest availability**: >= 99.5% successful ingest over rolling 7 days.
- **SCM ingest latency p95**: <= 120 seconds from `occurred_at` to accepted event record.
- **Exception triage SLA conformance**: >= 95% for `eta_drift` ack <= 15 min.
- **Hold first-action SLA conformance**: >= 95% for customs/documentation holds <= 30 min.
- **Replay safety SLO**: 100% duplicate replay attempts produce zero duplicate side effects.
- **Canonical flow completion rate** (WMS->MES->SCM->Store): >= 98% successful completion in pilot lanes.

### 1.2 Alert thresholds and ownership
- **Critical (P1)**: availability < 99.0% (7-day) OR replay safety < 100%.
  - Owner: Operations Lead (Accountable), SRE + SCM Platform (Responsible).
- **High (P2)**: ingest latency p95 > 120s for >= 30 minutes OR SLA conformance < 95% in 24h window.
  - Owner: SCM Coordinator (Responsible), Operations Lead (Accountable).
- **Medium (P3)**: flow completion < 98% for one business day.
  - Owner: Planner + Coordinator.

### 1.3 Incident readiness requirements
- On-call rota exists for Planner/Coordinator/Ops Lead coverage for pilot window.
- Incident playbook includes: triage, lane isolation, replay dry-run, replay execute, rollback path, partner communications.
- Tabletop exercise frequency: weekly during first 4 pilot weeks; bi-weekly thereafter.
- Escalation policy follows `SCM.operating_model.sla_targets.escalation` threshold.

---

## 2) Full E2E acceptance matrix tied to public promises

Public promises are mapped to acceptance IDs in `apps/logistics_management_suite/pilot_acceptance_matrix.json`.

- Promise P1: integrated WMS/MES/SCM/Store operating flow.
- Promise P2: real-time tracking + exception handling.
- Promise P3: route/booking resilience with deterministic replay behavior.
- Promise P4: guided rollout with measurable reliability and support readiness.
- Promise P5: catalog/package-manager install, uninstall, and rollback readiness.
- Promise P6: operational pilot execution readiness (runbook, handoff, lane-first rollout).

Gate policy:
- Pilot gate requires 100% pass for all P1/P2 scenarios and >= 95% pass for P3/P4 scenarios over two consecutive cycles.
- Package/install gate requires 100% pass for P5 scenarios over two consecutive cycles.
- Operational gate (P6) is a hard go-live gate: runbook drill pass + go-live signoff + one-port-lane/one-warehouse-lane validation are all required.
- Any P1/P2 fail is automatic no-go for pilot expansion.

---

## 3) Dedicated logistics acceptance pack

Dedicated canonical acceptance pack file:
- `apps/logistics_management_suite/pilot_acceptance_matrix.json`

Coverage includes canonical end-to-end flow:
1. Store order captured and reserved in WMS.
2. MES handoff confirms production/material readiness.
3. SCM booking + tracking events ingested with contract parity.
4. Exception path simulation (`eta_drift`, `customs_hold`) with queue routing.
5. Delivery proof + store reconciliation.
6. Replay and idempotency safety checks.

Evidence artifacts required per run:
- event ledger snapshot,
- exception queue report,
- SLA conformance summary,
- replay audit telemetry export,
- incident/ticket links when any threshold is breached,
- package install/uninstall/rollback rehearsal logs,
- go-live checklist signoff snapshot and operator handoff log.
