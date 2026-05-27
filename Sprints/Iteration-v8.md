---
title: Iterationsrapport – vecka 8
---
## Reflection

Iteration 8 tog editorn närmare en fungerande MVP. Efter föregående iterations fokus på CI/CD och textöverlagringar prioriterades nu funktioner som krävs för en riktig videoredigerare: scenfilter, ljudkontroller, scenövergångar och en tydligare kodstruktur.

De viktigaste genomförda uppgifterna var:

* Scenfilter (ljusstyrka och kontrast) samt zoomfokus.
* 'Ljudkontroller (originalljud, bakgrundsmusik, synk och mute).
* Persistens i utkast.
* Refaktorering av mallredigering och draft merge.
* En tydligare editor-controller och standardiserade paneler.
* Val och förhandsvisning av övergångarna Cut, Fade och Slide i tidslinjen.

De mest relevanta uppgifterna var issues #7, #8, #78, #79 och #82. Tillhörande testfall (kopplade i respektive GitLab-issue) är samlade och verifierade i Testrapport 4.

Insikter från arbetet under iteration 8:

* **Framgångar:** Appen har gått från en statisk mallvisare till en riktig videoredigerare. Möjligheten att nu kunna kombinera text, filter, ljud och scenövergångar knyter ihop kärnflödet och tydliggör appens syfte.
* **Utmaningar:** Ansvarsfördelningen i gränssnittet var komplex. När filter, ljud, video, övergångar, textöverlägg och effekter samlas i samma vy, växer koordineringslogiken snabbt. Lösningen blev att lyfta ut ansvaret till `useEditorController` och dedikerade domänfiler, vilket gav en mer lättläst och testbar kodbas.
* **Lärdomar:** AI-genererad kod kräver rigorös granskning för att inte bryta mot projektets kodstandard. Det bekräftar vikten av att konsekvent använda JSDoc för all exporterad kärnlogik och att tillämpa testning på flera nivåer enligt tystpyramiden.

## Fokus under iterationen

Målet med iterationen var att kombinera ny funktionalitet med en förbättrad kodstruktur. Fokus låg på fyra huvudområden:

1. Möjliggöra visuell anpassning av specifika scener genom filter
2. Göra editorn mer komplett genom avancerade ljudkontroller.
3. Tydliggöra scenflödet med hjälp av övergångar mellan scener.
4. Förbättra kodbasens testbarhet genom strategisk refaktorering.
5. Dokumentera testningen mer systematiskt i linje med kursens fokus på automatiserad testning.

## Genomfört arbete

**Notering kring planering och prioritering:** Denna vecka prioriterades implementationsarbetet för att stänga issues och närma mig en stabil MVP med all kärnfunktionalitet. Eftersom jag arbetade mindre än planerat förra veckan, utökades veckans planering med 4 extra timmar för att hinna ikapp.

Nedan sammanfattas veckans genomförda arbete per kategori, med tillhörande tidsestimat och faktiskt nedlagd tid:

<table>
<tr>
<th>Kategori</th>
<th>Beskrivning av arbete</th>
<th>Estimerad tid</th>
<th>Arbetat</th>
</tr>
<tr>
<td>implementation</td>
<td>Kärnfunktionalitet och refaktorisering</td>
<td>30h</td>
<td>23h 45min</td>
</tr>
<tr>
<td>documentation</td>
<td>Testrapport, iterationsrapport, MR-beskrivningar och issue-uppdateringar</td>
<td>6h</td>
<td>10h 15min</td>
</tr>
<tr>
<td>learning</td>
<td>Föreläsningsmaterial, automatiserad testning och kurslitteratur</td>
<td>4h</td>
<td>5h</td>
</tr>
<tr>
<td>testing</td>
<td>Testfall för ovannämnda issues, se Testrapport 4</td>
<td colspan="2">

\*Ingår i feature/refactor-issues tidsräkning
</td>
</tr>
<tr>
<td>process</td>
<td>Arbeta med presentation i grupp och individuellt, diskussion, examination</td>
<td>4h</td>
<td>4h 45min</td>
</tr>
<tr>
<td>

**Totalt**
</td>
<td></td>
<td>

**44**
</td>
<td>

**43h 45min**
</td>
</tr>
</table>

## Kort beskrivning av arbetet

Iterationen inleddes med att slutföra dokumentation och åtgärda restpunkter från föregående sprint. Därefter genomfördes arbetet i följande huvudsteg:

* **Scenfilter och zoom:** Ett nytt verktyg implementerades för att låta användaren anpassa enskilda scener oberoende av varandra med kontroller för ljusstyrka, kontrast och zoomfokus.
* **Ljudkontroller och persistens:** Ljudfunktionen utvecklades för att ge användaren full kontroll över både originalljud och bakgrundsmusik, så att musiken inte överröstar talet. Inställningarna integrerades i utkastlagringen så att de bevaras när projektet öppnas igen.
* **Utbrytning av domänlogik:** Logik för volymberäkningar, malluppdateringar samt utkastlogik bröts ut till avgränsade hjälpfunktioner i domänlagret för att förbättra enhetstestningen.
* **Refaktorering av koordineringslogik:** Editor-skärmen hade samlat på sig för stort ansvar (projektladdning, tidslinje, aktiv scen, textöverlägg, effekter, ljud och övergångar). Genom att introducera `useEditorController` renodlades skärmen till att enbart hantera rendering.
* **Scenövergångar:** Avslutningsvis implementerades övergångarna Cut, Fade och Slide. Användaren kan nu välja övergång, se valet i tidslinjen, ändra det, spara i utkastet samt förhandsvisa effekten direkt i videospelaren.

## Koppling till kursmaterial vecka 8

Vecka 8 fokuserade på automatiserad testning och testnivåer.. Genom att separera koden i presentations-, applikations- och domänlager kunde testteorin och testpyramiden tillämpas i projektet:

* **Enhetstester:** Implementerades för att verifiera domänlagrets logik (parser, volym, mallredigering och effekter) frikopplad från gränssnittet.
* **Komponenttester:** Användes i presentationslagret för att isolerat verifiera gränssnittskomponenter via

  (t.ex. `AudioPanel` och `Timeline`) via `@testing-library/react-native`.
* **Integrationstester:** Utvecklades för att säkra dataflödet genom att testa samspelet mellan tillståndshanteraren (Zustand), domänlogik och lokal persistens.
* **Manuella systemtester:** Genomfördes för att validera hela applikationskedjan och kritiska användarflöden (som tidslinjesynk och filter) ur ett slutanvändarperspektiv.

Detta etablerade en stark automatiserad grund i testpyramidens lägre och mellersta nivåer. Fullständig automatiserad systemtestning och verifiering av exportflödet sparas till sista sprinten.

## Koppling till Testrapport 4

Testrapport 4 utgör den primära verifieringskällan för denna iteration. Den omfattar flertal testfall, teststrategi, spårbarhet samt resultatet från verifieringen via `npm run verify`. All testning täckte fyra huvudområden:

1. **Scenfilter:** Anpassning av ljusstyrka, kontrast och zoomfokus (#7).
2. **Ljudkontroller:** Synk, mute och persistens för originalljud och musik (#8).
3. **Regressionsmätning:** Validering av kärnfunktionalitet efter refaktoreringar (#78, #79, #82).
4. **Scenövergångar:** Val, ändring, persistens och förhandsvisning av Cut, Fade och Slide (#11).

Alla kopplade testfall passerade utan anmärkning. Nedan visas strukturen och tidsrelationerna för de testade modulerna:

graph LR
    F7["<b>Feature #7</b><br/>Estimat: 6h<br/>Faktisk: 5h (-1h)"] --> TC67[TC-F1 #67]
    F7 --> TC68[TC-F2 #68]
    F7 --> TC69[TC-F3 #69]
    F7 --> TC70[TC-F4 #70]

    F8["<b>Feature #8</b><br/>Estimat: 8h<br/>Faktisk: 7h (-1h)"] --> TC71[TC-A1 #71]
    F8 --> TC72[TC-A2 #72]
    F8 --> TC73[TC-A3 #73]
    F8 --> TC74[TC-A4 #74]

    F78["<b>Feature #78</b><br/>Estimat: 2h<br/>Faktisk: 2h (0h)"] --> TC75[TC-R1 #75]
    F78 --> TC76[TC-R2 #76]
    F78 --> TC77[TC-R3 #77]

    F79["<b>Feature #79</b><br/>Estimat: 2h<br/>Faktisk: 50min (-1h 10min)"] --> TC80[TC-R4 #80]
    F79 --> TC81[TC-R5 #81]

    F82["<b>Feature #82</b><br/>Estimat: 45min<br/>Faktisk: 1h 20min (+35min)"] --> TC83[TC-R6 #83]
    F82 --> TC84[TC-R7 #84]

    F11["<b>Feature #11</b><br/>Estimat: 5h<br/>Faktisk: 6h 24min (+1h 24min)"] --> TC85[TC-T1 #85]
    F11 --> TC86[TC-T2 #86]
    F11 --> TC87[TC-T3 #87]
    F11 --> TC88[TC-T4 #88]

    style F7 fill:#f5f5f5,stroke:#333,stroke-width:2px
    style F8 fill:#f5f5f5,stroke:#333,stroke-width:2px
    style F78 fill:#f5f5f5,stroke:#333,stroke-width:2px
    style F79 fill:#f5f5f5,stroke:#333,stroke-width:2px
    style F82 fill:#f5f5f5,stroke:#333,stroke-width:2px
    style F11 fill:#f5f5f5,stroke:#333,stroke-width:2px

### Tidsanalys

Tidsuppskattningarna blev relativt träffsäkra för de flesta issues då jag fick hjälp av ai att göra en tidsestimat baserat på den tiden det tog mig att genomföra tidigare issues. Feature #7 och #8 blev båda 1 timme snabbare än planerat, vilket tyder på att arbetet med scene effects och ljudkontroller hade tydliga ramar. #78 landade exakt på estimatet och #79 gick snabbare eftersom refaktoreringen främst handlade om att flytta befintlig logik utan att ändra beteende.

De tydligaste avvikelserna var #82 och #11. #82 tog 35 minuter längre eftersom standardisering av paneler krävde extra regressionstestning. Issue tog 1 timme och 24 minuter längre eftersom övergångar inte bara var ett UI-val i tidslinjen, utan även behövde förhandsvisning, persistens och verifiering runt scenbyten.

## **Problem och lösningar**

* **Synkronisering mellan video och bakgrundsmusik:** Det räckte inte med simultan start. Musiken behövde hantera pauser, tidssökning (seek) och växlingar sömlöst. _Lösning:_ Musikstyrningen kapslades i en dedikerad hook där tillstånden för uppspelning, sökning och volym hölls strikt isolerade.
* **Överskrivning av aktuell malldata vid utkastladdning:** Om ett utkast skapats från en äldre mallversion fanns risk att uppdaterade källor eller tider raderades. _Lösning:_ En kontrollerad merge-logik implementerades för att säkert kombinera källmallen med användarens specifika ändringar.
* **Monolitiskt ansvar i Editor-skärmen:** Komponenten växte okontrollerat på grund av samlad koordineringslogik. _Lösning:_ Logiken flyttades till en anpassad controller-hook (useEditorController), vilket separerade tillståndshantering från rendering.
* **Hackig förhandsvisning av Fade-övergångar:** Att hantera Fade via en sekundär videospelare skapade visuella mjukvaruglitchar. _Lösning:_ Fade gjordes om till en ren overlay-effekt i gränssnittet, medan Slide-övergången behöll den dämpade förhandsvisningsspelaren för att simulera rörelse.

## **Vad gick bra?**

* **Spårbarhet och acceptanskriterier:** Kärnfunktionerna byggdes vidare med stark koppling mellan acceptanskriterier och testfall, vilket gjorde definitionen av "done" väldigt tydlig.
* **Praktisk tillämpning av testteori:** Kursens teorimaterial integrerades direkt i projektet genom ett ökat antal enhetstester och komponenttester framför manuella ad hoc-tester.
* **Strukturell refaktorering:** Kodens ansvarsfördelning förbättrades avsevärt mellan ljud, mallredigering, controllerlogik och panelgränssnitt.

## **Vad gick mindre bra?**

* **Komplexa tidsberoenden:** Integrationen av ljud, video, övergångar och textlager tog längre tid än beräknat på grund av subtila timingproblem och asynkrona beteenden.
* **Frånvaro av automatiserad systemtestning:** Trots god enhetstestäckning saknas fortfarande ett heltäckande, automatiserat end-to-end-test för hela användarflödet.
* **Tidskrävande AI-granskning:** Kvalitetskontroll av AI-genererade kodförslag krävde mycket tid för att säkerställa att projektets arkitektur, JSDoc-krav och kodstandarder efterlevdes.

## **Vad tar jag med mig?**

* **Struktur ger testbarhet:** Genom att bryta ut logik till små, rena funktioner blir testerna deterministiska och enkla att skriva. UI-bundet tillstånd ökar behovet av tidskrävande manuella tester.
* **Regressionstestning är ett krav:** Refaktorering som syftar till oförändrat beteende kräver ett stabilt skyddsnät av tester för att verifiera att inga dolda buggar introduceras.
* **Förbättrad tidsestimering:** Tidiga underskattningar (t.ex. kring issues #1, #2, #3) har ersatts av more realistiska beräkningar där kravanalys, testfallsskrivande, kodgranskning och versionshantering inkluderas. Detta syns tydligt i #79 och #82 där estimaten matchade verkligheten väl.

## **Arbetsprocess och GitLab**

GitLab har använts konsekvent för hantering av issues, testfall, merge requests (MR) och Wiki-dokumentation. I stället för administrativa och tidskrävande labels har projektet förlitat sig på standardiserade prefix i ämnesraderna (t.ex. USER STORY, SYSTEM, REFACTOR). Detta har gett god sökbarhet och struktur för ett enmansprojekt, med insikten att ett systematiskt label-system bör introduceras om teamet expanderar.

## **Kvarstående risker**

| Risk | Påverkan | Åtgärd inför sista sprinten | Status |
|------|----------|-----------------------------|--------|
| Compile och export saknas | Hög | Prioritera compile-payload, API-anrop till compile-server och hantering av färdig video-URL. | Hög |
| Ingen automatiserad systemtestning | Medel | Säkra minst ett komplett manuellt systemtest samt ett enklare automatiserat smoke-test om tid medges. | Medel |
| Native mobilmiljö ej sluttestad | Medel | Verifiera centrala användarflöden i Expo Go på en fysisk enhet inför slutdemot. | Medel |
| Skillnader mellan mockdata och Template-JSON | Medel | Testapplikationen mot en fullskalig, realistisk produktionsmall och dokumentera eventuella begränsningar. | Medel |
| AI-kod skapar falsk trygghet | Medel | Behåll strikt krav på JSDoc för kärnfunktionalitet, eliminera inline-kommentarer och kör verifieringsskript före commit. | Medel |
| Scope creep i slutfasen | Hög | Frys ny funktionalitet; prioritera strikt kompilering, export, QA och slutrapport. | Hög |
| Dokumentation släpar efter kodändringar | Medel | Uppdatera krav, testspeficationer och risklistor kontinuerligt i direkt anslutning till kodavslut. | Medel |

## **Framåtblick inför sista sprinten**

Fokus under den sista sprinten ligger på att göra MVP:n komplett, vältestad och redo för slutleverans. Följande huvudområden är kritiska för att uppfylla målen:

| Område | Vad saknas | Prioritet |
|--------|------------|-----------|
| Compile payload | En builder som serialiserar aktuell redigeringssession till compile-serverns format. | Hög |
| Compile-server integration | API-klient som skickar payload och hanterar loading, success och error. | Hög |
| Export / download | Spara färdig video till kamerarulle eller galleri när compile-servern returnerar videon. | Hög |
| Systemtestning | Komplett test av flödet från template till redigering och export. | Hög |
| QA inför slutdemo | Samlad kontroll av kärnflöden, buggar och kända begränsningar. | Hög |
| Etik och professionellt ansvar | Reflektion kring AI-genererad kod, upphovsrätt, TikTok-material och användaransvar. | Medel |
| Överlämning | Tydligare dokumentation av installation, körning, begränsningar och fortsatt utveckling. | Medel |

**Prioriterad aktivitetslista för nästa sprint:**

1. Implementera buildCompilePayload i domänlagret.
2. Skapa den infrastrukturella klienten för kommunikation med compile-servern.
3. Utveckla användargränssnitt för att indikera kompileringsstatus.
4. Integrera visning och uppspelning av den färdiga videofilen från servern.
5. Lägga till funktionalitet för lokal export/nedladdning av den kompilerade videon.
6. Genomföra en fullständig QA-cykel över hela MVP-flödet.
7. Dokumentera kända buggar och arkitektoniska begränsningar transparent.
8. Slutställa risklistan, testspecifikationen och slutrapporten.
9. Förbereda inför slutpresentation och systemdemo.
```