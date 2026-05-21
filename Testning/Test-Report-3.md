---
title: Testrapport 3
---
# Testrapport 3

## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Iteration 7, CI/CD-pipeline och scenbaserade videofilter |
| Miljö (Lokal) | Windows 11, VS Code PowerShell, Node.js, Expo Web, Chrome |
| Miljö (CI/CD) | GitLab CI/CD, GitLab Merge Request pipeline, GitLab Container Registry |
| Testtyp | Manuell webbläsartestning, CI/CD-verifiering, automatiserad enhetstestning, lintning och TypeScript-kontroll |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi (författare) |

## Syfte & Scope

Att verifiera det som byggdes under iteration 7. Fokus låg på två delar:

* GitLab CI/CD-pipeline för att automatiskt kontrollera kodkvalitet vid Merge Request.
* Scenbaserade visuella filter i editorn, där användaren kan ändra ljusstyrka, kontrast, zoom och zoomfokus för vald scen.

Den här rapporten upprepar inte de deploymenttestfall som redan togs upp i Testrapport 2. Lokal Docker-build, lokal Docker Compose-körning, Cumulus-deployment, säkerhetskontroll och HTTPS-testning behandlades där. Den här rapporten fokuserar därför på den nya CI/CD-strukturen och på nya editorfunktioner.

**Följande verifierades:**

* GitLab CI/CD-pipeline körs vid Merge Request.
* Verify-steget kör lintning, TypeScript-kontroll och Jest-tester.
* Docker-image kan byggas i CI-flödet efter godkänd verifiering.
* Ljusstyrka, kontrast och zoom kan ändras för vald scen.
* Zoomfokus kan flyttas genom att dra i den inzoomade videoytan.
* Filter påverkar endast scenen där de är inställda.
* Filterändringar sparas som utkast.
* Reset återställer scenens filter.
* Kodens struktur håller isär UI, state och domänlogik.

**Utanför scope:** Native release (iOS/Android), backend-rendering med FFmpeg, export av färdig video, avancerad färggradering, keyframes, animerade filterövergångar och lasttestning.

## Testresultat

| Test | Issue | Resultat | Kommentar |
|------|-------|----------|-----------|
| **TC-C1** Merge Request pipeline | #63, #62 | Pass | Verify-steget kördes i pipeline. Lintning, TypeScript-kontroll och Jest-tester används som kvalitetsgrind innan merge. |
| **TC-C2** Docker-image i CI | #65, #62 | Pass | Docker-image kunde byggas i CI-flödet efter godkänd verifiering. |
| **TC-C3** CI/CD-deployflöde | #66, #62 | Pass | Deployflödet kunde användas från GitLab CI/CD. Själva Cumulus- och HTTPS-detaljerna upprepas inte här eftersom de redan testades i Testrapport 2. |
| **TC-F1** Ändra ljusstyrka, kontrast, zoom och zoomfokus | #67 | Pass | Filterkontrollerna uppdaterade previewen och zoomfokus kunde flyttas genom dragning inom videoytan. |
| **TC-F2** Filter påverkar endast vald scen | #68 | Pass | Filter syntes under första scenen och försvann när videon gick vidare till andra scenen. |
| **TC-F3** Filterändringar sparas som utkast | #69 | Pass | Ändrade filtervärden fanns kvar när projektet öppnades igen. |
| **TC-F4** Reset återställer filter | #70 | Pass | Reset återställde ljusstyrka, kontrast, zoom och zoomfokus för scenen. |
| **Automatiska tester** | Flera | Pass | `npm run verify` körde lint, typecheck och Jest-tester utan fel. |

## Testfall

### Manuella

### TC-C1: Merge Request pipeline verifierar kodkvalitet

**Kravkoppling:** CI/CD-pipeline för kodkvalitet vid Merge Request.

**Förutsättning:** En feature branch finns och en Merge Request har skapats.

**Steg:**

1. Pusha branchen till GitLab.
2. Öppna Merge Request.
3. Kontrollera att pipelinen startar.
4. Kontrollera att verify-steget kör lintning.
5. Kontrollera att verify-steget kör TypeScript-kontroll.
6. Kontrollera att verify-steget kör Jest-tester.

**Förväntat resultat:** Pipelinen körs automatiskt. Om lint, typecheck eller test misslyckas ska pipelinen markeras som misslyckad.

**Faktiskt resultat:** Verify-steget kördes och kontrollerna passerade.

**Status:** Pass

**Kommentar:** Detta gör att `main` skyddas bättre än tidigare. Det räcker inte längre att koden fungerar lokalt, utan den måste också passera projektets automatiska kontroller.

---

### TC-C2: Docker-image byggs i CI-flödet

**Kravkoppling:** CI/CD-pipeline ska kunna bygga applikationen som Docker-image.

**Förutsättning:** Verify-steget är godkänt.

**Steg:**

1. Kör pipeline i GitLab.
2. Kontrollera att build-steget startar efter verify.
3. Kontrollera att Docker-image byggs utan fel.
4. Kontrollera att imagen kan kopplas till GitLab Container Registry.

**Förväntat resultat:** Docker-image byggs utan fel och kan användas som deploybar artefakt.

**Faktiskt resultat:** Docker-image kunde byggas i CI-flödet.

**Status:** Pass

**Kommentar:** Detta test är nytt för iteration 7. Själva lokala Docker-testningen från föregående rapport upprepas inte här.

---

### TC-C3: CI/CD-flödet kan användas för deployment

**Kravkoppling:** CI/CD-pipeline ska kunna stödja deployment efter godkänd verifiering och build.

**Förutsättning:** Verify och build är godkända.

**Steg:**

1. Kör deployment-steget i GitLab CI/CD.
2. Kontrollera att deploy-jobbet startar.
3. Kontrollera att flödet använder den byggda imagen.
4. Kontrollera att deployment-steget avslutas utan fel.

**Förväntat resultat:** Deployment-steget går igenom utan fel och använder den image som byggts i pipelineflödet.

**Faktiskt resultat:** Deployflödet kunde användas från CI/CD.

**Status:** Pass

**Kommentar:** Detta test kontrollerar CI/CD-kopplingen. Cumulus-detaljerna testades redan i Testrapport 2 och tas därför inte upp på nytt.

---

### TC-F1: Ändra ljusstyrka, kontrast och zoom för vald scen

**Kravkoppling:** Användaren ska kunna ändra visuella filter för vald scen.

**Förutsättning:** Appen körs och "The Bunny and the Butterfly" är inläst i editorn.

**Steg:**

1. Välj första scenen i tidslinjen.
2. Öka ljusstyrkan med filterkontrollen.
3. Öka kontrasten med filterkontrollen.
4. Zooma in lite med filterkontrollen.
5. Dra inom videoklippets kanter för att flytta fokuset till en ny position.
6. Spela videon inom den första scenens tidsintervall.

**Förväntat resultat:** Videon blir ljusare, mer kontrastrik och lätt inzoomad när första scenen spelas upp. Det valda zoomfokuset används, vilket gör att videon fokuserar på den del av klippet som användaren dragit fram. Ändringen syns i previewen utan att appen kraschar.

**Faktiskt resultat:** Filterändringarna syntes direkt i previewen. Zoomfokus kunde flyttas och appen kraschade inte.

**Status:** Pass

**Kommentar:** Detta test var viktigast för själva editorfunktionen, eftersom det testar både filterkontroller och interaktiv zoompositionering.

---

### TC-F2: Filter påverkar endast vald scen

**Kravkoppling:** Filter ska vara scenspecifika och inte globala.

**Förutsättning:** Första scenen har ändrade filtervärden och andra scenen har standardvärden.

**Steg:**

1. Spela videon från början.
2. Observera videons utseende under första scenen.
3. Spola eller låt videon gå vidare till andra scenen.
4. Observera videons utseende under andra scenen.

**Förväntat resultat:** Filtereffekterna syns under första scenen men försvinner när videon går in i andra scenen. Andra scenen påverkas inte av första scenens filter.

**Faktiskt resultat:** Filtren tillämpades bara inom den scen där de hade ställts in.

**Status:** Pass

**Kommentar:** Detta test minskade risken att implementationen av misstag gjorde filter globala för hela videon.

---

### TC-F3: Filterändringar sparas som utkast

**Kravkoppling:** Filtervärden ska sparas i aktiv session och finnas kvar när projektet öppnas igen.

**Förutsättning:** En scen har fått ändrade filtervärden, till exempel högre ljusstyrka, högre kontrast, zoom och ändrat zoomfokus.

**Steg:**

1. Lämna editorn och gå tillbaka till startsidan.
2. Öppna samma projekt igen.
3. Spela videon fram till scenen där filtren ändrades.

**Förväntat resultat:** Scenen visar tidigare filterändringar. Appen laddar det sparade utkastet och återställer inte originalvärdena.

**Faktiskt resultat:** Filterändringarna fanns kvar när projektet öppnades igen.

**Status:** Pass

**Kommentar:** Detta verifierar att funktionen inte bara fungerar visuellt i stunden, utan också sparas i redigeringsflödet.

---

### TC-F4: Reset återställer scenens filter

**Kravkoppling:** Användaren ska kunna återställa filter för vald scen.

**Förutsättning:** En scen har ändrade filtervärden.

**Steg:**

1. Välj scenen med ändrade filter.
2. Klicka på reset-knappen för scenfilter.
3. Spela videon inom scenens tidsintervall.

**Förväntat resultat:** Scenen återgår till standardutseende. Ljusstyrka och kontrast är tillbaka till normal nivå, zoom är återställd och zoomfokus används inte längre för scenen.

**Faktiskt resultat:** Scenen återgick till standardutseende efter reset.

**Status:** Pass

**Kommentar:** Reset behövs för att användaren ska kunna backa från en misslyckad visuell ändring utan att behöva ladda om projektet.

## Automatiska tester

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
* scene effects
* zoom pan-beräkningar
* edit session state
* overlay positioning
* playback time formatting
* active scene lookup
* draft storage

## Spårbarhet

* **#62 (Feature: CI/CD-pipeline):** TC-C1, TC-C2, TC-C3.
* **#63 (Test: Merge Request pipeline):** TC-C1.
* **#65 (Test: Docker-image i CI):** TC-C2.
* **#66 (Test: CI/CD-deployflöde):** TC-C3.
* **#67 (Test: Filterkontroller och zoomfokus):** TC-F1.
* **#68 (Test: Filter påverkar endast vald scen):** TC-F2.
* **#69 (Test: Filterändringar sparas som utkast):** TC-F3.
* **#70 (Test: Reset av filter):** TC-F4.

## Insikter

* CI/CD gör projektets arbetsflöde mer professionellt eftersom kontrollerna körs innan ändringar går in i `main`.
* Filterfunktionen behövde testas mot scenmodellen, inte bara mot UI:t. Det viktigaste var att säkerställa att första scenens filter inte läcker över till nästa scen.
* Zoom blev mer användbar när användaren kunde dra fokuset, istället för att alltid zooma mot mitten.
* Separationen mellan video, overlays och state var viktig. Om videozoom hade påverkat overlay-lagret hade det skapat fel i editorn.
* Automatiska tester behövdes särskilt för domänlogiken, eftersom små ändringar i zoomvärden, normaliserade positioner och scene effects snabbt kan skapa svårupptäckta fel.

## Problem och lösningar

Ett problem var att zoom först riskerade att bara bli en enkel förstoring av mitten av videon. Det hade fungerat tekniskt, men inte varit särskilt användbart för videoredigering. Lösningen blev att spara zoomfokus som normaliserade koordinater (`positionX` och `positionY`) och låta användaren dra den inzoomade videoytan.

Ett annat problem var att testfallen behövde uppdateras när zoomfokus lades till. TC-F1 ändrades därför så att det inte bara testar ljusstyrka, kontrast och zoom, utan också att fokus kan flyttas inom videoklippet.

Det fanns också en risk att CI/CD-testningen skulle blandas ihop med deploymenttestningen från Testrapport 2. Därför avgränsas denna rapport till CI/CD-flödet och upprepar inte de gamla Docker- och HTTPS-testfallen.

## Slutsats

Samtliga testfall i denna rapport är godkända. CI/CD-pipelinen fungerar som kvalitetsgrind och de scenbaserade filtren fungerar i editorn. Användaren kan ändra ljusstyrka, kontrast, zoom och zoomfokus för en vald scen. Ändringarna visas direkt i previewen, påverkar inte andra scener och sparas som utkast.

Funktionen är redo att räknas som klar för iteration 7. Kvarstående arbete är främst att koppla dessa editorändringar till framtida export/compile-payload och att genomföra bredare QA inför slutleverans.