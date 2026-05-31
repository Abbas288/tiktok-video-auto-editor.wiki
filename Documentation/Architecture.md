# Architecture

## System overview

LeTrend Mobile är en template-baserad videoredigeringsapp där en upstream AI/API analyserar en TikTok-referens och skapar en Template-JSON. Mobilappen importerar och validerar templaten, låter användaren lägga in egna scenklipp, visar preview/timeline och skapar en compile-payload. Compile-servern tar emot payload och media, renderar video med FFmpeg och returnerar en färdig MP4 som appen kan öppna, ladda ner eller spara.

## Diagram

```mermaid
flowchart LR
  A[TikTok-reference] --> B[Upstream AI/API]
  B --> C[Template-JSON]

  C --> D[Expo app]
  D --> E[EditSession]
  E --> F[Editor UI]
  F --> G[Preview / Timeline]
  F --> H[Compile-payload]

  D --> I[Scene video uploads]
  H --> J[Compile-server]
  I --> J
  J --> K[FFmpeg]
  K --> L[Rendered MP4]
  L --> D

  M[Supabase / GCS future external storage] -. templates / media .- C
  M -. media references .- D
```

## Components

| Component | Responsibility | Technology |
|-----------|----------------|------------|
| Upstream AI/API | Analyserar TikTok-referens och skapar Template-JSON med scener, timing, overlays, effekter, transitions och ljuddata. | AI/API utanför mobilappen |
| Mobile app | Importerar templates, hanterar projekt, editor, scenklipp, preview, timeline, text, effekter, audio och exportflöde. | React Native, Expo, TypeScript, Expo Router |
| Presentation layer | Visar routes, screens och UI-komponenter utan tung affärslogik. | `app/`, `src/components/` |
| Application layer | Orkestrerar editorflöde, scene state, compile state, video selection och användaråtgärder. | React hooks, Zustand |
| Domain layer | Definierar Template, Scene, TextOverlay, Transition, Effect, Music och compile-payload. Innehåller ren validering och transformation. | TypeScript, pure functions |
| Infrastructure layer | Kapslar filval, mediahantering, template repository, compile-service och externa beroenden. | Expo APIs, repository/service modules |
| Compile-server | Tar emot compile-payload och media, validerar data och skapar renderad output. | Node.js, Express, TypeScript, Zod |
| FFmpeg renderer | Klipper scenklipp, applicerar text/effects/transitions/audio och producerar MP4. | FFmpeg, FFprobe |
| Storage | Hanterar uppladdade scenklipp och färdiga renderade filer i MVP. Framtida Supabase/GCS kan användas för persistens och media. | `.uploads`, `.compiled`, Supabase/GCS senare |
| Deployment | Kursrimlig webbdeployment och framtida backenddrift. | Expo Web export, Docker, Nginx/Caddy, Cumulus |

## Key decisions

- **Why React Native/Expo:** passar mobilappens mål, ger snabb iteration och stöd för video, media, filval och webbdemo.
- **Why Expo Router:** filbaserad routing gör startsida, editor och guide tydliga och lätta att följa.
- **Why TypeScript:** Template-JSON och compile-payload behöver tydliga kontrakt.
- **Why Zustand/application hooks:** editor state och användarens ändringar behöver hållas samlat men separerat från UI.
- **Why Node/Express compile-server:** mobilappen ska inte köra FFmpeg lokalt, rendering isoleras i backend.
- **Why FFmpeg:** videoklippning, concat, transitions, text, effects och ljudmix är renderingsarbete.
- **Why Supabase/GCS later:** passar som framtida lagring för template metadata och media, men MVP:n ska inte låsas till det innan integrationen finns.
- **Why web deployment:** Expo Web + containerbaserad servering räcker för kursdemo och verifierbar leverans.

## Boundaries

Mobilappen ska inte analysera TikTok-videor, köra FFmpeg lokalt eller generera upstream AI-data. Den ska konsumera Template-JSON, låta användaren lägga in eget material och skicka en tydlig compile-payload till backend.

Compile-servern ska inte vara en full videoredigerare. Den ska vara en smal renderingskomponent som följer payloaden och returnerar en användbar video-referens.

## Architecture quality

Arkitekturen är medvetet uppdelad för att stödja testbarhet och spårbarhet:

- UI-komponenter kan testas utan backend.
- Domain-funktioner kan testas som rena TypeScript-funktioner.
- Infrastructure kan mockas i tester.
- Compile-servern kan testas separat med Vitest.
- Krav, issues och testfall kan kopplas till konkreta flöden.