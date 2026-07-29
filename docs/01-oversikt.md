# 01 – Projektöversikt

## Problemet
Att äga en tomt betyder inte att man får bygga på den. Vad som är möjligt styrs av ett
lapptäcke av skydd och regler – strandskydd, naturvårdsområden, jordbruksmark,
kustzonsbestämmelser, planläge, väg- och VA-förutsättningar med mera. Informationen finns,
men är utspridd över många myndigheters karttjänster och lagtexter, och är svår att relatera
till **just min mark** – och ännu svårare att förstå **ute i terrängen** när man går och tittar.

## Syfte
**Byggbart** samlar de avgörande gränserna för en fastighet i **en enda mobilkarta** som fungerar
som ett **fältverktyg**: man går runt på sin mark med telefonen och ser i realtid – med en
GPS-prick för sin egen position – var de olika gränserna går. Den centrala frågan verktyget
besvarar på plats är:

> **"Står jag innanför eller utanför strandskyddet just här?"**
> …och mer generellt: *var på min tomt är det överhuvudtaget möjligt att bygga?*

## Målgrupp
Privatpersoner som **äger en tomt och vill förstå förutsättningarna för att bygga** – innan de
lägger tid och pengar på arkitekt, förhandsbesked eller lantmäteriförrättning.

## Vad appen gör
- **📍 Live GPS-position** (blå prick + noggrannhetsring) som följer dig.
- **Statusrad** som säger om du står inom/utanför strandskydd, på byggbar mark, inom
  naturvårdsområde eller på ett jordbruksskifte.
- **Togglingsbara gränslager:** officiellt strandskydd, möjlig byggbar mark, mark som
  kräver dispens, fastighetsgräns (inkl. inholmade tomter), naturvårdsområde, jordbruksskiften.
- **Bakgrund:** vanlig karta (OpenStreetMap) eller flygbild (bra för orientering i skog).

Det analytiska nyckellagret **"Möjlig byggbar mark"** beräknas som:

```
fastighet (−4,5 m gräns-setback) − strandskydd − naturvårdsområde − jordbruksskifte
  − buffert runt hus & fornlämningar − krav på vägtillgång (inom 150 m)
```

uppdelat i två nivåer: **utan dispens** (utanför strandskydd) och **med dispens** (den del som
ligger inom strandskyddet och alltså kräver dispens). Faktorer som **inte** prövas automatiskt
(VA, terräng/berg, fullständiga fornlämningar, kustzon MB 4 kap) visas som noter/varningar –
se [03 – Kartlager](03-kartlager.md).

## Hur det fungerar (teknik)
Ren **statisk HTML** + [Leaflet](https://leafletjs.com) + `navigator.geolocation`. Inget ramverk,
ingen backend, inget byggsteg. All gränsdata är **förbehandlad och inbäddad direkt i `index.html`**
(GeoJSON), så gränserna fungerar även offline – bara bakgrundskartans rutor kräver nät.
Källfilerna finns även i `data/`. Se [03 – Kartlager](03-kartlager.md) för hur datan tas fram.

Publiceras enklast på en statisk HTTPS-host (t.ex. GitHub Pages). **HTTPS krävs** för att
webbläsarens geolocation ska fungera.

## Exempelfastighet
Verktyget är initialt fyllt med data för **Lysekil Skaftö 1:55** (Bohuslän, vid Gullmarsfjorden).
Att byta fastighet innebär att man ersätter GeoJSON-filerna i `data/` och bäddar in dem på nytt.

## Viktiga förbehåll
- **Vägledande, inte myndighetsbeslut.** Bygg aldrig på verktyget – begär skriftligt besked
  (strandskyddsbesked/förhandsbesked) från kommunen och Länsstyrelsen.
- **Osäkerhet i både data och GPS.** Gränserna är inte centimeterexakta och telefonens GPS är
  typiskt ±3–10 m. Nära en gräns: lita inte på pricken på metern.
- **Statisk ögonblicksbild.** Skydd, planer och stödansökningar ändras över tid; datan speglar
  det datum den hämtades.

## Status och nästa steg
- ✅ Fungerande fältverktyg för en fastighet (statisk data, live GPS, distinkt färgsatta lager).
- 🔜 **Generalisering:** låta användaren mata in sin egen fastighetsbeteckning och hämta gränserna
  automatiskt (samma datakällor som i [03 – Kartlager](03-kartlager.md)).
- 🔜 Fler underlag vid behov: fornlämningar (Riksantikvarieämbetet), nyckelbiotoper
  (Skogsstyrelsen), detaljplaner, VA-verksamhetsområde.
