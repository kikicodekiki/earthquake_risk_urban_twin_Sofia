# 2026-12-13 — Architecture review against the course brief

The first review changed no design files; see the last line for what was accepted.

- The brief's 7 components and OGC rule are covered on paper. Gaps: dynamic state, data quality, interface list, decision 2, owners and dates for D3 (due 17.12.2026).
- Fix before coding: KPIs from "most likely state", retrofit cost and objective undefined, inspection sort order, stock versioning, magnitude updates from EMSC, stuck jobs.
- Also: assumed building classes, point source for Vitosha, no PGA to MSK conversion, `scenario_result` growth.
- Proposed minimal runtime: frontend, api, worker, ingest, pygeoapi, PostGIS (+ loader and migration Jobs).
- Kept: PostGIS only, no broker, pygeoapi, OpenLayers, greedy ranking.
- Scope correction: assess architecture only; code-level points move to the implementation backlog. Architecture proposal: one API, one worker (only holder of the models), ingest, pygeoapi, PostGIS, frontend; not yet accepted.
- Accepted: AGENTS.md Architecture updated to this structure. Docker Compose replaces Kubernetes (Ingress routing moves to the frontend nginx). Diagram: `2026-12-13-component-diagram.md`.
