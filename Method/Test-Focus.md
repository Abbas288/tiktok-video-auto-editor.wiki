# Test Focus

## Testning som kvitto på kvalitet

När AI genererar kod snabbt introduceras även fel, missförstånd och dolda antaganden i hög hastighet. Därför blir testning en förutsättning för att kunna avgöra om något faktiskt är klart.

Mitt fokus på testning fyller fyra avgörande funktioner i projektet:

* Upptäcka regressioner och buggar tidigt.
* Definiera vad korrekt beteende faktiskt innebär i praktiken.
* Förhindra att AI-genererad kod accepteras blint bara för att den ser rätt ut.
* Bygga verklig tillit till appen inför produktionssättning.

## Min teststrategi i tre nivåer

Eftersom appen innehåller interaktiva gränssnitt, tung tillståndshantering (state) och externa beroenden, räcker det inte med en enda testmetod. Jag arbetar utifrån tre kompletterande nivåer:

**1. Manuell verifiering av UX:** En app kan vara tekniskt "rätt" i koden men ändå vara oanvändbar för företaget. Den manuella testningen fokuserar på det som inte kan mätas i rena returvärden:

* Känns flödet, tempot och återkopplingen logisk för användaren?
* Går det att enkelt förstå scener och redigeringsflöden?
* Beter sig video och UI stabilt, även när jag växlar snabbt mellan olika vyer?

**2. Stresstestning och gränsfall (Edge cases):** AI-genererad kod brukar fungera utmärkt när allt går som det ska, men brister när systemet pressas. Därför kan jag inte nöja mig med normalfallet, utan jag måste aktivt försöka bryta appen genom att testa:

* Ovanligt stora mängder data eller extremt snabba uppdateringar av state.
* Tomma värden, felaktiga format eller trasiga länkar.
* Oväntade användarbeteenden (klicka på fel saker i fel ordning).
* Dåliga nätverksförhållanden.

**3. Automatiserad testning av kärnlogik:** Jag försöker inte automatisera allt, utan fokuserar på logik som är kritisk, repeterbar och känslig för regressioner – där ett fel snabbt kan sprida sig och slå ut hela appen. Detta inkluderar:

* State-hantering (Zustand).
* Funktioner som transformerar eller validerar data.
* Beräkningar och strukturering av projektinformation.

## Arkitektur för isolerad testning

För att de automatiska testerna ska vara snabba och pålitliga måste logiken kunna testas isolerat, utan att kopplas upp mot verkliga nätverk eller tunga databaser. Här förlitar jag mig på två tekniker:

* **Mockning:** Jag ersätter externa beroenden med kontrollerade "låtsasversioner". På så sätt kan jag styra exakt vilken indata som kommer in, simulera nätverksfel och testa logiken i ett vakuum.
* **Dependency Injection (DI):** Istället för att hårdkoda (låsa fast) ett beroende inuti en funktion, skickar jag in det utifrån. Genom att injicera beroendet blir det enkelt att byta ut den riktiga koden mot en mock när jag kör mina tester.

Jag ser inte denna testbara arkitektur som något jag lägger på i efterhand, det är en grundläggande del av själva lösningen.

## Testning som en förlängning av kraven

Min avsikt är att testerna inte ska vara slumpmässiga gissningar, utan en direkt förlängning av mina User Stories och acceptanskriterier (se wikisida "Quality Assurance" för mer info).

* Är kraven vaga, blir testningen vag.
* Har jag skarpa kriterier vet jag exakt hur jag ska bevisa att funktionen gör rätt sak.

På så sätt knyts hela min kvalitetssäkring ihop i följande flöde: 

**Kravspecifikation ➔ AI-driven implementation ➔ Testat och bevisat resultat**

## Sammanfattning

Mitt testfokus bygger på insikten att hög utvecklingshastighet kräver en hög grad av verifiering. Genom att kombinera manuell UX-verifiering, stresstestning och automatiserade tester (med hjälp av mockning och Dependency Injection) minskar jag glappet mellan producerad och verifierad kod. Testning är därför mitt viktigaste verktyg för att bevisa att det jag bygger faktiskt går att lita på.