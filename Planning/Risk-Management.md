# Risk Management

## Hur min riskbild förändrades

Min riskbild har förändrats sedan jag bytte arbetssätt i vecka 4 (iteration 3). Initialt handlade riskerna om det tekniska genomförandet om jag skulle hinna bygga appens svåra delar.

Med AI producerar jag nu kod snabbare. Därför är min största risk inte längre att jag inte hinner bygga tillräckligt, utan att jag bygger mer än jag hinner förstå, testa och verifiera. Risken har därmed flyttats från ren produktion till kvalitet och säkerhet.

## Tidigare risker

I mitt tidigare arbetssätt (se iteration 2) låg fokus på tekniska flaskhalsar:

* **Komplex UX:** Tidsbrist för att bygga dynamiska och interaktiva flöden, såsom scenhantering och tidslinjer.
* **Videouppspelning i Expo:** Risken att videohanteringen inte skulle vara stabil nog och därmed slå ut appens kärnfunktionalitet.
* **Integrationer:** Problem med dataformat och externa beroenden som kunde stoppa utvecklingen

## Nya risker

Min nya övergripande risk är en falsk trygghet. Jag producerar kod snabbare än jag hinner verifiera den.

Detta skapar en illusion av att projektet går snabbt framåt, medan det i själva verket kan byggas upp en osynlig skuld av buggar och svag logik. Jag kan inte lita på koden bara för att den existerar eller fungerar i ett normalfall; jag måste bevisa att den håller i alla möjliga fall som jag kan komma på.

## Vad bristande tillit till koden innebär i praktiken

Konkreta risker med detta snabba arbetssätt inkluderar:

* **Ytlig förståelse:** Jag får kod där jag förstår riktningen men missar kanske bieffekter i koden.
* **Testningen halkar efter:** Implementationstakten springer ifrån verifieringstakten. Backloggen ser klar ut, men kvaliteten är okänd.
* **Falsk trygghet:** AI-genererade lösningar fungerar i enkla normalfall men kan krascha vid felaktig input eller extrema scenarier.
* **Följdfel:** När kod genereras snabbt sprids buggar snabbt. Ett litet fel i state-hanteringen kan slå ut flera delar av appen.
* **Ospecifika krav ger svag kod:** Vaga instruktioner till AI:n leder till inkonsekvent kodstruktur.

## Hur jag hanterar min nya riskbild

För att möta dessa kvalitetsrisker har jag anpassat mitt arbetssätt:

* **Verifiering före volym:** Målet är inte maximal mängd kod, utan maximal mängd _verifierad_ kod.
* **Tydligare krav:** Jag lägger mer tid på att definiera exakt vad som ska byggas. Det hindrar AI:n från att fylla i tomrum med felaktiga gissningar.
* **Tidig och regelbunden testning:** Jag testar manuellt och automatiskt så tidigt som möjligt för att stänga "tillitsgapet".
* **Ärlig dokumentation:** Jag dokumenterar inte bara det som fungerar utan även osäkerheter, svagheter och kvarstående risker.

## Sammanfattning

Min riskhantering har gått från att handla om tekniska hinder till att handla om tillit, kvalitet och verifiering.

Jag ser denna förändring som positiv, rolig och spännande. Det är bättre att befinna sig i ett läge där kod kan tas fram snabbt och granskas hårt än att projektet fastnar för att koden skrivs för långsamt. Det kräver dock disciplin. Mitt primära fokus framåt är inte att koda så mycket som möjligt utan att minska glappet mellan producerad och verifierad kod.