# 2026-12-13 — Architecture section in AGENTS.md

- Added `# Architecture` to AGENTS.md: principles, services per layer, models, data model, technologies, repo/k8s layout, NFR scope, phased implementation plan (no dates).
- Structure follows the lecture's "linked state + models + decisions" and its 5-layer reference architecture; `building.id` links state → result → recommendation.
- Decisions: no Redis (PostGIS job table with SKIP LOCKED + frontend polling meets FR-1's 60 s); one backend image, one Deployment per service; pygeoapi for OGC API – Features; OpenLayers because the ESHM20 WMS is EPSG:4326 only.
- Finding: damage per building depends only on its own IM and class, so FR-4 reinforcement benefits are computed per building without re-simulating.
- Open: `openquake.hazardlib` is a heavy dependency, so confirm it before Phase 3. Deferred NFRs: TLS/cert-manager, Keycloak 2FA, HA PostGIS.
