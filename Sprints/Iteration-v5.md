---
title: Iterationsrapport – vecka 5
---
## Inledning och Status

Jag var sent ute med att publicera denna iterationsrapport på GitLab Wikin. Jag har fört anteckningar och skrivit på den lokalt i ett textdokument under veckan, men publicerar den i sin helhet först nu. Veckans fokus har varit att bygga en stabil grund för appen (Issue #1) och att få ordning på mitt arbetsflöde med AI-verktygen.

## Analys av iterationen och AI-arbetsflödet

Under denna iteration lade jag mycket tid på att jobba med min `ai-context`  katalog (se repo) och att utvärdera hur jag bäst interagerar med AI:n.

Jag började med att använda Gemini CLI, men insåg snabbt att det verktyget var för "dumt" och svårt att manövrera för mina behov just nu. CLI:t lyssnade inte på mina instruktioner. Det ändrade i md-filerna trots att jag tydligt angav att det inte fick göra det. Dessutom läste det in filer som egentligen inte behövdes för min specifika prompt, och gjorde ändringar i flera filer samtidigt vilket snabbt gjorde att man tappade överblicken. Jag stötte också på problem med att CLI:t hade en större begränsning på mängden data den kunde läsa in per prompt.

När jag insåg nackdelarna med CLI:t gick jag över till Geminis webbsajt. På webben kunde jag granska kodförslagen en fil i taget innan jag bestämde mig för att acceptera koden och manuellt föra över den till min kodbas. Detta har minimerat antalet buggar och hjälpt mig att styra projektet i rätt riktning med mer kontroll över arkitekturen.

## Teknisk leverans

Den tekniska leveransen kretsade kring **Issue #1**, där jag introducerade en stabil grund för inläsning av template-data.

**Hur Issue #1 uppfylls:** Applikationen konsumerar nu all data via ett Repository-mönster (Dependency Injection) och validerar okänd input. UI:t bygger inte längre direkt på rådata. Ogiltiga mall-ID:er eller felaktiga dataföljder fångas i try/catch-block och kraschar inte applikationen, utan hanteras graciöst.

**Testfall som täcks:**

* **TC1.1:**  Startsidans rutt visar listan med templates.
* **TC1.2 & TC1.3:** Navigeringen skickar ID till editorn som laddar upp instansen i `EditSession`.
* **TC1.6:** Ogiltigt ID kraschar inte appen; istället renderas en "Go Back"-knapp.
* **TC2.1 - TC2.6:** Manuell typkontroll i `parseTemplate.ts` (Domain) uppfyller krav genom att avvisa ofullständiga objekt, kontrollera start- och varaktighetstider samt hantera okänd data utan `any`.

## Risker

* **Typ-synkronisering:** Motsättningen mellan filerna `template.ts` och `schema.ts` löstes genom uppdaterade imports i frontend. En risk är att eventuella gamla imports från `template.ts` dröjer sig kvar och skapar kompileringsfel vid vidareutveckling.
* **Manuell validering:** Eftersom vi använder en manuell typerror-logik, måste denna manuellt uppdateras i koden varje gång Schemat får nya fält. Kan importera  Zod/Yup-bibliotek för schema-validering) som åtgärd.

## Tidsestimering och uppföljning

| Uppgift | Estimerad tid (h) | Verklig tid (h) |
|---------|-------------------|-----------------|
| Strukturera och felsöka AI-arbetsflöde (`ai-context`, CLI vs Web) | 8 | 16 |
| Utveckling Issue #1 (Validering, Repository, Zustand, Routing) | 7 | 9 |
| Examination och göra code review och contribution på klasskramraters kodbas | 3 | 4 |
| Dokumentation, QA & Testning (Manuella UI-tester, skriva Test Report 1, Jest)  | 10 | 7 |
| Genomgång av kursmaterial för vecka 5 | 2 | 1 |
| **Totalt** | **30 h** | **37 h** |

**Kommentar på tid:** Övergången från CLI till webb krävde en tid för att hitta rätt form, och det dök upp några oförutsedda buggar i Expo Router-arkitekturen under testningen som krävde omarbetning. Den nedlagda tiden på struktur och arkitektur är dock en investering som kommer att göra nästa fas mycket snabbare.

## Tas med till nästa iteration

Nu när grunden är validerad är nästa steg att koda logiken för att spela upp källvideon enligt de definierade starttiderna.