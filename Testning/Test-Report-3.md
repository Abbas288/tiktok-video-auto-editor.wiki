---
title: Testrapport 3
---
## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Iteration 7, editor-MVP och CI/CD |
| Miljö lokal | Windows 11, VS Code PowerShell, Node.js, Expo Web, Chrome |
| Miljö CI/CD | GitLab CI/CD, GitLab Merge Request pipeline, GitLab Container Registry, Cumulus |
| Testtyp | Manuell webbläsartestning, CI/CD-verifiering, automatiserad enhetstestning, lintning och TypeScript-kontroll |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi (författare) |

## Syfte & Scope

Syftet med Testrapport 3 är att verifiera det som byggdes under iteration 7. Fokus låg på att få editorn närmare en fungerande MVP och samtidigt säkra utvecklingsflödet med CI/CD.

Den här rapporten upprepar inte de deploymenttestfallen från Testrapport 2 som redan kontrollerade lokal Docker-build, lokal Docker Compose-körning, grundläggande Cumulus-deployment, säkerhetskontroll och HTTPS. Den här rapporten fokuserar på nya och uppdaterade sprint-issues.

Följande verifierades:

* Videospelaren laddar källvideon i editorn.
* Ogiltig eller trasig video-URL hanteras utan appkrasch.
* Tidslinjen renderar scener kronologiskt och kan scrollas horisontellt.
* Tidslinjen hanterar tom scenlista säkert.
* Klick på scenblock hoppar videon till rätt starttid.
* Upprepade scenbyten håller videospelare och aktiv scen synkade.
* Textöverlagringar visas och döljs vid rätt uppspelningstid.
* Text renderas med rätt stil, position och marginaler.
* Textoverlay-edge cases hanteras utan krasch.
* Fullscreen bevarar textöverlagringar ovanpå videon.
* Textöverlagringar kan markeras och redigeras.
* Textändringar sparas som utkast och överlever att editorn öppnas igen.
* Browser-refresh tar inte bort sparade textutkast.
* Fullscreen fungerar som förhandsvisning och blockerar textredigering.
* Go back fungerar även vid direktnavigering till ogiltigt template-id.
* Scenbaserade filter kan ändras, sparas, resetas och hållas scenspecifika.
* GitLab CI/CD verifierar Merge Requests.
* Docker-image byggs och sparas i registry.
* Deployflödet kan uppdatera appen på Cumulus.

Obs! Mobil-release, export/backend-rendering, lasttestning samt avancerade videoeffekter faller utanför scope för denna sprint.

## Testning

Testningen gjordes både manuellt och automatiskt. Den manuella testningen användes främst för att kontrollera editorflöden, visuell rendering, fullscreen-beteende, drag-and-drop, utkastlagring och CI/CD-flöden. Den automatiska testningen användes för att kontrollera domänlogik, statehantering, edge cases och kodkvalitet.

### Testresultat

| Test | Spårbarhet: Test och tillhörande feature | Resultat | Kommentar |
|------|------------------------------------------|----------|-----------|
| TC-V1 Videon laddas och kan spelas upp i editorn | #44, #2 | Pass | Videospelaren laddade källvideon från editor-state och kunde startas och pausas. |
| TC-V2 Ogiltig video-URL kraschar inte appen | #45, #2 | Pass | Felhantering visades utan att appen kraschade. |
| TC-T1 Tidslinjen renderar scener kronologiskt och går att scrolla | #46, #3 | Pass | Scener visades i en horisontell tidslinje i kronologisk ordning. |
| TC-T2 Tidslinjen hanterar tom scenlista säkert | #47, #3 | Pass | Tomt läge visades utan krasch. |
| TC-S1 Videon hoppar till rätt starttid vid klick på scen | #48, #4 | Pass | Klick på andra scenen flyttade videon till scenens starttid och markerade rätt aktiv scen. |
| TC-S2 Upprepade klick på olika scener synkar spelaren korrekt | #49, #4 | Pass | Upprepade scenbyten fungerade utan fördröjning, krasch eller tappad synk. |
| TC-O1 Text visas och döljs synkroniserat med videons tid | #50, #5 | Pass | Textöverlagringar syntes inom sina tidsfönster. |
| TC-O2 Text renderas med rätt stil och position ovanpå videon | #51, #5 | Pass | Text låg ovanpå videon och följde mallens färg, storlek, stil och position. |
| TC-O3 Hantering av extremt långa textsträngar | #52, #5 | Pass | Långa texter hanterades utan krasch och utan att spräcka layouten. |
| TC-O4 Hantering av tomma textsträngar | #53, #5 | Pass | Tomma textsträngar gav inga renderingfel. |
| TC-O5 Flera överlappande textöverlagringar | #54, #5 | Pass | Flera overlays kunde renderas samtidigt. |
| TC-O6 Återgivning av specialtecken och emojis | #55, #5 | Pass | Unicode och emojis kunde visas utan trasiga symboler. |
| TC-O7 Fullscreen bevarar text-overlays på video | #56, #5 | Pass | Textöverlagringar fortsatte visas i fullskärm. |
| TC-E1 Redigera textinnehåll, färg och storlek uppdaterar vyn direkt | #57, #6 | Pass | Texten uppdaterades direkt och markerades när den var vald. |
| TC-E2 Dra-och-släpp uppdaterar textens position säkert | #58, #6 | Pass | Text kunde flyttas inom videoytan och positionen sparades säkert. |
| TC-E3 Utkast överlever att editorn stängs och öppnas igen | #59, #6 | Pass | Textändringar fanns kvar när projektet öppnades igen. |
| TC-E4 Utkast överlever browser-refresh | #60, #6 | Pass | Sparade textändringar fanns kvar efter refresh. |
| TC-E5 Fullscreen fungerar som förhandsvisning och blockerar textredigering | #61, #6 | Pass | Text syntes i fullskärm men kunde inte redigeras där. |
| TC-B1 Go back fungerar vid ogiltigt template-id | #33 | Pass | Go back skickade användaren till startsidan även när routerhistorik saknades. |
| TC-C1 Merge Request verifieras automatiskt med verify-steget | #63, #62 | Pass | verify_app körde lintning, TypeScript-kontroll och tester. |
| TC-C2 Docker-image byggs och sparas i registret vid merge till main | #65, #62 | Pass | build_container byggde image och kopplade den till GitLab Container Registry. |
| TC-C3 Appen uppdateras på Cumulus vid deploy-steget | #66, #62 | Pass | deploy_production kunde användas för att uppdatera containern på Cumulus. |
| Automatiska tester | Flera (se repo i katalogen "My IDV613 project") | Pass | `npm run verify` körde lint, typecheck och Jest-tester utan fel. |

### Manuella tester:

Detaljer för de manuella testerna nås via respektive issuenummer som länkar till Test-case-sidan på GitLab. För att följa DRY-principen och undvika dubbeldokumentation kopieras inte testfallens innehåll in här.

### Automatiska tester.

Följande kommando kördes lokalt:

```powershell
npm run verify
```

Detta kör:

```powershell
npm run lint
npm run typecheck
npm test
```

**Resultat:** Pass

De automatiska testerna täcker bland annat:

* template-parsning
* videorelaterad state
* text overlay timing
* text overlay edge cases
* overlay positioning
* edit session state
* draft storage

## Insikter

* Editorn behövde testas som ett sammanhängande flöde, inte bara som isolerade komponenter.
* Video, tidslinje och overlays är starkt beroende av korrekt tidssynkning.
* Textöverlagringar krävde både automatiska tester och manuell visuell kontroll.
* Fullscreen är inte bara en visuell detalj. Det påverkar hur användaren får interagera med overlays.
* Utkastlagring är viktig för att redigeringen ska kännas trygg.
* CI/CD gör arbetsflödet säkrare eftersom kontrollerna körs innan ändringar går in i `main`.

## Problem och lösningar

Ett problem var att textöverlagringar behövde fungera både i normal editorvy och i fullscreen. Lösningen blev att behandla hela videoytan som ett gemensamt stage, där video, overlays och kontroller ligger i separata lager.

Ett annat problem var att drag-and-drop kunde störa scrollning och state-uppdateringar. Lösningen blev att låta komponenten hantera live-rörelsen lokalt och uppdatera global edit session först när användaren släpper texten.

Ett tredje problem var att CI/CD-testningen lätt kunde blandas ihop med tidigare deploymenttestning. Därför avgränsas den här rapporten till nya pipeline-steg, Docker-image i registry och deployflödet från GitLab CI/CD. Tidigare lokal Docker- och HTTPS-testning upprepas inte.

## Slutsats

Samtliga testfall i denna rapport är godkända. Iteration 7 tog appen närmare en fungerande MVP genom att editorn nu har video, tidslinje, scenhopp, textöverlagringar, interaktiv textredigering, utkast.

Kvarstående arbete är främst att genomföra bredare QA, koppla redigeringsdata till framtida export/compile-payload och säkerställa att MVP:n är stabil nog för slutpresentation och vidareutveckling.