<p align="center"><img src="assets/banner.svg" width="100%" alt="Water supply: 79,242 API endpoints for AI agents. agentpopulation.com."></p>

# Water supply API endpoints

**79,242 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 7,972 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Water_supply_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 79,242.

Selection rule: rows whose title contains one of these words: `water, hydrant, hydrants, watermain, valves`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Water_supply_API_Endpoints_AgentPopulation_part01.csv.gz` | 79,242 |
| `data/Water_supply_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Water_supply_API_Services_AgentPopulation.csv` | 7,972 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| maps.casperwy.gov | maps.casperwy.gov | 549 |
| maps.arvada.org | maps.arvada.org | 543 |
| cw.hendersonvillenc.gov | cw.hendersonvillenc.gov | 524 |
| maps.cityofdubuque.org | maps.cityofdubuque.org | 476 |
| Virginia Tech (ArcGIS Online) | services2.arcgis.com | 459 |
| gis.bransonmo.gov | gis.bransonmo.gov | 437 |
| enterprise.gisdata.mn.gov | enterprise.gisdata.mn.gov | 436 |
| gis.ecology.wa.gov | gis.ecology.wa.gov | 418 |
| maps.pflugervilletx.gov | maps.pflugervilletx.gov | 388 |
| William & Mary (ArcGIS Online) | services1.arcgis.com | 355 |

## Examples

- [Municipal Energy and Water Consumption and Cost](https://data.cityofberkeley.info/resource/62bx-ehri.json?$limit=5) · data.cityofberkeley.info · 2026-12-16
- [Water Service Lines](https://services7.arcgis.com/JnaiTp8d3rhKkJ9G/arcgis/rest/services/Commerce_Utilities_External_Shared_view/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization JnaiTp8d3rhKkJ9G · 2026-12-19
- [Scheduled Water Crossings Activities (SWC)](https://services1.arcgis.com/TJH5KDher0W13Kgo/arcgis/rest/services/Nagagami_2026_AWS_2763_View/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Ontario Ministry of Natural Resources and Forestry (ArcGIS Online) · 2026-12-20
- [Spring\_Lake/SpringLake\_Water\_Infrastructure\_Projected\_WGS\_1984 / Village\_Waterma](https://gisserver.mbce.com/agsadmin/rest/services/Spring_Lake/SpringLake_Water_Infrastructure_Projected_WGS_1984/MapServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisserver.mbce.com · 2026-12-24
- [Hosted/Unspecified\_Well\_Type / WaterWells\_DNR\_Water\_IN\_102100](https://gisdata.in.gov/server/rest/services/Hosted/Unspecified_Well_Type/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisdata.in.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 77,596, geojson 986, xml 456, csv 204.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
