---
title: Iterationsrapport – vecka 6
---
## Mål

Målet med denna iteration var att fördjupa oss i GitLab-funktioner, testa varandras kodflöden samt genomföra projektets första driftsättning.

Specifika mål för perioden var att:

* Driftsätta applikationen på Cumulus, till exempel issue #35, och säkra den med HTTPS, issue #42.
* Uppdatera `ai-context`-katalogen med nya MVP-krav, till exempel issue #2, dokumentation, veckorapporter och AI-kontext gällande driftsättningen.
* Hålla backloggen ren genom att acceptera väntande Merge Requests för färdiga features.
* Besvara examinationsfrågor och delta i grupparbeten för denna iteration i kursen.

## Reflektion

**Vad gick bra?**

Driftsättningen gick bra. Applikationen paketerades i Docker, sattes upp på Cumulus-servern och skyddades med HTTPS via Caddy. Dokumentationen för detta, inklusive testfall, dokumenterades i GitLab Wiki. Det är viktigt att nämna att detta gäller en containeriserad webbdeployment av Expo Web-versionen, inte en färdig native mobilrelease. För kursens vecka 6 var detta ändå ett viktigt steg eftersom projektet nu kan byggas, köras och testas i en mer produktionsliknande miljö.

Testningen gick också bra. Deploymentflödet verifierades med TC-D1 till TC-D5, där lokal Docker-build, lokal körning, Cumulus-deployment, säkerhetskontroll och HTTPS kontrollerades. Utöver detta kördes även `npm test`, där 5 av 5 tester passerade, samt `npx tsc --noEmit` utan fel. Det gjorde att deploymenten inte bara blev något som "fungerade på min dator", utan något som verifierades.

För att knyta till föregående veckas iteration gav partnerövningen bra insikter i hur man kodgranskar. Genom att arbeta i mina klasskamraters repon fick vi testa olika flöden i praktiken. Övningen bekräftade att _Feature Branching_ är rätt strategi för projektet. Jag har, från och med iteration 6, använt mig av branches för att implementera nya features och göra specifika kodrättningar. Det har hjälpt mig isolera ny funktionalitet och gör det enkelt att granska koden via Merge Requests innan den slås ihop med `main`. Andra mer komplexa strategier, som GitFlow, valdes bort då de skulle skapa onödig administrativ overhead för ett projekt av denna storlek.

Jag valde också att använda `Closes #...` i Merge Request-beskrivningen i stället för direkt i commit-meddelandet. Det går att stänga issues via commit-meddelanden, men jag tycker att MR-beskrivningen passar bättre i mitt arbetssätt eftersom jag där kan skriva mer kontext, länka både feature-issue och test-issues samt visa vilka tester som har körts. Commit-meddelandet kan då hållas kort och fokuserat, medan MR:n blir platsen där kopplingen mellan krav, implementation och testning blir tydligare.

Rutinen för att mata AI:n blev också bättre. Katalogen `ai-context`, som nu finns som huvudkatalog i repot, uppdaterades konsekvent med nya krav, till exempel `11_mvp_requirements.md`, iterationsrapporter och testrapporter, vilket gör kontexten inför nästa sprint välkänd för AI:n.

**Utmaningar och lärdomar**

Reflektionen kring automatisering i GitLab tydliggjorde en brist i vårt nuvarande flöde, nämligen att vi fortfarande förlitar oss mycket på manuella steg. Även om Feature Branching fungerar bra i praktiken, måste byggen och tester just nu köras manuellt inför varje Merge Request. Det är en tidstjuv som kan leda till mänskliga fel när projektet växer.

Att få till HTTPS-certifikatet på driftsättningen tog också extra tid att konfigurera med Caddy, men det resulterade i en stabilare produktionsmiljö. Jag fick också en tydligare förståelse för skillnaden mellan lokal Docker Desktop och remote Docker mot Cumulus via `DOCKER_HOST`. Det är kraftfullt, men också något man måste vara försiktig med. Om miljövariabeln pekar fel kan man råka köra Docker-kommandon mot fel miljö.

En annan lärdom var att testfall inte bör dupliceras i flera issues. Först fanns risken att feature-issuet skulle innehålla samma teststeg som de separata test-issuesen. Det hade gjort dokumentationen svårare att underhålla. Därför är det bättre att låta test-issues innehålla detaljerna, medan feature-issuet bara visar vilka testfall som hör till featuren och om de är godkända eller inte. På så sätt blir testfallen lättare att uppdatera, köra och spåra. Se skärmdumpen nedan för illustration.

![image.png](https://raw.githubusercontent.com/wiki/Abbas288/tiktok-video-auto-editor/uploads/2cb62c234f22d865f5c6c447b3f99ba5/image.png){width=333 height=384}

## Uppdaterad Riskanalys

* **Tidigare risk:** Falsk trygghet där AI genererar mer kod än vi hinner testa.
* **Nuvarande risk:** Manuella processer. Utan en automatiserad CI/CD-pipeline finns det en risk att trasig kod godkänns i en Merge Request och försvårar underhållningen av main-branchen.
* **Ny teknisk risk:** Deploymenten är verifierad som webbdeployment, men den säger inte automatiskt något om framtida native mobilrelease, `expo-video`, GCS/Supabase-integration eller compile-servern.
* **Åtgärd:** Planera in tid för att automatisera tester och byggen direkt i GitLab CI/CD i nästa iteration. Fortsätta skilja på webbdeployment och framtida mobilrelease i dokumentationen.

## Tidsestimering och Tidsuppföljning

**Tidsuppföljning för Iteration 6**

_Notera: Timmar är sammanräknade utifrån min tidslogg som jag dokumenterar lokalt. Fokus har legat på driftsättning, möten och examinationer under perioden. Dokumentation och utveckling är hårt kopplade i detta projekt. Därför går det egentligen inte att separera dem helt, men det gjordes i nedanstående tabell för tydlighetens skull._

<table>
<tr>
<td>

**Kategori (Label)**
</td>
<td>

**Beskrivning av arbete**
</td>
<td>

**Estimerad tid (h)**
</td>
<td>

**Arbetat (h)**
</td>
</tr>
<tr>
<td>

**development**
</td>
<td>Feature-utveckling, driftsättning på Cumulus (Docker), HTTPS-fix</td>
<td>20</td>
<td>8.4</td>
</tr>
<tr>
<td>

**documentation**
</td>
<td>

Planering, uppdatering av wiki, `ai-context`, iterations- och testrapporter
</td>
<td>5</td>
<td>8</td>
</tr>
<tr>
<td>

**learning**
</td>
<td>Teoriläsning inför driftsättning, kurssajtens innehåll samt kurslitteratur</td>
<td>7</td>
<td>3</td>
</tr>
<tr>
<td>

**testing**
</td>
<td>Tester av issue #35 och HTTPS-fixen, inklusive TC-D1 till TC-D5, Jest och TypeScript-kontroll</td>
<td>2</td>
<td>1</td>
</tr>
<tr>
<td>

**process**
</td>
<td>Grupparbeten, möten, presentationer och examinationer, inklusive komplettering från vecka 6-iteration</td>
<td>8</td>
<td>11.5</td>
</tr>
<tr>
<td>

**Totalt (approx.)**
</td>
<td></td>
<td>42</td>
<td>

**32**
</td>
</tr>
</table>

## Tas med till nästa iteration

* **CI/CD-automatisering:** Sätta upp en pipeline i GitLab som automatiskt kör tester, TypeScript-kontroll och bygger projektet vid varje ny push eller Merge Request.
* **Vidareutveckling:** Fortsätta arbetet med appens kärnfeatures utifrån uppdaterade krav.
* **Videoflöde:** Börja undersöka riktig videouppspelning med `expo-video`, eftersom deploymenten inte testar den framtida native-upplevelsen.
* **Upprätthålla disciplin:** Fortsätta stänga issues och Merge Requests löpande för att hålla backloggen städad.
* **Tydligare spårbarhet:** Fortsätta använda Merge Requests som platsen där issues stängs med `Closes #...`, testfall sammanfattas och risker dokumenteras.
* **Krav på rätt nivå:** Var noga med att krav och user stories ska beskriva vad som ska uppnås och varför, inte låsa fast implementationen vid specifika komponenter, bibliotek eller state-lösningar. Acceptanskriterier ska därför vara tydliga men teknikneutrala, så att lösningen kan ändras utan att kravet i sig bryts.
* **Enhetligare testfall:** Testfallen ska uppdateras så att de följer samma struktur, med TC-D5 som mall. Alla steg som kontrollerar något ska ha motsvarande förväntat resultat, så att testfallen blir lättare att följa, granska och återanvända.