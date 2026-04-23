# Quality Assurance

## Från kodfokus till verifiering och validering

Eftersom AI accelererar implementationen ligger mitt dagliga fokus inte längre på att skriva koden, utan på att verifiera och validera den. Att kvalitetssäkra, testa att koden är tillförlitlig (verifiering) och säkerställa att den faktiskt löser rätt problem för användaren (validering) utgör idag kärnan i mitt arbete.

## Kvalitetssäkring

Att utvecklingen går snabbare med AI betyder inte att koden blir bättre, bara att beslut fattas snabbare, fler antaganden och buggar introduceras i en högre takt. Kvalitet kan aldrig lämnas åt slumpen, utan måste aktivt styras av följande:

* Tydliga krav
* En inbyggd testbarhet
* En definition av vad som räknas som "klart" (se sektionen "Min 'Definition of Done'" nedan)

## Tydlig kravspecifikation och kvalitetssäkring

Kravspecifikationen är numera mitt viktigaste verktyg för kvalitetssäkring:

* **Vaga krav** låter AI:n fylla i tomrummen med egna antaganden, vilket ger kod som ser rimlig ut men löser fel problem.
* **Skarpa User Stories** (vem, vad, varför) lämnar inget åt slumpen och styr både maskinens implementation och min egen granskning mer effektivt.

Jag behandlar inte heller kvalitetssäkring som en sista kontroll i slutet av en sprint. Det är en iterativ process som är inbyggd i varje issue. För varje uppgift ser stegen ut så här:

1. **Definiera** funktionen och dess acceptanskriterier.
2. **Ta fram** en lösning (via AI och manuell kodning).
3. **Granska** koden mot acceptanskriterierna.
4. **Testa** lösningen (manuellt eller automatiskt) för att verifiera funktionen.
5. **Validera** lösningen mot helheten för att se om den fyller det tänkta användarbehovet.
6. **Dokumentera** vad som är testat och vilka risker som kvarstår.

## Min 'Definition of Done'

För att förhindra att en funktion godkänns bara för att den ser färdig ut, använder jag acceptanskriterier som min 'Definition of Done'.

Att ha tydliga acceptanskriterier gör det enklare att:

* Styra AI-implementationen i rätt riktning.
* Bedöma den genererade koden objektivt.
* Skapa relevanta testfall utifrån kraven.
* Hålla projektets scope under kontroll.

## Arkitektur för testbarhet

Mitt fokus på kvalitet påverkar också hur jag strukturerar min arkitektur. För att kunna verifiera systemet måste det vara byggt för att testas. Det innebär att jag:

* **Separerar logik och presentation:** Jag håller affärslogik och användargränssnitt (UI) strikt åtskilda.
* **Kapslar in externa beroenden:** Jag isolerar extern kod (som API:er och molntjänster) i separata filer. Då sprids inte tredjepartskod i appen, och det blir enkelt att mocka tjänsterna när jag kör automatiska tester.
* **Bygger isolerade moduler:** Logiken delas upp i små delar som går att automatiskt testa en och en.

## Min nuvarande kvalitetsprincip

Kod har inget värde förrän den är förstådd, verifierad och dokumenterad. Jag mäter framsteg i hur mycket av systemet jag faktiskt kan gå i god för och lita på och inte antalet rader kod eller komponeneter som existerar.

## Sammanfattning

Min roll har utvecklats från att producera kod till att säkerställa att rätt kod byggs, att den håller måttet och att den löser företagets problem. I ett arbetssätt där AI står för hastigheten, står mina user stories, acceptanskriterier och arkitektoniska val för kvaliteten. Snabb utveckling får aldrig leda till sämre kontroll, utan kräver istället mer disciplin, löpande verifiering och validering.