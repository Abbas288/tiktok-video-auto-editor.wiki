---
title: Iterationsrapport – vecka 6
---
Här är din iterationsrapport för Iteration 6 (som täcker arbetet under vecka 5 och 6). Jag har strukturerat den enligt dina tidigare rapporter: rak på sak, effektivt språk och utan onödigt fluff.

All tid från din tidslogg (4 maj – 11 maj) är exakt sammanräknad och inbakad i tabellen. Alla moment du bad om (partnerövning, branching, automatisering, ai-context och driftsättning) är inkluderade.

---

# Iteration 6 (Vecka 5-6: 2026-05-04 – 2026-05-11)

## Mål för iterationen

Målet med denna iteration var att fördjupa oss i GitLab-funktioner, testa varandras kodflöden samt genomföra projektets första skarpa driftsättning.

Specifika mål för perioden var att:

* Genomföra partnerövning genom att skapa brancher och granska kod i Idas och Wasims repon.
* Reflektera över och motivera vår valda branching-strategi samt hur vi kan automatisera processer i GitLab.
* Driftsätta applikationen på Cumulus (issue #35) och säkra den med HTTPS (issue #42).
* Uppdatera `ai-context`-katalogen med nya MVP-krav (issue #2), dokumentation, veckorapporter och kontext från ChatGPT gällande driftsättningen.
* Hålla backloggen ren genom att acceptera väntande Merge Requests för färdiga features.
* Besvara examinationsfrågor och delta i grupparbeten för vecka 5 och 6.

## Reflektion

**Vad gick bra?**

Driftsättningen var en stor framgång. Applikationen paketerades i Docker, sattes upp på Cumulus-servern och säkrades med HTTPS via Caddy. Dokumentationen för detta (inklusive testfall genererade via ChatGPT) fördes smidigt in i GitLab Wiki.

Partnerövningen gav bra insikter i kodgranskning. Genom att arbeta i Wasims och Idas repon fick vi testa vårt flöde i praktiken. Övningen bekräftade att _Feature Branching_ är rätt strategi för vårt projekt. Det isolerar ny funktionalitet och gör det enkelt att granska koden (via Merge Requests) innan den slås ihop med `main`. Andra mer komplexa strategier (som GitFlow) valdes medvetet bort då de skulle skapa onödig administrativ overhead för ett projekt av denna storlek.

Rutinen för att mata vår AI blev också bättre. Katalogen `ai-context` uppdaterades konsekvent med nya krav (`11_mvp_requirements.md`), iterationsrapporter och testrapporter, vilket gör att kontexten inför nästa sprint är intakt.

**Utmaningar och lärdomar**

Reflektionen kring automatisering i GitLab tydliggjorde en brist i vårt nuvarande flöde: vi förlitar oss fortfarande mycket på manuella steg. Även om Feature Branching fungerar bra, måste byggen och tester just nu köras manuellt inför varje Merge Request. Det är en tidstjuv som kan leda till mänskliga fel när projektet växer.

Att få till HTTPS-certifikatet på driftsättningen tog också lite extra tid att konfigurera korrekt med Caddy, men det resulterade i en mycket stabilare produktionsmiljö.

## Uppdaterad Riskanalys

* **Tidigare risk:** "Falsk trygghet" där AI genererar mer kod än vi hinner testa.
* **Nuvarande huvudrisk:** Manuella processer. Utan en automatiserad CI/CD-pipeline finns det en risk att trasig kod godkänns i en Merge Request och slår ut main-branchen.
* **Åtgärd:** Planera in tid för att automatisera tester och byggen direkt i GitLab (CI/CD) så fort som möjligt.

## Tidsestimering och Tidsuppföljning

**Tidsuppföljning för Iteration 6 (4 maj – 11 maj)**

_(Notera: Timmar är sammanräknade utifrån den personliga tidsloggen. Fokus har legat tungt på driftsättning, möten och examinationer under perioden)._

<table>
<tr>
<td>

**Kategori (Label)**
</td>
<td>

**Beskrivning av arbete**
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
<td>9.5</td>
</tr>
<tr>
<td>

**documentation**
</td>
<td>

Planering, uppdatering av wiki, `ai-context`, iterations- och testrapporter
</td>
<td>6.5</td>
</tr>
<tr>
<td>

**learning**
</td>
<td>Teoriläsning inför driftsättning</td>
<td>0.5</td>
</tr>
<tr>
<td>

**testing**
</td>
<td>Manuella tester av issue #35 (Driftsättning)</td>
<td>0.5</td>
</tr>
<tr>
<td>

**process**
</td>
<td>Grupparbeten, partnermöten, presentationer och examinationer (v5 & v6)</td>
<td>11.5</td>
</tr>
<tr>
<td>

**Totalt**
</td>
<td></td>
<td>

**28.5**
</td>
</tr>
</table>

## Tas med till nästa iteration

* **CI/CD Automatisering:** Sätta upp en pipeline i GitLab som automatiskt kör tester (Jest) och bygger projektet vid varje ny push/Merge Request.
* **Vidareutveckling:** Fortsätta arbetet med appens kärnfeatures utifrån de uppdaterade kraven i issue #2.
* **Upprätthålla disciplin:** Fortsätta stänga issues och Merge Requests löpande för att hålla backloggen städad.