---
title: Testrapport 2
---
# Testrapport 2

## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Iteration 5/6, huvudsakligen driftsättning av applikation och versionshantering |
| Miljö (Lokal) | Windows 11, VS Code PowerShell, Docker Desktop 4.55.0, Docker Engine 29.1.3, Chrome |
| Miljö (Server) | Git, Cumulus, Ubuntu 24.04, Docker Engine, Docker Compose |
| Testtyp | Manuell deployment-, webbläsar- och automatiserad enhetstestning, TypeScript-kontroll |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi (författare) |

## Syfte & Scope

Att verifiera appens deploymentflöde under iteration 6. Huvudfokus var issue #35 (Driftsättning på Cumulus med Docker Compose) och issue #41 (HTTPS för Cumulus). Notera att detta utvärderar webbdeployment av Expo-versionen, inte en native mobilrelease.

**Följande verifierades:**

* Expo Web-build (`npx expo export --platform web`).
* Docker-paketering och lokal körning (`http://localhost:8080`).
* Remote deployment till Cumulus (`ssh://cumulus-1dv613`) med Nginx (statiska filer).
* Reverse proxy via Caddy med HTTPS från LNU Campus CA.
* HTTP/HTTPS-routing och säker versionshantering (inga secrets).
* Automatiserade tester (Jest) och typkontroll (TypeScript).

**Utanför scope:** Native release (iOS/Android), `expo-video`, GCS/Supabase-integration, compile-server, CI/CD-pipeline och lasttestning (eng. load testing).

## Testresultat

<table>
<tr>
<th>Test</th>
<th>Issue</th>
<th>Resultat</th>
<th>Kommentar</th>
</tr>
<tr>
<td>

**TC-D1** Lokal Docker-build
</td>
<td>#36</td>
<td>Pass</td>
<td>Imagen byggdes utan fel.</td>
</tr>
<tr>
<td>

**TC-D2** Lokal körning
</td>
<td>#37</td>
<td>Pass</td>
<td>

Appen kördes via Docker Compose (`0.0.0.0:8080->80/tcp`).
</td>
</tr>
<tr>
<td>

**TC-D3** Cumulus-deployment
</td>
<td>#38</td>
<td>Pass</td>
<td>

Byggdes/startades via remote host `ssh://cumulus-1dv613`.
</td>
</tr>
<tr>
<td>

**TC-D4** Säkerhetskontroll
</td>
<td>#39</td>
<td>Pass</td>
<td>Endast deploymentfiler iscensattes. Inga secrets läckte.</td>
</tr>
<tr>
<td>

**TC-D5** HTTPS (Cumulus)
</td>
<td>#42</td>
<td>Pass</td>
<td>

Caddy hämtade certifikat. HTTP omdirigerade till HTTPS (`200 OK`).

`curl.exe -I` gav `200 OK` (före HTTPS-fix).

`curl.exe -k -I` gav `200 OK`.
</td>
</tr>
<tr>
<td>

**TC2.1-TC.26** Jest unit tests
</td>
<td>#1, #26-31</td>
<td>Pass</td>
<td>

`npm test` kördes. 5/5 tester passerade.
</td>
</tr>
<tr>
<td>

**TC1.5** TypeScript
</td>
<td>#24</td>
<td>Pass</td>
<td>

`npx tsc --noEmit` kördes utan fel.
</td>
</tr>
</table>

## Testtfall

### Manuella:

**TC-D1 & TC-D2: Lokal build och körning**

* **Utförande:** `docker compose up --build -d` kördes lokalt.
* **Resultat (Pass):** Docker-imagen byggdes. Containern startade och webbappen kunde nås via `http://localhost:8080`.

**TC-D3: Deployment till Cumulus**

* **Utförande:** `DOCKER_HOST` sattes till `ssh://cumulus-1dv613` och port sattes till 80. Compose startades.
* **Resultat (Pass):** Containern kördes framgångsrikt på Cumulus och returnerade `HTTP/1.1 200 OK` via Nginx.

**TC-D4: Säkerhetskontroll**

* **Utförande:** Statuskontroll av filer inför commit.
* **Resultat (Pass):** Endast `.dockerignore`, `Dockerfile`, `docker-compose.yml` och `nginx.conf` inkluderades. Ingen källkod, `.env` eller nycklar kom med.

**TC-D5: HTTPS och Certifikat (Caddy)**

* **Utförande:** Caddy startades som reverse proxy. `LNU_FTK_Campus_Root_CA` verifierades.
* **Resultat (Pass):** Certifikat hämtades via LNU Campus CA. Anrop mot port 80 gav `308 Permanent Redirect`, och port 443 gav `HTTP/1.1 200 OK`.

### **Automatiska:**

**TC2.1 - TC2.6 (automatiska verifieringar)**

* **Utförande:** `npm test` och `npx tsc --noEmit`.
* **Resultat (Pass):** Domänlogik för template-parsning validerades utan regressioner (5 passerade testfall) och typkontrollen var felfri.

## Spårbarhet

* **#35 (Feature: Cumulus deployment):** TC-D1, TC-D2, TC-D3, TC-D4.
* **#36 (Test: Lokal Docker-build):** TC-D1.
* **#37 (Test: Lokal körning):** TC-D2.
* **#38 (Test: Cumulus deployment):** TC-D3.
* **#39 (Test: Säkerhetskontroll):** TC-D4.
* **#40 (Fix: HTTPS):** TC-D5.
* **#1 (Feature: Inläsning av template JSON):** Relaterade tester/logik TC2.1-TC2.6.
* **#24 (Test: TypeScript och lintning):** TC1.5.

## Insikter

* **Bortkopplad från dev-server:** Appen kan nu byggas statiskt, paketeras i Docker och serveras via Nginx.
* **Säker routing:** Caddy fungerar utmärkt som reverse proxy för att hantera HTTPS via LNU Campus CA, vilket löste avsaknaden av TLS.
* **Miljövariabel-hygien:** Att styra deployment via `DOCKER_HOST` kräver att variabeln rensas lokalt efteråt för att inte oavsiktligt köra dev-kommandon mot produktionsservern.
* **Teststruktur:** Upplägget med separata och länkade test-issues i feature-issues har minskat duplicering och underlättat uppdateringar.

## Kvarstående risker

* Ingen automatiserad CI/CD-pipeline för tester och byggen (aktuellt i iteration 7).
* Kärnflöden (riktig backend, `expo-video`, export) är fortfarande utanför scope.
* Deployment är optimerat för webb men verifierar inte den framtida native-upplevelsen.

## Nästa steg

1. Utvärdera införandet av CI/CD-pipeline för tester och byggen.
2. Testa i Expo Go/mobil när videospelaren implementeras.

## Sammanfattning

Deployment via Docker Compose uppfyller alla krav i issue #35. Införandet av Caddy löste säkerhetskraven (issue #41). MVP:n kan nu paketeras, köras lokalt och driftsättas säkert via HTTPS på `https://cu1223.camp.lnu.se`.