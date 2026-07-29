# 03 – Kartlager: källor & motivering

*Varje lager vi hämtar och visar: **källa, endpoint, format/CRS, anledning, licens och förbehåll.***
Kopplingen till regelverket beskrivs i [02 – Vad lagen säger](02-juridik.md).

All hämtad data projiceras/lagras i appen som **GeoJSON i WGS84 (EPSG:4326)**. Källorna levererar
ofta **SWEREF99 TM (EPSG:3006)**; transformationen görs med Lantmäteriets Gauss‑Krüger‑formler
(se längst ned).

---

## A. Inbäddade vektorlager (kärnan i fältappen)

### Fastighet (fastighetsgräns, inkl. inholmade tomter)
- **Källa:** Lantmäteriet, via **Min kartas** publika backend.
- **Endpoint:** `https://minkarta.lantmateriet.se/api/searchservice/searchinput?searchtext=<beteckning>`
  → ger `objektidentitet` (UUID) → `…/fastighetsgeometri/v1?objektidentitet=<UUID>`.
- **Format/CRS:** JSON, SWEREF99 TM (Northing/Easting). Polygoner per delyta, med **inre ringar =
  hål** (inholmade tomter som tillhör *annan* fastighet).
- **Anledning:** grundreferensen – var går min mark, och vilka bitar inuti är *inte* min.
- **Licens:** Fastighetsindelningen är avgiftsfri öppen/HVD-data hos Lantmäteriet.
- **Förbehåll:** Min kartas backend är **odokumenterad** (ingen SLA). För produktion bör man byta
  till Lantmäteriets officiella Geotorget-API (*Fastighetsindelning Direkt/Nedladdning*). Hålen
  **måste** bevaras – annars ritas inholmningar felaktigt som en del av fastigheten.

### Strandskydd (officiell gräns) — *appens viktigaste lager*
- **Källa:** **Länsstyrelsen Västra Götaland** (lagret `LstO_Strandskydd`).
- **Endpoint:** `https://ext-geodata-lokala-visning.lansstyrelsen.se/arcgis/rest/services/LSTO/lsto_strandskydd/MapServer/0/query`
  (ArcGIS REST, `f=geojson`, `outSR=4326`, bbox runt fastigheten).
- **Format/CRS:** GeoJSON, ursprung SWEREF99 TM. Polygon per kommun, **inkl. eventuellt utvidgat
  strandskydd** (100 m + utvidgning i samma yta).
- **Anledning:** avgör om marken kräver strandskyddsdispens – kärnfrågan i fält.
- **Licens:** Länsstyrelsernas geodata (öppna data).
- **Förbehåll:** Det **utvidgade** strandskyddet finns **inte** i den nationella ATOM-filen
  `Lsts.Utvidgat_strandskydd_beslutat` (den innehöll vid kontroll endast Värmland) – för VG ligger
  utvidgningen inbakad i lagret ovan. Gränsen har viss generalisering; nära linjen krävs skriftligt
  besked. Det legala beslutet för Lysekil är **Länsstyrelsens författning FS 2017:100**.

### Möjlig byggbar mark / Med dispens *(beräknade)*
- **Källa:** beräknas lokalt med [Shapely](https://shapely.readthedocs.io) ur lagren ovan + nedan.
- **Metod:**
  ```
  bas          = fastighet − naturvårdsområde − jordbruksskifte
  byggbar      = bas − strandskydd        (utanför strandskydd → ingen dispens)
  med dispens  = bas ∩ strandskydd        (inom strandskydd → kräver dispens)
  ```
  Slivrar < 100 m² tas bort. Hålen (inholmningar, skiften) bevaras.
- **Anledning:** visar direkt *var* det är möjligt att bygga, och var det kräver dispens.
- **Förbehåll:** grovsållning – tar **inte** hänsyn till fornlämningar, VA, väg, terräng, MB 4 kap
  m.m. "Byggbar" = *inte utesluten av dessa tre filter*, inte "får bebyggas".

### Naturvårdsområde
- **Källa:** **OpenStreetMap**-relation `1025132` (*Gullmarns naturvårdsområde*) via Overpass, som
  vektor. Visualiseras även via **Naturvårdsverkets** WMS (`ps-nvr:PS.ProtectedSites.NVO`).
- **Endpoint (vektor):** `https://overpass-api.de/api/interpreter` (relation → geometri).
  **WMS:** `https://geodata.naturvardsverket.se/geoserver/ows` (layer `ps-nvr:PS.ProtectedSites.NVO`).
- **Anledning:** inom området krävs dispens/tillstånd av Länsstyrelsen utöver bygglov/strandskydd.
- **Licens:** OSM = ODbL; Naturvårdsverkets skyddade natur = öppna data (CC0).
- **Förbehåll:** OSM-geometrin bekräftades mot Naturvårdsverkets officiella register
  (nvrid 2001950). Använd det officiella registret för skarpa gränser.

### Jordbruksskifte
- **Källa:** **Jordbruksverket** (SAM-ansökan, senaste årslager).
- **Endpoint:** `https://epub.sjv.se/inspire/inspire/wfs`
  (`typeNames=inspire:senaste_arslager_skifte`, `outputFormat=application/json`).
- **Format/CRS:** GeoJSON, EPSG:4326. Attribut bl.a. `blockid`, `skiftesbeteckning`,
  `grdkod_mar` (grödkod), `ansokt/faststalld_areal_ha`, `arslager`.
- **Anledning:** stödsökt jordbruksmark är starkt bevis för *brukningsvärd* mark (MB 3:4) → svår
  att bebygga. Grödkoder t.ex. **50** = slåtter-/betesvall, **60** = insådd för vilt/pollinatörer
  (träda).
- **Licens:** Jordbruksverkets öppna data.
- **Förbehåll:** speglar ett visst ansökningsår; sökandens identitet är personuppgift och ingår inte.

---

## B. Ytterligare lager i analyskartan (desktop)
Den fylligare desktop-kartan (`skafto_1_55_bedomning.html`) visar även:

| Lager | Källa | Endpoint / layer | Anledning |
|---|---|---|---|
| **Jordbruksblock** | Jordbruksverket | `epub.sjv.se/inspire/inspire/wms` · `senaste_arslager_block` | Bredare brukningsvärd-indikator än skifte |
| **Ängs-/betesmark (TUVA)** | Naturvårdsverket | `geodata.naturvardsverket.se/geoserver` · `HB.Angs-och_betesmarksinventeringen_naturtyper` | Naturvärdesskydd + jordbruk |
| **Marktäcke (NMD 2018)** | Naturvårdsverket | samma GeoServer · `lc-nmd:LC.LandCoverRaster.Bas.2018` | Byggbarhet: skog (röja) vs öppen mark/berg (spränga) |
| **Byggnader / vägar / vatten** | OpenStreetMap (Overpass) | `overpass-api.de` | Orientering, "komplettering", väg-/tillfartsbedömning |

---

## C. Bakgrundskartor
| Lager | Källa | URL-mönster | Licens |
|---|---|---|---|
| Karta | OpenStreetMap | `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` | © OSM-bidragsgivare (ODbL) |
| Flygbild | Esri World Imagery | `…/World_Imagery/MapServer/tile/{z}/{y}/{x}` | Esri (attribution) |
| Hybrid | Esri Imagery + Reference (Transportation, Boundaries) | `…/Reference/World_Transportation/…` m.fl. | Esri |

Bakgrundsrutorna kräver nätuppkoppling; vektorlagren är inbäddade och fungerar utan nät.

---

## D. Koordinattransformation
Källorna blandar **SWEREF99 TM (EPSG:3006)** och **WGS84 (EPSG:4326)**. All konvertering görs med
**Lantmäteriets Gauss Conformal Projection-formler (GRS 80)**, verifierade till 0,0 mm i round‑trip
mot den inversa formeln. Klickfunktionen i analyskartan visar valfri punkt i **båda** systemen.

---

## E. Ej använda / avvecklade källor (för referens)
- **Terrängskuggning (Esri World Hillshade)** – testades men togs bort: för grov upplösning i
  området (tunnas ut vid hög inzoomning). Byggbarhet bedöms i stället med **Marktäcke (NMD)** +
  **flygbild**.
- **Gränspunkt Direkt (Lantmäteriet)** – den ursprungligen påtänkta tjänsten för gränspunkter;
  **avvecklad 2025‑11‑01** och ersatt av *Fastighetsindelning Direkt*.
- **Officiella Geotorget-API:er** (Fastighetsindelning Direkt/Nedladdning) – kräver konto och
  åtkomstansökan; valdes bort till förmån för nyckelfria, direkt nåbara källor.

> Samtliga lager är **vägledande**. Officiella gränser och beslut inhämtas hos respektive myndighet.
