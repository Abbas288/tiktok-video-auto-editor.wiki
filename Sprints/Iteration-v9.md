---
title: Iterationsrapport – vecka 9
---
## Reflektion

Iteration 9 handlade om att knyta ihop appens MVP-flöde. Tidigare iterationer byggde editorn, ljud, scene effects, text, transitions och CI/CD. Den här veckan låg fokus på att gå från mall och egna scenvideor till en renderbar video.

Det viktigaste resultatet är att appen nu har ett tydligare produktflöde:

1. Användaren skapar eller väljer ett projekt.
2. Projektet bygger på en importerad Template-JSON.
3. Användaren lägger in egna scenvideor.
4. Appen bygger en compile-payload.
5. Compile-servern kan rendera en video med template-data.
6. Resultatet kan öppnas, laddas ner eller sparas beroende på miljö.

Samtidigt blev det tydligt att deployed compile fortfarande har risker. Upload och godkända scenvideor fungerar, men compile gav senare status 500 i Cumulus. Det ska hanteras som ny fix-issue i sista spurten av kursen.

## Fokus under iterationen

Målet var att färdigställa ett demonstrerbart helflöde och samtidigt minska friktion i gränssnittet.

Fokusområden:

1. Compile-server och FFmpeg-rendering.
2. Egna scenvideor per scen.
3. JSON-template import och projektflöde.
4. Export, download och open.
5. Renare gränssnitt via mindre text och fler ikoner
6. Refaktorering av stora komponenter.
7. CI/CD för både app och compile-server.
8. Uppdaterad dokumentation om AI- och kurskontext.

## Genomfört arbete

| Område | Issues | Resultat |
|--------|--------|----------|
| Compile och export | #96, #100, #9, #10, #147, #160 | Appen kan bygga payload, kontakta server, hantera output och separera Open/Download. CI/CD deployar även compile-servern. |
| Egna scenvideor | #106 | Alla scener kräver godkänd video före compile. För lång video kräver trim. För kort video nekas. |
| Editor och UX | #113, #119 | Controller-ansvar minskades och editorn blev mer fokuserad. |
| Projekt och templates | #124, #130, #135, #142, #153, #159 | Startsidan blev en riktig projektöversikt med import, rename, delete, template-guide och renare navigation. |
| Dokumentation | #158 | `ai-context` och `GEMINI.md` uppdaterades med aktuell kurs- och projektkontext. |

Kommentar: Arbetet med Issue #160 slutfördes i början av nästa iteration egentligen men redovisas här. Detta av logiska skäl eftersom felet upptäcktes och den inledande planeringen påbörjades redan under söndagen.

## Testning

Detaljerad testning finns i **Testrapport 5**. Kort resultat:

- Kommandot `npm run verify` passerar lokalt både i app och compile-server.
- GitLab-pipelinen delades upp i separata verifieringsjobb för app och compile-server.
- Build och deploy gick igenom.
- Ny avvikelse upptäcktes efter deploy: compile-delen av flödet gav status 500 trots godkända scenvideor.

Det betyder att testningen gav både bekräftelse och ny information. Det är bra processmässigt: pipelinen var grön, men manuell systemtestning avslöjade ett runtime-fel som automatiska tester inte fångade.

## Tidsuppföljning

Jag vet om att den totala tidsåtgången denna vecka innebär övertid. Detta var dock nödvändigt för att arbeta ikapp tid som jag tyvärr förlorade på grund av influensa under mitten av kursen.

Nedanstående tabell sammanfattar tidsåtgången per område. All testning är inkluderad i tidsestimaten för respektive issue (features, refaktorering och fixar). För detaljer kring testfall, se Testrapport 4.

| Område | Issues | Estimate | Spend | Kommentar |
|--------|--------|----------|-------|-----------|
| Compile, export och deployment | #96, #100, #9, #10, #147, #160 | 20h 30min | 23h 5min | FFmpeg och deployment tog mer tid än planerat. |
| Scenvideo, editor och UX | #106, #113, #119 | 9h 30min | 10h 31min | Trim, preview och UX krävde flera justeringar. |
| Templates och projektöversikt | #124, #130, #135, #142, #153, #159 | 10h 45min | 7h 8min | Bättre avgränsade issues gav snabbare implementation. |
| Referensmaterial och AI-kontext | #158 | 1h | 2h 10min | Tog längre tid på grund av korrekturläsning |
| Dokumentation | Testrapport, iterationsrapport, MR-beskrivningar och issue-uppdateringar | 10h | 19h 40min | Utökad wikidokumentation inför slutspurten (t.ex. arkitektur, design och diagram) krävde mer tid än estimerat. |
| Process | Egen planering, standupvlogg, möte i klass och grupp, examination | 4h | 6h | Förberedelser inför individuell presentation drog upp tidsåtgången |
| **Totalt** |  | **55h 45min** | **68 h 34min** | Estimaten var nära totalen, men enskilda issues varierade. |

Kommentar: Issue #9 hade ett gammalt estimat från tidigare i kursen. Därför är tidsavvikelsen mellan estimerad tid och arbetad tid inte lika relevant som hos nyare issues. Mot senare iterationer ser man ett tydligt mönster: tidsestimaten blev mer realistiska eftersom avgränsningen blev tydligare.

## Koppling till kursmaterial

Iteration 9 knyter an till kursens kärna:

- **Tydligare spårbarhet:** Beroenden mellan uppgifter, krav och testfall tydliggjordes.
- **Strukturerad versionshantering:** Merge Requests fungerade som brygga för att stänga issues och dokumentera kodverifiering.
- **Automatiserat arbetsflöde:** CI/CD-flödet byggdes ut för att verifiera både app och backend, vilket stödjer kontinuerlig leverans.
- **Strukturerad testning:** Både automatiserade och manuella tester kombinerades för att kontinuerligt utvärdera implementationen.
- **Fokuserad redovisning:** Dokumentationen bantades allt mer för att bli mer läsbar. Lärare betonade att rapporter ska vara användbara, inte romanlånga. Detta resulterade i mindre upprepning, ökad användning av tabeller/listor och fler korsreferenser mellan wikisidor.

Sammantaget bidrar dessa förbättringar till en mognare utvecklingsprocess i linje med kursens mål.

## AI-arbetssätt och teknisk skuld

Under iterationen använde jag AI mer kontrollerat än tidigare. I slutet av kursen använde jag främst ChatGPT för implementation och Gemini för att förbättra promptar innan jag bad om kod. Syftet var att minska risken för dolda antaganden.

Viktiga lärdomar:

- Som tidigare konstaterat AI-genererad kod ger snabbhet men också falsk trygghet.
- Det räcker inte att koden ser rimlig ut.
- Kod måste verifieras mot krav, testfall, arkitektur och faktisk körning.
- Feature issues bör beskriva mål och beteende, inte låsa fast implementationen.
- Kortare issues och testfall gör projektet lättare att följa.

Detta blev extra tydligt när pipeline och deploy passerade men compile ändå gav status 500. Automatisering är nödvändig, men inte tillräcklig. Därför är E2E-testning extra viktigt i detta skede. I slutspurten av kursen kommer en mer omfattande QA göras för att säkerställa att kvaliten på system-nivå håller.

## Avgränsning: compile-server

Compile-servern är delvis verifierad och byggdes snabbt för att kunna demonstrera helflödet innan kursens slut. Den ska visa att appen kan gå från Template-JSON till renderad video med scener, textöverlägg, filter, musik och scene effects.

Det läraren främst bör bedöma är appdelen: editorflöde, state, templates, preview, testbarhet och CI/CD. Efter kursen är planen att ersätta nuvarande renderingslösning med en separat service som kan prata med en mer mogen FFmpeg-lösning, troligen i Python.

## Kända begränsningar

- Deployed compile gav status 500 efter godkända scenvideor.
- Preview och renderad video är inte pixelperfekt lika.
- Större templates kan kräva bättre status och progress.
- Web och mobil kan skilja sig vid media/export.
- Mobilrelease med Expo-app återstår.
- Supabase/GCS för långsiktig lagring är framtida arbete.
- Playwright är fortfarande ett möjligt steg framåt för att automatisera E2E-testning.
- Mätning och uppföljning av code coverage behöver inkluderas för att säkerställa testningens omfång/kvalitet.

Mer detaljer hör hemma i slutrapporten.

## Tas med till nästa iteration

1. Skapa ny fix-issue för status 500 i deployed compile.
2. Kontrollera compile-serverloggar på Cumulus.
3. Stärka systemtestning av deployed compile.
4. Flytta compile mot mer bakgrundsbaserat flöde med jobbstatus.
5. Fortsätta minska scroll och text i editorn.
6. Anpassa mobilversionen till mobiler med notch (tänk iPhone 14).
7. Avrunda inför kurslut både vad gäller dokumentation och implementation.