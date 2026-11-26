# PLAN.md: Hvis havet stiger

Status: plan only. No application code, no deploy, nothing published.
Verification date for every source below: **2026-11-26** (WebFetch/WebSearch, no accounts created, no large downloads).
Recipe: Andrej Karpathy's "USA Civ" approach (Claude Code, Opus 5.5, medium effort, the agent fetches and processes the open datasets itself, ends in one interactive map with many view modes plus an Explorer). Note: karpathy.ai/usaciv renders client-side and showed only a loading screen to our fetcher; the recipe summary (Opus 5.5, medium effort, ~7 h, 31 federal sources, 19 lenses, county Explorer) comes from secondary write-ups and is **UNVERIFIED against the primary page**.

> **Timing alert (verified).** Dataforsyningen is in a service window from 26.11.2026 16:00 to 30.11.2026 08:00 and moves to a new platform where *every* service needs a free login. The 0.4 m DHM services move to Datafordeleren. DAWA already returns HTTP 410. On 1.12.2026 DMI and Klimadatastyrelsen merge into "DMI, Kort og Grunddata", so attribution wording may change. **Do not start the data build before 30.11.2026**, and re-check endpoints on build day.

---

## 1. Pitch and audience

**Pitch.** *Hvis havet stiger* is a street-by-street map of what Denmark loses to the sea. Drag a slider from today's water level to +0.5 m, +1 m, +2 m, or switch to a 100-year storm surge, and watch the water move in over Danish terrain from the national elevation model. Every flooded building in the national building register lights up, and every kommune gets a running count: buildings, homes, estimated residents, floor area, roads, railways, nature. It is open, reproducible from one `make` command, and honest about what a simple "bathtub" model can and cannot tell you: every number ships with its uncertainty and its source. Prior art exists and is credited (Klimadatastyrelsen's *Havvand på Land*, Plan- og Landdistriktsstyrelsen's *potentielle farekort for hav*, the 2026 DTU/KL/Klimaalliancen report); the contribution here is the **building-level exposure accounting per kommune, the editorial explainability, and a fully open pipeline** anyone can audit.

**Audience.**
- Primary (portfolio): hiring managers and leads at data/graphics desks (DR, Politiken, Ingeniøren, Berlingske, Zetland, Information) and climate-adaptation / GIS teams at consultancies (COWI, Rambøll, NIRAS, Sweco, WSP).
- Secondary (public): Danish readers asking "is my street at risk?", local journalists, kommune climate planners, students.
- Tertiary: the open-data / MapLibre community (as a reference implementation).

---

## 2. Datasets

Legend: **Verified** = URL/terms loaded on 2026-11-26. **Partly** = source exists and licence or endpoint confirmed, but some detail not. **UNVERIFIED** = says what to check.

All keys go in an **untracked `.env`** (see §3.1). Nothing secret is committed.

### 2.1 Core

| # | Dataset | Publisher | URL / endpoint | Format | Licence | Size / coverage | Access | Used for | Verified |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Danmarks Højdemodel, **Terræn** (DTM) 0.4 m | Klimadatastyrelsen (KDS); from 1.12.2026 "DMI, Kort og Grunddata" | New: Datafordeleren "DHM Fildownload (Raster)", datasets `Terraen`, `Terraen2023`, `Terraen2015`, 10x10 km GeoTIFF tiles (DDKN grid). Docs: https://confluence.kds.dk/x/CVUPCQ . Old WCS `https://api.dataforsyningen.dk/dhm_wcs_DAF` (coverage `dhm_terraen`) is on KDS's closing list, replaced by Datafordeleren | GeoTIFF float32, EPSG:25832 + DVR90 (EPSG:7416) | CC BY 4.0, credit "Klimadatastyrelsen" ( https://datafordeler.dk/vejledning/brugervilkaar/kds-geografiske-data/ ) | ~250 GB nationally (2015 spec); stated vertical accuracy 0.05 m, horizontal 0.15 m (2016 spec); water surfaces flattened | Free Datafordeler user + IT-system + API key | Base terrain for flood threshold raster | Partly: products, licence, spec verified. **Exact raster download REST URL UNVERIFIED** (check Confluence page above on build day). 2023 accuracy figures UNVERIFIED |
| 2 | DHM **Overflade** (DSM) 0.4 m | KDS | Same download, dataset `Overflade` / `Overflade2023` | GeoTIFF | CC BY 4.0 | similar size | same | Optional: hillshade texture only. Not used for flooding (buildings would block water) | Partly |
| 3 | **Havvand på Land** (sea water on land) | KDS | FTPS `ftps://ftp.dataforsyningen.dk/dhm_danmarks_hoejdemodel/DHM_Havvand_paa_land`; WMTS `https://api.dataforsyningen.dk/wmts/dhm_havvandpaaland`; spec https://dataforsyningen.dk/asset/PDF/produkt_dokumentation/dk_dhm_havvandpaaland_v1_apr_2017.pdf ; metadata geodata-info `c3cc6c75-cb5e-c37e-7cbe-10c690309795` | GeoTIFF, 40 cm | CC BY 4.0 | National | Dataforsyningen login (unauth WMTS returned 400). KDS says file download moves to Datafordeleren in Q1 2027; FTP until then | **Validation layer and possible shortcut** (official connected-sea flooding by water level in DVR90) | Partly: product + licence verified. **Raster semantics (threshold level per cell vs. fixed scenario bands) UNVERIFIED: read the spec PDF first** |
| 4 | **Potentielle farekort for hav** (2026) | Plan- og Landdistriktsstyrelsen | Anonymous FTP `ftp.sdfe.dk/planlov_hoeringsversion/2026` (`hav_dybde`, `hav_farekort`); viewer kort.plandata.dk; https://www.plandata.dk/vejledning-til-kommuneplaner/klimatilpasning ; metadata `23bc62f3-9d38-4bf9-b83c-d20c134186fb` | Raster, 5 m | CC BY 4.0 | National; 100-yr storm surge + sea level to 2150 (SSP3-7.0, 83rd pct), max depth | None (anonymous FTP) | **"Officielt farekort" comparison layer** and sanity check of our storm scenario | Verified |
| 5 | **BBR** (Bygnings- og Boligregistret): `BBR_Bygning`, `BBR_Enhed` | KDS (moved from Vurderingsstyrelsen 1.11.2026) | Datafordeler GraphQL, endpoint form `https://graphql.datafordeler.dk/BBR/v1` ; bulk via Fildownload. Terms: datafordeler.dk brugervilkår (BBR) | JSON (GraphQL), bulk files | CC BY 4.0 ("frie grunddata"), credit BBR | ~all Danish buildings and units | Free Datafordeler account (email or MitID Erhverv) + API key (active ~15 min after creation). REST, Filudtræk and events end **15.1.2027** | Building use, year, floor area, number of dwelling units, point coordinate | Partly: access model + licence verified; **GraphQL endpoint URL seen only in a search snippet, UNVERIFIED**; field names (e.g. use code, area, coordinate) to confirm via schema introspection |
| 6 | **GeoDanmark Bygning** (footprints) | GeoDanmark / KDS | Datafordeler file download pattern `https://api.datafordeler.dk/FileDownloads/GetFile?Register=GEODKV&LatestTotalForEntity=Bygning&Type=Current&Format=gpkg&apikey=$DATAFORDELER_API_KEY` | GPKG | CC BY 4.0; credit "@geodanmark", terms https://www.geodanmark.dk/home/vejledninger/vilkaar-for-data-anvendelse/ | National polygons | Datafordeler key | Building polygons for the map; link to BBR | Partly: licence verified; **URL pattern from search snippet, and one Datafordeler deck lists GeoDK Vektor as "beskyttet": test with a free key**. Fallback: OSM `building=*` (ODbL) |
| 7 | **DAWA** (Danmarks Adressers Web API) | (KDS) | `api.dataforsyningen.dk`, `dawa.aws.dk` | n/a | n/a | **Shut down: HTTP 410** (first seen 1.10.2026) | n/a | **Do not use** | Verified (410) |
| 8 | **DAR** (Danmarks Adresseregister), DAWA replacement | KDS | Datafordeler GraphQL (DAR); KDS page https://www.klimadatastyrelsen.dk/.../danmarks-adresseregister ; closest UI replacement "Adressevælgeren" | JSON | CC BY 4.0 (free, per KDS DAR page) | All addresses | Datafordeler key | Address search box (prebuilt static index: address to coordinate, per kommune shard) | Partly: free + Datafordeler confirmed; exact query/entity names UNVERIFIED |
| 9 | **DAGI Kommuneinddeling** | KDS | Datafordeler entity `DAGI_Kommuneinddeling` via GraphQL, WFS or file download (DAGI v4). Old Dataforsyningen DAGI downloads close with no replacement there | GPKG / GeoJSON / GML / CSV | CC BY 4.0, credit KDS | 98 kommuner; **no generalised 1:250k/500k variants**, simplify ourselves | Datafordeler key | Kommune boundaries, aggregation units | Partly: entity + licence verified; exact download URL UNVERIFIED. Fallback: OSM `admin_level=7` (ODbL) |
| 10 | **Statistikbanken API** | Danmarks Statistik | `https://api.statbank.dk/v1/tableinfo/{ID}` , `/v1/data` ; docs https://www.dst.dk/en/Statistik/hjaelp-til-statistikbanken/api | JSON / CSV | CC BY 4.0, credit "Kilde: Danmarks Statistik" + table link ( https://www.dst.dk/da/presse/kildeangivelse ) | National | **No key** for subjects/tables/tableinfo/data | Population, dwellings, property tax values per kommune | Verified |
| 10a | FOLK1A | DST | tableinfo FOLK1A | | | kommuner, latest 2026Q4 | | Residents per kommune (denominator) | Verified |
| 10b | BOL101 | DST | tableinfo BOL101 | | | kommuner, latest 2026 (2021-22 closed due to BBR errors) | | Dwellings per kommune (denominator, BBR cross-check) | Verified |
| 10c | ESKAT | DST | tableinfo ESKAT | | | 98 kommuner, latest 2025; land value, buildings value, property assessment (DKK m) | | Kommune total property value used to **estimate** exposed value | Verified |
| 10d | EJDSK3 / EJDFOE1 | DST | tableinfo | | | EJDSK3: land tax by kommune and property type (2025); EJDFOE1: market value by **owner's** kommune (not property location) | | Explorer context only; EJDFOE1 not used for exposure | Verified |
| 10e | Household size per kommune | DST | candidate tables to find via `/v1/tables` | | | | | Residents per dwelling for population estimate | **UNVERIFIED: no table id confirmed.** Fallback: FOLK1A / occupied dwellings from BOL101 |
| 11 | Property values per property (VUR, Ejendomsvurdering) | Vurderingsstyrelsen via Datafordeler | datafordeler.dk VUR pages | | CC BY 4.0 only for "frie grunddata"; unclear which VUR parts are free | | Old request route (email) phased out 30.6.2026 | Would allow true value per building | **UNVERIFIED, likely restricted. Ask Vurderingsstyrelsen what is open on GraphQL.** No free per-kommune sale-price table at DST (EJ56/EJEN77/EJEN88 are regional; kommune tables EJS10-40 are paid) |

### 2.2 Climate, sea level, coast

| # | Dataset | Publisher | URL / endpoint | Format | Licence | Coverage | Access | Used for | Verified |
|---|---|---|---|---|---|---|---|---|---|
| 12 | **DMI Klimaatlas** v2025a (+ v2026a extended sea level) | DMI | https://www.dmi.dk/klima-atlas/data-og-rapporter-klimaatlas ; `https://download.dmi.dk/Research_Projects/klimaatlas/v2025a/excel_spreadsheets/DMI_Klimaatlas_v2025a_Kommuner_Alle.xlsx` ; `.../DMI_Klimaatlas_v2025a_Kyststraekninger_Alle.xlsx` ; `.../v2026a/extended_datasets/DMI_Klimaatlas_v2026a_Udvidet_havniveau.xlsx` ; NetCDF `.../latest/netcdf_indicators/` ; GIS hub https://klimaatlas-dmidata.opendata.arcgis.com/ | XLSX, NetCDF | CC BY 4.0 (Zenodo DOI 10.5281/zenodo.17491764; DMI terms https://www.dmi.dk/friedata/dokumentation/terms-of-use ). Site itself says "gratis og kan frit benyttes" | Per kommune and per coastal stretch; SSP1-1.9 to SSP5-8.5; storm surge return levels 20/50/100 yr; land uplift included | None | Scenario presets ("2100, SSP2-4.5, din kyst"), storm surge levels per coastal stretch | Verified (files, scenarios, licence). **Coastal-stretch geometry layer on the GIS hub UNVERIFIED** (search returned 0 items). Datum of storm levels (DVR90 vs. relative) UNVERIFIED: read the sheet headers |
| 13 | **Højvandsstatistikker 2024** | Kystdirektoratet (now under Miljøstyrelsen; kyst.dk 301 to mst.dk) | Page https://mst.dk/erhverv/kyster-og-klimatilpasning/klimatilpasning/vaerktoejer/hoejvandsstatistikker ; PDF https://mst.dk/media/ikykmzej/hoejvandsstatistikker-2024-05-11-2024.pdf | PDF | **UNVERIFIED** | 69 stations, data to 31.12.2023; 200-yr level removed | None | Station return levels; fallback for storm scenario if Klimaatlas stretches lack geometry | Partly: document verified; licence, tabular download and datum UNVERIFIED (extract table from PDF, check datum statement) |
| 14 | **Kystbeskyttelsesanlæg** (coastal protection structures) | Kystdirektoratet / MST | WFS `https://gisportal.mst.dk/server/services/ekstern/KDI_Kystbeskyttelsesanlaeg/MapServer/WFSServer?SERVICE=WFS&REQUEST=GetCapabilities` ; metadata `2492ff69-1d6a-4234-9017-a7ca0bd597be` | WFS (GeoJSON, GPKG, SHP, CSV), EPSG:25832 | CC BY 4.0 | National | None | Dike/wall layer; **burn dike crests into the coarse DTM** so connectivity respects them | Verified |
| 15 | **Oversvømmelsesdirektivet** risk areas + hazard (3rd cycle 2022-2027) | Kystdirektoratet / MST | https://oversvommelse.kyst.dk/webgis-og-data/hent-og-vis-data ; WMS `https://gisportal.mst.dk/server/services/ekstern/OD_risikoomraader_2024/MapServer/WMSServer` ; `OD_fare_2024`; SFTP on sftp.statens-it.dk | WMS, files | **UNVERIFIED** (page gives none; old 2016-21 record said "No conditions apply") | 26 risk areas | None for WMS | Context layer "Udpegede risikoområder" | Partly |
| 16 | **Kystatlas** | Kystdirektoratet / MST | https://gisportal.mst.dk/portal/apps/experiencebuilder/experience/?id=e75275cfdd774eabb50d18613704f9c7 | ArcGIS app | UNVERIFIED | | | Link-out only | Partly (link loads; layers UNVERIFIED) |
| 17 | **DMI Open Data API, oceanObs** (water level) | DMI | `https://opendataapi.dmi.dk/v2/oceanObs/collections/observation/items?parameterId=sealev_dvr` (old `dmigw.govcloud.dk` still documented as keyed, did not resolve) | GeoJSON | CC BY 4.0 | Tide gauges, levels in DVR90 | **No key** on `opendataapi.dmi.dk` (since 2.12.2025) | Compute "dagens middelvandstand" offset above DVR90 per station (multi-year mean) | Verified (loaded with no key) |
| 18 | **DKup24** land uplift model | DTU Space | DOI 10.11583/DTU.27277848.v1 (DTU Data / figshare; API https://api.figshare.com/v2/articles/27277848 ) | TIF / GTX / GRD / XYZ | CC BY 4.0 (dataset) | National | None | "Landet hæver/sænker sig" info layer; explains why Klimaatlas numbers differ north vs. south | Verified |
| 19 | DVR90 definition | SDFI / KDS, GeoNotes 10 v2 | https://sdfe.dk/Media/638477285996407950/010-DVR90.pdf | PDF | CC BY 4.0 | DVR90 = mean sea level around DK in 1990; 1990 MSL at defining gauges -7.9 cm (Hirtshals) to +5.2 cm (Gedser) | None | Method note | Verified. **"MSL today vs DVR90" offset: no official sentence found, UNVERIFIED**, we compute it from #17 |

### 2.3 Infrastructure and nature

| # | Dataset | Publisher | URL | Format | Licence | Size | Access | Used for | Verified |
|---|---|---|---|---|---|---|---|---|---|
| 20 | **OpenStreetMap Denmark** | Geofabrik / OSM contributors | https://download.geofabrik.de/europe/denmark/denmark-latest.osm.pbf | PBF | ODbL 1.0, "© OpenStreetMap contributors" | 475 MB | None | Roads (`highway`), rail (`railway`), power lines/substations (`power`), ports (`harbour`, `industrial=port`), airports (`aeroway=aerodrome`), hospitals, schools, care homes, water treatment (`man_made=wastewater_plant`); building fallback | Verified |
| 21 | Energinet grid geometry ("El kabler og Luftledninger") | Energinet | INSPIRE record (geoportal did not resolve) | | Copyright, permission needed (search snippet) | | | **Not used**; use OSM `power=*` | UNVERIFIED (treat as closed) |
| 22 | Energi Data Service | Energinet | https://www.energidataservice.dk/terms-and-conditions | API | CC BY 4.0 | time series, not geometry | None | Not needed for v1 | Verified (licence) |
| 23 | GeoDanmark Vejmidte / Jernbane | GeoDanmark / KDS | Datafordeler GEODKV | GPKG | CC BY 4.0 (GeoDanmark terms) | National | Datafordeler key | Optional authoritative road/rail lengths vs OSM | UNVERIFIED (availability/protection status) |
| 24 | Banedanmark, Vejdirektoratet (cvf.dk) | | bane.dk GIS viewer only; cvf.dk ECONNRESET | | | | | **Not used**; OSM/GeoDanmark instead | UNVERIFIED |
| 25 | **Natura 2000** (np3_2022) | Miljøstyrelsen, MiljøGIS | WFS `https://wfs2-miljoegis.mim.dk/np3_2022/ows?service=wfs&version=1.1.0&request=GetCapabilities` (layers `np3_2022_natura_2000_omraader`, `np3_2022_habitatomr`, `np3_2022_fugle_beskyt`); metadata `f037960d-5425-4ff7-af7a-aef362973a76` | WFS / GeoJSON | "Ingen betingelser" (no conditions) | National, static | None | Flooded nature hectares per kommune; "natur der skifter fra land til hav" | Verified |
| 26 | Danmarks Miljøportal Arealinfo (§3 nature etc.) | Danmarks Miljøportal | kort.arealinfo.dk; WMS/WFS by contact form | | UNVERIFIED | | form | Not in v1 | UNVERIFIED |

### 2.4 Prior art (credit and compare, not ingest unless noted)

- **Havvand på Land** (KDS), #3 above: the official bathtub layer.
- **Potentielle farekort for hav** (PLST 2026), #4: the official planning hazard map.
- **DTU / KL / Klimaalliancen report, March 2026**, flood maps for 51 coastal areas, 5 to 500-yr, SSP1-2.6/2-4.5/3-7.0: https://www.kl.dk/media/rwujzhbi/rapport_skader-ved-stormflod-i-dk_klimaalliancen_mar2026.pdf (read before writing the method page; cite).
- **SCALGO Live**: no free public tier (education SSO only). Not used.
- **Climate Central Coastal Risk Finder**: CoastalDEM is licensed; not used; mention as global contrast.

Target of ~30 sources: the core above plus derived OSM layers (roads, rail, power, ports, airports, hospitals, schools, care homes, wastewater, fuel/industry) and DST tables lands at roughly 28-32 ingested inputs, in line with the recipe.

---

## 3. Processing pipeline

### 3.1 Secrets and access

- `.env` (untracked, in `.gitignore` from the first commit) with **names only** documented in a committed `.env.example`:
  - `DATAFORDELER_API_KEY=` (free: create user at datafordeler.dk with email or MitID Erhverv, create an "IT-system", generate API key; active after ~15 min)
  - `DATAFORSYNINGEN_TOKEN=` (free: account with email/password at dataforsyningen.dk on the new platform from 30.11.2026; personal keys last max 14 days, organisation keys up to 2 years)
- Scripts read keys from env only; keys are never echoed, logged, written to cache filenames or put in URLs that get logged. `make` targets fail fast with a clear message if a key is missing.
- DST, DMI oceanObs, Geofabrik, MiljøGIS, MST WFS and the PLST FTP need no key.

### 3.2 Tools

| Tool | Role | Licence | Verified |
|---|---|---|---|
| GDAL 3.13.x (current 3.13.3, 2026-08-18) | `gdalwarp` resample, `gdalbuildvrt`, `gdal_translate` to COG, `ogr2ogr` | MIT/X | Verified |
| rasterio + numpy + scipy.ndimage | windowed raster ops, zonal stats | BSD | (standard, not re-verified) |
| WhiteboxTools `FillDepressions` (or `BreachDepressionsLeastCost`) | flood threshold via depression filling with the sea as outlet | MIT; repo marked legacy, successor "Whitebox Workflows Next Gen" (licence UNVERIFIED) | Partly; **check tool flags on install** |
| Fallback: own priority-flood (Barnes et al. 2014) in numba | same, if Whitebox misbehaves | | n/a |
| osmium-tool | OSM tag filtering | GPL-3 | (not re-verified) |
| DuckDB 2.x + `spatial` extension (`INSTALL spatial; LOAD spatial;`) | joins, aggregation, Parquet | MIT | Partly (ST_Read details UNVERIFIED) |
| tippecanoe (felt/tippecanoe) | vector tiles straight to `.pmtiles` | BSD-2 | Verified |
| go-pmtiles CLI | convert/inspect raster MBTiles to PMTiles, `pmtiles extract` | BSD-3 | Verified (repo); latest version date unclear |
| `rio-rgbify` or own encoder | encode threshold raster to Terrarium/Mapbox RGB PNG tiles | | UNVERIFIED tool choice |

Runtime environment: `uv` Python project with locked deps, plus a `Dockerfile` pinning GDAL, tippecanoe, osmium, pmtiles for full reproducibility.

### 3.3 Core idea: one "flood threshold" raster, not one mask per scenario

Instead of computing a separate mask for +0.5/+1/+2 m, compute once, for every land cell, **the lowest sea level (in m DVR90) at which that cell gets connected to the open sea**. This is depression filling where the sea is the only outlet:

`threshold(cell) = max(terrain(cell), spill_level(cell))`

Then any scenario `h` is simply `threshold <= h`, and depth is `h - terrain`. Benefits: connectivity is built in (an inland hollow below `h` stays dry until the water can spill over the rim), the slider becomes continuous in the browser, and all per-kommune curves (0 to 3 m in 10 cm steps) come from a single pass.

### 3.4 Steps (each a Makefile target, each idempotent, each writes to `data/` with a manifest)

```
make env-check        # keys present, tools versions printed
make fetch            # all downloads -> data/raw/<source>/<date>/ + manifest.json (URL, date, sha256, licence)
make dem              # DTM tiles -> coastal tile selection -> resample -> burn dikes -> VRT
make threshold        # depression fill with sea as outlet -> threshold COG (cm, int16)
make validate         # compare with Havvand på Land + farekort -> report/validation.md
make buildings        # GeoDanmark footprints + BBR attributes -> zonal threshold per building -> Parquet
make infra            # OSM extracts -> segments with threshold -> Parquet
make aggregate        # per kommune x level (0..300 cm step 10) + storm scenarios -> JSON
make tiles            # threshold raster PMTiles, vector PMTiles, kommune GeoJSON
make site             # build static site (no data fetch)
make all
```

**1. Fetch.** All sources in §2 to `data/raw/` with a `manifest.json` per source (URL without key, timestamp, SHA-256, licence string, attribution line). The attribution page in the site is generated from these manifests.

**2. DEM preparation.**
- Coastal tile selection: only 10x10 km DTM tiles where the terrain has any cell below +6 m DVR90 within a coastal buffer matter. Use Havvand på Land (or the 5 m farekort) as a coarse pre-filter to pick tiles. Expected: a large share of Denmark's ~600 land tiles; estimate **100-180 GB** of 0.4 m download (UNVERIFIED estimate; the 250 GB national figure is verified).
- Resample 0.4 m to **1.6 m (pilot kommuner) and 4 m (national)** with `gdalwarp -r average`. Average resampling erodes narrow dikes, so:
- **Burn dikes**: rasterise Kystbeskyttelsesanlæg lines (#14), buffered by one output pixel, and set those cells to the **max** of the 0.4 m terrain under the line (`-r max` on the buffer only). Also burn a max-resampled ridge for any linear feature narrower than 3 output pixels where available (road/rail embankments from OSM, optional).
- Sea mask: cells that are DHM-flattened water surfaces connected to the open sea (DHM flattens water; confirm the flag/value in the spec), or a coastline polygon (GeoDanmark `Kyst` or OSM water polygons) as fallback. Lakes are excluded from the sea mask.
- Store as int16 centimetres DVR90, COG, DEFLATE + predictor 2.

**3. Flood threshold.** WhiteboxTools `FillDepressions` on the DEM with sea cells set to NoData (so NoData edges act as outlets). Process per **hydrological block** (each island separately; Jutland as one block at 4 m: ~30,000 km² / 16 m² ≈ 1.9 G cells, ~3.8 GB int16, feasible on a 32 GB machine; on 16 GB split Jutland at watershed-safe seams or use 5 m). Use 4-connectivity to avoid diagonal leaks through 1-pixel dikes (check Whitebox setting; fallback numba priority-flood with explicit 4-neighbour).
- Output: `threshold_4m.cog.tif` (national), `threshold_1m6_<kommune>.cog.tif` (pilots).
- Also output a **"lavtliggende, men beskyttet" raster**: cells with `terrain <= h` but `threshold > h` for h = 2 m. These are areas below the water level that are dry only because something (dike, dune, embankment) holds. Shown hatched: this is the most important honesty layer.

**4. Validation.** Sample 10,000 random coastal cells: compare our `threshold <= h` against Havvand på Land at matching levels, and our storm scenario against PLST `hav_farekort`. Report agreement (accuracy, IoU per kommune) in `report/validation.md` and on the method page. Acceptance: IoU >= 0.8 nationally at +1 m vs Havvand på Land; kommuner below 0.6 get a visible flag in the UI and a note.

**5. Buildings.**
- GeoDanmark footprints joined to BBR by BBR building UUID if present in GeoDanmark (UNVERIFIED field), else spatial join of the BBR point coordinate into the footprint.
- Per building: `t_min` (lowest threshold under footprint, = "water reaches the building"), `t_med` (median, = "half the footprint wet"), terrain min, use code, floor area, number of dwelling units, construction year, kommune code.
- Only buildings with `t_min <= 400 cm` (plus storm max) go into flood tiles; all buildings go into the aggregation denominators.
- Residents (estimate): `dwellings x kommune residents per occupied dwelling` (FOLK1A / BOL101 or the household-size table, #10e). Never shown per building, only as kommune totals with "anslået".
- Property value (estimate): kommune ESKAT property assessment total allocated to buildings proportional to BBR floor area by broad use class. Shown only as kommune totals, rounded to 2 significant figures, labelled "groft skøn". If VUR turns out to be open (#11), replace with real values.

**6. Infrastructure.** osmium filter to roads, rail, power, ports, airports, hospitals, schools, care homes, wastewater. Lines are split at 25 m and get the threshold sampled at the midpoint; points get the cell value. Output km of road by class and km of rail flooded per level, plus lists of named facilities.

**7. Aggregation.** DuckDB: for each kommune and each level 0 to 300 cm in 10 cm steps, plus storm scenarios (100-yr today; 100-yr in 2050 and 2100 under SSP2-4.5 and SSP5-8.5): flooded land km², buildings, dwellings, floor area, estimated residents, estimated value, road km by class, rail km, Natura 2000 ha, named critical facilities. Also shares of kommune totals. Output `kommuner.json` (~98 x 31 x ~15 numbers, well under 1 MB) and `kommuner.geojson` (simplified boundaries, ~300 KB).

**Storm scenario construction.** Storm level per coastal stretch from Klimaatlas (#12) (or Højvandsstatistikker station levels, #13, assigned by nearest station along the coast). Water level varies along the coast, so the storm layer is a separate run: a spatially varying sea level raster (each sea cell gets its stretch's level), then the same depression fill. Static: a storm surge lasts hours, so this is an upper bound (see §4).

**8. Tiles.**
- Threshold raster: encode cm DVR90 as Terrarium RGB PNG/WebP tiles, z6 to z14 (4 m) and z15-16 for pilot kommuner (1.6 m), pack to PMTiles. Estimated **1.5-4 GB** national (UNVERIFIED estimate; only coastal tiles rendered, others transparent).
- Buildings: tippecanoe to `buildings.pmtiles` with `t_min`, `t_med`, use class, dwellings (no personal data). ~0.3-0.8 GB (estimate).
- Infrastructure + Natura + dikes + risk areas: `context.pmtiles`, < 200 MB.
- Basemap: Protomaps basemap extract for Denmark (`pmtiles extract`), ODbL attribution. Size ~0.5-1 GB at z15 (estimate).

### 3.5 Sizes, storage, runtime (estimates, to be measured in hour 1)

| Stage | Data | Runtime (8-core laptop, 32 GB RAM, 1 TB SSD, 500 Mbit/s) |
|---|---|---|
| DTM download (coastal tiles) | 100-180 GB | 1-3 h at full speed; **start it first, run in background** |
| Resample + dike burn | 4 m national ~2-3 GB COG | 1-2 h |
| Depression fill | per block | 20-60 min |
| BBR + GeoDanmark | 2-6 GB raw | 30-60 min (API pagination is the bottleneck) |
| OSM | 475 MB | 10 min |
| Aggregation | | < 5 min |
| Tiles | 3-6 GB total | 30-60 min |

Disk: keep `data/raw` on an external SSD if needed; ~300 GB peak. `data/` is gitignored. Only `kommuner.json`, the manifests and the validation report are small enough to commit.

---

## 4. The model and its honest limitations

**What it is.** A connected "bathtub" screening model: a cell floods at sea level `h` if its terrain is at or below `h` **and** water can reach it from the open sea over terrain that is also at or below `h`. Static water, no time, no flow, no waves.

**Limitations (all shown on the method page "Sådan har vi regnet", and condensed in the UI):**

1. **Hydrological connectivity is approximate.** Narrow barriers (dikes, quays, sluice gates, road embankments) can vanish at 4 m resolution. We burn mapped dikes back in, but unmapped walls and culverts can still be wrong in both directions: water can leak through a pipe the model does not know, or be held back by a wall it does not see.
2. **Dikes, sluices and pumps are assumed to work.** Areas behind a dike stay dry until overtopping. Dike failure, breaches and pumping capacity are not modelled. Reclaimed land below sea level (e.g. Lammefjord, Vadehavet marsh) shows as "lavtliggende, men beskyttet", not as safe.
3. **DHM resolution and accuracy.** 0.4 m source, stated vertical accuracy 0.05 m (2015 spec). Resampling to 4 m nationally averages terrain; errors are larger on steep or vegetated ground. Water surfaces are flattened in DHM. Near-threshold buildings (within ±10 cm) are flagged "usikker".
4. **Groundwater is ignored.** Rising sea raises coastal groundwater; basements and low areas can get wet well before the sea reaches them. Not modelled, mentioned explicitly.
5. **Storm surge is static and an upper bound.** Real surges last hours; water may not fill a large low area before the tide turns. Waves, wind setup inside fjords, and simultaneous rain or high river flow (compound flooding) are not modelled. Return levels carry statistical uncertainty (from Højvandsstatistikker/Klimaatlas); we show the central value and say so.
6. **Vertical datum.** Terrain is in DVR90, defined as 1990 mean sea level (±8 cm between gauges). Today's mean sea level is higher than in 1990. The slider is labelled "meter over dagens middelvandstand", and we add a per-station offset computed from DMI tide-gauge data (#17); the computed offset is shown on the method page. Because no official offset figure was found, this is our own calculation and labelled as such.
7. **Land uplift and subsidence.** Northern Jutland rises, southern Denmark subsides slightly (DKup24, #18). The slider shows a uniform rise above *today's* level; uplift matters only in the scenario presets, which use Klimaatlas numbers that already include it.
8. **People and money are estimates.** No per-building population (CPR is not open) and no open per-property value. Residents and value are modelled from kommune totals and labelled "anslået" and "groft skøn".
9. **Erosion and coastline change** over decades are not modelled.

**How the UI communicates uncertainty.**
- A persistent one-line badge on the map: "Screeningsmodel, ikke en prognose. [Sådan har vi regnet]".
- Buildings within ±10 cm of the current level render with a dashed outline and the tooltip says "usikker: inden for modellens fejlmargen".
- The protected-low-land hatch layer is on by default above +1 m.
- Counts show ranges where the input is an estimate ("ca. 4.100-4.600 indbyggere"), using ±10 cm threshold bands for the range and the estimation method for residents/value.
- Kommuner with poor agreement against Havvand på Land get a small flag and a note.
- Every number links to its source and download date (generated from manifests).
- Tone: factual, never alarmist. No red full-screen effects, no countdown framing.

---

## 5. View modes and Explorer

All modes share one map, one slider, one kommune selector, and URL state (`?niveau=1.0&tilstand=bygninger&kommune=0101&z=13&ll=...`) so every view is linkable.

| # | View mode (UI label) | Data | Interaction |
|---|---|---|---|
| 1 | **Vandet** (default) | threshold raster | Slider 0 to 3 m (snaps at 0.5/1/2 m), water depth in a 5-step blue ramp; scroll story on first visit ("Hvis havet stiger 1 meter...") |
| 2 | **Stormflod** | storm runs | Toggle "I dag / 2050 / 2100" and "SSP2-4.5 / SSP5-8.5"; legend explains "100-års hændelse" in one sentence |
| 3 | **Bygninger** | buildings.pmtiles | Flooded buildings filled by use (bolig, erhverv, offentlig, landbrug, andet); click: use, year, m², dwellings, water depth at building, "usikker" flag. No owner data, no address-level value |
| 4 | **Mennesker og boliger** | kommuner.json | Choropleth per kommune: share of dwellings flooded at current level; hover card with absolute numbers |
| 5 | **Værdier** | kommuner.json | Choropleth of estimated value at risk, with "groft skøn" label and method link |
| 6 | **Infrastruktur** | context.pmtiles | Roads by class, rail, power lines/substations, ports, airports, hospitals, care homes, wastewater; list panel "Kritiske funktioner under vand" |
| 7 | **Natur** | Natura 2000 | Hectares of Natura 2000 that become sea; habitat names in tooltip |
| 8 | **Beskyttet lavland** | protected raster + dikes | Hatched low land behind dikes; dike lines with type; "hvis diget svigter" explainer text (no breach model) |
| 9 | **Officielt farekort** | PLST farekort + Havvand på Land | Swipe comparison our model vs official layers, so users and editors can see agreement |
| 10 | **Landet bevæger sig** | DKup24 | mm/year uplift/subsidence, explains regional differences |
| 11 | **Min adresse** | DAR static index | Search an address, fly to it, card: "Vandet når din bygning ved ca. X m (± usikkerhed)", with model caveat |

**Explorer ("Udforsk kommunerne").**
- Pick any indicator (flooded km², buildings, dwellings, residents, value, road km, rail km, Natura ha, critical facilities; absolute or share of kommune) and a level (or storm scenario).
- **Table**: 98 kommuner, sortable, sparkline per row showing the 0 to 3 m curve, search box, CSV download of exactly what is shown.
- **Chart**: ranked bar chart for the selected level; second tab "kurve" plots indicator vs. sea level for up to 5 selected kommuner (where does each kommune have its "cliff"?).
- **Map link**: clicking a row flies the map to the kommune with the current indicator as the active mode; the map choropleth and table share selection state.
- Per-kommune page section (`#kommune/0101`): headline sentence auto-written from data ("Ved 1 meter står 1.240 bygninger i Esbjerg Kommune helt eller delvist under vand"), key numbers, curves, top-10 critical facilities, method caveats specific to that kommune (validation score).

---

## 6. Stack

- **Static site, no backend.** Vite + TypeScript + Svelte 5 for UI state (small runtime, good for a table/chart-heavy Explorer). Precomputed JSON for all numbers; nothing computed server-side. Justification: zero ops, cheap, fast, archivable, and the honest "everything is precomputed and downloadable" story fits journalism.
- **MapLibre GL JS v6** (verified current major, v6.19.0): open-source, vector + raster, PMTiles protocol support via the `pmtiles` JS library.
- **The slider runs on the GPU.** The threshold raster is loaded as a raster-DEM source; water is drawn by comparing each pixel's threshold with the slider value. Option A: MapLibre `color-relief` style layer driven by the slider via `setPaintProperty` (**UNVERIFIED that the v6 color-relief layer accepts the needed expression; check in hour 1**). Option B: a small custom WebGL layer (or **deck.gl v9** `TileLayer` + `BitmapLayer` with a custom shader module) that decodes Terrarium RGB and thresholds. Building tiles use a MapLibre filter `["<=", ["get","t_min"], level]`, so no tile reload while dragging.
- **PMTiles** for every tileset: single files, HTTP range requests, no tile server.
- **Charts**: Observable Plot (or hand-written SVG for the sparklines) for small bundle and editorial look.
- **Hosting**: **Cloudflare Pages for the site + Cloudflare R2 for the PMTiles.** Verified constraints: Cloudflare Pages has a **25 MiB per-file limit** (so PMTiles cannot live on Pages), 20,000 files on Free. R2 free tier: 10 GB-month storage, 10M Class B reads/month, no egress fees; each tile range request is a Class B GET. CORS must allow GET/HEAD with `range` and `if-match`. Protomaps documents R2 as the recommended PMTiles store. Whether a public R2 bucket serves range requests without a Worker is UNVERIFIED (the Protomaps guide uses a Worker, ~$5/month, optional). Alternative: GitHub Pages (1 GB site limit, ~100 GB/month soft bandwidth, no commercial use) can host only the site and small JSON, not the multi-GB tiles. **Any account creation or paid plan needs Dima's explicit yes.**
- **Fonts and assets self-hosted** (no Google Fonts CDN calls, GDPR-friendly). No analytics by default; if wanted later, a cookieless one, decided by the author.

---

## 7. Visual direction

**Concept: "Havet som tekst".** It should feel like a front page of a serious Nordic newspaper printed on a map, not like a GIS tool. Quiet land, one sharp colour for water, numbers set like headlines.

- **Map style.** Custom Protomaps-based style: land in warm paper (`#F2EFE8`), roads hairline warm grey (`#D9D4CA`), labels in dark ink at small sizes, no POI clutter, no green parks (nature appears only in Natur mode). Existing sea in a deep, flat ink blue (`#1E3442`), so new water reads as different from old water. Subtle DSM hillshade at 8% opacity for texture on coastlines.
- **Flood palette.** New water: sequential, perceptually even blue ramp by depth, light to deep: `#CFE6EE`, `#9BCBDC`, `#5FA8C4`, `#2E7FA5`, `#145A80`. Flooded buildings: a single editorial signal colour, **vermilion `#D2462D`** (high contrast against blue and paper, also distinct for deuteranopia when paired with fill vs outline). "Usikker" buildings: vermilion dashed outline, no fill. Protected low land: ink diagonal hatch at 35% over paper. Check all pairs to WCAG AA 3:1 for graphics and run a CVD simulation.
- **Dark mode** ("Nat"): land `#14191C`, existing sea `#0A1116`, flood ramp lifted one step, buildings `#FF6B4A`. Follows `prefers-color-scheme`, toggle available.
- **Typography (all OFL, self-hosted).** Headlines and the big numbers: **Source Serif 4** (display optical size, tight tracking), giving newspaper authority. UI and labels: **IBM Plex Sans** (excellent Danish glyphs æ ø å, compact). Numbers in tables and the slider readout: **IBM Plex Mono** or Plex Sans with tabular figures. Map labels: Plex Sans Condensed. Type scale 14/16/20/28/44/72 px; the slider readout is 72 px serif ("+1,0 m").
- **Layout.** Desktop: map full-bleed, a 360 px left editorial column (headline, slider, three key numbers, mode switcher as text tabs, not icons). Explorer opens as a full-page sheet over the map with a hairline grid. Mobile: map top 60% of the viewport, bottom sheet with the slider always reachable by thumb, three snap points; Explorer becomes a stacked card list with the table as horizontally scrollable with a sticky kommune column.
- **Motion.** Water rises smoothly while dragging (GPU threshold, no frame drops); on preset click, the level animates over 1.2 s with an ease-out, numbers count up in sync (tabular figures so nothing jitters). Map fly-to max 1.5 s. Everything respects `prefers-reduced-motion` (jumps instead of animations). No parallax, no particle water, no waves.
- **Tone and copy, Danish first.** Short, concrete, sober. Examples:
  - Headline: "Hvis havet stiger 1 meter"
  - Dek: "Se hvilke gader og bygninger der står under vand, kommune for kommune."
  - Key numbers: "1.240 bygninger · ca. 2.300 indbyggere · 14 km vej"
  - Slider label: "Havniveau over dagens middelvandstand"
  - Presets: "+0,5 m", "+1 m", "+2 m", "Stormflod (100-års hændelse)"
  - Caveat badge: "Screeningsmodel, ikke en prognose."
  - Method link: "Sådan har vi regnet"
  - Empty state: "Ved dette niveau står ingen bygninger i kommunen under vand ifølge modellen."
  - Danish number format everywhere (`1.240`, `+1,0 m`). English toggle (`/en`) as a later extra.
- **Accessibility.** Full keyboard operation (slider with arrow keys in 10 cm steps, Page Up/Down 50 cm), ARIA live region announcing "Ved +1,0 m: 1.240 bygninger under vand i Esbjerg Kommune", the Explorer table is the accessible equivalent of the map, focus outlines visible, text contrast AA 4.5:1, touch targets >= 44 px, no information by colour alone (hatch + outline + labels).
- **Social card.** Static OG image per preset and per kommune rendered at build time (map thumbnail + big number), so shared links look like newsroom graphics.

---

## 8. Milestones by the hour

Target build: **12 hours of agent work**, plus **2-4 hours of unattended download** running in parallel from hour 1. Estimated total: **14-16 hours wall clock**, realistically split over two days (one evening for keys + download, one long day for build).

| Hour | Deliverable | Acceptance check |
|---|---|---|
| 0 (before, author) | Free Datafordeler user + API key, Dataforsyningen account on the new platform (after 30.11.2026 08:00), keys in `.env` | `make env-check` passes; `.env` listed in `git check-ignore` |
| 0-1 | Repo skeleton, Dockerfile/uv lock, Makefile, `.env.example`, manifest writer; confirm DHM raster download URL, BBR GraphQL schema, Havvand på Land semantics, MapLibre color-relief capability | `make fetch` dry run lists every source with resolved URL; decision note on Option A/B for the slider |
| 1-2 | Start DTM coastal-tile download (background). Fetch all small sources: DST, Klimaatlas XLSX, DMI oceanObs, MST WFS, Natura WFS, PLST farekort, OSM, DKup24, DAGI | All manifests exist with SHA-256; DST tables return 98 kommuner |
| 2-3 | **Pilot kommuner** (proposal: Esbjerg, Køge, Lolland) at 1.6 m: DEM, dike burn, depression fill | Threshold COG opens in QGIS; visual check: inland hollows dry, harbour floods at +1 m |
| 3-4 | Validation vs Havvand på Land and farekort for pilots | `report/validation.md` with IoU per pilot; IoU >= 0.8 at +1 m or a documented reason |
| 4-5 | BBR + GeoDanmark join for pilots, building `t_min/t_med`, residents/value estimates | Counts at +1 m for pilots; spot-check 20 buildings manually against terrain |
| 5-6 | Frontend skeleton: MapLibre v6, PMTiles, GPU slider over pilot raster, building filter | Dragging slider at 60 fps on a laptop; buildings toggle without tile reload |
| 6-8 | National run at 4 m (download finished): DEM, threshold, buildings, infra, aggregation, storm runs | `kommuner.json` with 98 kommuner x 31 levels; national totals plausible vs DTU/KL report order of magnitude |
| 8-9 | Tiles: raster, buildings, context, basemap extract; upload plan (not executed) | PMTiles open in pmtiles.io viewer locally; sizes recorded |
| 9-10 | All view modes + URL state + address search | Each mode reachable by URL; address search returns in < 200 ms from static index |
| 10-11 | Explorer: table, chart, curves, CSV, map link, kommune sections | Sorting/filters work; CSV equals visible table; row click flies map |
| 11-12 | Method page, attribution page from manifests, uncertainty UI, accessibility and mobile pass, OG images | Lighthouse a11y >= 95; keyboard-only walkthrough passes; all sources credited with licence |
| 12 (gate) | Second-model review of pipeline and copy; author review | Review notes resolved. **Deploy only after Dima's explicit yes** |

---

## 9. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Dataforsyningen/Datafordeleren migration (30.11.2026) changes URLs, tokens, FTP | Fetch fails | Start after 30.11; all URLs in one `sources.yaml`; Havvand på Land and PLST farekort (anonymous FTP) as fallbacks; re-verify on build day |
| Agency merger 1.12.2026 changes attribution text | Wrong credit | Attribution generated from manifests; re-check wording at launch |
| GeoDanmark buildings protected / not downloadable with free key | No footprints | OSM buildings (ODbL) with BBR points; or render BBR points as small squares |
| BBR GraphQL pagination slow / rate limited | Hours lost | Bulk Fildownload while still available (until 15.1.2027); cache per kommune; pilots first |
| 0.4 m DTM download too large/slow | Timeline slips | Coastal tiles only; start first; national at 4 m; fallback to resampling Havvand på Land or 5 m farekort-era DEM if needed (documented) |
| Memory limits in depression fill for Jutland | Crash | 5 m for Jutland, or split along high-ground seams (>10 m DVR90) that cannot affect sea connectivity below 3 m |
| Dikes lost at 4 m → false flooding of polders | Misleading headline numbers | Dike burning from MST layer; validation vs official layers; "Beskyttet lavland" layer; pilot spot checks |
| Today's MSL offset unofficial | Systematic bias of ~0.1 m (UNVERIFIED magnitude) | Compute from DMI gauges, publish the number and method; sensitivity table ±10 cm in Explorer |
| Property value estimate misread as real values | Credibility | Kommune totals only, "groft skøn", ranges, method link; drop value mode if VUR stays closed and editors find it weak |
| Address lookup seen as "my house will flood" | Public anxiety, liability | Careful copy, uncertainty band, link to official farekort and kommune klimatilpasningsplan |
| Duplicating official tools | "Why does this exist?" | Position as exposure accounting + explainer + open pipeline; credit prior art prominently; comparison mode |
| R2 costs above free tier on a viral day | Spend | Cloudflare cache in front, monitor, cap; no paid plan without Dima's yes |
| Unverified items in §2 turn out wrong | Rework | Hour 0-1 verification checkpoint; every UNVERIFIED has a named fallback |
| Launch during a real storm surge | Seen as exploitative | Hold launch while a DMI storm warning is active; if a storm happens after launch, update numbers but do not push |

---

## 10. Launch plan (press and portfolio)

Nothing is sent or published without Dima's explicit yes.

**Write-up (Danish, ~1,200 words) on the site and on the author's portfolio:** "Vi har regnet på, hvad havet tager" with three findings from the data (the kommune with the most homes below +1 m; the largest protected low-lying area; the most exposed critical infrastructure), each with a map screenshot and caveat.

**Case study structure (English, for portfolio/CV links):**
1. The question (one paragraph, a single strong image).
2. Data: ~30 open sources, table with licences, what was closed and how it was worked around (VUR, Energinet geometry).
3. Method: threshold raster idea, connectivity, dike burning, validation numbers vs official layers (show the IoU table, this is the consultancy hook).
4. Design: decisions on palette, uncertainty, Danish copy, mobile.
5. Engineering: static stack, PMTiles, GPU slider, reproducible `make all`, size/runtime numbers.
6. Limits: the honest section from §4.
7. How it was built: Claude Code (Opus 5.5) in about N hours, what the human decided vs what the agent did, mistakes caught in review. This matters for 2026 hiring conversations.
8. Links: live map, repo, data downloads.

**Who to approach (types, not named people):**
- Data/graphics desks: DR (Nyheder, DR Data/Detektor), Politiken (data and graphics), Berlingske, Information, Zetland, Ingeniøren, Altinget Klima, TV 2 and its regional stations, regional dailies in exposed areas (Sydvestjylland, Lolland-Falster, Vestkysten, Fyn).
- Consultancies: climate-adaptation, coastal and GIS team leads at COWI, Rambøll, NIRAS, Sweco, WSP; also KL's and Realdania's climate teams as domain reviewers.
- Community: Danish data journalism circles (FUJ, Datajournalistik networks), MapLibre/Protomaps showcases, Hacker News "Show HN", r/dataisbeautiful, LinkedIn post with a short screen recording.
- Domain sanity check before launch: offer a preview to a coastal engineer or Kystdirektoratet/MST contact for feedback (not endorsement; never imply official backing, per KDS terms).

**Timing.** Storm-surge season (December to February) is when the topic is in the news. Launch on a weekday morning (Tuesday-Thursday, ~07:00) in a quiet news week, not during an active storm warning. Exclusive-first option: offer one outlet a short head start with a local angle before the public post (author's call).

**CV presentation.** One line under Projects: "*Hvis havet stiger*: national sea-level exposure map of Denmark (DHM, BBR, ~30 open datasets); connected-flooding model validated against official layers; static MapLibre/PMTiles site; reproducible pipeline (GDAL, Whitebox, DuckDB, tippecanoe). Built with Claude Code." Plus one quantified result (e.g. "IoU 0.8x vs Havvand på Land", "98 kommuner, 31 levels") and the link. For journalism roles, lead with the findings; for consultancy roles, lead with the method and validation.

---

## 11. Open questions for the author

1. Is Havvand på Land acceptable as the primary flood layer if its semantics turn out to be "threshold level per cell", with our own run as cross-check, or must the model be our own run for portfolio reasons?
2. Which three pilot kommuner (proposal: Esbjerg, Køge, Lolland)?
3. Show estimated property value at all, given no open per-property values? Or only floor area and dwellings?
4. Address search ("Min adresse"): include in v1, given the risk of over-reading results?
5. Hosting: OK to create a Cloudflare account with R2 (free tier), and is a ~$5/month Worker acceptable if range requests need it? Custom domain or `*.pages.dev`?
6. Machine: how much RAM and free disk, and internet speed? (Decides 4 m vs 5 m national and whether the download is overnight.)
7. Licence for the code (MIT?) and for derived data (CC BY 4.0, matching sources?).
8. English version at launch or later?
9. Exclusive head start to one outlet, or a general public launch?
10. Will the author ask Vurderingsstyrelsen about open VUR access and a domain expert for a pre-launch review?
11. Name the build-time AI use in the case study in detail (hours, model, what was human-decided)?
