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

## Testning

Testningen gjordes både manuellt och automatiskt.

Manuellt testade jag att:

* videon laddas och kan spelas upp i editorn.
* ogiltig video-URL inte kraschar appen.
* tidslinjen visar scener och hanterar tom scenlista.
* klick på scenblock hoppar till rätt starttid.
* upprepade scenbyten håller videospelare och aktiv scen synkade.
* text visas och döljs vid rätt tidpunkt.
* text renderas med rätt stil, position och marginaler.
* långa texter, tomma strängar, överlappande overlays och Unicode hanteras säkert.
* fullscreen bevarar overlays ovanpå videon.
* text kan redigeras, förstoras, färgändras och flyttas.
* textändringar sparas som utkast och överlever att editorn öppnas igen.
* textutkast överlever browser-refresh.
* fullscreen fungerar som förhandsvisning och blockerar textredigering.
* filter kan ändras för vald scen.
* filter påverkar bara vald scen.
* filterändringar sparas som utkast.
* reset återställer scenens filter.
* CI/CD-pipeline körs vid Merge Request.
* Docker-image byggs i CI-flödet.
* deployflödet kan användas från GitLab CI/CD.

Automatiskt testade jag att:

* lintning passerar.
* TypeScript-kontroll passerar.
* Jest-tester passerar.
* template-parsning fungerar säkert.
* text-overlay-logik fungerar vid olika tidsintervall.
* edge cases för textöverlagringar hanteras.
* overlay-positionering fungerar.
* edit session sparar ändringar som utkast.
* scene effects fungerar med standardvärden och extrema värden.
* zoompan-beräkningar fungerar.
* active scene lookup fungerar.
* playback time formattering fungerar.

Följande kommando kördes:

```powershell
npm run verify
```

Resultatet var godkänt.

## Test cases som användes under iterationen

| Test case | Kopplat till | Resultat |
|-----------|--------------|----------|
| #44 | Videon laddas och kan spelas upp i editorn | Passed |
| #45 | Ogiltig video-URL kraschar inte appen | Passed |
| #46 | Tidslinjen renderar scener kronologiskt och går att scrolla | Passed |
| #47 | Tidslinjen hanterar tom scenlista säkert | Passed |
| #48 | Videon hoppar till rätt starttid vid klick på scen i tidslinjen | Passed |
| #49 | Upprepade klick på olika scener synkar spelaren korrekt | Passed |
| #50 | Text visas och döljs synkroniserat med videons tid | Passed |
| #51 | Text renderas med rätt stil och position ovanpå videon | Passed |
| #52 | Hantering av extremt långa textsträngar | Passed |
| #53 | Hantering av tomma textsträngar | Passed |
| #54 | Flera överlappande textöverlagringar | Passed |
| #55 | Återgivning av specialtecken och emojis | Passed |
| #56 | Fullscreen bevarar text-overlays på video | Passed |
| #57 | Redigera textinnehåll, färg och storlek uppdaterar vyn direkt | Passed |
| #58 | Dra-och-släpp uppdaterar textens position säkert | Passed |
| #59 | Utkast överlever att editorn stängs och öppnas igen | Passed |
| #60 | Utkast överlever browser-refresh | Passed |
| #61 | Fullscreen fungerar som förhandsvisning och blockerar textredigering | Passed |
| #63 | Merge Request verifieras automatiskt med verify-steget | Passed |
| #65 | Docker-image byggs och sparas i registret vid merge till main | Passed |
| #66 | Appen uppdateras på Cumulus vid deploy-steget | Passed |
| #67 | Filterkontroller och zoomfokus | Passed |
| #68 | Filter påverkar endast vald scen | Passed |
| #69 | Filterändringar sparas som utkast | Passed |
| #70 | Reset av filter | Passed |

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

Det tog längre tid än förväntat att få textöverlagringar och interaktiv redigering att fungera på ett stabilt sätt. Estimatet för issue  var 1 h 30 min, men den faktiska tiden blev 6 h. Det visar att jag underskattade komplexiteten i Video Stage, textpositionering, edge cases och fullscreen.

Även issue #6 hamnade något över estimatet. Där var problemet framför allt att drag and drop, utkastlagring och fullscreen-beteende behövde fungera tillsammans utan att skapa sidofel.

Samtidigt blev vissa issues snabbare än förväntat. Tidslinjen estimerades till 4 h men tog 45 min. Det berodde på att grunden redan fanns i appstrukturen och att implementationen var mer avgränsad än text- och videologiken.

## Vad tar jag med mig?

Jag tar med mig att fungerande kod inte automatiskt är färdig kod. För att kunna räkna en feature som klar behöver den också vara testad, begriplig och ligga på rätt nivå i vårt arkitekturval.

Jag tar också med mig att manuella och automatiska tester kompletterar varandra. Jest kan bekräfta logik och edge cases, men visuella delar som fullscreen, native rendering och textplacering behöver fortfarande granskas manuellt.

En annan viktig insikt är att CI/CD inte ersätter lokal förståelse. Pipeline kan säga att koden passerar, men jag behöver fortfarande förstå varför lösningen fungerar och vilka risker som finns kvar.

## Kvarstående risker

* Compile-payload behöver senare bära med sig overlay- och filterdata om backend-rendering ska stödjas.
* Native mobilrelease är fortfarande inte testad.
* Fullständig videoexport med FFmpeg ingår inte i nuvarande implementation.
* Appen börjar se färdig ut visuellt, men MVP:n behöver bredare sluttestning.

## Koppling till Testrapport 3

Den här iterationen verifieras i Testrapport 3. Testrapporten beskriver testresultaten för video, tidslinje, textöverlagringar, textredigering, scenbaserade filter och CI/CD. Iterationsrapporten fokuserar mer på arbetet, problemen, tidsåtgången och vad jag lärde mig.

## Framåtblick inför nästa iteration

Nästa iteration behöver fokusera på att få ihop en testad och välfungerande MVP. Eftersom produkten kommer att fortsätta utvecklas efter kursen är ambitionen inte att implementera så många tilläggsfunktioner som möjligt. Huvudmålet är i stället att säkerställa en robust kärnfunktionalitet som är noggrant testad, såväl på enhetsnivå som integrerat i det övergripande systemet.

Fokus för nästa sprint blir därför:

* Slutföra kvarvarande kärnfunktioner i appen / stänga kärnkraven som är formulerade.
* Genomföra bredare QA och dokumentera eventuella buggar.
* Fixa buggar som upptäcks i sluttestning.
* Säkerställa att MVP:n är stabil nog att demonstrera och vidareutveckla.

Målet för nästa iteration är alltså inte maximal feature-volym, utan en stabil, testad och begriplig MVP som kan stå på egna ben vid slutpresentationen.