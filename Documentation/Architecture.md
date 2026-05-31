---
title: Arkitektur
---
## Systemöversikt

LeTrend Mobile är en template-baserad videoredigeringsapp där en upstream AI/API analyserar en TikTok-referens och skapar en Template-JSON. Mobilappen importerar och validerar templaten, låter användaren lägga in egna scenklipp, visar preview/timeline och skapar en compile-payload. Compile-servern tar emot payload och media, renderar video med FFmpeg och returnerar en MP4 som appen kan öppna, ladda ner eller spara.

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
| Upstream AI/API | Analyserar TikTok-referens och skapar Template-JSON med scener, timing, overlays, effekter, transitions och ljuddata. | AI/API från Google AI Studio utanför mobilappen |
| Mobilapp | Importerar templates, hanterar projekt, editor, scenklipp, preview, timeline, text, effekter, audio och exportflöde. | React Native, Expo, TypeScript, Expo Router |
| Presentationslager | Visar routes, screens och UI-komponenter utan tung affärslogik. | `app/`, `src/components/` |
| Applikationslager | Orkestrerar editorflöde, scen state, compile state, video selection och användaråtgärder. | React hooks, Zustand |
| Domänlager | Definierar Template, Scene, TextOverlay, Transition, Effect, Music och compile-payload. Innehåller ren validering och transformation. | TypeScript, pure functions |
| Infrastrukturlager | Kapslar filval, mediahantering, template repository, compile-service och externa beroenden. | Expo APIs, repository/service modules |
| Compile-server | Tar emot compile-payload och media, validerar data och skapar renderad output. | Node.js, Express, TypeScript, Zod |
| FFmpeg renderer | Klipper scenklipp, applicerar text/effects/transitions/audio och producerar MP4. | FFmpeg, FFprobe |
| Lagring | Hanterar uppladdade scenklipp och färdiga renderade filer i MVP. Framtida Supabase/GCS kan användas för persistens och media. | `.uploads`, `.compiled`, Supabase/GCS senare |
| Driftsättning | Kursrimlig webbdeployment och framtida backenddrift. | Expo Web export, Docker, Nginx/Caddy, Cumulus |

## Viktiga beslut

* **Varför React Native/Expo:** Passar mobilappens mål, ger snabb iteration och stöd för video, media, filval och webbdemo.
* **Varför Expo Router:** Filbaserad routing gör startsida, redigerare och guide tydliga och lätta att följa.
* **Varför TypeScript:** Utöver att vara standard för Expo behöver Template-JSON och compile-payload tydliga kontrakt. Strikt typning eliminerar gissningsleken kring datastrukturer och säkrar ett felfritt E2E-flöde från analys till rendering.
* **Varför Zustand/applikationshookar:** Redigeringstillstånd (_editor state_) och användarens ändringar behöver hållas samlade men separerade från UI.
* **Varför Node/Express compile-server:** Mobilappen ska inte köra FFmpeg lokalt; renderingen isoleras i backend.
* **Varför FFmpeg:** Det är branschstandarden för videorendering på servern som ger full kontroll över allt från klippning och effekter till ljudmix, helt utan att vi låser fast oss i tredjepartstjänster.
* **Varför Supabase/GCS senare:** Planeras för framtida molnlagring men strikt utanför MVP-scopet. Jag håller mig till uppdragsgivarens instruktioner i README.md och fokuserar på kärnfunktionalitet istället för att överimplementera.
* **Varför webbdriftsättning:** Expo Web + containerbaserad servering räcker för kursdemo och verifierbar leverans.

## Avgränsningar

* **Mobilappen** ska inte analysera TikTok-videor, köra FFmpeg lokalt eller generera AI-data. Dess uppgift är uteslutande att konsumera Template-JSON, låta användaren infoga eget material och skicka en compile-payload till backend.
* **Compile-servern** ska inte agera som en fullständig videoredigerare. Den ska vara en smal renderingskomponent som strikt följer instruktionerna i payloaden och returnerar en färdig videoreferens.

## Arkitekturkvalitet

Arkitekturen är medvetet uppdelad för att stödja testbarhet och spårbarhet:

- UI-komponenter kan testas utan backend.
- Domain-funktioner kan testas som rena TypeScript-funktioner.
- Infrastructure kan mockas i tester.
- Compile-servern kan testas separat med Vitest.
- Krav, issues och testfall kan kopplas till konkreta flöden.

## Sammanfattning

Målet med den här arkitekturen är att hålla systemet rent och förutsägbart. Genom att separera appen, AI:n och renderingsmotorn löser vi MVP-kraven effektivt. Resultatet är en kodbas som är lätt att testa, uppdelad i lager och enkel att bygga vidare på.