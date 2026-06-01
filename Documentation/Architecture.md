---
title: Arkitektur
---
## Systemöversikt

LeTrend Mobile är en template-baserad videoredigeringsapp där en upstream AI/API analyserar en TikTok-referens och skapar en Template-JSON. Mobilappen importerar och validerar templaten, låter användaren lägga in egna scenklipp, visar preview/timeline och skapar en compile-payload. Compile-servern tar emot payload och media, renderar video med FFmpeg och returnerar en MP4 som appen kan öppna, ladda ner eller spara.

## Diagram

Följande diagram kompletterar systemöversikten ovan. De visar de mest kritiska flödena i aktuell kodbas: scenvideo till projektstate och compile från `Template` till renderad MP4.

### Flödesdiagram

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

### Sekvensdiagram: lägga till scenvideo

```mermaid
sequenceDiagram
  autonumber
  actor User as Användare
  participant UI as Editor UI
  participant SceneCtrl as useSceneVideoController
  participant AssetSvc as sceneVideoAssetService
  participant UploadApi as Compile-server POST /assets/videos
  participant TemplateState as Template state

  User->>UI: Väljer video för en scen
  UI->>SceneCtrl: handlePickSceneVideo(sceneId)
  activate SceneCtrl
  SceneCtrl->>AssetSvc: pickSceneVideoCandidate()
  activate AssetSvc
  AssetSvc-->>SceneCtrl: candidate eller null
  deactivate AssetSvc

  alt ingen video vald
    SceneCtrl-->>UI: ingen ändring
  else videon är för kort
    SceneCtrl-->>UI: sceneVideoMessage
  else videon behöver trimmas
    SceneCtrl-->>UI: sceneVideoTrimDraft
    User->>UI: Väljer trim-start
    UI->>SceneCtrl: handleConfirmSceneVideoTrim(startSeconds)
  else videon passar scenen
    SceneCtrl->>SceneCtrl: createSceneVideoDecision(...)
  end

  SceneCtrl->>AssetSvc: uploadSceneVideoCandidate(candidate)
  activate AssetSvc
  AssetSvc->>UploadApi: multipart video upload
  activate UploadApi
  UploadApi-->>AssetSvc: assetUrl, fileName
  deactivate UploadApi
  AssetSvc-->>SceneCtrl: UploadedSceneVideo
  deactivate AssetSvc

  SceneCtrl->>SceneCtrl: createSceneVideoSource(...)
  SceneCtrl->>TemplateState: updateSceneVideoSource(sceneId, source)
  SceneCtrl->>SceneCtrl: resetFinishedOutput()
  SceneCtrl-->>UI: Video approved.
  deactivate SceneCtrl
```

### Sekvensdiagram: compile och rendering

```mermaid
sequenceDiagram
  autonumber
  actor User as Användare
  participant UI as Editor UI
  participant CompileCtrl as useEditorCompileController
  participant Payload as buildCompilePayload
  participant Client as compileService.compile
  participant Http as POST /compile
  participant Api as createApp
  participant Parser as parseCompilePayload
  participant Service as compileSession
  participant Renderer as renderWithFfmpeg
  participant FFmpeg as FFmpeg/FFprobe
  participant State as Template state

  User->>UI: Trycker Compile
  UI->>CompileCtrl: handleCompileProject()
  activate CompileCtrl
  CompileCtrl->>CompileCtrl: getSceneVideoReadiness(scenes)

  alt saknade scenvideor
    CompileCtrl->>State: selectScene(firstMissingScene.id)
    CompileCtrl-->>UI: Add videos for all scenes first.
  else alla scener godkända
    CompileCtrl->>Payload: buildCompilePayload(currentTemplate)
    Payload-->>CompileCtrl: CompilePayload
    CompileCtrl->>Client: compile(payload)
    activate Client
    Client->>Http: POST /compile
    activate Http
    Http->>Api: route handler
    Api->>Parser: parseCompilePayload(request.body)
    Parser-->>Api: validated CompilePayload
    Api->>Service: compileSession(payload, config)
    activate Service

    alt renderer = ffmpeg
      Service->>Renderer: renderWithFfmpeg(payload, config, jobId)
      activate Renderer
      Renderer->>Renderer: prepareSceneInputs(payload, jobDir)
      Renderer->>Renderer: createSubtitleFiles(payload, jobDir)
      loop varje scen
        Renderer->>FFmpeg: renderSceneVideos(...)
        FFmpeg-->>Renderer: scene-N.mp4
      end
      Renderer->>FFmpeg: composeSceneVideos(...)
      FFmpeg-->>Renderer: composed-video.mp4
      Renderer->>FFmpeg: renderAudioTrack(...)
      FFmpeg-->>Renderer: source/music audio
      Renderer->>FFmpeg: muxVideoAndAudio(...)
      FFmpeg-->>Renderer: final MP4
      Renderer-->>Service: compiledVideoUrl
      deactivate Renderer
    else renderer = placeholder
      Service-->>Api: source/placeholder URL
    end

    deactivate Service
    Api-->>Http: CompileResult
    Http-->>Client: JSON response
    deactivate Http
    Client-->>CompileCtrl: CompileResult
    deactivate Client
    CompileCtrl->>CompileCtrl: ensureVideoReferenceAvailable(url)
    CompileCtrl->>State: updateCompiledVideo(url)
    CompileCtrl-->>UI: Ready
  end

  deactivate CompileCtrl
```

### Klassdiagram: Template och compile-payload

Detta diagram visar huvudtyperna som bär projektets data från intern template till serverns compile-kontrakt. Det är medvetet förenklat för läsbarhet: underliggande detaljtyper som `Effect`, `Transition`, `Music` och `TextOverlayLayout` visas som fält i stället för egna rutor.

```mermaid
classDiagram
  direction LR

  class Template {
    +string id
    +string title
    +string sourceVideoUrl
    +Orientation orientation
    +number originalVolume
    +Scene[] scenes
    +Music? music
  }

  class Scene {
    +string id
    +number orderIndex
    +number startSeconds
    +number durationSeconds
    +string instruction
    +Transition? transition
    +TextOverlay[] textOverlays
    +Effect[] effects
    +SceneVideoSource? videoSource
  }

  class SceneVideoSource {
    +string type
    +string localUri
    +string uploadUrl
    +string fileName
    +number originalDurationSeconds
    +number sourceStartSeconds
    +number durationSeconds
  }

  class TextOverlay {
    +string id
    +string text
    +number positionX
    +number positionY
    +number fontSizePt
    +string color
    +TextOverlayLayout? layout
  }

  class CompilePayload {
    +string templateId
    +string sourceVideoUrl
    +Orientation orientation
    +number originalVolume
    +CompileScene[] scenes
    +Music? music
  }

  class CompileScene {
    +string id
    +number orderIndex
    +number startSeconds
    +number durationSeconds
    +string instruction
    +Transition transition
    +CompileTextOverlay[] textOverlays
    +Effect[] effects
    +CompileSceneVideoSource? videoSource
  }

  class CompileSceneVideoSource {
    +string url
    +number sourceStartSeconds
    +number durationSeconds
  }

  class CompileTextOverlay {
    +inherits TextOverlay
    +TextOverlayLayout layout
  }

  Template "1" *-- "1..*" Scene : scenes
  Scene "1" o-- "0..1" SceneVideoSource : selected video
  Scene "1" *-- "0..*" TextOverlay : overlays

  CompilePayload "1" *-- "1..*" CompileScene : scenes
  CompileScene "1" o-- "0..1" CompileSceneVideoSource : render source
  CompileScene "1" *-- "0..*" CompileTextOverlay : overlays

  TextOverlay <|-- CompileTextOverlay

  Template ..> CompilePayload : buildCompilePayload()
  Scene ..> CompileScene : createCompileScene()
  SceneVideoSource ..> CompileSceneVideoSource : uploadUrl -> url
```

#### Översikt

Klassdiagrammet visar hur data går från intern template i appen till den payload som skickas till compile-servern.

- `*--` betyder composition: objektet består av andra objekt. Exempel: `Template` består av flera `Scene`.
- `o--` betyder aggregation/valfri relation: objektet kan ha en kopplad del, men den är inte alltid obligatorisk. Exempel: en `Scene` kan ha en `SceneVideoSource`.
- `<|--` betyder inheritance/arv: `CompileTextOverlay` bygger vidare på `TextOverlay`.
- `..>` betyder dependency/transformation: något används för att skapa något annat. Exempel: `Template` används av `buildCompilePayload()` för att skapa `CompilePayload`.
- `1` betyder exakt en instans.
- `1..*` betyder en eller flera.
- `0..1` betyder noll eller en, alltså optional.
- `0..*` betyder noll eller flera.
- Vänster sida visar appens interna data: `Template`, `Scene`, `TextOverlay`, `SceneVideoSource`.
- Höger sida visar serverkontraktet: `CompilePayload`, `CompileScene`, `CompileTextOverlay`, `CompileSceneVideoSource`.
- Den viktigaste poängen är att appen inte skickar hela editor-statet rakt av. Den bygger en ren `CompilePayload` som servern kan validera och rendera.
- `SceneVideoSource.uploadUrl` blir `CompileSceneVideoSource.url`, eftersom servern behöver en åtkomlig videokälla, inte lokal app-state.
- Diagrammet är förenklat medvetet. Det visar kärnrelationerna utan att rita varje liten typ som egen ruta.

### Diagramavgränsning

Diagrammen visar aktuell MVP-kod, inte framtida Supabase/GCS-lagring. De visar inte varje React-komponent, eftersom arkitektursidan ska förklara kritiska data- och renderingsflöden, inte bli en komplett filkarta.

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