# Development TODO

## In Progress
- [ ] **Backend: Multi-entry/multi-exit orchestration**
  - Merge new entity/service layer into existing `TunnelServiceImpl` and ensure legacy single-node flows pass regression checklist.
  - Extend `GostUtil` to emit multi-node chains/services, add rollback on failure, and wire in health-driven routing.
  - Persist health results via `TunnelHealthService`, including status transitions (healthy/degraded/quarantined).

## Upcoming
- [ ] **Backend: Dynamic failover policies**
  - Implement state machine for node health, cooldown, quarantine release, and APIs for manual overrides.
  - Expose aggregated tunnel/node status API for frontend monitoring.

- [ ] **Backend: Forwarding failover validation**
  - Confirm multi-exit forwarding rules detect failures and automatically switch to a healthy egress to keep connections stable.
  - Implement periodic exit health probes that persist results through TunnelHealthService.
  - Route forward creation/update via TunnelRoutingService to skip unhealthy exits and trigger reconfiguration on failure.
  - Expose exit health status to diagnostics/monitoring APIs and sync frontend views.
  - Cover failover flows with automated tests and update deployment docs.

- [ ] **Frontend: Monitoring dashboard**
  - Add new page to visualize tunnel/node/forward health, using aggregated API (auto refresh, filtering, alerts consistent with UI style).

- [ ] **Frontend: User tunnel restrictions**
  - Update user creation/update flows to assign default tunnel permissions and enforce limits through existing `user_tunnel` table.

- [ ] **Installers & Scripts**
  - Extend `panel_install.sh` and `install.sh` for schema migrations, agent version checks, and multi-node enablement flag.
  - Publish custom gost binary in own repository release; update download URL and document steps.

- [ ] **Testing & Documentation**
  - Add unit/integration tests for new services, routing strategies, and health transitions.
  - Update vitepress docs (topology, deployment, failover guide) and README quick-starts.
  - Record manual regression checklist results after each milestone.

## Completed
- [x] Document architecture baseline and regression checklist (`docs/tunnel-architecture.md`).
- [x] Design schema/API plan for multi-entry/exit (`docs/tunnel-schema-plan.md`).
- [x] Scaffold DTOs, services, and routing strategies for multi-node support.
- [x] Verify backend builds/tests with JDK 21.