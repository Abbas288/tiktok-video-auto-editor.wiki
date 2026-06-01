## User personas

**Persona: Sara**

| Fält | Värde |
|------|-------|
| Ålder / Bakgrund | 34 år / driver ett mindre café och sköter marknadsföring själv. |
| Mål | Skapa TikTok-anpassade videos snabbt utan avancerad redigeringskunskap. |
| Frustration | Hon har bra råmaterial men saknar tid, trendkänsla och klippvana. |
| Använder appen för att... | Importera en template, lägga in scenklipp, granska resultatet och exportera video. |

## Wireframes

Wireframes visar MVP:ns huvudvyer på ett översiktligt sätt för att förstå hur allt hänger ihop på den specifika sidan.

### Projektöversikt

```text
+--------------------------------------------------+
| My Projects                                      |
|--------------------------------------------------|
| Projects                                         |
| Create project   Copy AI prompt   Guide          |
|--------------------------------------------------|
| Create from template                             |
| Add JSON template                                |
|--------------------------------------------------|
| Projects                                  count  |
| [Project card] title, scenes, actions            |
|   Open   Rename   Delete                         |
+--------------------------------------------------+
```

**Syfte:** Startsidan ska vara projektöversikt, inte bara importvy.

### Template guide

```text
+--------------------------------------------------+
| Back   Guide                                     |
|--------------------------------------------------|
| Template guide                                   |
| What the JSON controls and what you add.         |
|--------------------------------------------------|
| What is included | What you add | How it works   |
|--------------------------------------------------|
| Flow                                             |
| 1. Create/import template                        |
| 2. Add one video per scene                       |
| 3. Preview and adjust edits                      |
| 4. Compile and export                            |
|--------------------------------------------------|
| AI prompt snippet                                |
| Copy                                             |
| BEGIN AI PROMPT                                  |
| ...                                              |
| END AI PROMPT                                    |
+--------------------------------------------------+
```

**Syfte:** Hjälpa användaren förstå templates utan att överbelasta startsidan.

### Editor

```text
+--------------------------------------------------+
| Back   Project title                             |
|--------------------------------------------------|
| Video preview / locked preview state             |
|--------------------------------------------------|
| Scene videos                                     |
| [Scene 1] description, duration, status           |
| [Scene 2] description, duration, status           |
|--------------------------------------------------|
| Selected scene panel                             |
| Replace video   Remove video   Trim controls     |
|--------------------------------------------------|
| Editor panels                                    |
| Text | Effects | Transitions | Audio | Export    |
+--------------------------------------------------+
```

**Syfte:** Användaren ska se vilken scen som redigeras och vad som saknas.

### Export

```text
+--------------------------------------------------+
| Export                                           |
| Compile                                          |
|--------------------------------------------------|
| Ready / error / progress                         |
| Save or Download       Open                      |
+--------------------------------------------------+
```

**Syfte:** Export ska ha kort status och tydliga actions.

## Användarflöden

### UF-1: Importera template

1. Användaren öppnar startsidan.
2. Användaren trycker på **Create project**.
3. Användaren väljer **Add JSON template**.
4. Systemet validerar filen.
5. Giltig template visas som projekt.
6. Ogiltig template ger fel utan krasch.

### UF-2: Förstå template

1. Användaren öppnar startsidan.
2. Användaren trycker på **Guide**.
3. Systemet visar kort template-förklaring och AI-prompt.
4. Användaren kan kopiera prompten.
5. Användaren går tillbaka till projektöversikten.

### UF-3: Lägg till scenklipp

1. Användaren öppnar ett projekt.
2. Användaren väljer en scen.
3. Användaren väljer egen MP4-fil.
4. Systemet kontrollerar längd.
5. För kort video nekas.
6. För lång video kräver trimintervall.
7. Godkänt klipp kopplas till rätt scen.

### UF-4: Redigera och preview

1. Användaren lägger till godkända klipp för alla scener.
2. Förhandsgranskningen (preview) låses upp.
3. Användaren granskar scener, text, effekter, övergångar och ljud.
4. User justerar värden i panelerna.
5. Systemet uppdaterar `EditSession`.

### UF-5: Compile och export

1. Användaren trycker på **Compile**.
2. Appen skickar compile-payload till compile-servern.
3. Servern renderar MP4 där FFmpeg-läge stödjer det.
4. Appen visar färdig output.
5. Användaren kan spara/ladda ner eller öppna videon.

### UF-6: Hantera projekt

1. Användaren öppnar projektöversikten.
2. Användaren öppnar åtgärdsmenyn (actions) för ett projekt.
3. Användaren kan öppna, byta namn eller ta bort projekt.
4. **Delete** kräver bekräftelse.
5. Eventuella fel hanteras snyggt utan krasch.

## Flödesschema

```mermaid
flowchart TD
  A[Projektöversikt] --> B[Importera JSON-mall]
  A --> C[Mallguide]
  A --> D[Öppna projekt]

  B --> E{Giltig mall?}
  E -->|Nej| F[Visa importfel]
  E -->|Ja| D

  D --> G[Checklista för scenvideor]
  G --> H[Välj scenvideo]
  H --> I{Tillräckligt lång?}
  I -->|Nej| J[Visa fel för längd]
  I -->|Ja| K{Behöver trimmas?}
  K -->|Ja| L[Välj trimningsintervall]
  K -->|Nej| M[Godkänn scenvideo]
  L --> M
  M --> N{Alla scener godkända?}
  N -->|Nej| G
  N -->|Ja| O[Förhandsgranska och redigera]
  O --> P[Kompilera]
  P --> Q[Spara / Ladda ner / Öppna]
```

## Designbeslut

| Beslut | Varför |
|--------|--------|
| Mobile-first layout | Målgruppen skapar och granskar videoklipp snabbt. |
| Projektöversikt som startsida | Användaren ska hantera projekt, inte behöva leta efter importflödet. |
| Separat template-guide | Hjälptext finns nära men stör inte huvudflödet. |
| Scene-first redigering | Template-JSON och redigering bygger på scener. |
| Låst preview tills alla scener är godkända | Användaren ska inte förväxla saknat material med riktig preview. |
| Kompakta scenkort | Beskrivning, längd och status är tillräckliga för MVP:n. |
| Inline-feedback | Fel visas nära handlingen som orsakade felet. |
| Enkel och tydlig exportpanel | Export ska visa status och actions enkelt utan upprepning. |
| Separera Spara/Ladda ner och Öppna | Spara eller öppna en fil representerar två olika användarintentioner (terminologi: spara på mobil, ladda ner i desktop) |
| Ingen separat vy för förhandsgranskning efter redigering | Riktig preview sker i editorn via VideoStage. |
| Ikonknappar med text (labels) | Ikoner ger snabb skanning, labels minskar missförstånd. |
| Mörkt UI i redigeraren (Dark mode) | Passar videoarbete och framhäver previewytan. |

## UX-risker och uppföljning

| Risk | Planerad hantering efter kursens slut |
|------|---------------------------------------|
| Preview skiljer sig från renderad video | Dokumentera begränsning och förbättra iterativt. |
| Större templates kan bli svåra att överblicka | Lägg till progress/status vid behov. |
| Web och mobil beter sig olika vid media/export | Testa båda miljöerna och visa tydlig fallback. |
| AI-genererade templates kan vara otydliga | Ge exakta och kopierbara importfel. På så sätt kan användaren fixa problemet manuellt eller använda felmeddelandet som en prompt för att låta AI:n generera en rättad JSON. |

## Scope

**Observera:** MVP:n analyserar _inte_ TikTok-videon inuti mobilappen. Appen använder en redan genererad Template-JSON, låter användaren lägga in egna scenklipp och skickar sedan all redigeringsdata vidare till compile-servern för rendering.

## Avslutning

Designen levererar ett målinriktat MVP-flöde som guidar oerfarna användare (som Sara) linjärt från mall till färdig video. Genom att rensa bort sidospår och enbart visa nödvändiga val i stunden (t.ex. genom att hålla förhandsgranskningen låst tills scenerna är godkända) undviks kognitiv överbelastning helt.