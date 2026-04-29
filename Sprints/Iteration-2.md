---
title: Iterationsrapport 2 (vecka 3)
---
# **Reflektion**

**Vad gick bra? Vad gick mindre bra? Vad tas med till nästa iteration?**

Denna iteration markerade en övergång från en introduktionsfas till ett mer strukturerat arbetssätt.

Jag började använda GitLabs funktioner under denna iteration. Jag satte upp sprints via iterations cadence och började använda issues som kravspecifikation. Detta gjorde att arbetet blev mer konkret och lättare att strukturera. Samtidigt uppstod flera problem längs vägen, vilket diskuteras längre ner i texten.

Arbetet med kravspecifikation var centralt under denna iteration. Jag formulerade både user requirements och system requirements och försökte konsekvent utgå från användarperspektivet genom user stories, vilket ligger i linje med kurslitteraturen (Sommerville, kapitel 4).

Grupparbetet fortsatte i form av presentation 2, där vi arbetade med krav, planering och teststrategier. Detta gav en djupare förståelse för hur krav kopplas till testning samt skillnaden mellan funktionella och icke-funktionella krav (kapitel 4, 8 och 23).

Det som inte fungerade lika bra var fortfarande tidsloggningen och planeringen. Jag missförstod delar av GitLabs funktionalitet, särskilt iterations cadence, issue tracking och child items, vilket gjorde att jag inte loggade korrekt och saknade en korrekt sprintstruktur.

Ett konkret problem var att GitLabs iterations inte gick att anpassa till kursens veckostruktur. Istället för att följa måndag–söndag blev iterationerna låsta till söndag–lördag, vilket skapade onödig friktion i planeringen.

Jag ser också en risk i att förlita mig på GitLabs inbyggda funktioner som milestones och iterations cadence. De kan bli tidstjuvar som tar fokus från själva utvecklingen. Framåt kommer jag använda dem selektivt för struktur, men inte som verktyg för loggning/planering.

Jag kom igång med tidsloggning först under denna iteration, men lyckades endast logga 70-80 % av den faktiska arbetstiden. Målet till nästa iteration är att uppnå 100% täckning för att få mer tillförlitlig data för uppföljning och estimering.

**Tas med till iteration 3:**

* Förbättra tidsloggning
* Strukturera sprint backlog tydligare (om möjligt, annars gå vidare)
* Påbörja implementation av kärnfunktionalitet

---

# **Mål för denna iteration**

Målet med iteration 2 var att etablera en fungerande projektstruktur och kravspecifikation.

Specifika mål:

* Sätta upp sprintstruktur via GitLab (iterations cadence)
* Skapa issues som kravspecifikation
* Skilja på user requirements och system requirements
* Definiera acceptanskriterier
* Påbörja tidsestimering
* Genomföra grupparbete och presentation (krav, planering, teststrategi)
* Fördjupa riskanalys

---

# **Tidssammanställning**

Viktig notering: Endast mellan 70 % och 80 % av faktisk arbetstid loggades.

---

## Uppskattad tidsfördelning

| Label | Issues | Estimated (h) | Actual (h) |
|-------|--------|---------------|------------|
| development | Struktur + viss implementation | 4 | 5 |
| documentation | Krav, riskanalys, presentation | 20 | 15 |
| learning | Teststrategier, krav, Gitlabs funktioner | 5 | 10 |
| coding | Beta av en issue | 4 | \- |
| **Total** |  | **33** | **30** |

---

# **Kravspecifikation (exempel)**

### Användarkrav

Som användare vill jag att videon spelas upp baserat på definierade scener.

### Systemkrav

Systemet ska kunna läsa, validera och använda en template JSON.

---

# **Riskanalys**

**Hög risk:**

* **Videouppspelning från GCS:** Kärnfunktion. Funkar inte detta faller hela appen. Måste testas tidigt.
* **Scope creep i UI:** Risk att UI blir för avancerat och tar all tid. Börja med enkel MVP.
* **Kompileringsserver:** Risk att payload inte matchar servern. Testa integration tidigt.

**Låg risk:**

* **JSON-schema förändringar:** Gemini Vertex API:et kan ändras → kräver omkodning, men sannolikheten bedöms som låg.

---

# **Tidsestimering (issues backlog)**

Totala estimeringen för projektets funktionalitet ligger på ca **76 timmar**. Man kan förstås också inkludera **20 extra timmar** som en marginal för tekniska utmaningar, särskilt kring video, synkronisering och UI-interaktioner.

---

# **Framåtblick (Iteration 3)**

* Implementera JSON parsing
* Påbörja videouppspelning
* Testa kritiska tekniska risker
* Förbättra struktur i kod och påbörja testning