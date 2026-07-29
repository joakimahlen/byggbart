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
  setback      = fastighet krympt 4,5 m inåt   (byggnadsfritt mot gräns, PBL)
  bas          = setback − naturvårdsområde − jordbruksskifte
                         − (befintliga byggnader + 10 m)   (avstånd till hus)
                         − (fornlämningar + 15 m)          (indikativt, OSM)
                         ∩ (vägar + 150 m)                 (kräver rimlig vägtillgång)
  byggbar      = bas − strandskydd     (utanför strandskydd → ingen dispens)
  med dispens  = bas ∩ strandskydd     (inom strandskydd → kräver dispens)
  ```
  Slivrar < 100 m² tas bort. Hål (inholmade tomter, skiften) bevaras.
- **Parametrar** (justerbara i skriptet): setback 4,5 m · hus-buffert 10 m ·
  fornlämnings-buffert 15 m · vägtillgång 150 m.
- **Anledning:** visar var det är möjligt att bygga, och var det kräver dispens.
- **Prövas INTE automatiskt** (manuell koll krävs): **VA/avlopp** (inget öppet dataskikt;
  enskilt avlopp + hög skyddsnivå nära Gullmarn), **fullständiga fornlämningar** (RAÄ Fornsök;
  OSM är ofullständig), **terräng/berg** (spränga? – använd flygbild/marktäcke), och
  **MB 4 kap kustzon** (hela området är högexploaterad kust → hus endast som komplettering;
  visas som global not i appens popup). "Byggbar" = *inte utesluten av de kända filtren*,
  inte "får bebyggas".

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

### Befintliga byggnader
- **Källa:** OpenStreetMap (Overpass) – byggnader nära fastigheten.
- **Anledning:** avstånd till hus (brand/praktik) och för att bedöma **komplettering till befintlig
  bebyggelse** (MB 4:4). **Obs – vanlig missuppfattning:** närhet till befintliga hus är i
  kustzonen oftast *positivt* (komplettering krävs), inte ett hinder. Det som exkluderas är en smal
  buffert *runt själva byggnaden* + gräns-setbacken – **inte** ett stort "bort från bebyggelse".
- **Licens:** ODbL.

### Fornlämningar
- **Källa:** **Riksantikvarieämbetet**, Kulturmiljöregistret som INSPIRE-GML (nationell fil).
- **Endpoint:** `https://inspire-raa.metria.se/raafeed/files/gml/nationalMonumentsGML.zip`
  (62 MB zip → ~1 GB GML). Läses strömmande (`lxml.iterparse`) och filtreras på bbox – 348 377
  lämningar nationellt, **12** inom området.
- **Format/CRS:** GML 3.2, `ps:ProtectedSite`, punkter i **EPSG:4258** (lat/lon). Attribut:
  `localId` (t.ex. `L1968:4808-1`), klassificering och länk till objektet i **RAÄ Fornsök**.
- **Anledning:** fornlämningar har **automatiskt skydd** (kulturmiljölagen 2 kap) – ingrepp kräver
  Länsstyrelsens tillstånd → avslagsgrundande. Exkluderas med **50 m buffert**.
- **Licens:** RAÄ öppna data.
- **Förbehåll:** punktgeometri (registret har även ytor); lägesosäkerhet förekommer.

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

## E. Planerade källor (ej implementerade)

Principen: **byggbar mark filtreras endast av data som kan ge avslag.** Data som beskriver hur
*lätt eller svårt* det är att bygga ska ligga i ett **eget lager** och inte påverka byggbar mark.

### Berg / terräng — *planerat, eget svårighetslager*
- **Varför inte ett filter:** det finns inget förbud mot att bygga på berg – det är en
  kostnadsfråga (sprängning) och en VA-fråga, inte en avslagsgrund. Berg ska därför **inte**
  exkludera mark.
- **Tänkt användning:** ett separat lager som graderar marken efter svårighet, t.ex.
  *barmark → skog (röjning) → berg (sprängning)*, samt en rad i popupen om marktyp.
- **Källor:**
  - **SGU jordartskarta** (berg i dagen vs jord) – `https://resource.sgu.se/service/wms/130/jordarter-25-100-tusen` (verifierad nåbar).
  - **Marktäcke NMD 2018** (Naturvårdsverket) som snabb proxy – "öppen mark utan vegetation" ≈ hällmark.
- **Undantag som *kan* bli filter:** mycket **brant lutning** (ras-/skredrisk, PBL 2 kap) och
  kommunens utpekade **höglänta bergspartier** – då krävs höjddata (DEM → lutning) respektive
  planlager. Detta är avslagsgrundande och skulle i så fall hanteras separat.

---

## F. Ej använda / avvecklade källor (för referens)
- **Terrängskuggning (Esri World Hillshade)** – testades men togs bort: för grov upplösning i
  området (tunnas ut vid hög inzoomning). Byggbarhet bedöms i stället med **Marktäcke (NMD)** +
  **flygbild**.
- **Gränspunkt Direkt (Lantmäteriet)** – den ursprungligen påtänkta tjänsten för gränspunkter;
  **avvecklad 2025‑11‑01** och ersatt av *Fastighetsindelning Direkt*.
- **Officiella Geotorget-API:er** (Fastighetsindelning Direkt/Nedladdning) – kräver konto och
  åtkomstansökan; valdes bort till förmån för nyckelfria, direkt nåbara källor.

> Samtliga lager är **vägledande**. Officiella gränser och beslut inhämtas hos respektive myndighet.
