# Design

## User personas

**Persona: Sara**

| Field | Value |
|---|---|
| Age / background | 34, driver ett mindre café och sköter enklare marknadsföring själv. |
| Goal | Skapa korta TikTok-anpassade videos utan att lära sig avancerad videoredigering. |
| Frustration | Hon har råmaterial men saknar tid, trendkänsla och teknisk kunskap för att klippa rätt. |
| Uses the app to | Importera en template, lägga in egna scenklipp, granska resultatet och exportera en färdig video. |

## Wireframes

Wireframes nedan beskriver de viktigaste vyerna i MVP:n. De bygger på nuvarande implementation och kan ersättas med screenshots från Expo Web eller mobiltest senare.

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
| [Project card]  title, scenes, actions           |
|   Open   Rename   Delete                         |
+--------------------------------------------------+
```

**Syfte:** Startsidan ska fungera som projektöversikt, inte bara importvy.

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

**Syfte:** Ge användaren snabb förståelse utan att fylla startsidan med text.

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

**Syfte:** Användaren ska förstå vilken scen som redigeras och vad som saknas innan preview/compile.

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

**Syfte:** Export ska ha kort status och tydlig skillnad mellan save/download och open.

## User flows

### UF-1: Importera template

1. User öppnar startsidan.
2. User trycker på **Create project**.
3. User väljer **Add JSON template**.
4. Systemet validerar filen.
5. Giltig template visas som projekt.
6. Ogiltig template ger felmeddelande utan krasch.

### UF-2: Förstå template

1. User öppnar startsidan.
2. User trycker på **Guide**.
3. Systemet visar kort template-förklaring och AI-prompt.
4. User kan kopiera prompten.
5. User kan gå tillbaka till projektöversikten.

### UF-3: Lägg till scenklipp

1. User öppnar ett projekt.
2. User väljer en scen.
3. User väljer egen MP4-fil.
4. Systemet kontrollerar längd.
5. För kort video nekas med tydligt fel.
6. För lång video kräver trimintervall.
7. Godkänt klipp kopplas till rätt scen.

### UF-4: Redigera och förhandsgranska

1. User lägger till godkända klipp för alla scener.
2. Preview låses upp.
3. User granskar scenflöde, text, effects, transitions och audio.
4. User justerar värden i editor-panelerna.
5. Systemet uppdaterar preview och EditSession.

### UF-5: Compile och export

1. User trycker på **Compile**.
2. Appen skickar compile-payload till compile-servern.
3. Servern renderar MP4 med FFmpeg där läget stödjer det.
4. Appen visar färdig output.
5. User kan spara/ladda ner eller öppna videon.

### UF-6: Hantera projekt

1. User öppnar projektöversikten.
2. User öppnar actions för ett projekt.
3. User kan öppna, byta namn eller ta bort projektet.
4. Delete kräver bekräftelse.
5. Fel visas tydligt utan att appen kraschar.

## Flow diagram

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

## Design decisions

| Decision | Why |
|---|---|
| Mobile-first layout | Målgruppen ska kunna arbeta snabbt med egna videoklipp på mobil. |
| Project overview as start page | Startsidan ska ge kontroll över projekt, inte bara import. |
| Separate template guide | Förklarande text hålls borta från huvudflödet men finns nära när den behövs. |
| Scene-first editing | Template-JSON bygger på scener, därför ska användaren också tänka i scener. |
| Locked preview until all scene videos are approved | Användaren ska inte förväxla saknat material med riktig preview. |
| Short scene cards | Bara description, duration och status visas för att undvika textbrus. |
| Inline feedback | Fel visas nära handlingen som orsakade felet. |
| Compact export panel | Export ska visa status och actions utan upprepad text. |
| Save/Download and Open separated | Spara/ladda ner och öppna är olika intentioner och ska bete sig olika. |
| No separate preview route | Riktig preview sker i editorn via VideoStage. Extra preview-route gav inget användarvärde. |
| Icon buttons with labels | Ikoner gör UI:t snabbare att skanna, labels minskar missförstånd. |
| Dark editor UI | Passar videoarbete och gör previewytan tydligare. |

## UX risks and follow-up

| Risk | Planned handling |
|---|---|
| För mycket text i UI | Fortsätt korta labels och flytta hjälptext till guide. |
| Video-preview skiljer sig från renderad output | Dokumentera begränsningen och förbättra matchning iterativt. |
| Scene selection kan bli svår i större templates | Lägg till bättre progress/status om antalet scener växer. |
| Web och mobil beter sig olika vid media/export | Testa båda miljöerna och skriv tydliga fallback-meddelanden. |
