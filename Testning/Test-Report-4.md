---
title: Testrapport 4
---
# Testrapport 4

## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Iteration 8, automatiserad testning, ljudkontroller, refaktorering och scenövergångar |
| Miljö lokal | Windows 11, VS Code PowerShell, Node.js, Expo Web, Chrome |
| Miljö CI/CD | GitLab CI/CD, Merge Request pipeline, npm run verify |
| Testtyp | Manuell webbläsartestning, regressionstestning, automatiserade enhetstester, komponenttester, lintning och TypeScript-kontroll |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi |
| Testad version | Iteration 8 |

## Syfte & Scope

Syftet med Testrapport 4 är att dokumentera testningen av det som genomfördes under iteration 8. Fokus låg på att färdigställa fler kärnfunktioner i editorn och samtidigt minska risken för att tidigare funktioner gick sönder när kodbasen refaktorerades.

Den här iterationen testade främst:

* ljudkontroller för originalljud och bakgrundsmusik.
* synkronisering mellan video och bakgrundsmusik.
* mute och volymändring i realtid.
* persistens av ljudinställningar i utkast.
* refaktorering av ljudlogik, mallredigering och utkast.
* refaktorering av editorns koordineringslogik.
* standardisering av editorpaneler och kontrollrader.
* val och ändring av övergångar mellan scener.
* preview av Fade, Slide och Cut i editorn.
* regression av tidigare editorfunktioner.

Scenbaserade filter från Testrapport 3 upprepas inte som egna testfall här. De används i stället som regression inom refaktoreringstesterna, eftersom de påverkas av ändringar i editorpanelen, state och videostage.

**Utanför scope:** fullständig backendkompilering med FFmpeg, export till kamerarulle, native release, automatiserade systemtester med till exempel Playwright, lasttestning och faktisk TikTok-publicering.

## Teststrategi och testnivåer

Testningen följde samma huvudprincip som tidigare iterationer: varje feature ska kunna spåras från krav till testfall och resultat. Under vecka 8 låg kursens fokus på automatiserad testning, enhetstestning, integrationstestning och systemtestning. I mitt projekt betyder det att de automatiserade testerna framför allt används där logiken är isolerad från UI, medan de större användarflödena fortfarande testas manuellt i editorn.

| Testnivå | Användning i projektet | Exempel |
|----------|------------------------|---------|
| Enhetstestning | Testar ren domänlogik och hjälpfunktioner utan UI. | Volymklampning, mute, transitions, transition simulation, scene effects och parserlogik. |
| Komponenttestning | Testar React Native-komponenter med kontrollerade props. | AudioPanel, Timeline, TransitionPickerPanel och TransitionPreviewLayer. |
| Regressionstestning | Kontrollerar att refaktorering inte ändrar befintligt beteende. | Editorflöde, textöverlägg, scene effects, ljudpanel och kontrollrader. |
| Manuell systemtestning | Testar användarflödet i appen från ett användarperspektiv. | Öppna projekt, spela video, ändra ljud, välja övergång, lämna editorn och öppna igen. |
| Automatiserat systemtest | Inte färdigt ännu. | Planeras för sista sprinten när compile och exportflödet ska testas bredare. |

Den största begränsningen är att gröna enhetstester inte bevisar att hela appen fungerar på riktig mobilhårdvara. Därför kompletterades de automatiserade testerna med manuell acceptanstestning i editorn.

## Testresultat

| Test | Issue | Resultat | Kommentar |
|------|-------|----------|-----------|
| **TC-A1** Bakgrundsmusik följer videons uppspelning | #71, #8 | Pass | Bakgrundsmusiken spelades parallellt med videon, följde seek och pausades tillsammans med huvudvideon. |
| **TC-A2** Justera och tysta ljudkällor via editorn | #72, #8 | Pass | Originalljud och bakgrundsmusik kunde justeras separat. 0 procent tystade vald ljudkälla. |
| **TC-A3** Volyminställningar sparas i utkast | #73, #8 | Pass | Valda volymnivåer fanns kvar när projektet öppnades igen. |
| **TC-A4** Mute-knapp för varje ljudkälla | #74, #8 | Pass | Mute påverkade bara rätt ljudkälla och kunde återställas till hörbar nivå. |
| **TC-R1** Volymvärden efter refaktorering | #75, #78 | Pass | Automatiska tester verifierade volymklampning, stegning och mute. |
| **TC-R2** Malländringar utan mutation | #76, #78 | Pass | Malländringar bevarades utan att annan data ändrades oväntat. |
| **TC-R3** Utkast kombineras med aktuell mall | #77, #78 | Pass | Utkast kunde laddas utan att viktig information från den aktuella mallen försvann. |
| **TC-R4** Editorflödet efter refaktorering | #80, #79 | Pass | Projekt kunde öppnas, scenval fungerade och aktiv scen följde videons tid. |
| **TC-R5** Editorverktyg efter refaktorering | #81, #79 | Pass | Text, scene effects, reset och ljudkontroller fungerade som tidigare. |
| **TC-R6** Editorpaneler efter standardisering | #83, #82 | Pass | Panelerna visades i rätt läge och fungerade utan avvikelse. |
| **TC-R7** Kontrollrader och knappar efter standardisering | #84, #82 | Pass | Volym, mute och scene effects uppdaterades korrekt. |
| **TC-T1** Välja övergång mellan scener | #85, #11 | Pass | Övergångsval kunde öppnas från tidslinjen och Fade kunde väljas. |
| **TC-T2** Ändra vald övergång | #86, #11 | Pass | Fade, Slide och Cut kunde bytas utan att övriga editorverktyg påverkades. |
| **TC-T3** Övergångar sparas i utkast | #87, #11 | Pass | Vald övergång fanns kvar när samma projekt öppnades igen. |
| **TC-T4** Övergång förhandsvisas i editorn | #88, #11 | Pass | Fade, Slide och Cut visades enligt förväntan runt scenbytet. |
| **Automatisk verifiering** | Flera | Pass | npm run verify användes som samlad kvalitetskontroll för lint, TypeScript och Jest. |

## Manuella testfall

De detaljerade testfallen kopieras inte in här. De finns i projektets **Test cases** i vänstermenyn i GitLab. För att hitta respektive testfall används issuenumren i tabellen ovan. Där finns testfallens förutsättning, steg, förväntat resultat, faktiskt resultat och status. Testfallen arkiverades efter att de blev godkända och stängdes via `Closes #...` i respektive Merge Request.

Kort översikt över vad testfallen täcker:

| Testfall | Finns i GitLab som | Innehåll |
|----------|--------------------|----------|
| TC-A1 till TC-A4 | #71, #72, #73, #74 | Bakgrundsmusik, videosynk, volymkontroller, mute och utkast för ljudinställningar. |
| TC-R1 till TC-R3 | #75, #76, #77 | Refaktorering av volymhjälpare, immutabla malländringar och säker sammanslagning av utkast med aktuell mall. |
| TC-R4 till TC-R5 | #80, #81 | Regressionstestning av editorflödet och editorverktygen efter att koordineringslogiken flyttades till en controller. |
| TC-R6 till TC-R7 | #83, #84 | Regressionstestning av standardiserade paneler, kontrollrader och knappar. |
| TC-T1 till TC-T4 | #85, #86, #87, #88 | Val, ändring, utkastlagring och preview av övergångar mellan scener. |

## Automatiserad verifiering

Följande kommando användes som samlad kvalitetskontroll:

```powershell
npm run verify
```

Kommandot kör:

```powershell
npm run lint && npm run typecheck && npm test
```

Följande områden täcks av automatiska tester i den nuvarande kodbasen:

* volymhjälpare: clamp, stegning, mute och formattering.
* AudioPanel: mute och unmute för separata ljudkällor.
* parseTemplate: validering av obligatoriska fält, audio och transitions.
* templateEditing: immutabla uppdateringar av text, volym och transitions.
* templateDraftMerge: sammanslagning av sparade utkast och aktuell mall.
* useEditSession: textredigering, volymändringar, transitions och draft-persistens.
* sceneEffects: filtervärden, extrema värden, reset och zoomfokus.
* zoomPan: bounds, pan och normaliserad zoomposition.
* Timeline: transition slots och visning av vald övergång.
* TransitionPickerPanel: val av Cut, Fade och Slide.
* TransitionPreviewLayer: rendering av fade och slide-preview.
* transitionSimulation: aktiv transition runt scenbyte.

## Koppling till krav och issues

| Feature eller refaktorering | Kravområde | Testfall | Status |
|-----------------------------|------------|----------|--------|
| #8 Ljudkontroller | Originalljud, bakgrundsmusik, volym, mute och utkast | #71, #72, #73, #74 | Godkänd |
| #78 Refaktorering av ljud och mallredigering | Testbarhet, immutabilitet och utkast | #75, #76, #77 | Godkänd |
| #79 Refaktorering av editorcontroller | Separation mellan UI och koordineringslogik | #80, #81 | Godkänd |
| #82 Standardiserade paneler | Minskad duplicering och konsekvent UI-struktur | #83, #84 | Godkänd |
| #11 Scenövergångar | Val, ändring, preview och persistens av övergångar | #85, #86, #87, #88 | Godkänd |

## Spårbarhet och tidsavvikelse

Diagrammet nedan visar hur de manuella testfallen är kopplade till respektive feature eller refaktorering. Det visar även skillnaden mellan uppskattad och faktisk arbetstid. Feature #7 är med som jämförelse och regressionsunderlag eftersom filterfunktionen fortfarande påverkas av senare refaktoreringar.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 35, "rankSpacing": 60, "curve": "basis"}} }%%
flowchart LR
    F7["Feature #7<br/>Scene filters<br/><br/>Estimat: 6h<br/>Faktisk: 5h<br/>Avvikelse: -1h"]
    T7["Testfall<br/>#67 TC-F1: Filterkontroller och zoomfokus<br/>#68 TC-F2: Filter påverkar endast vald scen<br/>#69 TC-F3: Filter sparas som utkast<br/>#70 TC-F4: Reset av filter"]

    F8["Feature #8<br/>Audio levels<br/><br/>Estimat: 8h<br/>Faktisk: 7h<br/>Avvikelse: -1h"]
    T8["Testfall<br/>#71 TC-A1: Bakgrundsmusik i synk<br/>#72 TC-A2: Justera och muta volym<br/>#73 TC-A3: Volymer sparas som utkast<br/>#74 TC-A4: Säker ljudhantering"]

    F78["Feature #78<br/>Editor controller refactor<br/><br/>Estimat: 2h<br/>Faktisk: 2h<br/>Avvikelse: 0h"]
    T78["Testfall<br/>#75 TC-R1: Editorflöde fungerar efter refaktor<br/>#76 TC-R2: State och handlers är stabila<br/>#77 TC-R3: Befintlig funktionalitet påverkas inte"]

    F79["Feature #79<br/>Draft merge refactor<br/><br/>Estimat: 2h<br/>Faktisk: 50min<br/>Avvikelse: -1h 10min"]
    T79["Testfall<br/>#80 TC-R4: Utkast mergeas säkert<br/>#81 TC-R5: Nya templatefält bevaras"]

    F82["Feature #82<br/>Panel structure refactor<br/><br/>Estimat: 45min<br/>Faktisk: 1h 20min<br/>Avvikelse: +35min"]
    T82["Testfall<br/>#83 TC-R6: Panelstruktur återanvänds<br/>#84 TC-R7: UI fungerar efter refaktor"]

    F11["Feature #11<br/>Scene transitions<br/><br/>Estimat: 5h<br/>Faktisk: 6h 24min<br/>Avvikelse: +1h 24min"]
    T11["Testfall<br/>#85 TC-T1: Välja övergång<br/>#86 TC-T2: Ändra vald övergång<br/>#87 TC-T3: Övergång sparas i utkast<br/>#88 TC-T4: Transition preview visas"]

    F7 --> T7
    F8 --> T8
    F78 --> T78
    F79 --> T79
    F82 --> T82
    F11 --> T11

    classDef feature fill:#f5f5f5,stroke:#333,stroke-width:2px,color:#111;
    classDef tests fill:#eef8ff,stroke:#0077aa,stroke-width:1px,color:#111;

    class F7,F8,F78,F79,F82,F11 feature;
    class T7,T8,T78,T79,T82,T11 tests;
```

### Tidsanalys

Tidsuppskattningarna blev relativt träffsäkra för de flesta issues. Feature #7 och #8 blev båda 1 timme snabbare än planerat, vilket tyder på att arbetet med scene effects och ljudkontroller hade tydliga ramar. #78 landade exakt på estimatet och #79 gick snabbare eftersom refaktoreringen främst handlade om att flytta befintlig logik utan att ändra beteende.

De tydligaste avvikelserna var #82 och #11. #82 tog 35 minuter längre eftersom standardisering av paneler krävde extra regressionstestning. #11 tog 1 timme och 24 minuter längre eftersom övergångar inte bara var ett UI-val i tidslinjen, utan även behövde preview, persistens och verifiering runt scenbyten.

### Slutsats för testinsatsen

Kopplingen mellan features, testfall och tidsdata visar att testningen har varit spårbar och praktiskt kopplad till varje leverans. Alla testfall i diagrammet är godkända, vilket stärker slutsatsen att iterationens editorfunktioner fungerar som tänkt och att refaktoreringarna inte bröt tidigare kärnflöden.

## Begränsningar och kvarstående testbehov

Det finns fortfarande testnivåer som inte är kompletta.

* Det finns inga fullständiga automatiserade systemtester ännu.
* Native iOS och Android är inte sluttestade på fysisk enhet.
* Compile-servern är inte integrerad i det färdiga editorflödet.
* Export och nedladdning till kamerarulle är inte verifierad.
* Externa mediaflöden som riktig GCS-video och signerade URL:er är fortfarande riskområden.
* Nuvarande tester använder mycket mockdata, vilket minskar risken i domänlogiken men inte bevisar att alla externa miljöer fungerar.

Det viktigaste inför nästa sprint är därför att genomföra bredare QA på ett komplett MVP-flöde: öppna projekt, redigera, skapa compile payload, skicka till compile-server, ta emot färdig video och spara exporten.

## Slutsats

Iteration 8 blev godkänd ur testperspektiv. Ljudkontroller, refaktoreringar och scenövergångar har verifierats med en kombination av manuella tester och automatiserade tester. Testningen visar att editorn nu är mer komplett och att kodbasen är mer testbar än tidigare.

Samtidigt är systemtestningen inte färdig. Appen har många fungerande editorfunktioner, men det sista MVP-beviset saknas fortfarande: ett komplett exportflöde från redigerad session till färdig videofil. Det blir huvudfokus inför sista sprinten.