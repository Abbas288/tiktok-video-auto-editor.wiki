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

| Feature / Refactor | Beskrivning | Estimat | Faktisk tid | Diff | Testfall |
|--------------------|-------------|---------|-------------|------|----------|
| Feature #7 | Scenfilter & Zoom | 6h | 5h | \-1h | TC-F1–F4 |
| Feature #8 | Ljudkontroller | 8h | 7h | \-1h | TC-A1–A4 |
| Refactor #78 | Editor controller | 2h | 2h | 0h | TC-R1–R3 |
| Refactor #79 | Draft merge | 2h | 50m | \-1h 10m | TC-R4–R5 |
| Refactor #82 | Panel structure | 45m | 1h 20m | +35m | TC-R6–R7 |
| Feature #11 | Scenövergångar | 5h | 6h 24m | +1h 24m | TC-T1–T4 |

### Tidsanalys

AI användes för att uppskatta tiden utifrån hur lång tid tidigare issues hade tagit. Estimaten blev oftast träffsäkra.

Feature #7 och #8 blev båda klara 1 timme snabbare än planerat. Det visar att arbetet med scene effects och ljudkontroller var tydligt avgränsat.

Issue #78 tog exakt så lång tid som planerat. Issue #79 gick snabbare än väntat eftersom refaktoreringen främst handlade om att flytta befintlig logik utan att ändra beteendet.

De största avvikelserna var #82 och #11. Issue #82 tog 35 minuter längre än planerat eftersom standardiseringen av paneler krävde extra regressionstestning.

Issue #11 tog 1 timme och 24 minuter längre tid än planerat. Orsaken var att övergångar inte bara var ett UI-val i tidslinjen, utan även behövde fungera i förhandsvisning, sparas korrekt och verifieras vid scenbyten.

## **Problem och lösningar**

De största tekniska utmaningarna var:

1. **Synk mellan video och musik:** Musiken behövde följa uppspelning, paus och seek. Detta löstes med en separat hook för musikstyrning.
2. **Säker laddning av utkast:** Äldre utkast fick inte skriva över uppdaterad malldata. Detta löstes med kontrollerad merge-logik.
3. **För mycket logik i Editor-skärmen:** Editor-komponenten blev för stor. Logiken flyttades till useEditorController.
4. **Hackig Fade-preview:** Fade gav visuella glitchar. Lösningen blev att visa Fade som en overlay-effekt.

## **Vad gick bra?**

* **Spårbarhet och acceptanskriterier:** Kärnfunktionerna byggdes vidare med stark koppling mellan acceptanskriterier och testfall, vilket gjorde definitionen av "done" tydligare.
* **Praktisk tillämpning av testteori:** Kursens teorimaterial integrerades direkt i projektet genom ett ökat antal enhetstester och komponenttester framför manuella tester.
* **Strukturell refaktorering:** Kodens ansvarsfördelning förbättrades mellan ljud, mallredigering, controllerlogik och panelgränssnitt.

## **Vad gick mindre bra?**

* **Komplexa tidsberoenden:** Integrationen av ljud, video, övergångar och textlager tog längre tid än beräknat på grund av subtila timingproblem och asynkrona beteenden.
* **Tidskrävande AI-granskning:** QA av AI-genererade kodförslag kräver en del tid för att säkerställa att projektets arkitektur, dokumentation och kodstandarder efterlevdes.

## **Vad tar jag med mig?**

* **Struktur ger testbarhet:** Genom att bryta ut logik till små, rena funktioner blir det lättare att skriva tester.
* **Regressionstestning är ett krav:** Refaktorering som syftar till oförändrat beteende kräver många tester för att verifiera att inga dolda buggar introduceras.
* **Förbättrad tidsestimering:** Tidiga underskattningar har ersatts av mer realistiska beräkningar där kravanalys, testfallsskrivande, kodgranskning och versionshantering inkluderas. Detta syns tydligt i #79 och #82 där estimaten var nära den faktiska tiden som nedlades.
* **Frånvaro av automatiserad systemtestning:** Trots god enhetstestäckning saknas ett automatiserat end-to-end-test för hela användarflödet. Om tiden tillåter ska Playwright eller liknande paket installeras för detta. 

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