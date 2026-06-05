---
title: Etiskt förhållningssätt
---
## Syfte

Den här sidan beskriver hur jag förhåller mig till etik, ansvar och lagstiftning i LeTrend Mobile.

Projektet är en template-baserad videoredigeringsapp. Användaren importerar eller använder en Template-JSON, lägger in egna scenvideor och skickar en compile-payload till en compile-server som renderar en MP4 med FFmpeg.

Etiken i projektet handlar därför främst om:

* AI-användning
* personuppgifter
* användarens media
* kvalitet och testning
* tydlig kommunikation om begränsningar
* ansvar för kod som genereras med AI-stöd

För mer bakgrund finns även `ai-context/weekly/week_9_10_context.md`.

## Grundprincip

Min grundprincip är enkel: appen ska inte ge falsk trygghet.

Det betyder att jag inte ska låta appen se mer färdig, mer säker eller mer intelligent ut än den faktiskt är. Om något är en MVP-begränsning ska det dokumenteras. Om något kan gå fel ska appen visa begriplig feedback. Om AI används ska resultatet granskas och testas.

## Koppling till kursens etiska mål

Kursen kräver att projektet kan kopplas till lagstiftning och etiska frågor i mjukvaruutveckling. I mitt projekt är detta extra relevant eftersom appen bygger på AI-kontext, mediafiler, template-data och serverbaserad rendering.

Viktiga frågor:

* Vad händer om en AI-genererad template är fel?
* Vad händer om användaren tror att preview och renderad video alltid är identiska?
* Vad händer om personuppgifter råkar skickas in i AI-verktyg?
* Vem ansvarar för kod som AI har hjälpt till att skriva?

Mitt svar är att jag som utvecklare fortfarande ansvarar för projektets kvalitet, testning och dokumentation.

## Projektets viktigaste etiska risker

| Område | Risk | Förhållningssätt |
|--------|------|------------------|
| AI-genererad kod | Koden kan se rimlig ut men innehålla dolda fel. | AI-kod granskas, testas och kopplas till issues och MR. |
| AI-promptar | Stora filer kan innehålla personuppgifter eller känslig information. | Skicka bara relevant information till AI och undvik personuppgifter. |
| Preview och rendering | Preview kan skilja sig från FFmpeg-output. | Skillnaden dokumenteras som begränsning. |
| TikTok-referenser | Projektet kan uppfattas som att det kopierar TikTok-innehåll. | Appen använder template-idén och användarens eget material, inte otillåten kopiering. |
| Deployment | Grön pipeline kan ge falsk trygghet om systemtest saknas. | CI/CD kompletteras med manuell testning av deployed E2E-flöde. |

## AI och personuppgifter

En viktig etisk risk är vad som skickas till AI-verktyg.

I projektet använder jag AI för stöd i kod, struktur, felsökning, dokumentation och testfall. Det innebär en risk om jag skickar in stora filer utan att veta vad de innehåller. Personuppgifter, tokens, servernamn, interna detaljer eller andra känsliga uppgifter kan följa med av misstag.

Mitt arbetssätt:

* Jag undviker att skicka hemligheter och privata nycklar till AI.
* Jag granskar filer innan de används som AI-kontext.
* Jag försöker begränsa promptar till relevant kod och relevant dokumentation.
* Jag behandlar AI-svar som förslag, inte som sanning.
* Jag verifierar tekniska beslut mot dokumentation, tester och faktisk körning.

Detta är särskilt viktigt eftersom projektet har både frontend, compile-server, Docker, GitLab CI/CD och Cumulus-deployment.

## Professionellt ansvar

Kursmaterialet lyfter exempel där mjukvarufel eller oetiska beslut fick stora konsekvenser. Horizon-skandalen visar hur dålig kvalitet och mörkläggning kan skada människor. Volkswagen-exemplet visar att utvecklare inte kan gömma sig bakom att de bara följde instruktioner. Cambridge Analytica-exemplet visar att organisationens incitament kan skapa oetiska system även när enskilda ändringar verkar små.

Min app är inte ett säkerhetskritiskt system, men principen är ändå relevant: jag måste ta ansvar för kvalitet, transparens och konsekvenser.

För mitt projekt betyder det:

* kända fel ska inte döljas
* begränsningar ska dokumenteras
* testfall ska vara kopplade till krav
* deployment ska verifieras, inte bara antas fungera
* AI-genererad kod ska inte accepteras blint
* användaren ska få tydlig feedback när något går fel

## Kvalitet som etiskt ansvar

Kvalitet är inte bara en teknisk fråga. Dålig kvalitet kan vilseleda användaren.

Exempel från projektet:

* Om en template saknar fält ska appen neka den.
* Om scenvideor saknas ska compile blockeras.
* Om compile-servern returnerar fel ska appen inte visa success.
* Om en gammal session innehåller trasiga mediareferenser ska de inte visas som godkända.
* Om preview inte exakt motsvarar renderad video ska det ses som en känd begränsning.

Därför använder projektet:

* GitLab issues
* acceptanskriterier
* manuella testfall
* `npm run verify`
* separata verifieringsjobb i CI/CD
* MR-beskrivningar med kopplade issues
* tydlig dokumentation av buggar och begränsningar

## Lagstiftning och rättigheter

Projektet behandlar inte användarkonton eller permanent persondatalagring i MVP-versionen. Ändå finns juridiska och etiska frågor.

Viktiga punkter:

* Användaren ska helst använda eget videomaterial.
* Appen ska inte påstå att den har rätt att kopiera TikTok-innehåll.
* Template-data ska inte innehålla onödiga personuppgifter.
* Hemligheter och miljövariabler ska inte committas.
* Personuppgifter ska minimeras och bara användas om de behövs.
* Upphovsrätt och licenser ska respekteras när kod, media eller externa resurser används.

## Beslut i projektet

| Beslut | Etisk motivering |
|--------|------------------|
| Template-JSON valideras före användning. | Minskar risken att defekt AI-data förstör editorflödet. |
| Compile blockeras tills alla scener har användbar video. | Användaren ska inte få falsk success. |
| Compile-servern loggar renderingsfel tydligare. | Felsökning blir möjlig och fel döljs inte. |
| Kända begränsningar dokumenteras i wiki och rapport. | Projektet överdriver inte sin mognad. |
| AI-context används för att styra AI-assistenter. | Minskar risken för felaktiga antaganden. |
| CI/CD används men ersätter inte manuell systemtestning. | Automatiska tester fångar inte allt. |

## Avgränsningar

Detta projekt är en kurs-MVP, inte en färdig kommersiell produkt.

Avgränsningar:

* Ingen fullständig juridisk granskning av TikTok-villkor.
* Ingen produktionsklar användarhantering.
* Ingen långsiktig molnlagring av användarmedia.
* Ingen garanti att preview är pixelperfekt mot renderad video.
* Ingen färdig upstream AI/API i mobilappen.
* Ingen komplett mobilrelease via appbutik.

Det viktiga är att dessa begränsningar är synliga, inte gömda.

## Praktisk checklista

Innan en feature räknas som klar ska jag fråga:

* Är kravet tydligt?
* Finns testfall?
* Har jag kört relevant verifiering?
* Kan användaren förstå felmeddelandet?
* Har AI-genererad kod granskats?
* Finns risk för personuppgifter i AI-input?
* Finns risk att appen visar success trots fel?
* Är begränsningen dokumenterad om den inte är löst?
* Är ändringen kopplad till issue och MR?

## Sammanfattning

Mitt etiska förhållningssätt är att bygga en liten men ärlig MVP. Appen ska inte dölja fel, inte överdriva AI-förmåga och inte behandla osäkra mediareferenser som giltiga. AI används som stöd, men ansvaret ligger fortfarande hos mig som utvecklare.

Det professionella målet är inte att appen ska vara perfekt. Målet är att den ska vara spårbar, testad, begriplig och ärligt avgränsad.