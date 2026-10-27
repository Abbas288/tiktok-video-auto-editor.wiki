---
title: Testrapport 4
---
## Allmän information

| Fält | Värde |
|------|-------|
| Tema | Iteration 8, automatiserad testning, scenfilter, ljudkontroller, refaktorering och scenövergångar |
| Miljö lokal | Windows 11, VS Code PowerShell, Node.js, Expo Web, Chrome |
| Miljö CI/CD | GitLab CI/CD, Merge Request pipeline, npm run verify |
| Testtyp | Manuell webbläsartestning, regressionstestning, automatiserade enhetstester, komponenttester, lintning och TypeScript-kontroll |
| Testobjekt | LeTrend Mobile, The TikTok Catalyst |
| Testare | Abbas Faeq Hadi |
| Testad version | Iteration 8 |

## Syfte

Testrapport 4 dokumenterar verifieringen av kärnfunktionaliteten samt regressionssäkringen i iteration 8 under refaktorering. Notera att scenbaserade textöverlagringar från Testrapport 3 exkluderas här.

**Utanför scope:** Backendkompilering (FFmpeg), export till kamerarulle, native release, automatiserade systemtester (t.ex. Playwright), lasttestning och TikTok-publicering.

## Teststrategi och testnivåer

Testningen följde samma huvudprincip som tidigare iterationer: varje feature ska kunna spåras från krav till testfall och resultat. Under vecka 8 låg kursens fokus på automatiserad testning, enhetstestning, integrationstestning och systemtestning. I mitt projekt betyder det att de automatiserade testerna framför allt används där logiken är isolerad från UI, medan de större användarflödena fortfarande testas manuellt i editorn.

| Testnivå | Användning i projektet | Exempel |
|----------|------------------------|---------|
| Enhetstestning | Testar ren domänlogik och hjälpfunktioner utan UI. | Volymklampning, mute, transitions, transition simulation, scene effects och parserlogik. |
| Komponenttestning | Testar React Native-komponenter med kontrollerade props. | AudioPanel, Timeline, TransitionPickerPanel och TransitionPreviewLayer. |
| Regressionstestning | Kontrollerar att refaktorering inte ändrar befintligt beteende. | Editorflöde, textöverlägg, scene effects, ljudpanel och kontrollrader. |
| Manuell systemtestning | Testar användarflödet i appen från ett användarperspektiv. | Öppna projekt, spela video, ändra ljud, välja övergång, ändra scenfilter, lämna editorn och öppna igen. |
| Automatiserat systemtest | Inte färdigt ännu. | Om tiden tillåter, planeras detta inför sista sprinten när compile- och exportflödet ska testas mer. |

Den största begränsningen är att gröna enhetstester inte bevisar att hela appen fungerar på riktig mobilhårdvara. Därför kompletterades de automatiserade testerna med manuell testning av editorns kärnfunktioner.

## Testresultat

| Test | Test←Parent | Resultat | Kommentar |
|------|-------------|----------|-----------|
| **TC-F1** Ändra ljusstyrka, kontrast och zoom för vald scen | #67 ← #7 | Pass | Ljusstyrka, kontrast och zoom kunde ändras och inzoomningen fokuserade på vald position. |
| **TC-F2** Filter påverkar endast vald scen | #68 ← #7 | Pass | Filtereffekterna syntes under den valda scenen och påverkade inte andra scener. |
| **TC-F3** Filterändringar sparas som utkast | #69 ← #7 | Pass | Sparade filterändringar återställdes korrekt när utkastet laddades. |
| **TC-F4** Reset återställer scenens filter | #70 ← #7 | Pass | Scenen återgick till standardutseendet med återställd ljusstyrka, kontrast och zoom. |
| **TC-A1** Bakgrundsmusik följer videons uppspelning | #71 ← #8 | Pass | Bakgrundsmusiken spelades parallellt med videon, följde seek och pausades tillsammans med huvudvideon. |
| **TC-A2** Justera och tysta ljudkällor via editorn | #72 ← #8 | Pass | Originalljud och bakgrundsmusik kunde justeras separat. 0 procent tystade vald ljudkälla. |
| **TC-A3** Volyminställningar sparas i utkast | #73 ← #8 | Pass | Valda volymnivåer fanns kvar när projektet öppnades igen. |
| **TC-A4** Mute-knapp för varje ljudkälla | #74 ← #8 | Pass | Mute påverkade bara rätt ljudkälla och kunde återställas till hörbar nivå. |
| **TC-R1** Volymvärden efter refaktorering | #75 ← #78 | Pass | Automatiska tester verifierade volymklampning, stegning och mute. |
| **TC-R2** Malländringar utan mutation | #76 ← #78 | Pass | Malländringar bevarades utan att annan data ändrades oväntat. |
| **TC-R3** Utkast kombineras med aktuell mall | #77 ← #78 | Pass | Utkast kunde laddas utan att viktig information från den aktuella mallen försvann. |
| **TC-R4** Editorflödet efter refaktorering | #80 ← #79 | Pass | Projekt kunde öppnas, scenval fungerade och aktiv scen följde videons tid. |
| **TC-R5** Editorverktyg efter refaktorering | #81 ← #79 | Pass | Text, scene effects, reset och ljudkontroller fungerade som tidigare. |
| **TC-R6** Editorpaneler efter standardisering | #83 ← #82 | Pass | Panelerna visades i rätt läge och fungerade utan avvikelse. |
| **TC-R7** Kontrollrader och knappar efter standardisering | #84 ← #82 | Pass | Volym, mute och scene effects uppdaterades korrekt. |
| **TC-T1** Välja övergång mellan scener | #85 ← #11 | Pass | Övergångsval kunde öppnas från tidslinjen och Fade kunde väljas. |
| **TC-T2** Ändra vald övergång | #86 ← #11 | Pass | Fade, Slide och Cut kunde bytas utan att övriga editorverktyg påverkades. |
| **TC-T3** Övergångar sparas i utkast | #87 ← #11 | Pass | Vald övergång fanns kvar när samma projekt öppnades igen. |
| **TC-T4** Övergång förhandsvisas i editorn | #88 ← #11 | Pass | Fade, Slide och Cut visades enligt förväntan runt scenbytet. |
| **Automatisk verifiering** | Flera | Pass | npm run verify användes som samlad kvalitetskontroll för lint, TypeScript och Jest. |

## Manuella testfall

För att hålla wikin översiktlig kopieras de detaljerade testfallen inte in här . De finns istället i projektets **Test cases** i Gitlabs vänstermenyn. För att hitta manuella testfall ska du använda issuenumren i tabellen ovan. Där finns testfallens _förutsättning_, _steg_, _förväntat resultat_ och _status_. Testfallen arkiverades efter att de blev godkända och stängdes via `Closes #...` i respektive Merge Request.

## Automatiserad verifiering

Precis som jag tog upp i Testrapport 3 användes följande kommando som samlad kvalitetskontroll:

```powershell
npm run verify
```

Kommandot kör:

```powershell
eslint . && tsc --noEmit && jest
```

Följande områden täcks av automatiska tester i den nuvarande kodbasen:

![image.png](https://raw.githubusercontent.com/wiki/Abbas288/tiktok-video-auto-editor/uploads/a1988d93fda185e68f5212a8fa45584a/image.png){width="398" height="291"}

Alla automatiska tester passerade. Testkörningen brukar ligga mellan 3 och 5 sekunder.

## Spårbarhet

Diagrammet nedan visar hur de manuella testfallen är kopplade till respektive feature eller refaktorering.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 35, "rankSpacing": 60, "curve": "basis"}} }%%
flowchart LR
    F7["Feature #7<br/>Scene filters"]
    T7["Testfall<br/>#67 TC-F1: Filterkontroller och zoomfokus<br/>#68 TC-F2: Filter påverkar endast vald scen<br/>#69 TC-F3: Filter sparas som utkast<br/>#70 TC-F4: Reset av filter"]

    F8["Feature #8<br/>Audio levels"]
    T8["Testfall<br/>#71 TC-A1: Bakgrundsmusik i synk<br/>#72 TC-A2: Justera och muta volym<br/>#73 TC-A3: Volymer sparas som utkast<br/>#74 TC-A4: Säker ljudhantering"]

    F78["Refactor #78<br/>Editor controller"]
    T78["Testfall<br/>#75 TC-R1: Editorflöde fungerar efter refaktor<br/>#76 TC-R2: State och handlers är stabila<br/>#77 TC-R3: Befintlig funktionalitet påverkas inte"]

    F79["Refactor #79<br/>Draft merge"]
    T79["Testfall<br/>#80 TC-R4: Utkast mergeas säkert<br/>#81 TC-R5: Nya templatefält bevaras"]

    F82["Refactor #82<br/>Panel structure"]
    T82["Testfall<br/>#83 TC-R6: Panelstruktur återanvänds<br/>#84 TC-R7: UI fungerar efter refaktor"]

    F11["Feature #11<br/>Scene transitions"]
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

### Synpunkt om testinsatsen

Kopplingen mellan features, testfall och tidsdata visar att testningen har varit spårbar och kopplad till varje leverans. Alla testfall i diagrammet är godkända, vilket stärker slutsatsen att iterationens editorfunktioner fungerar som tänkt och att refaktoreringarna inte bröt tidigare kärnflöden.

## Begränsningar och kvarstående testbehov

Det finns fortfarande testnivåer som inte är kompletta.

* Det finns inga automatiserade systemtester ännu.
* Native iOS och Android är inte sluttestade på fysisk enhet.
* Compile-servern är inte integrerad i det färdiga editorflödet.
* Export och nedladdning till kamerarulle är inte verifierad.
* Externa mediaflöden som riktig GCS-video och signerade URL:er är fortfarande riskområden.
* Nuvarande tester använder mycket mockdata, vilket minskar risken i domänlogiken men inte bevisar att alla externa miljöer fungerar.

Det viktigaste inför nästa sprint är därför att genomföra bredare QA på ett närmare komplett MVP-flöde: öppna projekt, redigera, skapa compile payload, skicka till compile-server, ta emot färdig video och spara exporten.

## Slutsats

Implementationen under Iteration 8 blev godkänd ur testperspektiv. Scenfilter, ljudkontroller, refaktoreringar och scenövergångar har verifierats med en kombination av manuella tester och automatiserade tester. Testningen visar att editorn nu fungerar som förväntat på webben och att kodbasen är mer testbar än tidigare.

Samtidigt är systemtestningen inte färdig. Appen har många fungerande editorfunktioner, men det sista MVP-beviset saknas fortfarande: ett komplett exportflöde från redigerad session till färdig videofil. Det blir huvudfokus inför sista sprinten. Dessutom har projektet ännu inte testats i mobilversionen. Mitt mål är att hinna verifiera även den, men om tiden inte räcker till kommer jag att nöja mig med webbversionen så länge, då detta projekt kommer att fortsätta efter kursens slut.