---
title: Överlämning till extern uppdragsgivare
---
## Syfte

Den här sidan beskriver hur projektet överlämnas till den externa uppdragsgivaren efter kursens slut. Projektet har genomförts individuellt inom kursen 1DV613, men med ett verkligt behov från en extern person och ett litet startup som utgångspunkt.

Målet är att göra överlämningen tydlig, realistisk och användbar utan att ge intryck av att MVP:n är en färdig produktionslösning.

## Uppdragsgivare och samarbetsform

Uppdragsgivaren är en extern person med koppling till ett mindre startup. Personen har ett konkret behov som kan lösas med mjukvara och har bidragit med idéer, behovsbild och en omfattande produktspecifikation.

Eftersom vi känner varandra sedan tidigare har kommunikationen varit direkt och enkel. Jag har ändå behandlat samarbetet som ett professionellt studentprojekt:

- Jag har förklarat att projektet är kursstyrt.
- Jag har beskrivit mitt agila arbetssätt med iterationer, återkoppling och avgränsningar.
- Jag har varit tydlig med att kurskraven styr prioriteringen.
- Jag har haft löpande avstämningar kring idéer, behov och progress.
- Jag har förklarat att vissa önskemål behöver flyttas till framtida arbete.

## Arbetssätt

Projektet har genomförts iterativt. I praktiken betyder det att jag har byggt ett mindre fungerande flöde först och sedan förbättrat det stegvis.

Det viktigaste arbetssättet har varit:

1. Förstå behovet.
2. Bryta ner det till mindre krav och issues.
3. Bygga en avgränsad del.
4. Testa den.
5. Dokumentera resultatet.
6. Ta med lärdomarna till nästa iteration.

Detta passade projektet bättre än att försöka bygga hela den ursprungliga specifikationen direkt. Appen innehåller många tekniska risker, särskilt video, templates, preview, export och serverbaserad rendering.

## Leveransomfattning

Den levererade MVP:n fokuserar på kärnflödet:

```text
Template-JSON -> projekt -> editor -> scenvideor -> preview -> compile -> renderad video
```

Det innebär att appen kan demonstrera huvudidén bakom produkten utan att försöka vara en fullständig kommersiell videoplattform.

MVP:n visar särskilt:

- import och validering av Template-JSON
- projektöversikt
- redigering av scener
- egna scenvideor per scen
- text, effekter, ljud och transitions
- preview/timeline
- compile-payload
- compile-server med FFmpeg
- exportflöde för renderad video
- CI/CD och Cumulus-deployment

## Avgränsningar

Jag har inte försökt leverera hela uppdragsgivarens ursprungliga specifikation. Det hade gjort projektet för stort och svårare att kvalitetssäkra inom kursens tidsram.

De viktigaste avgränsningarna är:

- Appen analyserar inte TikTok-videor själv.
- Upstream AI/API ligger utanför mobilappens MVP.
- Appen är inte en fullständig CapCut-ersättare.
- Pixelperfekt matchning mellan preview och renderad video är inte garanterad.
- Datalagring för användare och media är medvetet bortvald i MVP:n.
- Supabase/GCS eller annan molnlagring är framtida arbete.

## Etisk avvägning kring datalagring

En viktig avvägning var att inte inkludera permanent datalagring i MVP:n. Skälet är att en lösning med användarkonton, uppladdade medier och långsiktig lagring snabbt skapar ansvar kring personuppgifter, säkerhet och åtkomstkontroll.

För kursens MVP valde jag därför en smalare lösning som prioriterar funktion, testbarhet och minskad risk framför bredare datainsamling.

Om projektet fortsätter efter kursen behöver datalagring införas med tydliga beslut kring:

- vilka data som samlas in
- varför de behövs
- hur länge de lagras
- vem som har åtkomst
- hur filer skyddas
- hur radering och export av data hanteras
- hur lösningen följer relevant lagstiftning

Mer om detta finns på wikisidan **Etiskt förhållningssätt**.

## Överlämning efter kursen

Uppdragsgivaren har informerats om att den huvudsakliga demonstrationen sker efter kursens slut. Det har varit en rimlig avvägning eftersom projektet först behövde uppfylla kursens krav på process, testning, dokumentation och leverans.

Vid överlämningen kommer följande visas:

1. Kort bakgrund och syfte.
2. Vad MVP:n kan göra.
3. Hur Template-JSON används.
4. Hur editorn fungerar.
5. Hur egna scenvideor läggs till.
6. Hur compile och export fungerar.
7. Vilka begränsningar som finns.
8. Vad som krävs för fortsatt utveckling.

## Material som ingår i överlämningen

Överlämningen består inte bara av appen. Den ska också göra projektet begripligt för framtida utveckling.

Relevant material:

- GitLab-repo med kodbas.
- README med körning och verifiering.
- Wiki med vision, krav, arkitektur, design, testning, etik och deployment.
- Issues och Merge Requests som visar utvecklingshistorik.
- Testfall och testrapporter.
- `ai-context` och projektguide för AI-stöd.
- Kända begränsningar och framtida förbättringar.

## Kvarstående arbete

För att gå från MVP till release krävs:

- stabil upstream AI/API för att skapa Template-JSON från videoreferenser
- säker och laglig datalagring
- tydligare användarkonton och behörighet
- bättre mediahantering
- robustare köbaserad rendering
- mer systemtest och E2E-test
- bättre matchning mellan preview och serverrendering
- tydligare produktdesign för riktiga slutanvändare

## Slutsats

Samarbetet med uppdragsgivaren har gett projektet ett verkligt sammanhang, men projektet har fortfarande varit ett kursprojekt. Jag har därför prioriterat ett fungerande, testbart och dokumenterat MVP-flöde över att försöka bygga hela produktvisionen direkt.

Överlämningen ska vara ärlig: appen visar att idén är tekniskt möjlig, men den behöver mer arbete innan den kan behandlas som en färdig produktionslösning.