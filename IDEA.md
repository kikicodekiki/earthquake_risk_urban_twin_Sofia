# IDEA — Sofia Seismic Risk Digital Twin
 
## What we are building
An urban digital twin that estimates earthquake damage to Sofia's buildings and population, lets users run what-if earthquake scenarios, and recommends which buildings to reinforce or inspect first. Course project (FMI, urban digital twins); the prototype must show a full workflow from real data to a decision, not just a dashboard.
 
## Goal
Support three decisions for Sofia Municipality disaster experts, district administrations and school/kindergarten directors:
1. **Prevention:** which vulnerable buildings to reinforce first.
2. **Emergency planning:** where to place shelters and emergency resources.
3. **Post-event response:** which buildings and facilities (hospitals, schools) to inspect first after a quake.
 
## Context
- **Scope:** the whole city of Sofia, Bulgaria at planning-unit level;
- **KPIs (5):** buildings by damage state; people in buildings with moderate+ damage; displaced people; schools/kindergartens with moderate+ damage; total repair cost (EUR).
- **Baseline:** current building stock under (a) ESHM20 475-year hazard and (b) "Vitosha" Mw6.5 scenario on the fault next to the city (like 1858).
- **Damage model:** 5 damage states, from "none" to "complete collapse".
- **Data sources:** ESHM20 hazard (EFEHR, WMS + API), EMSC real-time feed (WebSocket/FDSN) + USGS, GFZ European building model (BGR.Bulgaria.db), Sofiaplan API (building types, floors, faults, micro-seismic zones, schools, kindergartens, census population), OSM (buildings, hospitals), ESRM20 damage/capacity curves. Details: team data-sources doc.
- **Validation:** compare Vitosha Mw6.5 results with NIGGG-BAS study (Solakov et al. 2024, up to 8.7 MSK in SW Sofia); replay 2012 Pernik event.
- **OGC:** consume ESHM20 as WMS; publish data via OGC API – Features.
- **Privacy:** population data is anonymised and aggregated per building only (no names, EGN, apartment numbers).
- **Team:** Ekaterina Stoyanova, Kaloyan Kolev, Gabriela Nikolova. Final prototype, code, docs and demo due 24.01.2027.
 
## Functional requirements
| ID | Requirement | Acceptance |
|---|---|---|
| FR-1 | **Live earthquakes:** ingest EMSC real-time feed; store every event within a configurable radius (km) of Sofia: time, coordinates, depth, magnitude, source. | Event on map and in DB within 60 s of EMSC publishing; EMSC/USGS duplicates of one event stored once. |
| FR-2 | **What-if scenario:** user sets epicentre (map click or Sofiaplan fault), magnitude 4.0–7.5, depth; system computes ground shaking and damage state per building. | Pilot district done in < 30 s; every building gets one of 5 damage states. |
| FR-3 | **Scenario comparison:** any two saved scenarios side by side (e.g. baseline vs reinforced); absolute value and difference for all 5 KPIs. | Table and charts update instantly, no re-simulation. |
| FR-4 | **Reinforcement recommendation:** ranked buildings to reinforce within a user budget (EUR), each with justification: risk reduction, occupants, structural class, facility type, cost. | Total never exceeds budget; each item states which KPIs improve and by how much (e.g. "−45 displaced people"). |
| FR-5 | **OGC data sharing:** publish buildings, ground zones and scenario results via OGC API – Features; load ESHM20 map as external WMS layer. | Buildings open in QGIS via the OGC API URL with bbox filtering; ESHM20 layer renders for ≥ 1 return period. |
| FR-6 | **One-click report:** PDF or Word report for any scenario or comparison, in plain language for non-specialists (council, mayor, school boards). | Generated in < 5 s; includes KPI charts and maps, top-10 most at-risk sites, concrete recommendations; no manual editing needed. |
| FR-7 | **Drag-and-drop sandbox:** drag an epicentre icon onto the map, set magnitude with a slider; assistant offers historical templates ("1917", "1858"). | Controls update in real time; templates switch in one click; usable on tablet/mobile. |
 
## Non-functional requirements (summary)
Security (TLS 1.3, 2FA, audit log), high availability (99.9%, RTO 15 min, RPO 5 min), performance (maps < 2 s, 150 concurrent what-if sessions, 100k+ buildings, 10 years of building-stock versions), GDPR compliance. See the requirements PDF for full criteria.
 
