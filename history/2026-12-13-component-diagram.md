# 2026-12-13 — System overview

Simplified view of the Architecture section in AGENTS.md.

## How it works

```mermaid
flowchart TB
    sources[Data sources<br/>EMSC/USGS, Sofiaplan, GFZ, OSM, ESRM20, ESHM20]

    subgraph l1[1. Ingestion]
        ingest[ingest<br/>live earthquakes]
        loaders[loaders<br/>city data imports]
    end

    subgraph l2[2. Storage]
        db[(PostGIS<br/>city twin)]
    end

    subgraph l3[3. Models]
        worker[worker<br/>shaking → damage → KPIs<br/>reinforce and inspect rankings]
    end

    subgraph l4[4. Application and sharing]
        api[api<br/>map data, scenarios,<br/>recommendations, reports]
        ogc[ogc<br/>OGC API – Features]
    end

    subgraph l5[5. Experience]
        frontend[Web app]
        qgis[QGIS]
    end

    sources --> l1
    l1 -->|events, city data| l2
    l2 <-->|jobs and results| l3
    l2 <-->|requests and results| api
    l2 --> ogc
    api <--> frontend
    ogc --> qgis
```

Layers meet only in the database: backend components never call each other. The web app also loads the ESHM20 hazard map (WMS) directly.

## What it looks like

A sketch of the main screen, not a final design.

```text
+------------------------------------------------------------------------+
|  Sofia Seismic Twin                        [Compare]  [Report (PDF)]   |
+------------------+------------------------------------+----------------+
| WHAT-IF          |                                    | IMPACT         |
|                  |      . . : : # # : .               | Buildings by   |
| (*) drag the     |    . : # # # # # : : .             |  damage state  |
|     epicentre    |    : # # (*) # # : : .             | People in      |
|                  |      : # # # # : .                 |  moderate+     |
| Magnitude        |        . : : : .                   | Displaced      |
| 4.0 ---o--- 7.5  |                                    | Schools hit    |
|                  |   map: buildings coloured by       | Repair cost    |
| [1858] [1917]    |        damage state                |                |
| [2012 Pernik]    |                                    |                |
+------------------+------------------------------------+----------------+
| [Reinforce]  [Inspect]  [Shelters]                                     |
|  1. building ...   why: occupants, class, cost, KPI gain               |
|  2. building ...                                                       |
+------------------------------------------------------------------------+
```
