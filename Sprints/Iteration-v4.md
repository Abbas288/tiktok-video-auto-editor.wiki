---
title: Iterationsrapport — vecka 4
---
# Mål för iterationen

Målet med denna iteration var att gå från krav till implementation och etablera det ramverk som kursen kräver (projektskelett, linter, testplan, definition of done).

Mina mål för denna vecka var att:

* Påbörja implementation från sprint backlog.
* Fortsätta minimera projektets största risker (spikes).
* Formulera en testplan utifrån det som implementerats.
* Tydliggöra arkitekturen (klassdiagram/lagerindelning).
* Knyta ihop tidigare iterationsrapporter med den nya AI-integrerade approachen (se wikisidorna under kategorierna 'Planning' och 'Method' i vänstermenyn).
* Uppdatera issue-strukturen i GitLab.
* Genomföra grupparbete med fokus på arkitektur, test och implementation.

## Reflektion

**Vad gick bra?**

Det strategiska skiftet jag gjorde i förra iterationen är nu formulerat i wiki (se Project Plan i vänstermenyn). Den nya hybridmodellen gav mig en tydligare riktning. Googles Gemini kommer agera motor för boilerplate och jag styr arkitektur, kvalitetssäkring (eng. Quality Assurance, QA) och verifiering/validering. Under grupparbetet presenterade jag min mjukvaruarkitektur i fyra lager (presentation, applikation, domän och infrastruktur). Den preliminära arkitekturskissen gav en bra brygga mellan kraven och kodbygget.

En annan förändring var GitLab-strukturen. Genom att märka issues med prefix (`USER_STORY:`, `TASK:`, `SYSTEM:`) och använda labels (`feature`, `test`, `docs`, `style`) är backloggen nu enklare att prioritera ifrån. Jag har också anpassat min planering efter vad som funkar bäst för mig: GitLab används nu för kod- och kravrelaterade issues medan övrig planering, såsom teoriläsning, dokumentationsutkast och egna anteckningar, hanterar jag separat i en anteckningsbok för att minska mentalt brus.

**Utmaningar och lärdomar**

Tyvärr blev denna iteration inte den implementationsvecka jag hade planerat. Influensa i kombination med ett pressat schema tvingade mig att prioritera teorin, arkitekturen och förberedelserna inför examinationen.

Tidsestimeringen var fortfarande en utmaning: det som såg ut som några timmars inläsning om Docker och kursmaterial tog i praktiken nästan en och en halv arbetsdag (särskilt med hänsyn till sjukdomen). Kodningen trängdes undan.

Jag insåg också att stora issues blir svårhanterliga. Jag måste bli bättre på att bryta ner dem i child items/tasks för att kunna stänga avslutade moment snabbare.

## Uppdaterad Riskanalys

Under presentationen diskuterade jag hur mitt strategibyte har ritat om min riskbild:

* **Tidigare risker:** Fokuserade på produktionshinder (Tidbrist för komplex UX, instabil videouppspelning i Expo).
* **Nuvarande huvudrisk:** Fokuserar på tillitsgapet. AI möjliggör snabbare kodskrivande men det betyder att felhantering, buggar och edge cases introduceras lika snabbt. Risken ligger nu i "falsk trygghet", dvs. att jag producerar mer kod än jag hinner förstå och verifiera.
* **Åtgärd:** Testning och skarp arkitektur blir mitt enda försvar. AI minskar inte behovet av disciplin, det ökar det.

## Tidsestimering och Tidsuppföljning

**Tidsuppföljning för Iteration 4**

_(Notera: Tidsestimaten var skeva. Teori och dokumentation krävde mycket mer tid än planerat och tid för implementering och testning fick skjutas upp på grund av sjukdom)._

<table>
<tr>
<td>

**Kategori (Label)**
</td>
<td>

**Beskrivning av arbete**
</td>
<td>

**Estimerat (h)**
</td>
<td>

**Arbetat (h)**
</td>
</tr>
<tr>
<td>

**development**
</td>
<td>Projektskelett, arkitektur/klassdiagram, implementation</td>
<td>15</td>
<td>

\-
</td>
</tr>
<tr>
<td>

**documentation**
</td>
<td>Wiki, testplan, iterationsrapport, grupparbete, presentation</td>
<td>8</td>
<td>13</td>
</tr>
<tr>
<td>

**learning**
</td>
<td>Kursmaterial v.4, Docker, arkitektur</td>
<td>4</td>
<td>14</td>
</tr>
<tr>
<td>

**testing**
</td>
<td>Struktur för testfall och JSON-validering</td>
<td>12</td>
<td>

\-
</td>
</tr>
<tr>
<td>

**process**
</td>
<td>Omstrukturering av GitLab (issues, labels, backlog)</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>

**Totalt**
</td>
<td></td>
<td>

**40**
</td>
<td>

**28**
</td>
</tr>
</table>

## Tas med till nästa iteration

Nästa iteration måste fokusera på att ta igen förlorat momentum i kodproduktionen utan att kompromissa med den nya strategins krav på testning och verifiering.

1. **Öka implementationstempot:** Få kod att landa i repot och få åtminstone hälften av det förväntade flödet att fungera.
2. **GitLab-disciplin:** Dela upp stora issues i child items (tasks) med egna tidsestimat för att skapa ett bättre arbetsflöde.
3. **Från testplan till testissues:** Skapa konkreta test-issues (ex. `TEST_CASE1.1:`) i GitLab baserat på formatet från de skrivna kraven.
4. **Minska tillitsgapet:** Knyta ihop arkitekturen med körbar, testad kod (ex. stänga JSON-valideringstester).