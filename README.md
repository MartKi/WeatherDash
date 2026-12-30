# WeatherDash

Et statisk vejrdashboard til GitHub Pages, bygget til tre konkrete beslutninger:
**skal jeg køre nu, kan jeg være udenfor, og hvad har planterne på den sydvendte terrasse brug for i dag?**

Ingen build, ingen afhængigheder, ingen API-nøgle — tre filer og en `index.html`.

## Sådan lægger du det på GitHub Pages

**Enten** via Actions (workflowet ligger i `.github/workflows/pages.yml`):

1. Merge til `main`.
2. *Settings → Pages → Build and deployment → Source: **GitHub Actions***.
3. Siden bliver deployet ved hvert push til `main`.

**Eller** direkte fra branchen uden Actions:

1. *Settings → Pages → Source: **Deploy from a branch***, vælg `main` og mappen `/ (root)`.
2. `.nojekyll` sørger for at filerne serveres som de er.

Siden lander på `https://<bruger>.github.io/WeatherDash/`.

Lokalt kan `index.html` åbnes direkte i browseren, eller serveres med `python3 -m http.server`.

## Data

Alt hentes i browseren fra [Open-Meteo](https://open-meteo.com/) — gratis, ingen nøgle, ingen sporing:

* `api.open-meteo.com` — time- og dagsprognose 7 dage frem (temperatur, føles-som, nedbør og sandsynlighed, vind og vindstød, sigtbarhed, UV, skydække, indstråling, ET₀-fordampning, sol op/ned).
* `geocoding-api.open-meteo.com` — bysøgning og opslag af koordinater fra browserens stedbestemmelse.
* `ensemble-api.open-meteo.com` — ECMWF's ensemble (`ecmwf_ifs025`): samme model kørt ~51 gange med små forstyrrelser i starttilstanden. Medlemmerne læses ud af svaret ved at scanne nøglerne (`temperature_2m_member01` osv.) frem for at antage et antal, og bruges til p10/p90-båndet.
* `air-quality-api.open-meteo.com` — luftkvalitet og pollental fra Copernicus' CAMS-model: europæisk luftkvalitetsindeks, PM2,5, PM10, ozon, kvælstofdioxid samt pollen fra el, birk, græs, bynke og ambrosia. Pollen og de europæiske indeks dækker kun Europa; uden for Europa udelades de felter, der mangler.

De fire kald sendes af sted samtidig. Ingen af URL'erne afhænger af et andet svar — kun formningen af
tallene gør — så der er ingen grund til at hente dem i runder efter hinanden, og tre af dem rammer hvert
sit værtsnavn, hvor opslag og TLS-håndtryk er det dyre på mobil. `<head>` har derfor `preconnect` til de
tre, så forbindelsen kan stå klar, inden `app.js` overhovedet er kørt. Et svar, der når frem, før nogen
har brug for det, får sin fejl fanget med det samme (`settle`) og pakket ud igen dér, hvor der er en
try/catch om det (`unwrap`).

Valgt sted og tema gemmes i `localStorage`. Data genindlæses hvert 15. minut, når fanen er synlig — og
med det samme, når en fane, der har ligget skjult i mere end fem minutter, kommer frem igen; ellers ville
tallene være op til et kvarter gamle, netop når man kigger på dem. En genindlæsning holder fast i den
valgte dag og den åbne time, fundet på dato og tidsstempel frem for på plads i listen, så en automatisk
opdatering ikke kaster én tilbage til "i dag" midt i en aflæsning.
Kan API'et ikke nås, viser dashboardet **demo-data** med en tydelig banner, så layoutet stadig kan ses.

## Sådan beregnes tallene

Alt sker i `assets/app.js` og er bevidst simpelt nok til at kunne justeres.

**Kørsel (0–10, gennemsnit af de næste 12 timer)** — træk fra for sne og isslag, regnmængde,
temperatur nær frysepunktet kombineret med fugt eller nedbør, vindstød, nedsat sigtbarhed og tåge,
samt lavtstående sol inden for en time af solop-/nedgang ved lavt skydække.

**Udendørs (0–10)** — føles-som-temperatur vægter tungest, derefter nedbørssandsynlighed og
-mængde, vindhastighed, torden og høj UV. Dashboardet finder også det længste sammenhængende
vindue med score ≥ 6,8 mellem kl. 06 og 22.

**Time for time** — én række pr. time i stedet for et vandret bånd. Temperaturen får en tone fra en rampe med ni trin, ét pr. oplevelse, forankret absolut i grader, så 20 ° altid har samme farve uanset hvilken dag man ser på:

| trin | °C | farve |
|---|---|---|
| hård frost | -12 | dyb blå |
| frost | -1 | blå |
| koldt | 5 | himmelblå — sidste rene blå |
| friskt | 9 | turkis |
| mildt | 13 | frisk grøn |
| behageligt | 18 | limegrøn |
| lunt | 22 | solgul |
| varmt | 26 | orange |
| hedt | 31 | rød |

Blå er forbeholdt frost og de kolde grader op til ca. 9 °: 12–16 ° er ikke koldt og skal derfor ikke se blåt ud. Tre skalaer blev prøvet først. En symmetrisk to-polet skala om 15 ° gjorde tallene orange allerede ved 18–19 °; en ren blanding mellem to poler går gennem grå og blev mudret netop midt på skalaen, hvor de fleste danske timer ligger; og en syv-trins rampe med ét bredt neutralt bånd fra 15 til 19 ° holdt ganske vist blå væk fra de varme grader, men strakte blå helt op til 14 ° og kunne ikke skelne 12 ° fra 16 °. De ni trin giver hele spændet 10–20 ° sin egen graduering. Der blandes i oklab frem for sRGB, så overgangene ikke går gennem en olivengrå mellemvej. Farverne var først dæmpede, fordi hvert trin skulle bære 3:1 mod fladen bagved helt selv — men en dæmpet grøn ved 13 ° og en dæmpet gulgrøn ved 18 ° ligner camouflage. Kravet er derfor flyttet fra farven til formen: kurven tegnes med en mørk kant under sig, som stikker 0,6 px ud i hver side og måler 3,27:1 mod fladen, og farven ovenpå må så være så frisk, den skal være. På mørk bund bærer farverne selv kontrasten, og kanten er slået fra. Tonens styrke følger de samme forankringer, og hele skalaen er målt efter i begge temaer: tallet mod sin tone er mindst 6,4:1, kurvens kant 3,27:1 mod kortets flade i lyst tema, og kurven selv 4,23:1 i mørkt (WCAG-kravet til grafik er 3:1). Hver times temperatur står desuden som tal i listen nedenunder, så kurven aldrig er eneste bærer af værdien. På lys bund er tonen en flade bag mørk tekst; på mørk bund bliver den samme flade brunlig, uanset styrke, så dér bærer tallet selv farven på en næsten neutral flade. Nedbøren deler sig i to kanaler, som ikke kan forveksles: **banen bærer kun regnrisikoen**, hvor fuld bane er 100 %, og **mængden står som tal** med farve og vægt efter intensitet. De to tal kommer fra hver sin beregning — risikoen fra ensemblet (andelen af kørsler med nedbør), mængden fra den deterministiske model — så en høj risiko kan følges af en meget lille mængde. Derfor skrives "< 0,1 mm" frem for ingenting, når risikoen er mindst 40 % og mængden runder til nul; ellers ville rækken vise "100 %" og intet andet og læses som en selvmodsigelse. To størrelser i samme bane blev prøvet først og forkastet — forskellige skalaer i samme form gav spørgsmålet "hvor mange procent af hvad?", som visningen ikke kunne besvare. Rækken rummer desuden vejrtypen i ord — ikoner alene er tvetydige — og vindstød, når de ligger mindst 3 m/s over middelvinden. Risikobanen er rækkens fleksible element og optager den overskydende bredde, så der ikke opstår et hul: en længere bane er lettere at aflæse. Tekstkolonnen har til gengæld fast bredde, så banen bliver præcis lige lang i alle rækker og længderne kan sammenlignes fra time til time — med `auto`-bredde skubbede en lang tekst banen kortere. Timer med nedbør får en blå kant, nattetimer en svag tone. Listen viser 12 timer med en knap til hele vinduet, og oversigtsgrafen øverst fylder bredden uden vandret scroll. Grafens kurve farves af samme rampe som rækkernes toner, blot i fuld styrke, så linjen skifter farve time for time i stedet for at være ensfarvet. Signaturen nederst viser hele rampen som ét bånd frem for løsrevne prikker — rækkefølgen er selve pointen. Natfelter skriver selv "Nat" og tidsrummet mellem solnedgang og solopgang, så den grå blok ikke skal gættes.

**Kvartersnedbør** — `minutely_15` viser de næste to timer i 15-minutters trin. Open-Meteo leverer kun ægte kvartersdata, hvor en højopløst model dækker; ellers er tallene interpoleret fra timeprognosen og siger intet nyt. Striben sammenligner derfor kvartersværdierne med timenedbøren fordelt jævnt, og vises kun når afvigelsen er reel (`shapeNowcast`).

**Prognosesikkerhed** — afsnittet svarer på to forskellige spørgsmål med hver sin visning. De fire farvede linjer er nationale centres deterministiske bud, og markeringen viser den time, hvor de er mest uenige — altså strukturel uenighed mellem uafhængige beregninger. Det tonede felt er derimod ECMWF's ensemble: p10–p90 af ~51 kørsler, så 80 % af dem ligger inden i feltet. Kun ensemblet giver en egentlig sandsynlighed, fordi medlemmerne er indbyrdes ombyttelige; "3 af 4 modeller" er ikke 75 %. Regnrækken viser derfor andelen af ensemble-kørsler med nedbør, når ensemblet kan hentes, og ellers antallet af de fire modeller.

**Nedbørssandsynligheden har én kilde.** Både Time for time og Prognosesikkerhed viser hovedprognosens `precipitation_probability`, slået op på tidsstemplet, så de to afsnit ikke kan vise forskellige tal for samme time. Det var de før: Prognosesikkerhed talte selv ensemble-medlemmer med mindst 0,2 mm, hvilket gav 0 % hvor hovedprognosen sagde 56 %. Ensemblet bruges nu kun til temperaturbåndet, hvor det er den eneste kilde. Falder hovedprognosens sandsynlighed bort, viser rækken i stedet antallet af de fire modeller med nedbør — og siger det.

Markøren bliver bevidst ved modellernes uenighed frem for ensemblets spredning: sidstnævnte vokser pr. definition med prognoselængden og ville derfor altid udpege den sidste time i vinduet.

Bemærk at `dmi_seamless` kun er DMI's egen Harmonie de første ~2,5 døgn; derefter syr Open-Meteo ECMWF IFS på. Sammenligningens vindue er 48 timer (`MODEL_HOURS`) netop for at blive inden for det, hvor DMI og ECMWF stadig er uafhængige kilder.

**Terrasse** — vandingsbehovet er `ET₀ × southFactor − nedbør × shelterFactor`:

| Antagelse | Standard | Betydning |
| --- | --- | --- |
| `southFactor` | 1,25 | Fuld sydsol fordamper mere end referencefladen i ET₀ |
| `shelterFactor` | 0,55 | Hvor stor en del af regnen der reelt rammer potterne i læ |
| `potArea` | 0,049 m² | En 25 cm potte — bruges til ml pr. potte |

Konstanterne står øverst i `assets/app.js` under `TERRACE` og bør justeres efter din terrasse:
står potterne under et halvtag, sænk `shelterFactor`; er terrassen delvist skygget om eftermiddagen,
sænk `southFactor`. "Sol på terrassen" tælles som timer mellem kl. 08 og 19 med indstråling over
120 W/m². Varslinger udløses ved frost (min. ≤ 2 °C), varme (maks. ≥ 28 °C eller UV ≥ 7),
vindstød ≥ 14 m/s og kraftig nedbør ≥ 15 mm.

Terrassens dagsscore (`plantScore`) regnes ét sted og læses af både Dagens vurdering og ugerækken. To
formler for samme dag gav tidligere en rød prik i ugen ved siden af et grønt "Planterne har det fint" i
kortet. Trinene følger de varsler, kortet selv skriver, så en rød note aldrig kan stå sammen med en grøn
score: rutinevanding koster intet synligt, "vand morgen og aften" og nærfrost giver gul, og frost,
stormstød eller hedebølge med tørke giver rød.

**Luft og pollen** — luftkvalitetsindekset følger EEA-skalaen (god ≤ 20, rimelig ≤ 40, moderat ≤ 60, ringe ≤ 80, meget ringe ≤ 100, derover ekstremt ringe). Hvert enkelt stof vurderes på samme skala via EEA's del-indeks, så et tal som "88 µg/m³ ozon" kan læses uden at kende grænseværdierne. Rækkefølgen er: Open-Meteos egne del-indeks bruges, når de følger med svaret, for de følger EEA, hvis grænserne revideres; ellers placeres stoffet efter denne tabel i `AQ_SUB`:

| Stof | God | Rimelig | Moderat | Ringe | Meget ringe |
| --- | --- | --- | --- | --- | --- |
| PM2,5 (24-t snit) | < 10 | < 20 | < 25 | < 50 | < 75 |
| PM10 (24-t snit) | < 20 | < 40 | < 50 | < 100 | < 150 |
| Ozon (time) | < 50 | < 100 | < 130 | < 240 | < 380 |
| NO₂ (time) | < 40 | < 90 | < 120 | < 230 | < 340 |

Del-indeksene ligger på samme endpoint og i samme `hourly`-parameter som stofferne og hentes derfor i samme kald — ét opslag frem for to i rækkefølge. Prisen ved at lægge dem sammen er, at et variabelnavn, API'et ikke kender, ville give 400 på hele luftafsnittet i stedet for blot at falde tilbage på tabellen; derfor gøres der ét forsøg mere uden dem, når og kun når svaret var 400. Normaltilfældet koster én rundtur, og uden for Europa, hvor kolonnerne findes men står tomme, overtager tabellen af sig selv. Pollen måles i korn pr. m³ og inddeles i fire trin pr. art, fordi arterne har vidt forskellige niveauer: træpollen (el, birk) ved 1/10/50/500, græs ved 1/5/20/200 og urter (bynke, ambrosia) ved 1/5/20/100. Trinene er de gængse europæiske grænser og er omtrentlige — de er ikke en klinisk skala, og din egen tærskel kender du bedst. Arter uden for sæson nævnes samlet i stedet for at fylde med nuller. Er luften eller pollental forhøjet, nævnes det også direkte på udendørs-kortet.

**Foldede sektioner** — alle syv afsnit er `<details>` og viser deres konklusion som en chip i overskriften, når de er foldet sammen: intet er skjult, kun sammenfattet. Time for time sammenfatter hele vinduet, ikke kun de viste timer, så chippen ikke skifter, når listen foldes ud, og bruger samme grænse for "våd time" som rækkerne selv (≥ 0,05 mm eller ≥ 40 %). Ét sammenhængende stræk nævnes med klokkeslæt, flere spredte timer kun med antal — "kl. 7–22" ville love regn i hele mellemrummet.

**Brede og smalle skærme** — layoutet har tre trin, fordi to af rækkerne har en naturlig mindstebredde. Timerækken kræver 780 px med alle otte kolonner; mellem 621 og 860 px viger UV og vindstød, og teksten får ellipse. Ugerækken kræver 402 px på én linje (navn, ikon, bane på mindst 146 px og tre chips på 88 px); under 560 px flytter temperaturbanen derfor ned på sin egen linje, hvor den samtidig bliver længere og lettere at aflæse. Datatabellen under Prognosesikkerhed har sin egen vandrette scroll, men grid-felter har `min-width: auto`
og kan ikke krympe under indholdets mindstebredde — uden `min-width: 0` på kæden skubbede tabellens
`min-width: 460px` hele kortet, og dermed siden, bredere end skærmen i stedet for at scrolle indeni.
Alle trin er målt fra 320 til 1440 px med hvert afsnit foldet ud og tabellen åbnet, så siden aldrig kan
scrolles vandret.

**Tema og farvetokens** — paletten står ét sted. Hvert farve-token er en `light-dark(lys, mørk)`, og hvilken af de to der vælges, afgøres af `color-scheme`: `light dark` på `:root` følger systemet, og `[data-theme="light"]`/`[data-theme="dark"]` låser valget. Tre linjer er hele temaskiftet. Før stod hver farve to gange — én gang under `@media (prefers-color-scheme: dark)` og én gang under `[data-theme="dark"]` — og de to kunne komme ud af trit. Det skete: `--s1..--s4` manglede i `@media`-blokken, så systemets mørke tilstand fik de lyse seriefarver, der er for mættede på en mørk flade. Den fejl kan ikke opstå i én erklæring. Undtagelsen er `--shadow`, som ikke er en farve og derfor ikke kan rummes i `light-dark()`; mørk tilstand ændrer desuden dens geometri, fordi en skygge på mørk bund skal spredes mere for at kunne ses, så den står stadig to steder. `light-dark()` kræver Chrome 123, Safari 17.5 eller Firefox 120 — alle fra 2024. På en ældre motor falder farverne tilbage til deres startværdier: layout, tekst og ikoner holder, men farvekodningen forsvinder, og siden bliver sort på hvidt.

Tallene er vejledende — en prognose er en prognose, og din terrasse kender du bedre end modellen.

## Filer

```
index.html          markup og sektioner
assets/styles.css   design-tokens, lyst/mørkt tema, responsivt layout
assets/app.js       datahentning, scoring, rendering, demo-data
```
