# Slutrapport

## Översikt

| Fält | Innehåll |
|------|----------|
| Projekt | LeTrend Mobile, The TikTok Catalyst |
| Student | Abbas Faeq Hadi |
| Användarnamn | af223qz |
| Kurs | 1DV613 Mjukvaruutvecklingsprojekt |
| Deployment | http://cu1223.camp.lnu.se/ |
| Slutversion | v1.0.1                    // Tags implementerades sent i projektet därav...  |
| Teknik | React Native, Expo, TypeScript, Node.js, Express, FFmpeg, Docker, Caddy, GitLab CI/CD |
| Huvudleverans | Deployed webbversion av template-baserad videoredigeringsapp |
| Viktig dokumentation | Wiki, README, `AI_PROJECT_GUIDE.md`, `ai-context/`, issues, testfall och MR |

## Sammanfattning

LeTrend Mobile började som en vision om en AI-driven TikTok-redigerare för restauranger, caféer och andra serviceverksamheter. Slutresultatet är en fungerande MVP där användaren kan importera eller använda en Template-JSON, lägga in egna scenvideor, redigera centrala template-värden, bygga en compile-payload och rendera en färdig MP4 via compile-servern.

Projektet är inte en komplett produktionseditor. Det är en spårbar, testad och deployed MVP som visar kärnflödet från template till färdig video.

## Vision jämfört med slutlig implementation

Den ursprungliga visionen var bredare än det som hann byggas i kursen. Tanken var en AI-driven app som automatiskt analyserar trendande TikTok-videor och omvandlar råmaterial till trendanpassade videor.

Den slutliga MVP:n fokuserar på den del av kedjan som går att verifiera i kursen:

```text
Template-JSON -> EditSession -> Editor -> egna scenvideor -> compile-payload -> compile-server -> renderad MP4
```

Upstream AI/API ligger utanför mobilappen. I praktiken betyder det att appen inte själv analyserar TikTok-videor via integrerad AI API, utan konsumerar Template-JSON som skapats utanför appen.

## Bedömning mot grundkraven i visionen

Denna tabell sammanfattar hur väl den nuvarande MVP:n uppfyller projektets ursprungliga grundkrav.

| Grundkrav | Bedömning | Kommentar |
|-----------|-----------|-----------|
| BR-1: Omvandla rått videomaterial till färdig kortvideo | Uppfyllt på MVP-nivå | Egna scenvideor kan importeras och exporteras som färdig MP4. |
| BR-2: Minska behovet av manuell videoredigering | Väsentligen uppfyllt | Templates styr scener, text, effekter och ljud. Full AI-automation är framtida arbete. |
| BR-3: Skapa marknadsföringsvideo utan djup redigeringskunskap | Uppfyllt | Mallstyrningen eliminerar helt behovet av avancerad tidslinjeredigering. |
| BR-4: Snabbt arbetsflöde för verksamheter med begränsad tid | Väsentligen uppfylltt | Kärnflödet fungerar. För ökad effektivitet kan appen förslagsvis rekommendera branschspecifika JSON-templates med videoexempel, så att användaren ännu snabbare kan emulera trender. |
| BR-5: Skapa innehåll som känns genuint och relevant | Uppfyllt | Bygger på eget råmaterial. Slutresultatet styrs av användarens egen ambition och kreativitet. |

Slutsatsen är att projektet fortfarande följer visionens riktning, men scope har flyttats från full automation till ett verifierbart template-baserat editorflöde. Det är en rimlig MVP-avgränsning under implementationstadiet.

## Arkitektur och tekniska val

Webbversionen av systemet (Expo Web) är uppdelad i följande ansvarsområden:

| Del | Ansvar |
|-----|--------|
| Expo-app | Projektöversikt, editor, scenvideor, preview, payload och export UI. |
| Domain/Application | Template-validering, EditSession, compile-payload och scene state. |
| Infrastructure | Filval, upload, compile-service och mediareferenser. |
| Compile-server | Payloadvalidering, FFmpeg-rendering och färdig videoreferens. |
| Caddy/Docker | Reverse proxy, `/api`, webapp och backend i Cumulusmiljö. |

Den viktigaste arkitekturprincipen är separation mellan extern Template-JSON, intern EditSession, UI och compile-payload. Det gör systemet mer testbart och enklare att ändra när AI/API-formatet förändras.

## Krav, issues och spårbarhet

Projektet har arbetat med krav som bryts ner till GitLab-issues, acceptanskriterier och testfall. Requirements-sidan hålls kondenserad, medan GitLab-issues innehåller mer detaljer om syfte, testtäckning och checklista.

Spårbarhetskedjan är:

```text
Vision -> krav -> issue -> acceptanskriterier -> testfall -> implementation -> MR -> verifiering
```

Detta blev särskilt tydligt i slutet av kursen. Deployed compile-felet hanterades som egen fix-issue, testades isolerat och stängdes först när Cumulus-verifieringen var godkänd.

## Testning och kvalitet

Teststrategin kombinerar:

* automatiska tester i appen
* automatiska tester i compile-servern
* lint och TypeScript-kontroll
* manuella testfall i GitLab
* systemtestning i deployed Cumulusmiljö
* regressionstestning efter refaktorering

För detaljer, se **Testrapport 4-6**.

Testpyramiden är starkast i basen: ren logik, komponenter och helpers är bäst täckta. Det finns färre systemtester, vilket är rimligt för kursens omfattning men bör förbättras efter kursen.

## Code coverage

Code coverage används inte som formellt mått i slutleveransen. Det betyder inte att testning saknas. Testningen har i stället verifierats genom `npm run verify`, GitLab CI/CD, manuella testfall och Cumulus-test.

Efter kursen kan coverage införas för att mäta hur stor del av appens och serverns kod som nås av automatiska tester. Det skulle ge bättre signaler kring domänlogik, compile-payload, mediahantering och serverrendering.

Coverage ska dock inte bli ett mål i sig. Ett högt coverage-tal garanterar inte att användarflödet fungerar. Det behöver kombineras med systemtestning.

## CI/CD och deployment

Projektets deploymentmodell blev en viktig del av slutleveransen.

Faktiskt flöde:

```text
MR -> verify jobs -> merge to main -> verify jobs -> build Docker images -> manual deploy_production -> Cumulus containers
```

GitLab CI/CD verifierar koden och bygger Docker-images. Därefter uppdateras Cumulus-servern automatiskt via SSH. Tidigare var deployment ett manuellt sidospår där allt gjordes för hand. Nu är processen i stället reproducerbar. Det betyder att systemet gör exakt samma sak vid varje uppdatering.

## Etik och ansvar

Eftersom AI används både i produktvisionen och under utvecklingen krävs strikt verifiering. Detta för att undvika falsk trygghet, förhindra spridning av personuppgifter som kan gömma sig i input-data till AI, och samtidigt säkerställa full transparens kring systemets förmåga.

Projektets etiska ansvar innebär därför att:

* att inte dölja kända begränsningar
* att testa kritiska flöden
* att tydligt hålla isär MVP och produktionsklar lösning
* att granska AI-stödd kod
* att tydligt dokumentera vad appen gör och inte gör

För en mer utvecklad diskussion, se Wiki-sidan **Etiskt förhållningssätt**.

## Kända buggar och begränsningar

Här listas de huvudsakliga begränsningarna och UX-riskerna i den aktuella MVP:n.

| Område | Status | Kommentar |
|--------|--------|-----------|
| Preview skiljer sig från renderad video | Känd begränsning | MVP kräver inte pixel-perfect matchning. Förbättras stegvis/iterativt. |
| Web och mobil kan skilja sig vid export | Känd risk | Webben är kursleveransen. Mobilrelease kräver mer testning. |
| Compile körs inte som bakgrundsjobb | Känd begränsning | Framtida version bör ha jobId, status och separat renderkö. |
| Compile-servern är inte slutlig backendarkitektur | Medveten avgränsning | Visar helflödet men ska ersättas/omarbetas efter kursen. |
| Ingen stabil och långsiktig datalagring | Känd risk | Lösning som Supabase/GCS krävs för persistens. |
| Editor kräver fortfarande skroll | UX-risk | Komprimera paneler, ersätt text med ikoner och anpassa för sensorpaneler/flärpar på mobiler. |

## Framtida utveckling

Följande tabell belyser förbättringsmöligheter för projektets fortsatta utveckling efter kursen.

| Risk / Teknisk skuld | Varför det spelar roll | Första åtgärd |
|----------------------|------------------------|---------------|
| Snabbyggd backend (demonstration) | Svårt att underhålla på sikt | Bryt ut rendering till en separat, asynkron service. |
| Suboptimal FFmpeg-logik i TypeScript | Mognare videoverktyg kan finnas i annat språk | Använd service mellan frontend och Python/FFmpeg-lösning. |
| Snabbt växande komponentmängd | Risk för duplicering | Granska komponentstruktur och återanvänd gemensamma UI-block. |
| Föränderlig Template-JSON | Parser och payload kan gå sönder | Versionera Template-JSON och compile-payload (t.ex. v1, v2). |
| Mobilrelease saknas | Produkten är tänkt som mobilapp | Testa Expo-appen grundligt på fysisk enhet och skapa en releaseplan. |
| Saknad automatisk E2E-testning | Tidskrävande och montont arbete med manuell testning ökar risken för slarv vid trötthet | Implementera Playwright eller motsvarande ramverk för webben. |

## Katalogen ai-context som extra dokumentation

Utöver GitLab Wiki finns `ai-context/` i repot. Den fungerar som kompakt projektminne för framtida utveckling och förklarar bland annat arkitektur, testning, CI/CD, kravmodell och kurskrav.

Om läsaren har ont om tid räcker det att skumma:

* `AI_PROJECT_GUIDE.md`
* `ai-context/04_architecture.md`
* `ai-context/12_wiki_context.md`
* `ai-context/13_cicd_deployment_context.md`

Dessa filer ersätter inte Wikin, men gör det lättare att förstå varför projektet är uppbyggt som det är.

## Slutreflektion

Den viktigaste lärdomen är att ett mjukvaruprojekt inte blir klart bara för att koden kör lokalt. Projektet behövde krav, issues, testfall, CI/CD, deployment, dokumentation och manuell verifiering i rätt miljö.

MVP:n är mindre än den ursprungliga visionen, men mer verklig. Den har ett fungerande flöde, testad appdel, deployed compile-server och tydliga begränsningar. Det gör projektet lättare att fortsätta bygga vidare på efter kursen.