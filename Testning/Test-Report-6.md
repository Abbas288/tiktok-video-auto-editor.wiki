# Testrapport 6

## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Slutverifiering, deployed compile, Cumulus, stale media, CI/CD och release |
| Miljö lokal | Windows 11, VS Code, PowerShell, Node.js, Expo Web, Chrome |
| Miljö deployed | GitLab CI/CD, Docker, Cumulus, Caddy, compile-server, FFmpeg |
| Testtyp | Automatiserade tester, lintning, typkontroll, manuell systemtestning och deployverifiering |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi |
| Testad version | Slutleverans, v1.0.1 |

## Syfte

Testrapport 6 dokumenterar slutverifieringen av de sista kritiska riskerna innan kursavslut:

1. Deployed app ska kunna kommunicera med compile-servern.
2. Compile-servern ska kunna rendera på Cumulus.
3. Uppladdade scenvideor ska fungera i production-lik miljö.
4. Gamla mediareferenser ska inte förstöra ny editor-session.
5. Dokumentation och release-metadata ska stämma med faktisk kod och deployment.

Rapporten kompletterar Iterationsrapport 10. Iterationsrapporten sammanfattar arbetet, medan denna sida fokuserar på testning.

## Teststrategi

Nedan följer projektets teststrategi och dess användning.

| Testnivå | Användning i projektet |
|----------|------------------------|
| Enhetstestning | Domänlogik, helpers, payload, mediareferenser, validering och renderplan. |
| Komponenttestning | Appens paneler, navbar, projektöversikt, template-guide, exportpanel och video UI. |
| Integrationstestning | Compile-service, HTTP-flöde, payloadvalidering och serverrespons. |
| Manuell E2E systemtestning | Hela flödet i webbläsare och deployed miljö: projekt, scenvideo, compile och export. |
| CI/CD-verifiering | Separata jobb för lint, typecheck och test i app och compile-server. |

Testpyramiden är inte perfekt balanserad än. Basen är starkast med många automatiska tester för isolerad logik. Framtida förbättring efter kursen är fler kontrollerade, automatiska systemtester för hela flöden, exempelvis med Playwright eller liknande.

## Automatiserad verifiering

Här redovisas resultaten från den automatiserade verifieringen.

| Del | Kommando eller jobb | Resultat |
|-----|---------------------|----------|
| App lokalt | `npm run verify` | Pass |
| Compile-server lokalt | `npm run verify` | Pass |
| App CI | `lint_app`, `typecheck_app`, `test_app` | Pass |
| Compile-server CI | `lint_compile_server`, `typecheck_compile_server`, `test_compile_server` | Pass |
| Build | Docker-images för webapp, compile-server och Caddy | Pass |
| Deploy | `deploy_production` via GitLab | Pass |

Kodbasen innehåller både app- och servertester. Det ger bra stöd för regressionstestning, men code coverage mäts inte ännu.

## Code coverage

Code coverage skulle kunna införas senare för att mäta hur stor del av koden som nås av den automatiska testningen. För appen kan Jest användas med coverage-flaggor, och för compile-servern kan Vitest köras med coverage-provider.

Det infördes inte i denna kursdel eftersom slutmålet var att verifiera ett fungerande MVP-flöde, inte att optimera teststatistik. Coverage är ändå relevant som framtida förbättring, särskilt för domänlogik, compile-payload och serverrendering.

## Testresultat

Tabellen nedan visar utfallet för specifika testfall.

| Main issue | Testfall | Resultat | Kommentar |
|------------|----------|----------|-----------|
| #160 | #165, #166 | Pass | Deployed appen använder `/api` och compile-servern ingår i Docker Compose och CI/CD. |
| #167 | #168, #170, #171 | Pass | Compile 500 på Cumulus löstes och verifierades med FFmpeg-rendering i isolerad container. |
| #169 | #161, #162, #163, #164 | Pass | Gamla mediareferenser återställs och compile blockeras tills scener har användbara videor. |
| #172 | Inga separata testfall | Pass | Ren dokumentations- och metadataändring. Verifierad med `git diff`, MR och checklista. |

## Manuell Cumulus-verifiering

Följande steg genomfördes under Cumulus-verifieringen.

| Steg | Resultat |
|------|----------|
| Skapa Docker context mot Cumulus | Pass |
| Bygga compile-server image på Cumulus | Pass |
| Starta isolerad testcontainer på localhost-port | Pass |
| Kontrollera `/health` | Pass |
| Kontrollera `ffmpeg` och `ffprobe` i containern | Pass |
| Skapa testvideo i upload-volymen | Pass |
| Skicka compile-payload med lokal test-URL | Pass |
| Skicka compile-payload med production-lik `/api/assets/videos/...` URL | Pass |
| Kontrollera att renderad MP4 skapades | Pass |
| Rensa testcontainer, volymer, image och payload-filer | Pass |

Det viktigaste testet var production-lik URL. Det bekräftade att servern kan hantera uppladdade scenvideor i Cumulus-scenario.

## Manuell appverifiering

Här presenteras resultaten från appens testade huvudflöden.

| Flöde | Resultat |
|-------|----------|
| Öppna deployed app | Pass |
| Öppna projekt | Pass |
| Ladda upp scenvideor | Pass |
| Se att scener blir godkända | Pass |
| Starta compile | Pass |
| Få renderad videoreferens | Pass |
| Öppna renderad video | Pass |
| Hantera gammal session-state utan att rensa webbplatsdata | Pass |

## Upptäckta/kända avvikelser och begränsningar

Nedan listas projektets kända avvikelser och nuvarande begränsningar.

| Avvikelse | Status | Kommentar |
|-----------|--------|-----------|
| Preview och renderad video är inte pixel-perfect lika | Känd begränsning | Accepteras i MVP. Ska förbättras iterativt. |
| Web och mobil kan skilja sig vid media/export | Känd risk | Webbversionen är huvudleverans i kursen. Mobilrelease görs efter kursen. |
| Compile-servern är inte slutlig produktionsarkitektur | Medveten avgränsning | Den demonstrerar helflödet men ska ersättas eller byggas om efter kursen. |
| Code coverage saknas | Framtida förbättring | Kan läggas till efter kursen när testsviten stabiliserats. |
| Bakgrundsbaserad compile med jobblista saknas | Framtida förbättring | Nuvarande compile är tillräcklig för MVP-demonstration. |

## Slutsats

Slutverifieringen är godkänd. De största riskerna från iteration 9 är hanterade: deployed compile fungerar, gamla scenvideoreferenser återställs och CI/CD-flödet verifierar både app och compile-server.

Automatiska tester fångar mycket av domän- och komponentlogiken, medan den manuella systemtestningen gav det slutliga kvittot på att MVP-flödet faktiskt fungerar i Cumulus-miljön.