<p align="center"><img src="assets/banner.svg" width="100%" alt="Austria: 2,120 API endpoints for AI agents. agentpopulation.com."></p>

# Austria API endpoints

**2,120 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 50 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Austria_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 2,120.

Selection rule: rows where `country` is `AT` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Austria_API_Endpoints_AgentPopulation_part01.csv.gz` | 2,120 |
| `data/Austria_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Austria_API_Services_AgentPopulation.csv` | 50 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| service.salzburg.gv.at | service.salzburg.gv.at | 234 |
| sdi.noe.gv.at | sdi.noe.gv.at | 219 |
| Stadtmagistrat Innsbruck (ArcGIS Online) | services8.arcgis.com | 157 |
| Amt der Tiroler Landesregierung - Tiris (ArcGIS Online) | services3.arcgis.com | 148 |
| data.stadt-salzburg.at | data.stadt-salzburg.at | 136 |
| Universität Innsbruck (ArcGIS Online) | services.arcgis.com | 134 |
| SynerGIS (Esri Distributor in Austria) (ArcGIS Online) | services1.arcgis.com | 124 |
| Marktgemeinde St. Johann in Tirol (ArcGIS Online) | services6.arcgis.com | 123 |
| SynerGIS (Esri Distributor in Österreich) (ArcGIS Online) | services.arcgis.com | 123 |
| Stadt\_Graz (ArcGIS Online) | services5.arcgis.com | 96 |

## Examples

- [Folder cut 1:1000 (M34) Lower Austria](https://sdi.noe.gv.at/at.gv.noe.geoserver/OGD/wfs?request=GetFeature&version=1.1.0&typeName=OGD:BS_M34_1K&srsName=EPSG:4326&outputFormat=application/json) · sdi.noe.gv.at · 2026-12-16
- [ogdsbg:hoehenmodell-vektor](http://data.stadt-salzburg.at/geodaten/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=ogdsbg%3Ahoehenmodell-vektor&count=5) · data.stadt-salzburg.at · 2026-12-16
- [Wegedatenbank F BoundingBox Sektion](https://services-eu1.arcgis.com/rCZoRdhnpuir5w5n/arcgis/rest/services/Wegedatenbank_F_BoundingBox_Sektion/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Österreichischer Alpenverein (ArcGIS Online) · 2026-12-17
- [Öffentliche Sporteinrichtungen](https://services6.arcgis.com/MROLohjpSnN2YJvU/arcgis/rest/services/Anrufsammeltaxi/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Marktgemeinde St. Johann in Tirol (ArcGIS Online) · 2026-12-19
- [Defibrillatoren](https://services3.arcgis.com/u41nx4am1GAXetCw/arcgis/rest/services/Defibrillatoren/FeatureServer/32/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · voestalpine AG (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,343, xml 588, geojson 152, csv 37.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
