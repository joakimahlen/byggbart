# 02 – Vad lagen säger

*Syfte: förklara det juridiska ramverket för att bygga på en tomt, och peka ut **vilken indata
(geodata) som är intressant** för varje regel – dvs. varför vi hämtar de lager vi hämtar.*

> **Detta är inte juridisk rådgivning.** Det är en översikt av regelverket för att förstå vilka
> faktorer och data som avgör byggbarheten. Skarpa besked lämnas av kommun, Länsstyrelse och
> Lantmäteriet. Lagrum kan ändras – kontrollera aktuell lydelse på [riksdagen.se](https://www.riksdagen.se).

## Två spår – och de materiella skydden

Att få bygga (eller stycka av en byggbar tomt) hänger på tre saker som prövas var för sig:

1. **Bygglov / förhandsbesked (Plan- och bygglagen, PBL)** – är platsen *lämplig* att bebygga?
2. **Fastighetsbildning / avstyckning (Fastighetsbildningslagen, FBL)** – om en *ny* tomt ska
   bildas: är den varaktigt lämpad för sitt ändamål?
3. **De materiella skydden i Miljöbalken (MB)** – strandskydd, områdesskydd, jordbruksmark,
   kustzon. Dessa kan **ensamt stoppa** både bygglov och avstyckning.

Nyckelinsikt: **de flesta tomter faller på de materiella skydden**, inte på PBL/FBL i sig. Därför
är det de skydden – och den geodata som representerar dem – som verktyget fokuserar på.

---

## De avgörande faktorerna (och deras geodata)

### 1. Strandskydd — *ofta den viktigaste*
**Lag:** MB 7 kap 13–18 §§. Strandskydd gäller **automatiskt 100 m** från strandlinjen (både på
land och i vatten), och kan av Länsstyrelsen **utvidgas till max 300 m** (utvidgat strandskydd).
Inom strandskydd är det bl.a. **förbjudet att uppföra nya byggnader** och att anlägga sådant som
privatiserar marken. Att bygga kräver **dispens**, som bara får ges om ett av **sex "särskilda
skäl"** (7 kap 18c §) är uppfyllt – och åtgärden inte motverkar strandskyddets syften (allmän
tillgång + växt/djurliv). Närmast vattnet ska alltid lämnas en **fri passage** (18f §).

**Undantag:** små sjöar (< 1 ha) och smala vattendrag (≤ 2 m) samt anlagda våtmarker/diken är i
regel undantagna – i **Västra Götaland** finns generella sådana undantag. En sankmark/tjärn som
inte är en "sjö" ger normalt inget strandskydd.

**Intressant indata:** den **officiella strandskyddsgränsen** (Länsstyrelsen). Detta är
verktygets viktigaste lager – ligger tomten *utanför* linjen behövs ingen dispens.

### 2. Områdesskydd (naturreservat, naturvårdsområde, Natura 2000)
**Lag:** MB 7 kap 4–7 §§ (reservat/naturvårdsområde) och 7 kap 28a § (Natura 2000).
Inom ett reservat/naturvårdsområde gäller särskilda **föreskrifter** som kan förbjuda byggnad,
väg och exploatering; åtgärder kräver **dispens/tillstånd av Länsstyrelsen**. Natura 2000 ger en
**självständig tillståndsplikt** för åtgärder som märkbart kan påverka området (t.ex. brygga,
muddring, avlopp) – även utanför området. Ligger marken här flyttas dessutom
strandskyddsprövningen från kommunen till **Länsstyrelsen**.

**Intressant indata:** naturvårdsområdets/reservatets och Natura 2000-områdets **utbredning**.

### 3. Brukningsvärd jordbruksmark
**Lag:** MB 3 kap 4 §. Brukningsvärd jordbruksmark (åker/bete som är *lämpad för
jordbruksproduktion*) får bebyggas **endast** för att tillgodose ett **väsentligt samhällsintresse**
som inte kan lösas på annan mark. **Ett enskilt bostadshus är aldrig ett sådant intresse**
(praxis, MÖD, mål P 4087‑15) → normalt **avslag**. "Brukningsvärd" avser markens *inneboende*
lämplighet – mark som legat obrukad kan fortfarande vara brukningsvärd, och att sluta bruka
den tar inte bort skyddet.

**Intressant indata:** **jordbruksblock och jordbruksskiften** (Jordbruksverket). Att marken är
ett stödsökt skifte är starkt bevis för att den är brukningsvärd.

### 4. Hushållningsbestämmelser för kusten
**Lag:** MB 4 kap. Bohusläns kust är i sin helhet av riksintresse. Kustzonen delas i **"obruten
kust"** (4 kap 3 §) och **"högexploaterad kust"** (4 kap 4 §). Inom den högexploaterade kusten
(dit t.ex. Skaftö hör) får **ny fritidsbebyggelse i princip bara ske som komplettering till
befintlig bebyggelse**. Hela kusten är dessutom riksintresse för friluftsliv/turism.

**Intressant indata:** kustzons-/riksintressegränser, samt **var befintlig bebyggelse finns**
(för att bedöma "komplettering").

### 5. Fastighetsbildning / avstyckning
**Lag:** FBL 3 kap 1–3 §§. En ny tomt måste vara **varaktigt lämpad för sitt ändamål** – bl.a.
ha **godtagbar väg/tillfart** och möjlighet till **godtagbart vatten & avlopp (VA)** (3:1). Den
får **inte strida mot detaljplan eller mot markanvändningsbestämmelser** som strandskydd/
naturvårdsföreskrifter (3:2), och utanför plan får den inte försvåra lämplig planläggning (3:3).
Högsta domstolen (NJA 2022 s. 133) har slagit fast att utrymmet att bilda bostadsfastighet inom
strandskydd är starkt begränsat.

**Intressant indata:** **fastighetsgränsen** (inkl. inholmade tomter), **vägar**, samt underlag
för VA (avstånd till kommunalt verksamhetsområde).

### 6. Bygglov / förhandsbesked
**Lag:** PBL, särskilt lokaliseringsprövningen (2 kap). Utanför detaljplan söker man i praktiken
**förhandsbesked** *först* – det prövar om platsen alls är lämplig att bebygga. Ett **positivt**
förhandsbesked är bindande vid efterföljande bygglov i **två år**; ett negativt = stopp.

**Intressant indata:** **detaljplaner/områdesbestämmelser** (planläge).

### 7. Övriga faktorer (byggbarhet i praktiken)
Även om marken *får* bebyggas avgör markens beskaffenhet **hur** svårt/dyrt det blir:
- **Fornlämningar** (kulturmiljölagen 2 kap) – automatiskt skydd, ingrepp kräver Länsstyrelsens
  tillstånd. *Indata: Riksantikvarieämbetets fornlämningsregister.*
- **Naturvärden** – nyckelbiotoper, skyddade arter. *Indata: Skogsstyrelsen m.fl.*
- **Terräng & marktäcke** – berg (spränga), skog (röja) eller barmark. *Indata: höjddata/relief
  och marktäckedata (NMD).*
- **VA och väg-tillfart**, **klimat/översvämning** nära vatten, **inholmade tomter** (annan
  fastighet inuti din mark – inte din att bygga på).

---

## De sex särskilda skälen för strandskyddsdispens (MB 7 kap 18c §)
Dispens får ges endast om marken:
1. redan är **ianspråktagen** (t.ex. befintlig, laglig tomtplats),
2. är **väl avskild** från stranden av väg/järnväg/bebyggelse,
3. behövs för en **anläggning som måste ligga vid vattnet**,
4. behövs för att **utvidga en pågående verksamhet**,
5. behöver tas i anspråk för ett **angeläget allmänt intresse**, eller
6. behöver tas i anspråk för ett **annat mycket angeläget intresse**.

Inom utpekat **LIS-område** (landsbygdsutveckling i strandnära läge, 18d–e §§) tillkommer ett
extra skäl. För ett *privat bostadshus på oexploaterad strandmark* passar normalt **inget** av
skälen. **Olovligt ianspråktagande** (t.ex. att anlägga uppfart/trädgård utan dispens) får
**inte** läggas till grund för skäl 1.

---

## Sammanfattning: avgörande indata
| Fråga | Regel | Geodata som svarar |
|---|---|---|
| Ligger marken inom strandskydd? | MB 7 kap | Officiell strandskyddsgräns (Länsstyrelsen) |
| Inom naturreservat/naturvårdsområde/Natura 2000? | MB 7 kap | Områdesskyddens utbredning |
| Är det jordbruksmark? | MB 3:4 | Jordbruksblock/skifte (Jordbruksverket) |
| Kustzon som begränsar? | MB 4 kap | Riksintresse-/kustzonsgränser |
| Var går fastighetsgränsen (inkl. hål)? | FBL | Lantmäteriets fastighetsgeometri |
| Finns väg/VA/plan? | FBL 3:1, PBL | Väg-, VA- och planlager |
| Hur byggbar är marken fysiskt? | – | Terräng/relief + marktäcke (NMD) |

Se [03 – Kartlager](03-kartlager.md) för exakt vilka av dessa vi hämtar, varifrån och varför.
