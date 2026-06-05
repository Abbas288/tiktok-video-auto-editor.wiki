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

Testrapport 6 dokumenterar slutverifieringen inför kursavslut. Fokus ligger på att kontrollera att MVP-flödet fungerar och att kända risker är hanterade.

## Teststrategi

- Enhetstest: ren domänlogik.
- Komponenttest: viktiga UI-flöden.
- Integrationstest: app-logik, repository, compile-service.
- Systemtest: deployed app och compile-server.
- Defect testing: kontrollerat provocerade fel.

Testpyramidens mitt bör byggas ut efter kursen med fler integrationstester. Appen har många unit- och komponenttester, men kritiska flöden som media, compile och export bör testas mer sammanhängande.

## Automatiserad verifiering

Här redovisas resultaten från den automatiserade verifieringen.

| Del | Kommando | Resultat |
|-----|----------|----------|
| App | `npm run verify` | Pass |
| Compile-server | `npm run verify` | Pass |
| GitLab CI | lint, typecheck, test | Pass |
| Build/deploy | Docker och Cumulus | Pass |

Kodbasen innehåller både app- och servertester. Det ger bra stöd för regressionstestning, men code coverage mäts inte ännu.

## Slutlig QA

Enligt wikisidan **Quality Assurance** ska kvalitet inte bara mätas med gröna tester. Slutlig QA omfattade därför:

- krav mot testfall
- regressionstest av tidigare features
- deployed Cumulus-test
- manuell genomgång av kritiska flöden
- kontroll av felhantering
- kontroll av kända begränsningar

## Code coverage

Code coverage används inte som ett formellt mått i slutleveransen. Slutmålet var att verifiera ett fungerande MVP-flöde, inte att optimera teststatistik. Det betyder dock inte att testning saknas; systemet har i stället verifierats löpande genom `npm run verify`, GitLab CI/CD, manuella testfall och Cumulus-test.

Som en framtida förbättring kan code coverage införas för att mäta exakt hur stor del av koden som nås av den automatiska testningen. Rent tekniskt kan detta lösas genom att använda Jest med coverage-flaggor för appen, och Vitest med en coverage-provider för compile-servern. Detta skulle ge tydligare kvalitetssignaler, särskilt vad gäller kritisk domänlogik, compile-payload, mediahantering och serverrendering.

Samtidigt bör coverage inte bli ett mål i sig. Ett högt coverage-tal garanterar inte automatiskt att användarflödet fungerar i praktiken, varför mätvärdet alltid måste kombineras med systemtestning.

## Testresultat

Tabellen nedan visar utfallet för specifika testfall.

| Main issue | Testfall | Resultat | Kommentar |
|------------|----------|----------|-----------|
| #160 | #165, #166 | Pass | Deployed appen använder `/api` och compile-servern ingår i Docker Compose och CI/CD. |
| #167 | #168, #170, #171 | Pass | Compile 500 på Cumulus löstes och verifierades med FFmpeg-rendering i isolerad container. |
| #169 | #161, #162, #163, #164 | Pass | Gamla mediareferenser återställs och compile blockeras tills scener har användbara videor. |
| #172 | Inga separata testfall | Pass | Ren dokumentations- och metadataändring. Verifierad med `git diff`, MR och checklista. |
| #185 | TC-E2E-FINAL | Pass | Hela MVP-flödet verifierades i den driftsatta miljön. Detta inkluderar import av template, mediauppladdning, preview, kompilering och uppspelning av renderad video, samt korrekt hantering av inaktuell media-state utan krasch. |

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

## Kända begränsningar

Nedan listas projektets kända begränsningar.

| Begränsning | Åtgär |
|-------------|-------|
| Preview matchar inte renderad video perfekt | Förbättra render-kontraktet senare. |
| Inga E2E-tester är automatiserade | Inför Playwright efter kursen. |
| Frontend-tester tar ibland lång tid (4-7.5s) | Identifiera och minska långsamma tester. |
| Code coverage saknas | Läggas till efter kursen när testsviten stabiliserats. |
| Web och mobil kan skilja sig vid media/export | Webbversionen är huvudleverans i kursen. Mobilrelease görs efter kursen. |
| Lokal/containerbaserad mediahantering | Inför säker molnlagring senare. |
| Bakgrundsbaserad compile med jobblista saknas | Planerar på att implementera detta, men nuvarande compile är tillräcklig för MVP-demonstration. |

## Slutsats

MVP:n är verifierad utifrån kursens förväntningar och alla viktiga risker inför överlämning är åtgärdade. För framtida kvalitetssäkring rekommenderas fler integrationstester, E2E-tester med Playwright samt mätning av code coverage.