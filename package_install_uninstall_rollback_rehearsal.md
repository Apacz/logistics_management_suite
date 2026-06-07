# Logistics Suite Package Install/Uninstall/Rollback Rehearsal

Date: 2026-05-27  
Package: `logistics_management_suite`  
Scope: catalog/package-manager readiness proof for pilot rollout

## 1) Bundle manifest + entitlement checks

Source of truth:
- `apps/logistics_management_suite/src/meta.json`
- `apps/logistics_management_suite/src/app.json`
- `apps/logistics_management_suite/src/module_bundle.json`

Manifest/entitlement gate (must pass before pilot expansion):
- Required modules resolved: `WMS`, `MES`, `SCM`.
- Required features present: `wms.core`, `mes.core`, `scm.core`, `store.order_tracking`.
- Installer role present: `ROLE_PACKAGE_INSTALLER`.
- Operator role present (one of): `ROLE_LOGISTICS_MANAGER` or `ROLE_OPERATIONS_ADMIN`.

## 2) Rehearsal procedure (catalog -> package manager)

1. Resolve purchase intent from catalog and store returned install payload.
2. Execute install with dependency cascade enabled.
3. Validate post-install smoke checks:
   - WMS/MES/SCM dashboards reachable,
   - package menu entries rendered,
   - module entitlements reported as active.
4. Execute uninstall and verify:
   - app package is removed from installed list,
   - module-specific data remains policy-compliant (no unintended destructive delete),
   - user-facing routes are no longer mounted for removed package.
5. Execute rollback reinstall using same saved purchase intent/install payload and verify routes/menu/entitlements restore.

## 3) Evidence required per rehearsal run

- Purchase-intent response artifact (`install_request.endpoint`, `install_request.payload`).
- Install request/response logs with correlation id.
- Post-install smoke check report.
- Uninstall request/response logs + post-uninstall verification report.
- Rollback reinstall request/response logs + final smoke check report.
- Incident ticket link if any step fails.

## 4) Pilot messaging guardrail

Until two consecutive rehearsal cycles pass for install, uninstall, and rollback:
- Keep logistics suite positioned as **guided rollout / early access**.
- Do not switch to production-ready package claims.
- Keep CTA language as rollout-planning oriented.
