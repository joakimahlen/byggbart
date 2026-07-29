# Byggbart

En liten mobilkarta (fältverktyg) för dig som **äger en tomt och vill förstå förutsättningarna för att bygga**. Du går runt i terrängen med telefonen och ser i realtid var de olika gränserna går — t.ex. **var strandskyddet tar slut** — med en GPS-prick för din egen position.

> Exempelfastighet: **Lysekil Skaftö 1:55**. Byt data (se nedan) för en annan fastighet.

## Vad den visar
- **📍 Din GPS-position** (blå prick + noggrannhetsring), följer dig medan du går.
- **Statusrad** högst upp som säger om du just nu står **innanför eller utanför strandskyddet**, om du är på **byggbar mark**, inom **naturvårdsområde** eller på ett **jordbruksskifte**.
- Lager (togglas uppe till höger):
  - **Strandskydd** (Länsstyrelsens officiella gräns, VG, inkl. utvidgat)
  - **Möjlig byggbar mark** = fastighet − strandskydd − naturvårdsområde − jordbruksskifte
  - **Med dispens** (den del som ligger inom strandskyddet)
  - **Fastigheten**, **Naturvårdsområde**, **Jordbruksskifte**
- Bakgrund: **Karta** (OpenStreetMap) eller **Flygbild** (Esri) — flygbilden är bra för orientering i skog.

## Använda den
1. **Lägg den på en HTTPS-adress** (t.ex. GitHub Pages, Netlify, eller valfri statisk webhost). Geolocation kräver `https://` (fungerar även på `localhost`).
2. Öppna adressen i **Safari på iPhone**, tillåt platsåtkomst.
3. Gå ut i terrängen. Pricken visar var du är; statusraden säger var du står i förhållande till gränserna.

Tips: "Lägg till på hemskärmen" i Safari så beter den sig som en app (helskärm).

## Viktiga begränsningar
- **Vägledande, inte myndighetsbeslut.** Bygg aldrig på det här — begär skriftligt besked (strandskydd/förhandsbesked) från kommunen/Länsstyrelsen.
- **GPS har osäkerhet** (typ ±3–10 m), och gränserna i datan är inte cm-exakta. Nära en gräns: lita inte på pricken på metern.
- Bakgrundskartans rutor kräver nätuppkoppling; **gränslagren är inbäddade** och fungerar utan nät.

## Teknik
Ren **statisk HTML** + [Leaflet](https://leafletjs.com). Inget ramverk, ingen backend, inget bygg-steg. All gränsdata är **inbäddad direkt i `index.html`** (så appen fungerar även som lokal fil / offline för gränserna). Källfilerna finns även i `data/`.

### Byta fastighet / uppdatera data
Ersätt filerna i `data/` med nya GeoJSON (WGS84):
`fastighet.geojson`, `strandskydd.geojson`, `byggbar.geojson`, `byggbar_dispens.geojson`, `naturvardsomrade.geojson`, `jordbruksskifte.geojson`
— och bädda in dem i `index.html` (objektet `const D = {…}`).

## Datakällor
- Fastighetsgeometri: Lantmäteriet
- Strandskydd: Länsstyrelsen Västra Götaland (LstO_Strandskydd)
- Naturvårdsområde: Naturvårdsverket (Gullmarn) via OpenStreetMap-relation
- Jordbruksskiften: Jordbruksverket (SAM, senaste årslager)
- Bakgrund: © OpenStreetMap-bidragsgivare, Esri
