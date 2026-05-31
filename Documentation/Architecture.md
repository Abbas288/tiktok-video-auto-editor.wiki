# Arkitektur

## Systemöversikt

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

<table>
<tr>
<th>Component</th>
<th>Responsibility</th>
<th>Technology</th>
</tr>
<tr>
<td>Upstream AI/API</td>
<td>Analyserar TikTok-referens och skapar Template-JSON med scener, timing, overlays, effekter, transitions och ljuddata.</td>
<td>AI/API utanför mobilappen</td>
</tr>
<tr>
<td>Mobilapp</td>
<td>Importerar templates, hanterar projekt, editor, scenklipp, preview, timeline, text, effekter, audio och exportflöde.</td>
<td>React Native, Expo, TypeScript, Expo Router</td>
</tr>
<tr>
<td>Presentationslager</td>
<td>Visar routes, screens och UI-komponenter utan tung affärslogik.</td>
<td>

`app/`, `src/components/`
</td>
</tr>
<tr>
<td>

Applikationslager
</td>
<td>Orkestrerar editorflöde, scene state, compile state, video selection och användaråtgärder.</td>
<td>React hooks, Zustand</td>
</tr>
<tr>
<td>Domänlager</td>
<td>Definierar Template, Scene, TextOverlay, Transition, Effect, Music och compile-payload. Innehåller ren validering och transformation.</td>
<td>TypeScript, pure functions</td>
</tr>
<tr>
<td>Infrastrukturlager</td>
<td>Kapslar filval, mediahantering, template repository, compile-service och externa beroenden.</td>
<td>Expo APIs, repository/service modules</td>
</tr>
<tr>
<td>Compile-server</td>
<td>Tar emot compile-payload och media, validerar data och skapar renderad output.</td>
<td>Node.js, Express, TypeScript, Zod</td>
</tr>
<tr>
<td>FFmpeg renderer</td>
<td>Klipper scenklipp, applicerar text/effects/transitions/audio och producerar MP4.</td>
<td>FFmpeg, FFprobe</td>
</tr>
<tr>
<td>Lagring</td>
<td>Hanterar uppladdade scenklipp och färdiga renderade filer i MVP. Framtida Supabase/GCS kan användas för persistens och media.</td>
<td>

`.uploads`, `.compiled`, Supabase/GCS senare
</td>
</tr>
<tr>
<td>Driftsättning</td>
<td>Kursrimlig webbdeployment och framtida backenddrift.</td>
<td>Expo Web export, Docker, Nginx/Caddy, Cumulus</td>
</tr>
</table>

## Viktiga beslut

* **Varför React Native/Expo:** Passar mobilappens mål, ger snabb iteration och stöd för video, media, filval och webbdemo.
* **Varför Expo Router:** Filbaserad routing gör startsida, redigerare och guide tydliga och lätta att följa.
* **Varför TypeScript:** Template-JSON och compile-payload behöver tydliga kontrakt.
* **Varför Zustand/applikations-hookar:** Redigeringstillstånd (_editor state_) och användarens ändringar behöver hållas samlat men separerat från gränssnittet (UI).
* **Varför Node/Express compile-server:** Mobilappen ska inte köra FFmpeg lokalt; renderingen isoleras i backend.
* **Varför FFmpeg:** Videoklippning, sammanslagning, övergångar, text, effekter och ljudmix är utpräglat renderingsarbete.
* **Varför Supabase/GCS senare:** Passar som framtida lagring för mall-metadata och media, men MVP:n ska inte låsas till det innan integrationen finns på plats.
* **Varför webbdriftsättning:** Expo Web + containerbaserad servering räcker för kursdemo och verifierbar leverans.

## Avgränsningar

Mobilappen ska inte analysera TikTok-videor, köra FFmpeg lokalt eller generera upstream AI-data. Den ska konsumera Template-JSON, låta användaren lägga in eget material och skicka en tydlig compile-payload till backend.

Compile-servern ska inte vara en full videoredigerare. Den ska vara en smal renderingskomponent som följer payloaden och returnerar en användbar video-referens.

## Arkitekturkvalitet

Arkitekturen är medvetet uppdelad för att stödja testbarhet och spårbarhet:

- UI-komponenter kan testas utan backend.
- Domain-funktioner kan testas som rena TypeScript-funktioner.
- Infrastructure kan mockas i tester.
- Compile-servern kan testas separat med Vitest.
- Krav, issues och testfall kan kopplas till konkreta flöden.