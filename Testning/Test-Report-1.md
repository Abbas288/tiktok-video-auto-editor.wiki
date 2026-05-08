---
title: Testrapport 1
---
# Testrapport

## Övergripande Information

<table>
<tr>
<td>

**Field**
</td>
<td>

**Value**
</td>
</tr>
<tr>
<td>

**Version/Commit**
</td>
<td>

Iteration v5 (Issue #1: `3f04ba2`, Branch: `issue-1-template-editorstate` + bugfix)
</td>
</tr>
<tr>
<td>

**Test environment**
</td>
<td>Windows 11, VS Code, Node.js, Expo (Web/Android), Jest</td>
</tr>
<tr>
<td>

**Test type**
</td>
<td>Manual testing (Browser) & Automated Unit testing (Jest)</td>
</tr>
<tr>
<td>

**Test object**
</td>
<td>The TikTok Catalyst (LeTrend Mobile)</td>
</tr>
<tr>
<td>

**Tester**
</td>
<td>Abbas Faeq Hadi</td>
</tr>
</table>

## Mål

Målet med denna testrapport är att dokumentera verifieringen av systemkraven för inläsning av template-data och etableringen av appens `EditSession` (Issue #1). Fokus låg på att säkerställa att appens arkitektoniska kärnflöde fungerar stabilt innan media-features integreras.

I denna iteration testades framför allt att:

* Applikationen startar och sidorna laddas (Home, Editor, Preview).
* Att navigationen med Expo Router fungerar korrekt.
* Hantering av ogiltiga ID:n och felaktig data (Edge cases/Defect testing).
* Mock-data hämtas korrekt via ett asynkront repository-mönster.
* Parsning och strikt typvalidering av okänd JSON-indata (Template-JSON).
* Zustand-store populeras korrekt med vald template och aktiv scen.

---

## Spårbarhet

Testfallen är direkt härledda från systemkraven (SR), de funktionella kraven (FR) och de icke-funktionella kraven (NFR) som definierades `ai-context\11_mvp_requirements.md`.

`Issue #1: Läsa in template-data och skapa grund för editorstate ├─ FR1 Appen ska visa en startsida │ └─ TC1.1 Home route renders template list ├─ FR2 / SR2 Appen ska bygga en EditSession och navigera │ ├─ TC1.2 Template loads into EditSession │ ├─ TC1.3 Editor route opens with template id │ └─ TC2.6 EditSession stores active scene ├─ FR3 Appen ska kunna navigera till preview-route │ └─ TC1.4 Preview route opens with template id ├─ FR5 Hantera ogiltigt id utan krasch │ └─ TC1.6 Invalid template id does not crash app ├─ NFR1 Koden ska vara typad utan "any" │ └─ TC1.5 TypeScript and lint pass └─ SR1 Läsa in och validera Template-JSON via domänlogik ├─ TC2.1 Valid Template-JSON is parsed ├─ TC2.2 Missing scenes is rejected ├─ TC2.3 Empty scenes array is handled ├─ TC2.4 Negative duration is rejected └─ TC2.5 Invalid sourceVideoUrl is handled`

---

## Testplan

Denna iteration använder en kombination av manuella och automatiserade tester.

<table>
<tr>
<td>

**Aspect**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>

**Testing tools**
</td>
<td>Jest (enhetstester), Expo Web (manuella tester), ESLint/TSC</td>
</tr>
<tr>
<td>

**Automated testing**
</td>
<td>

**Ja.** Ramverk: _Jest_. Används uteslutande för att testa domänlagret (`parseTemplate.ts` där affärslogik och datavalidering sker.
</td>
</tr>
<tr>
<td>

**Manual testing**
</td>
<td>

**Ja.** Används för att _Validation Testing_ av UI, navigation (Expo Router) och UX-flöde i webbläsaren.
</td>
</tr>
<tr>
<td>

**Untested parts**
</td>
<td>

Videouppspelning (`expo-video`) och backend-koppling (Compile-server/FFmpeg) är ur scope för denna iteration och testas senare.
</td>
</tr>
</table>

---

## Täckning

Tabellen visar vilka övergripande kravkategorier varje testfall täcker.

<table>
<tr>
<td>

**Test**
</td>
<td>

**SR1 (Validera JSON)**
</td>
<td>

**SR2/FR2 (EditSession/Routing)**
</td>
<td>

**FR1 (Home)**
</td>
<td>

**FR5 (Felhantering ID)**
</td>
<td>

**NFR1 (TypeScript/Lint)**
</td>
</tr>
<tr>
<td>

**TC1.1**
</td>
<td></td>
<td></td>
<td>

:white_check_mark:
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>

**TC1.2 - 1.4**
</td>
<td></td>
<td>

:white_check_mark:
</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>

**TC1.5**
</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>

:white_check_mark:
</td>
</tr>
<tr>
<td>

**TC1.6**
</td>
<td></td>
<td></td>
<td></td>
<td>

:white_check_mark:
</td>
<td></td>
</tr>
<tr>
<td>

**TC2.1 - 2.6**
</td>
<td>

:white_check_mark:
</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

---

## Testresultat

### 1. Manuella tester (UI & Routing)

Genomfördes i webbläsaren via `npx expo start --web`.

<table>
<tr>
<td>

**Test**
</td>
<td>

**Issue**
</td>
<td>

**Result**
</td>
<td>

**Comment**
</td>
</tr>
<tr>
<td>

**TC1.1**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>Startsidan laddades korrekt. Rubrik och template-kort ("The Bunny and the Butterfly") med rätt antal scener (2) visas från mockdata.</td>
</tr>
<tr>
<td>

**TC1.2**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>

Klick på kortet populerar `useEditSession` och byter vy.
</td>
</tr>
<tr>
<td>

**TC1.3**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>

Editor-route (`/editor/[id]`) öppnas. Videospelar-placeholder och scenlista renderas korrekt baserat på state.
</td>
</tr>
<tr>
<td>

**TC1.4**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>

_Initialt Fail._ Expo Route Groups `(editor)` och `(preview)` dolde URL-strukturerna. Mapparna omstrukturerades för att synas i URL:en, därefter passerade testet.
</td>
</tr>
<tr>
<td>

**TC1.5**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>

`npm run lint:fix` och `npx tsc --noEmit` passerade utan varningar. Inga `any`-typer används.
</td>
</tr>
<tr>
<td>

**TC1.6**
</td>
<td>#1</td>
<td>

:white_check_mark: Pass
</td>
<td>

Ett ogiltigt ID fångas upp i editorn och visas i rätt fallback-state. <span dir="">_Initial fail på "Go back"-knappen_ vid direktnavigering i webbläsaren då historikstacken var tom.</span> Logiken justerades med `router.canGoBack()` för en fallback till startsidan, varefter testet passerade.
</td>
</tr>
</table>

### 2. Automaterade tester (Domain-logik)

Till skillnad från UI-testerna användes Jest för att köra isolerade enhetstester på dataparsern.

<table>
<tr>
<td>

**Test**
</td>
<td>

**Svit**
</td>
<td>

**Result**
</td>
<td>

**Comment**
</td>
</tr>
<tr>
<td>

**TC2.1**
</td>
<td>parseTemplate</td>
<td>

:white_check_mark: Pass
</td>
<td>Validerar att en korrekt formaterad Template-JSON (mockBunnyTemplate) accepteras.</td>
</tr>
<tr>
<td>

**TC2.2 & 2.6**
</td>
<td>parseTemplate</td>
<td>

:white_check_mark: Pass
</td>
<td>

_Defect testing:_ Avsaknad av obligatoriska fält nekas säkert.
</td>
</tr>
<tr>
<td>

**TC2.3**
</td>
<td>parseTemplate</td>
<td>

:white_check_mark: Pass
</td>
<td>

Testade scenariot med tomma listor (`scenes: []`). Beslut togs att tillåta det, varpå parsern och UI:t uppdaterades för att hantera "empty states" utan att krascha.
</td>
</tr>
<tr>
<td>

**TC2.4**
</td>
<td>parseTemplate</td>
<td>

:white_check_mark: Pass
</td>
<td>

Avvisar orimliga tidsvärden (t.ex. negativ `durationSeconds`).
</td>
</tr>
<tr>
<td>

**TC2.5**
</td>
<td>parseTemplate</td>
<td>

:white_check_mark: Pass
</td>
<td>Tomma listor hanteras gracefully (returnerar en tom array utan att krascha .map-funktioner).</td>
</tr>
</table>

---

## Reflektion (resultat och förbättringar)

Testningen visar att plattformen i nuläget fungerar som en stabil första version av appens arkitektoniska kärna. Navigationen och tillståndshanteringen fungerar och vi har säkrat att data rör sig från mock-källan, genom validering, in i vårt Zustand-state och slutligen ut i användargränssnittet. Genom att ha en test-driven approach under utveckling kunde flera arkitektur-buggar identifieras och åtgärdas inom samma iteration:

**Viktiga lärdomar från testningen:**

* **Routing-konflikter identifierades:** Det manuella testet **TC1.4** avslöjade att arkitekturen med Expo Routers "Route Groups" orsakade en URL-krock mellan Editor och Preview. Detta löstes genom att justera de berörda mapparna.
* **Navigations-edge cases:** Testet **TC1.6** visade att en tillbakaknapp som bygger blint på `router.back()` fallerar om användaren navigerar direkt till en ogiltig länk via adressfältet. Detta åtgärdades under testningens gång genom en villkorsstyrd fallback till startsidan.
* **Robust domänlogik:** Genom separation of concerns bröts `parseTemplate`-funktionen ut till domänlagret. Vi kunde därmed skriva 6 automatiska Jest-tester för att simulera trasig indata. Detta fungerar nu som ett skyddsnät (regressionstestning) inför framtida ändringar.
* **Hantering av Empty States:** TC2.3 tvingade fram ett designbeslut gällande tomma listor. Appen kraschar inte på tom data, utan renderar en snygg `ListEmptyComponent` för användaren.

**Förbättringspunkter inför nästa iteration:**

1. Uppspelningen av källvideon från mock-datan kunde inte testas eftersom `<VideoPlayerPlaceholder />` fortfarande används. I nästa sprint är huvudfokuset att integrera `expo-video` och knyta samman tidslinjen med videospelarens uppspelningstid.