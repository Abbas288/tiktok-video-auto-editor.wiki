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
    SceneCtrl-->>UI: Ingen ändring
  else videon är för kort
    SceneCtrl-->>UI: Visa felmeddelande
  else videon behöver trimmas
    SceneCtrl-->>UI: sceneVideoTrimDraft
    User->>UI: Väljer trim-start
    UI->>SceneCtrl: handleConfirmSceneVideoTrim(startSeconds)
    SceneCtrl->>SceneCtrl: clampSceneVideoStart(startSeconds)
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
  else videon passar scenen
    SceneCtrl->>SceneCtrl: createSceneVideoDecision(...)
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
  end

  deactivate SceneCtrl
```

Sekvensdiagrammet visar hur en användare lägger till en egen video för en scen.

- `User` är användaren som väljer en video.
- `Editor UI` är gränssnittet där scenkortet eller upload-knappen finns.
- `useSceneVideoController` styr hela scenvideo-flödet.
- `sceneVideoAssetService` kapslar filval och uppladdning.
- `Compile-server POST /assets/videos` tar emot videofilen och returnerar en serveråtkomlig URL.
- `Template state` är appens state där scenens valda videokälla sparas.
- Första beslutet är om användaren faktiskt valde en video.
- Om ingen video väljs sker ingen ändring.
- Om videon är för kort visas felmeddelande och ingen upload sker.
- Om videon är längre än scenen skapas en trim-draft, och upload sker först när användaren bekräftar trim-start.
- Om videon redan passar scenens duration laddas den upp direkt.
- Efter lyckad upload skapas `SceneVideoSource`, scenens video uppdateras i state och tidigare färdig output rensas.
- Diagrammet är mer korrekt än tidigare eftersom upload inte längre visas som ett obligatoriskt steg efter alla branches.

### Sekvensdiagram: compile och rendering

```mermaid
sequenceDiagram
  autonumber
  actor User as Användare
  participant UI as Editor UI
  participant CompileCtrl as useEditorCompileController
  participant Payload as buildCompilePayload
  participant Server as Compile-server /compile
  participant Renderer as compileSession + renderer
  participant State as Template state

  User->>UI: Trycker Compile
  UI->>CompileCtrl: handleCompileProject()
  CompileCtrl->>CompileCtrl: getSceneVideoReadiness(scenes)

  alt saknade scenvideor
    CompileCtrl->>State: selectScene(firstMissingScene.id)
    CompileCtrl-->>UI: Visa felmeddelande
  else alla scener godkända
    CompileCtrl->>Payload: buildCompilePayload(currentTemplate)
    Payload-->>CompileCtrl: CompilePayload

    CompileCtrl->>Server: POST /compile
    Server->>Server: parseCompilePayload(request.body)
    Server->>Renderer: compileSession(payload, config)

    alt FFmpeg-rendering
      Renderer->>Renderer: renderWithFfmpeg(payload, config, jobId)
      Renderer-->>Server: rendered MP4 URL
    else placeholder-läge
      Renderer-->>Server: source/placeholder URL
    end

    Server-->>CompileCtrl: CompileResult
    CompileCtrl->>CompileCtrl: ensureVideoReferenceAvailable(url)
    CompileCtrl->>State: updateCompiledVideo(url)
    CompileCtrl-->>UI: Ready
  end
```

Diagrammet visar compile-flödet från att användaren trycker Compile tills appen får tillbaka en färdig videoreferens.

- `User` är användaren som startar exporten.
- `Editor UI` är gränssnittet där Compile-knappen finns.
- `useEditorCompileController` styr compile-flödet i appen.
- `buildCompilePayload` omvandlar aktuell template till en ren payload som servern kan förstå.
- `Compile-server /compile` representerar HTTP-anropet till backendens compile-endpoint.
- `compileSession + renderer` representerar serverns compile-logik och valet mellan FFmpeg-rendering och placeholder-läge.
- `Template state` är appens state där vald scen och färdig videoreferens uppdateras.
- Första `alt`-blocket visar kontrollen före compile: om scenvideor saknas väljer appen första saknade scen och visar felmeddelande.
- `else alla scener godkända` visar huvudflödet: payload byggs, skickas till servern och renderas eller returneras som placeholder.
- Andra `alt`-blocket visar serverns renderer-val: `ffmpeg` ger en renderad MP4, medan placeholder-läge returnerar source/placeholder URL.
- `ensureVideoReferenceAvailable(url)` kontrollerar att videoreferensen går att använda innan appen sparar den i state.
- `updateCompiledVideo(url)` uppdaterar projektets färdiga videoreferens.
- Diagrammet är förenklat medvetet. Det visar ansvar och dataflöde, inte varje internt FFmpeg-steg.

Diagrammet visar compile-flödet på arkitekturnivå. Interna serversteg som scenklippning, subtitles, transitions, audio och muxning ligger samlade i `renderWithFfmpeg(payload)`, eftersom arkitektursidan ska visa ansvar och dataflöde, inte varje FFmpeg-steg.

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