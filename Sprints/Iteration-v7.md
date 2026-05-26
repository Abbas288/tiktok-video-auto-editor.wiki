---
title: Iterationsrapport – vecka 7
---
## Reflection

Den här iterationen handlade om att göra appen mer färdig som MVP och samtidigt höja kvaliteten i utvecklingsflödet. I föregående iteration låg fokus mycket på deployment, Docker och att få appen körbar på Cumulus. Under den här iterationen flyttades fokus tillbaka till själva editorn och till att få fler kärnflöden att fungera tillsammans.

De viktigaste delarna under iterationen var:

* Videospelare i editorn med felhantering.
* Horisontell tidslinje med scenöversikt.
* Synkning mellan tidslinje och videospelare.
* Video stage där textöverlagringar visas ovanpå videon.
* Fullscreen som förhandsvisning.
* Redigering av textöverlagringar med text, färg, storlek och position.
* Utkastlagring av textändringar.
* Scenbaserade filter med ljusstyrka, kontrast, zoom och zoomfokus.
* GitLab CI/CD-pipeline för verifiering av merge request, Docker-image och deploy.
* Uppdaterade testfall.

De relevanta feature issues under sprinten var:

* #3 Horisontell tidslinje.
* #4 Klick på scenblock hoppar till rätt tid i videon.
* #5 Text från mallen visas ovanpå videon vid rätt tidpunkt.
* #6 Interaktiv redigering av textöverlagringar.
* #33 Fix för Go back vid direktnavigering till ogiltigt ID.
* #62 CI/CD-pipeline.

Det som fungerade bra var att appens editor blev mer sammanhängande. Tidigare fanns delar av editorflödet, men nu hänger video, tidslinje, textöverlagringar, redigering, utkast och testning ihop på ett tydligare sätt. Det gör att appen känns mer som en riktig videoredigerare.

Det som var svårare var att hålla isär ansvaren i koden. Video, overlays, fullscreen, drag-and-drop, tidslinje och sparad redigeringsdata påverkar varandra. Om all logik hade hamnat direkt i komponenterna hade koden snabbt blivit svår att testa. Därför behövde vissa beräkningar och regler flyttas till domänlogik och statehantering.

En annan utmaning var tidsloggningen. Feature issues har estimat och spend i GitLab, medan testfall saknar egen tid eftersom jag kopplar dem till ett kärnkrav. Därför redovisar jag främst tid på feature- och fix-issues och låter testfallen ligga som verifiering av dessa. Eftersom jag arbetar iterativt med AI och hoppar fram och tillbaka mellan kod och test, fungerar feature och testfall i praktiken som en enda enhet för mig. Jag knyter ihop dem genom att länka till testfallens issuenummer i feature-beskrivningen. Tidsåtgången redovisas därför för hela denna logiska 'suite' på ett och samma ställe.

## Fokus under iterationen

Målet med iterationen var att stärka både appens editorfunktioner och projektets kvalitetssäkring.

Fokus låg på fyra större delar:

1. Göra editorn användbar som MVP genom video, tidslinje och overlays.
2. Göra overlays redigerbara och spara ändringar som utkast.
3. Säkra arbetsflödet genom CI/CD och tydligare testning.

## Genomfört arbete

<table>
<tr>
<th>Kategori</th>
<th>Beskrivning av arbete</th>
<th>Estimerad tid</th>
<th>Arbetat</th>
</tr>
<tr>
<td>

#3
</td>
<td>Horisontell tidslinje med scroll och tomt läge</td>
<td>4h</td>
<td>45min</td>
</tr>
<tr>
<td>

#4
</td>
<td>Klick på scenblock synkar videospelaren till scenens starttid</td>
<td>2h</td>
<td>1h 10min</td>
</tr>
<tr>
<td>

#5
</td>
<td>Video stage med synkroniserade textöverlagringar och fullscreen</td>
<td>1h 30min</td>
<td>6h</td>
</tr>
<tr>
<td>

#6
</td>
<td>Interaktiv redigering av text, färg, storlek, position och utkast</td>
<td>6h</td>
<td>6h 19min</td>
</tr>
<tr>
<td>#33</td>
<td>Fix för Go back vid ogiltigt template-id</td>
<td>5min</td>
<td>8min</td>
</tr>
<tr>
<td>#62</td>
<td>GitLab CI/CD-pipeline och Merge Request-verifiering</td>
<td>3h</td>
<td>2h 10min</td>
</tr>
<tr>
<td>documentation</td>
<td>Iterations- och testrapporter, MR-beskrivningar och issue-uppdateringar (features, fix och testfall)</td>
<td>4h</td>
<td>approx. 8h</td>
</tr>
<tr>
<td>learning</td>
<td>Teoriläsning inför driftsättning, kurssajtens innehåll samt kurslitteratur</td>
<td>2h</td>
<td>2h 15min</td>
</tr>
<tr>
<td>testing</td>
<td>Tester av ovannämnda feature issues i tabellen (se Testrapport 3 för mer info)</td>
<td colspan="2">

\*Ingår i feature issues tidsräkning
</td>
</tr>
<tr>
<td>process</td>
<td>Grupparbete, Teams veckoinspelnigar, övrigt arbete kopplat till presentation och examination</td>
<td>5h</td>
<td>approx. 6h</td>
</tr>
<tr>
<td>

**Totalt (approx.)**
</td>
<td></td>
<td>27h 35min</td>
<td>32 h 47min</td>
</tr>
</table>

## Kort beskrivning av arbetet

Fokus låg i början på att få videon att fungera i editorn. Issue löste sig: källvideon spelas faktiskt upp i stället för att editorn visar en tom yta. Det var en viktig grund eftersom resten av editorfunktionerna behöver en riktig video att synka mot.

Därefter byggdes tidslinjefunktionen. Issue #3 gav användaren en horisontell tidslinje med alla scener, medan issue #4 gjorde tidslinjen interaktiv. När användaren klickar på ett scenblock hoppar videon till scenens starttid och tidslinjen markerar rätt aktiv scen. Det gjorde editorn mer användbar eftersom användaren snabbt kan granska olika delar av videon.

En större del av iterationen handlade om textöverlagringar. Issue #5 introducerade ett mer isolerat Video Stage där text kan ligga ovanpå videon och synkas mot videons aktuella tid. Det inkluderade också edge cases som långa texter, tomma strängar, överlappande overlays, Unicode och fullscreen. Issue #6 byggde vidare på detta genom att göra texten redigerbar. Användaren kan markera text, ändra innehåll, färg och storlek samt dra texten till en ny position. Ändringarna sparas som utkast och finns kvar när projektet öppnas igen.

Det fanns också en bugfix i issue #33: Go-back-knappen fungerade inte om det saknades historik i routern. Lösningen blev att navigera tillbaka till startsidan när vanlig back-navigering inte är möjlig.

Till sist säkrades utvecklingsflödet med CI/CD. Pipelinen används för att verifiera Merge Requests med lintning, TypeScript-kontroll och tester. Den kan också bygga Docker-image och användas i deployflödet mot Cumulus.

## Problem och lösningar

Ett problem var att flera editorfunktioner byggde på varandra. Videospelaren behövde fungera innan tidslinjen kunde synkas. Tidslinjen behövde fungera innan text-overlay-testningen blev smidig. Video stage behövde fungera innan text kunde redigeras. Lösningen blev att arbeta stegvis och stänga en feature i taget med kopplade testfall.

Ett annat problem var att textöverlagringar inte bara handlar om att visa en Text-komponent. De måste visas vid rätt tid, ha rätt position, inte spräcka layouten och fungera i fullskärm. Därför behövdes både automatiska tester för logiken och manuella tester för den visuella delen.

Ett tredje problem var drag-and-drop. När användaren drar en textöverlagring måste scroll, overlay-position, media-yta och sparad state fungera ihop. Lösningen blev att uppdatera den globala sessionen först när dragningen avslutas, i stället för att skriva till global state vid varje liten rörelse.

Zoom och filter hade liknande problem. En enkel zoom mot mitten hade varit lättare men mindre användbar. Därför sparades zoomfokus som normaliserade värden, vilket gör funktionen robust och lätt att vidareutveckla.

## Vad gick bra?

Det som gick allra bäst var att editorn tog ett stort steg mot en fungerande MVP. Nu finns ett tydligare flöde där användaren kan öppna ett projekt, spela video, se scener, hoppa mellan scener, se textöverlagringar, redigera text och spara ändringar som utkast.

Det gick också bra att koppla feature issues till testfall. Varje större funktion fick flera testfall som gjorde det tydligare när funktionen faktiskt var klar.

CI/CD-arbetet var också positivt. Projektet har nu ett mer professionellt flöde där kod kan verifieras innan den mergas. Det passar bra med kursens fokus på kvalitet, testning, versionshantering och leverans.

## Vad gick mindre bra?

Det tog längre tid än förväntat att få textöverlagringar och interaktiv redigering att fungera på ett stabilt sätt. Estimatet för issue var 1 h 30 min, men den faktiska tiden blev 6 h. Det visar att jag underskattade komplexiteten i Video Stage, textpositionering, edge cases och fullscreen.

Även issue #6 hamnade något över estimatet. Där var problemet framför allt att drag and drop, utkastlagring och fullscreen-beteende behövde fungera tillsammans utan att skapa sidofel.

Samtidigt blev vissa issues snabbare än förväntat. Tidslinjen estimerades till 4 h men tog 45 min. Det berodde på att grunden redan fanns i appstrukturen och att implementationen var mer avgränsad än text- och videologiken.

## Vad tar jag med mig?

Jag tar med mig att fungerande kod inte automatiskt är färdig kod. För att kunna räkna en feature som klar behöver den också vara testad, begriplig och ligga på rätt nivå i vårt arkitekturval.

Jag tar också med mig att manuella och automatiska tester kompletterar varandra. Jest kan bekräfta logik och edge cases, men visuella delar som fullscreen, native rendering och textplacering behöver fortfarande granskas manuellt.

En annan viktig insikt är att CI/CD inte ersätter lokal förståelse. Pipeline kan säga att koden passerar, men jag behöver fortfarande förstå varför lösningen fungerar och vilka risker som finns kvar.

## Kvarstående risker

Tabellen nedan sammanfattar de viktigaste kvarstående riskerna inför kommande sprints.

| Risk | Beskrivning | Sannolikhet | Konsekvens | Åtgärd |
|------|-------------|------------:|-----------:|--------|
| Compile-payload och export är inte färdigkopplat | Previewen fungerar, men exportdata för overlays, filter och zoomfokus är inte färdigställd. | 4 | 5 | Definiera ett enkelt JSON-kontrakt för scener, overlays, filter och zoomfokus innan export byggs vidare. |
| Mobilmiljö är inte tillräckligt testad | Funktioner som video, drag-and-drop och layout kan bete sig annorlunda på riktig mobil än i Expo Web. | 3 | 4 | Testa kärnflödet i Expo Go eller development build på mobil. |
| MVP:n behöver bredare sluttestning | Enskilda funktioner fungerar, men buggar kan uppstå när flera flöden kombineras. | 4 | 3 | Prioritera QA av hela användarflödet: video, tidslinje, overlays, filter, fullscreen och utkast. |
| För mycket tid läggs på UI-detaljer | Mindre designjusteringar kan ta tid från kärnkrav och slutlig dokumentation. | 4 | 3 | Begränsa UI-arbete och fokusera på färdig MVP, testning och dokumentation. |

## Koppling till Testrapport 3

För att undvika dubbel dokumentation sammanfattar denna iterationsrapport endast vad som byggdes, problem som uppstod, genomförande och tidsfördelning, medan all detaljerad testning hänvisas till Testrapport 3. Den rapporten fungerar som det faktiska beviset på att sprintens leveranser har testats och godkänts, och redovisar samtliga kopplade testfall, resultat och den ingående verifieringen av videospelare, tidslinje, scenhopp, textöverlagringar, fullscreen, interaktiv textredigering, utkastlagring, Go-back-fixen samt CI/CD-flödet.

## Framåtblick inför nästa iteration

Nästa iteration behöver fokusera på att få ihop en testad och välfungerande MVP. Eftersom produkten kommer att fortsätta utvecklas efter kursen är ambitionen inte att implementera så många tilläggsfunktioner som möjligt. Huvudmålet är i stället att säkerställa en robust kärnfunktionalitet som är noggrant testad, såväl på enhetsnivå som integrerat i det övergripande systemet.

Fokus för nästa sprint blir därför:

* Slutföra kvarvarande kärnfunktioner i appen / stänga kärnkraven som är formulerade.
* Genomföra bredare QA och dokumentera eventuella buggar.
* Fixa buggar som upptäcks i sluttestning.
* Säkerställa att MVP:n är stabil nog att demonstrera och vidareutveckla.

Målet för nästa iteration är alltså inte maximal feature-volym, utan en stabil, testad och begriplig MVP som kan stå på egna ben vid slutpresentationen.