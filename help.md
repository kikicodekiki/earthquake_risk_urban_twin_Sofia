# Sofia earthquake digital twin — data sources

Dec 11, 2026 · @Ekaterina Stoyanova

## Overview

Public data is sufficient for an earthquake-risk digital twin of Sofia. Hazard, live earthquakes, ground conditions, faults, facilities and population are covered directly. Buildings need a combination of three sources because the main European building model is too coarse for the city.

Verification status used in the tables below:

- **Opened** — the page or documentation was opened and its content checked.
- **Tested** — a real query for the Sofia area returned data.
- **Listed** — the dataset appears in the provider's API catalogue but was not downloaded.
- **From docs** — the URL comes from the provider's documentation and was not opened.

Every source should be loaded once by the team before the D3 implementation plan (due 17.12.2026).

## Seismic hazard

The 2020 European Seismic Hazard Model (ESHM20) covers Sofia and is licensed CC BY 4.0. Its hazard maps are served as an OGC WMS, which on its own meets the course's OGC requirement.

| Source | What it gives | Link | Status |
| --- | --- | --- | --- |
| ESHM20 hazard platform | Hazard maps, curves, uniform hazard spectra | [hazard.efehr.org](https://hazard.efehr.org) | Opened |
| Hazard map data service | Map identifier for OGC WMS layer, plus shapefile and ASCII download | [hazard-map-data](https://hazard.efehr.org/en/web-services/hazard-map-data) | Opened |
| Hazard curve service | Curves for a site: `[base-url]/curve?lat=...&lon=...` | [hazard-curve-data](https://hazard.efehr.org/en/web-services/hazard-curve-data) | Opened |
| ESHM20 GitLab repository | Raw model, active faults, earthquake catalogue | [gitlab.seismo.ethz.ch/efehr/eshm20](https://gitlab.seismo.ethz.ch/efehr/eshm20) | From docs |
| ESHM20 licence and citation | CC BY 4.0; cite EFEHR Technical Report 001 | [efehr.org data access](https://efehr.org/earthquake-hazard/data-access) | Opened |

The WMS uses EPSG:4326 only. Run a GetCapabilities request to list layers and allowed parameters.

## Live and historical earthquakes

The EMSC WebSocket is the twin's live link to the physical world; USGS and EMSC catalogues provide history. A USGS query for the Sofia region (lat 41.9–43.4, lon 22.4–24.3) returned 12 events of magnitude 4.5 or more since 1900.

| Source | What it gives | Link | Status |
| --- | --- | --- | --- |
| USGS FDSN event API | Historical catalogue, CSV/GeoJSON | [earthquake.usgs.gov/fdsnws/event/1](https://earthquake.usgs.gov/fdsnws/event/1/) | Tested |
| EMSC FDSN event API | Catalogue of over 1.5 million events since 1998, includes small events; CC BY 4.0 | [seismicportal.eu/fdsn-wsevent](https://www.seismicportal.eu/fdsn-wsevent.html) | Opened (docs) |
| EMSC real-time WebSocket | Notifications of new and updated earthquakes | [seismicportal.eu/realtime](https://www.seismicportal.eu/realtime.html) | From docs |
| EMSC tutorials | Python and notebook examples | [github.com/EMSC-CSEM/webservices101](https://github.com/EMSC-CSEM/webservices101) | From docs |

Tested query: `https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=1900-01-01&minlatitude=41.9&maxlatitude=43.4&minlongitude=22.4&maxlongitude=24.3&minmagnitude=4.5&orderby=magnitude`

Strongest events in the result:

| Date (UTC) | Magnitude | Location |
| --- | --- | --- |
| 2012-05-22 | 5.6 | Serbia–Bulgaria–North Macedonia border region, near Pernik |
| 1977-11-03 | 5.2 | 8 km N of Velingrad |
| 1959-06-16 | 5.12 | 6 km SW of Dolna Banya |
| 1905-10-08 | 6.12 | 15 km NE of Bobov Dol |

The 2012 Pernik earthquake is a good replay case for the demo.

## Buildings and population

Buildings are the weak spot: combine the GFZ building model, Sofiaplan datasets and OSM. The ESRM20 exposure model alone is too coarse, because for Bulgaria it is aggregated by province and Sofia-grad is a single unit.

| Source | Resolution | Link | Status | Use |
| --- | --- | --- | --- | --- |
| GFZ “A model of European buildings” (file BGR.Bulgaria.db, SQLite/SpatiaLite, CC BY 4.0) | Quadkey tiles, \~100 m to 1 km | [doi.org/10.5880/GFZ.2.6.2023.011](https://doi.org/10.5880/GFZ.2.6.2023.011) | Opened (data description) | Main exposure layer |
| Sofiaplan API catalogue | Lists all datasets with id, date, size | [api.sofiaplan.bg/datasets](https://api.sofiaplan.bg/datasets) | Opened (docs) | Download any dataset with `GET /datasets/:id` (GeoJSON) |
| Sofiaplan 626: single-family, multi-family and panel residential buildings | Planning units | [/datasets/626](https://api.sofiaplan.bg/datasets/626) | Listed | Building-type mix for vulnerability |
| Sofiaplan 632: density, intensity and number of floors | Planning units | [/datasets/632](https://api.sofiaplan.bg/datasets/632) | Listed | Building height |
| Sofiaplan 218: geocoded NSI census addresses with population (2011) | Address | [/datasets/218](https://api.sofiaplan.bg/datasets/218) | Listed | Population at risk |
| Sofiaplan 640: NSI 2011 population on a 1×1 km grid | 1 km grid | [/datasets/640](https://api.sofiaplan.bg/datasets/640) | Listed | Population check |
| OSM buildings (`building:levels`, footprints) | Per building | [overpass-turbo.eu](https://overpass-turbo.eu) | Not checked | Per-building detail where tagged |
| ESRM20 exposure model (GitLab project 186) | Province (adm1) | [eu-risk.eucentre.it/exposure](https://eu-risk.eucentre.it/exposure) | Opened (docs) | Building-class definitions and replacement costs only |
| GEM Bulgaria exposure summary | Country and province | [docs.openquake.org … Bulgaria](https://docs.openquake.org/global_risk_model/exposure/Europe/Bulgaria/README.html) | Opened | About 2.3 million buildings nationally |

ESRM20 exposure CSV via the GitLab API: `https://gitlab.seismo.ethz.ch/api/v4/projects/186/repository/files/_exposure_models%2FExposure_Model_<Country>_Res.csv/raw?ref=v1.0`

## Ground conditions, faults and vulnerability

Sofiaplan has Sofia-specific seismic zoning and fault lines; ESRM20 provides the damage curves per building class.

| Source | What it gives | Link | Status |
| --- | --- | --- | --- |
| Sofiaplan 546: micro-seismic zoning, zone with seismic coefficient > 0.30 (2009) | Areas with stronger expected shaking | [/datasets/546](https://api.sofiaplan.bg/datasets/546) | Listed |
| Sofiaplan 548: faults | Fault lines in the city | [/datasets/548](https://api.sofiaplan.bg/datasets/548) | Listed |
| Sofiaplan 547: landslides | Secondary hazard layer | [/datasets/547](https://api.sofiaplan.bg/datasets/547) | Listed |
| ESRM20 site response model | Site amplification across Europe | [eu-risk.eucentre.it/site-model](https://eu-risk.eucentre.it/site-model) | From docs |
| ESRM20 capacity curves (GitLab project 188) | Damage curves per building class | [curve list via GitLab API](https://gitlab.seismo.ethz.ch/api/v4/projects/188/repository/tree?path=ESRM20_capacity_curves) | From docs |
| ESRM20 physical vulnerability | Overview of fragility and vulnerability models | [eu-risk.eucentre.it/physical-vulnerability](https://eu-risk.eucentre.it/physical-vulnerability) | From docs |
| risk.EFEHR map viewer | WMS/WFS URLs for each layer (“web services” menu) | [maps.eu-risk.eucentre.it](https://maps.eu-risk.eucentre.it) | From docs |

All risk.EFEHR products are licensed CC BY 4.0.

## Facilities and validation

Schools and kindergartens come from Sofiaplan and hospitals from OSM. The 2024 NIGGG scenario study is the validation benchmark.

| Source | What it gives | Link | Status |
| --- | --- | --- | --- |
| Sofiaplan 166 / 193: schools (points / buildings) | Facilities at risk | [/datasets/166](https://api.sofiaplan.bg/datasets/166), [/datasets/193](https://api.sofiaplan.bg/datasets/193) | Listed |
| Sofiaplan 142 / 43: kindergartens (points / buildings) | Facilities at risk | [/datasets/142](https://api.sofiaplan.bg/datasets/142), [/datasets/43](https://api.sofiaplan.bg/datasets/43) | Listed |
| OSM `amenity=hospital` | Hospitals (Sofiaplan has no hospital dataset) | [overpass-turbo.eu](https://overpass-turbo.eu) | Not checked |
| [Solakov et al. (2024), Seismic Risk Assessment for the City of Sofia](https://www.mdpi.com/2076-3263/14/11/307) | Mw6.5 scenario on the Vitosha northern-margin fault, reproducing 1858; up to 8.7 MSK in SW Sofia; Vs30 170–1100 m/s | MDPI Geosciences, CC BY 4.0 | Opened |

Validation plan: run the same Mw6.5 Vitosha scenario in the twin and compare the intensity pattern with the paper's figures. The paper's maps are images only, so comparison is visual and by quoted values.

## Gaps, assumptions and next steps

Three gaps need documented assumptions; none blocks the project.

| Gap | Assumption or workaround |
| --- | --- |
| No per-building construction year or structural type | Assign building classes from Sofiaplan 626 shares per planning unit and GFZ tile classes |
| Population data is from the 2011 census | Use it as the baseline; note it in the documentation as a known limitation |
| OSM floor tags may be incomplete | Fall back to Sofiaplan 632 floors per planning unit where OSM lacks `building:levels` |

Before D3 (17.12.2026):

- [ ] Download BGR.Bulgaria.db and check tile coverage for Sofia
- [ ] Download Sofiaplan 626, 632, 546, 548, 218 and check fields
- [ ] Run an Overpass query for `building:levels` in one district (e.g. Lozenets or Mladost)
- [ ] Load the ESHM20 WMS layer in QGIS via GetCapabilities
- [ ] Connect to the EMSC WebSocket and log one event
- [ ] Decide the pilot district for the prototype
