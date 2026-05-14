---
title: Iterationsrapport – vecka 6
---
## Mål

Målet med denna iteration var att fördjupa oss i GitLab-funktioner, testa varandras kodflöden samt genomföra projektets första driftsättning.

Specifika mål för perioden var att:

* Driftsätta applikationen på Cumulus (t.ex. issue #35) och säkra den med HTTPS (issue #42).
* Uppdatera `ai-context`-katalogen med nya MVP-krav (t.ex. issue #2), dokumentation, veckorapporter och ai-kontext  gällande driftsättningen.
* Hålla backloggen ren genom att acceptera väntande Merge Requests för färdiga features.
* Besvara examinationsfrågor och delta i grupparbeten för vecka  6.

## Reflektion

**Vad gick bra?**

Driftsättningen var en stor framgång. Applikationen paketerades i Docker, sattes upp på Cumulus-servern och skyddades med HTTPS via Caddy. Dokumentationen för detta (inklusive testfall) dokumenterades i GitLab Wiki.

För att knyta till föregående veckas iteration gav partnerövningen bra insikter i hur man kodgranskar. Genom att arbeta i mina klasskamraters repon fick vi testa olika flöden i praktiken. Övningen bekräftade att _Feature Branching_ är rätt strategi för projektet. Jag har, från och med iteration 6, använt mig av branches för att implementera nya features och göra specifika kodrättningar. Det har hjälp mig isolera ny funktionalitet och gör det enkelt att granska koden (via Merge Requests) innan den slås ihop med `main`. Andra mer komplexa strategier (som GitFlow) valdes medvetet bort då de skulle skapa onödig administrativ overhead för ett projekt av denna storlek.

Rutinen för att mata AI:n blev också bättre. Katalogen `ai-context` (finns nu som huvudkatalog i repot) uppdaterades konsekvent med nya krav (`11_mvp_requirements.md`), iterationsrapporter och testrapporter, vilket gör kontexten inför nästa sprint välkänd för AI:n.

**Utmaningar och lärdomar**

Reflektionen kring automatisering i GitLab tydliggjorde en brist i vårt nuvarande flöde, nämligen att vi fortfarande förlitar oss mycket på manuella steg. Även om Feature Branching fungerar bra i praktiken, måste byggen och tester just nu köras manuellt inför varje Merge Request. Det är en tidstjuv som kan leda till mänskliga fel när projektet växer.

Att få till HTTPS-certifikatet på driftsättningen tog också extra tid att konfigurera med Caddy, men det resulterade i en stabilare produktionsmiljö.

## Uppdaterad Riskanalys

* **Tidigare risk:** Falsk trygghet där AI genererar mer kod än vi hinner testa.
* **Nuvarande risk:** Manuella processer. Utan en automatiserad CI/CD-pipeline finns det en risk att trasig kod godkänns i en Merge Request och slår ut main-branchen.
* **Åtgärd:** Planera in tid för att automatisera tester och byggen direkt i GitLab (CI/CD) i nästa iteration.

## Tidsestimering och Tidsuppföljning

**Tidsuppföljning för Iteration 6 (4 maj – 11 maj)**

_Notera: Timmar är sammanräknade utifrån min tidslogg som jag dokumenterar lokalt. Fokus har legat på driftsättning, möten och examinationer under perioden._

<table>
<tr>
<td>

**Kategori (Label)**
</td>
<td>

**Beskrivning av arbete**
</td>
<td>

**Estimerad  tid (h)**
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
<td>Teoriläsning inför driftsättning (kurssajtens innehåll samt kurslitteratur)</td>
<td>7</td>
<td>3</td>
</tr>
<tr>
<td>

**testing**
</td>
<td>Tester av issue #35 (Driftsättning)</td>
<td>2</td>
<td>1</td>
</tr>
<tr>
<td>

**process**
</td>
<td>Grupparbeten, möten, presentationer och examinationer (notera att vi hjälptes åt med driftsättningen samt komplettering från vecka 6 iteration)</td>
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

* **CI/CD-automatisering:** Sätta upp en pipeline i GitLab som automatiskt kör tester (Jest) och bygger projektet vid varje ny push/Merge Request.
* **Vidareutveckling:** Fortsätta arbetet med appens kärnfeatures utifrån uppdaterade krav.
* **Upprätthålla disciplin:** Fortsätta stänga issues och Merge Requests löpande för att hålla backloggen städad.