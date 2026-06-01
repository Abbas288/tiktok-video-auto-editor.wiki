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

### Project overview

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

## User flows

### UF-1: Importera template

1. User öppnar startsidan.
2. User trycker på **Create project**.
3. User väljer **Add JSON template**.
4. Systemet validerar filen.
5. Giltig template visas som projekt.
6. Ogiltig template ger fel utan krasch.

### UF-2: Förstå template

1. User öppnar startsidan.
2. User trycker på **Guide**.
3. Systemet visar kort template-förklaring och AI-prompt.
4. User kan kopiera prompten.
5. User går tillbaka till projektöversikten.

### UF-3: Lägg till scenklipp

1. User öppnar ett projekt.
2. User väljer en scen.
3. User väljer egen MP4-fil.
4. Systemet kontrollerar längd.
5. För kort video nekas.
6. För lång video kräver trimintervall.
7. Godkänt klipp kopplas till rätt scen.

### UF-4: Redigera och preview

1. User lägger till godkända klipp för alla scener.
2. Preview låses upp.
3. User granskar scener, text, effects, transitions och audio.
4. User justerar värden i panelerna.
5. Systemet uppdaterar EditSession.

### UF-5: Compile och export

1. User trycker på **Compile**.
2. Appen skickar compile-payload till compile-servern.
3. Servern renderar MP4 där FFmpeg-läge stödjer det.
4. Appen visar färdig output.
5. User kan spara/ladda ner eller öppna videon.

### UF-6: Hantera projekt

1. User öppnar projektöversikten.
2. User öppnar actions för ett projekt.
3. User kan öppna, byta namn eller ta bort projekt.
4. Delete kräver bekräftelse.
5. Fel visas utan krasch.

## Flödesschema

```mermaid
flowchart TD
  A[Project overview] --> B[Import JSON template]
  A --> C[Template guide]
  A --> D[Open project]

  B --> E{Valid template?}
  E -->|No| F[Show import error]
  E -->|Yes| D

  D --> G[Scene video checklist]
  G --> H[Select scene video]
  H --> I{Video long enough?}
  I -->|No| J[Show duration error]
  I -->|Yes| K{Needs trim?}
  K -->|Yes| L[Choose trim interval]
  K -->|No| M[Approve scene video]
  L --> M
  M --> N{All scenes approved?}
  N -->|No| G
  N -->|Yes| O[Preview and edit]
  O --> P[Compile]
  P --> Q[Save / Download / Open]
```

## Designbeslut

| Beslut | Varför |
|--------|--------|
| Mobile-first layout | Målgruppen skapar och granskar videoklipp snabbt. |
| Project overview as start page | Användaren ska hantera projekt, inte leta efter importflödet. |
| Separate template guide | Hjälptext finns nära men stör inte huvudflödet. |
| Scene-first editing | Template-JSON och redigering bygger på scener. |
| Locked preview until all scene videos are approved | Användaren ska inte förväxla saknat material med riktig preview. |
| Short scene cards | Description, duration och status räcker i MVP:n. |
| Inline feedback | Fel visas nära handlingen som orsakade felet. |
| Compact export panel | Export ska visa status och actions utan upprepning. |
| Save/Download and Open separated | Spara/ladda ner och öppna är olika intentioner. |
| No separate preview route | Riktig preview sker i editorn via VideoStage. |
| Icon buttons with labels | Ikoner ger snabb scanning, labels minskar missförstånd. |
| Dark editor UI | Passar videoarbete och gör previewytan tydligare. |

## UX-risker och uppföljning

| Risk | Planerad hantering |
|------|--------------------|
| För mycket text i UI | Korta labels och flytta hjälptext till Guide. |
| Preview skiljer sig från renderad video | Dokumentera begränsning och förbättra iterativt. |
| Större templates kan bli svåra att överblicka | Lägg till tydligare progress/status vid behov. |
| Web och mobil beter sig olika vid media/export | Testa båda miljöerna och visa tydlig fallback. |
| AI-genererade templates kan vara otydliga | Validera JSON och visa begripliga importfel. |

## Avgränsning (Scope)

**Observera:** MVP:n analyserar _inte_ TikTok-videon inuti mobilappen. Appen använder en redan genererad Template-JSON, låter användaren lägga in egna scenklipp och skickar sedan all redigeringsdata vidare till compile-servern för rendering.