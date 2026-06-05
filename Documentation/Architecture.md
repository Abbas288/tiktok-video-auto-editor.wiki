---
title: Arkitektur
---
## Systemöversikt

LeTrend Mobile är en template-baserad videoredigeringsapp där en upstream AI/API analyserar en TikTok-referens och skapar en Template-JSON. Mobilappen importerar och validerar templaten, låter användaren lägga in egna scenklipp, visar preview/timeline och skapar en compile-payload. Compile-servern tar emot payload och media, renderar video med FFmpeg och returnerar en MP4 som appen kan öppna, ladda ner eller spara.

## Diagram

Följande diagram visar de mest kritiska flödena i aktuell kodbas: scenvideo till projektstate och compile från `Template` till renderad MP4.

**Sekvensdiagram: lägga till scenvideo**

![mermaid-diagram \(1\).png](uploads/06606ced8f2b68528eb7abe112cafd89/mermaid-diagram__1_.png){width=511 height=600}

Diagrammet visar hur en vald scen-video hanteras: controllern hämtar en kandidat, avgör om den är för kort, behöver trimmas eller kan användas direkt, och sparar sedan godkänd video via `saveSceneVideoSource(...)`. Vid sparning laddas videon upp, state uppdateras och tidigare renderat output nollställs.

**Sekvensdiagram: compile och rendering**

![mermaid-diagram \(2\).png](uploads/92e448bba00bfccbb144d14dfd058cd0/mermaid-diagram__2_.png){width=701 height=600}

Diagrammet visar hur compile-flödet startar när användaren trycker Compile. Controllern kontrollerar först att alla scener har godkända videor, annars markeras första saknade scen och ett fel visas. När allt är klart byggs en `CompilePayload`, skickas via `compileService` till compile-servern eller lokal preview, renderas med FFmpeg eller placeholder-läge, och resultatets video-URL sparas tillbaka i template state.

**Klassdiagram: Template och compile-payload**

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

Klassdiagrammet visar hur appens interna redigeringsdata (vänster) transformeras till ett strikt serverkontrakt (höger). Huvudpoängen är att appen inte skickar hela sitt state rakt av, utan använder `buildCompilePayload()` för att bygga en ren och validerbar `CompilePayload`. Modellen är medvetet förenklad och använder etablerad UML-notation för att illustrera hur app-specifika fält anpassas till serverns exakta krav, exempelvis när en intern `uploadUrl` mappas över till serverns förväntade `url`.

**Diagramavgränsning:** De olika diagrammen visar inte varje detalj i koden eftersom arkitektursidan ska förklara kritiska data- och renderingsflöden på en lite mer generell nivå, inte vara en komplett filkarta.

## Systemdelar

| Arkitekturdel | Ansvar | teknik |
|---------------|--------|--------|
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