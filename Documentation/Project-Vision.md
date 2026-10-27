# **LeTrend Mobile — "The TikTok Catalyst"**

Nedanstende tabell innehåller uppgifter om själva projektet.

| Fält | Innehåll |
|------|----------|
| Namn | Abbas Faeq Hadi |
| Användarnamn | af223qz |
| Projektnamn | LeTrend Mobile |
| Produktägare | Abbas Faeq Hadi, LeTrend |
| Tech stack | React Native/Expo, Node.js/Express, Supabase |

## Problem

Restauranger, barer och caféer vet att de behöver synas på TikTok, men deras egna strategier missar ofta måltavlan. Problemet är inte att de saknar bra innehåll (exempelvis en kock som lagar mat), utan att de saknar förståelse för TikTok-kulturen och hur man klipper för att skapa engagemang. De har inte tid eller råd att anlita dyra produktionsbolag, och tröskeln för att göra det själva är för hög.

## Målgrupp

Serviceverksamheter (restauranger, caféer, barer) som vill bygga en stark närvaro på TikTok och nå ut till fler kunder, men som saknar teknisk kunskap inom videoredigering och content creation

## Konkurrenter & Marknad:

Befintliga verktyg som **CapCut** är kraftfulla, men kräver hög teknisk kunskap och tid för manuell redigering, vilket vår målgrupp saknar.

## **Vår lösning & Unika Egenskap (USP)**

En smart videoredigeringsapp (mobilversion inspirerad av CapCut) som fungerar som en digital TikTok-manager. Appen drivs av AI som analyserar trendande videor. När användaren laddar upp sitt genuina råmaterial, använder appen analysdatan för att automatiskt bygga ihop videon med rätt scenindelning, tempo och captions som efterliknar den aktuella trenden.

## **Värdet för kunden**

Kunden behöver inte bry sig om "högt produktionsvärde" eller lära sig redigering. De får ut äkta, trend-anpassade videor som faktiskt fungerar på TikTok. Det sparar tid och skapar ett äkta engagemang som i slutändan konverterar tittare till betalande gäster.

## Grundkrav

_What must the system do to solve the problem? Focus on value, not obvious things like "users can log in". Aim for 3-5 requirements. Full requirements with acceptance criteria go in _[_Requirements_](https://github.com/Abbas288/tiktok-video-auto-editor/wiki/Requirements)_._

- BR-1: Hjälpa avändaren att omvandla rått videomaterial till en färdig kortvideo anpassad för TikTok.
- BR-2: Minska behovet av manuell videoredigering genom att automatiskt föreslå eller bygga upp videons struktur utifrån analysdata.
- BR-3: Göra det möjligt för användaren att skapa marknadsföringsvideo utan att behöva djup teknisk kunskap inom videoredigering.
- BR-4: Stödja ett arbetsflöde som är tillräckligt snabbt och enkelt för att passa verksamheter med begränsad tid i vardagen.
- BR-5: Skapa innehåll som känns genuint och relevant för målgruppen, snarare än överproducerat eller generiskt.

## Tech stack

Följande tech stack kommer att användas i projektet

| Part | Technology | Why |
|------|------------|-----|
| Frontend | React Native / Expo | Passar bra för mobilapp, relevant för den typ av användning projektet riktar sig mot, och bra möjlighet att lära mig mobilutveckling. |
| Backend | Node.js/ Express | Enkelt att komma igång med, välkänt och passar bra för API-baserad kommunikation. |
| Database | Supabase | Redan relevant i projektets sammanhang och bra för lagring av metadata, mallar och annan projektrelaterad information. |
| Deployment | Expo Go / Lokal utvecklingsmiljö, senare möjlig molndrift för backend | Rimligt för kursprojektets omfattning. Gör det möjligt att snabbt testa appen under utveckling och senare koppla backend till molnmiljö vid behov- |

## Hur dokumentationen hänger ihop

Varje artefakt bygger på den föregående:

```
Documentation (Vad vi bygger & hur det är uppbyggt)
  ├─ Project Vision         - Övergrippande vision med projektet
  ├─ Requirements           - Detaljerade systemkrav baserade på visionen
  ├─ Architecture           - Systemets tekniska struktur
  ├─ Design                 - Användarflöden och gränssnitt
  └─ Contributing           - Regler för kodbidrag och samarbete

Planning & Method (Hur vi planerar och arbetar)
  ├─ Project Plan           - Milstolpar, tidsplan och avgränsningar
  ├─ Risk Management        - Identifiering och hantering av risker
  ├─ Development Strategy   - Arbetsmetodik (Git-flöde, branching)
  └─ QA & Test Focus        - Strategi för att säkra kodkvaliteten

Testing (Hur vi verifierar att kraven uppfylls)
  ├─ Test Specification     - Testfall (TC) som verifierar kraven i Requirements
  └─ Testrapport 1          - Faktiska resultat från att ha kört testfallen

Sprints (Genomförande)
  └─ Iteration 0 - v...     - Levande dokumentation över arbetet vecka för vecka

Delivery (Avslut & Leverans)
  ├─ Demo                   - Slutpresentation av systemet
  └─ Post Mortem            - Projektutvärdering och reflektion
```

Fyll i dessa i grov ordning – du behöver inte allt i förväg, men visionen bör finnas innan du skriver designen, och kraven innan testfall. Arkitekturen bör vara en kvalificerad gissning utifrån design och krav, men kan förändras genom iterationer.

Dessa är levande dokument. Återvänd till dem varje iteration allt eftersom din förståelse av problemet och lösningen utvecklas. Ett krav du skrev i iteration 1 kan behöva uppdateras i iteration 3 – det är förväntat, inte ett misstag.