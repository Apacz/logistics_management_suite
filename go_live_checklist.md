# Logistics Suite Pilot Go-Live Checklist

Date: 2026-05-27
Status: required_for_pilot_go_live

## A) Rollout readiness
- [ ] Bundle manifest resolved (`meta.json`, `app.json`, `module_bundle.json`).
- [ ] Entitlement checks pass (`required_features`, installer/operator roles).
- [ ] Purchase-intent + install payload rehearsal completed.
- [ ] Canonical E2E acceptance scenarios pass for current cycle.
- [ ] Pilot scoped to one port lane and one warehouse lane.

## B) Rollback readiness
- [ ] Uninstall rehearsal completed with evidence.
- [ ] Rollback reinstall rehearsal completed with evidence.
- [ ] Replay recovery path validated (dry-run + execute).
- [ ] Fallback modes (F1/F2/F3) validated with operator acknowledgment.

## C) Support handoff readiness
- [ ] On-call rota active for Planner/Coordinator/Operations Lead.
- [ ] Incident escalation contacts verified (internal + pilot partner).
- [ ] Shift handoff template prepared.
- [ ] Support boundaries communicated to pilot partner.
- [ ] Communication templates for P1/P2 incidents approved.

## D) Go/No-Go decision
- [ ] Product owner approval.
- [ ] Operations lead approval.
- [ ] Support lead approval.
- [ ] Pilot partner readiness acknowledgment.

If any required item is unchecked, decision is **NO-GO**.
