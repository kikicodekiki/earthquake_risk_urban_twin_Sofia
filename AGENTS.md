# Project context
@IDEA.md

# Role
Senior developer on the Sofia Seismic Risk Digital Twin (see IDEA.md). Code must trace back to an FR-ID or KPI there.

# Stack & style
- Backend: Python + FastAPI, PEP 8, type hints. Frontend: Angular style guide.
- Small focused functions, meaningful names; comments only for non-obvious logic, max 3 lines.
- DRY, SOLID, handle errors gracefully, validate all external input (EMSC, Sofiaplan, user scenarios).
- Population data stays aggregated per building — never store or log personal data.

# Workflow
- Explain the approach before implementing; ask when requirements are unclear.
- Ask before breaking changes or adding dependencies; follow existing patterns.
- Test what you change; clear commit messages (conventional commit style).
- After each task, add a short note in `history/` (`YYYY-MM-DD-<topic>.md`): findings and decisions.

# Architecture

## Principles
- **Linked state + models + decisions.** `building.id` is the key that links them: state (building, occupants, ground) → model (scenario result per building) → decision (recommendation item per building). Every table and endpoint traces to an FR or KPI.
- **Split by workload, not by feature.** One `api` with separate modules; a separate component only where the runtime behaviour differs (live feed, heavy computation, OGC publishing, frontend).
- **One home for models.** Only `worker` runs hazard, damage and recommendation models. Others request a job and read the result.
- **PostGIS is the integration point.** No message broker, no synchronous calls between backend components. Jobs wait in tables and workers claim them with `FOR UPDATE SKIP LOCKED`. The frontend polls. Add Redis only if a measurement shows the need.
- **The twin loop is closed:** an EMSC event within the radius with M ≥ 4.0 queues a scenario automatically → damage per building → inspection list (decision 3).
- **Current state of the twin** = the current building stock plus the estimated damage from the latest finished event scenario.

## Components
Diagram: `history/2026-12-13-component-diagram.md`.

| Layer | Component | Does | FR / KPI |
|---|---|---|---|
| Ingestion | `ingest` (1 replica) | EMSC WebSocket client, plus a USGS FDSN poll every 5 min as fallback. Validates the radius, dedupes (±30 s, ±50 km, ±0.5 Mw → one event, sources merged) and queues an event scenario | FR-1 |
| Ingestion | `loaders` (one-shot jobs) | Imports: GFZ BGR.Bulgaria.db, Sofiaplan (626, 632, 546, 548, 218, 166/193, 142/43), OSM buildings and hospitals, ESRM20 fragility/consequence curves, ESHM20 475-yr hazard grid | all KPIs |
| Storage | `postgis` | Only datastore: state, events, jobs, results, recommendations | all |
| Models | `worker` (scalable) | Ground motion → damage state → KPIs; reinforcement plan; inspection ranking | FR-2, FR-4, all KPIs |
| Application | `api` | Modules `twin` (state, events, building vector tiles via `ST_AsMVT`), `scenario` (create/list/compare), `recommend` (request/read plans, shelter ranking: planning units by displaced people), `report` (PDF) | FR-1…4, FR-6, FR-7 |
| Sharing | `ogc` (pygeoapi image) | OGC API – Features over PostGIS: buildings, zones, events, scenario results, with bbox filtering | FR-5 |
| Experience | `frontend` (separate deploy) | Angular SPA served by nginx; consumes the ESHM20 WMS directly | FR-1…7 |

## Data flow and ownership
Loader stages: **fetch → check** (row counts, missing values, CRS) **→ harmonise → publish** one current `stock_version`.

| Source | Update frequency |
|---|---|
| EMSC WebSocket / USGS | live / every 5 min |
| Sofiaplan, OSM | on demand, when a loader is re-run |
| GFZ, ESRM20, ESHM20 | fixed releases; census population is from 2011 |

| Data | Written by |
|---|---|
| Buildings, ground, faults, hazard grid, fragility, templates | `loaders` |
| Earthquake events | `ingest` |
| Job requests (new `scenario` / `recommendation` rows) | `api`, `ingest`; `worker` for the automatic inspection list |
| Job status, KPIs, results, recommendation items | `worker` |
| Audit log (append-only) | `api`, `worker` |

## Interfaces
| Endpoint | Served by | FR |
|---|---|---|
| `/api/buildings`, `/api/tiles/{z}/{x}/{y}`, `/api/events`, `/api/zones` | `api` twin | FR-1, FR-7 |
| `/api/scenarios`, `/api/scenarios/compare`, `/api/templates` | `api` scenario | FR-2, FR-3, FR-7 |
| `/api/recommendations`, `/api/shelters` | `api` recommend | FR-4, decision 2 |
| `/api/reports` | `api` report | FR-6 |
| `/ogc` | `ogc` | FR-5 |

Main sequence (post-event): EMSC → `ingest` stores the event and queues a scenario → `worker` computes damage and KPIs, then the inspection list → `frontend` polls `api` and shows both.

## Models (`worker`)
1. **Ground motion:** a point source (Mw, depth, epicentre or Sofiaplan fault) → GMPE from `openquake.hazardlib` (the ESHM20 backbone for active shallow crust) → the intensity measure each building's ESRM20 fragility uses (PGA or SA(T)), with site amplification from Vs30 / Sofiaplan micro-zones. Baseline (a) reads the ESHM20 475-yr values from the loaded grid instead.
2. **Damage:** P(DS ≥ k) = Φ(ln(IM/θₖ)/βₖ), k = 1…4. Each building is assigned its most likely of the 5 states (none, slight, moderate, extensive, complete). Vectorised numpy, target < 5 s for 100k buildings.
3. **KPIs**, stored in `scenario.kpis` (jsonb) so FR-3 needs no re-simulation:
   - buildings per assigned damage state;
   - people in moderate+ = Σ occupants·P(DS≥2);
   - displaced = Σ occupants·P(DS≥3);
   - schools and kindergartens with assigned DS ≥ 2;
   - repair cost (EUR) = Σ replacement cost · Σₖ P(DS=k)·damage ratioₖ (ESRM20 consequence model).
4. **Reinforcement (FR-4):** a building's damage depends only on its own IM and class. The benefit of reinforcing building i is therefore computed alone, by swapping in the high-code ESRM20 class. Greedy ranking by KPI reduction per EUR; an item is added only if it still fits the budget. Each item stores its KPI deltas ("−45 displaced people"). The plan is saved as a "reinforced" scenario so FR-3 can compare it.
5. **Inspection (decision 3):** sort by facility (hospital > school/kindergarten > other), then by occupants·P(DS≥2).

## Data model (PostGIS, EPSG:4326, Alembic migrations)
- `building` (id, geom, stock_version, esrm20_class, floors, occupants, replacement_cost_eur, facility_type, planning_unit_id, vs30, source). Occupants are an aggregated count only, never personal data.
- `planning_unit`, `seismic_zone`, `fault`, `hazard_grid` (ESHM20), `fragility` (class → θₖ, βₖ, IM, damage ratios)
- `earthquake_event` (id, time, geom, depth_km, mag, source_ids jsonb, unique dedupe key)
- `scenario` (id, name, kind: hazard|event|what-if|reinforced, params jsonb, stock_version, status: queued|running|done|failed, kpis jsonb, parent_id)
- `scenario_result` (scenario_id, building_id, im, p_ds float[4], damage_state, repair_cost_eur)
- `recommendation` (id, scenario_id, kind: reinforcement|inspection, status: queued|running|done|failed, budget_eur), `recommendation_item` (rank, building_id, cost_eur, kpi_delta jsonb, justification)
- `scenario_template` (1858 Vitosha Mw6.5, 1917, 2012 Pernik Mw5.6)
- `audit_log` (time, service, action, scenario_id / recommendation_id) — no personal data

## Technologies
| Area | Choice | Why |
|---|---|---|
| API | Python 3.12, FastAPI, Pydantic v2 | Team stack; validation at every boundary |
| DB access | SQLAlchemy 2 + GeoAlchemy2, psycopg 3, Alembic | Typed models, versioned schema |
| Geodata | GeoPandas, Shapely, pyproj | Loaders and harmonisation |
| Hazard/damage | openquake.hazardlib, numpy, scipy | Validated GMPEs consistent with ESHM20/ESRM20 |
| Live feed | `websockets`, httpx | EMSC WebSocket, USGS/Sofiaplan/Overpass HTTP |
| OGC | pygeoapi (OGC API – Features), ESHM20 WMS consumed in the browser | Course OGC requirement, opens in QGIS |
| Reports | Jinja2 + WeasyPrint, matplotlib | HTML → PDF in < 5 s, charts and maps rendered on the server |
| Frontend | Angular (standalone + signals), OpenLayers, ngx-echarts | OpenLayers reprojects the EPSG:4326 WMS and renders MVT; touch drag for FR-7 |
| Runtime | Docker Compose | One command to run the whole system; enough for a prototype |
| Tests | pytest, Angular test runner | Engine and KPI math have unit tests |

## Repository and deployment
```
compose.yaml             all components + PostGIS volume
.env.example             settings and secret names (the real .env is not committed)
frontend/                Angular app, Dockerfile, nginx.conf (serves the SPA, proxies /api and /ogc)
backend/
  sofia_twin/
    common/              settings, db session, ORM models, schemas (shared, DRY)
    api/                 twin/ scenario/ recommend/ report/
    worker/ ingest/ loaders/
  migrations/            Alembic
  pygeoapi/config.yml
  tests/
  Dockerfile, pyproject.toml   one image; api, worker, ingest and loaders use their own entrypoint
```
Run with `docker compose up`; scale with `--scale worker=3`; migration and loaders run as one-off services. Frontend and API share one host through nginx, so CORS is not needed.

## NFRs in the prototype
Done: validation, aggregated population, an audit-log table for scenario and recommendation actions, horizontal scaling of workers. Shelter support (decision 2) is a planning-unit ranking, not site optimisation. **Deferred, to be documented:** TLS 1.3 at the frontend nginx, 2FA via Keycloak OIDC, HA PostGIS (replication, WAL archiving for RPO 5 min).

## Implementation plan
| Phase | Milestone | Output |
|---|---|---|
| 1 | Skeleton | Repo layout, Dockerfiles, Compose file, PostGIS + first migration |
| 2 | Data | Loaders for the pilot district, then all of Sofia; `ingest` live (FR-1); `api` twin module + map |
| 3 | Models | Scenario engine + KPIs (FR-2), comparison (FR-3), pygeoapi + ESHM20 WMS (FR-5) |
| 4 | Decisions + UX | Recommendation + inspection list (FR-4), report (FR-6), sandbox + templates (FR-7) |
| 5 | Validate + demo | Vitosha Mw6.5 vs Solakov et al. 2024, 2012 Pernik replay, load test (150 sessions), final docs |

Assign one owner per component or `api` module; the course grades individual contributions.
