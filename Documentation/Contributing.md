## Komma igång

```bash
git clone git@gitlab.lnu.se:1dv613/student/af223qz/workspace/my-1dv613-project.git
cd my-1dv613-project
```

Installera beroenden (dependencies):

```bash
cd tiktok-video-editor-app
npm install

cd ../compile-server
npm install
```

Kör compile-servern:

```bash
cd compile-server
cp .env.example .env
npm run dev
```

Kör appen:

```bash
cd tiktok-video-editor-app
npm run web
```

**För mobiltestning (fysisk enhet):** Det finns flera sätt att testa appen, men den snabbaste och mest rekommenderade lösningen är via **Expo Go**:

1. Ladda ner appen **Expo Go** till din smartphone (finns för iOS och Android).
2. Skanna QR-koden som visas i terminalen med din mobilkamera.
3. Klicka på länken för att öppna projektet i Expo Go.
4. Nu kan du se och interagera med appen direkt i din mobil.

## Miljövariabler

Commita aldrig `.env`, API keys eller lokala secrets.

### App

| Variabel | Beskrivning |
|----------|-------------|
| `EXPO_PUBLIC_COMPILE_SERVER_URL` | URL till compile-servern, t.ex. `http://localhost:3030`. |

### Compile server

| Variabel | Beskrivning |
|----------|-------------|
| `PORT` | Serverport. default: `3030` |
| `COMPILE_PUBLIC_BASE_URL` | Publik base-URL som används när kompilerade videolänkar returneras |
| `COMPILE_RENDERER` | `ffmpeg` för riktig rendering, `placeholder` för snabb smoke testing |
| `COMPILE_PLACEHOLDER_VIDEO_URL` | Frivillig URL för placeholder-video |
| `COMPILE_OUTPUT_DIR` | Mapp för renderade videor |
| `COMPILE_TEMP_DIR` | Temporär render-mapp |
| `COMPILE_FFMPEG_PATH` | FFmpeg kommando/sökväg |
| `COMPILE_FFPROBE_PATH` | FFprobe kommando/sökväg |
| `COMPILE_RENDER_TIMEOUT_MS` | Render-timeout i millisekunder |
| `COMPILE_FONT_FILE` | Frivillig typsnittsfil som används vid textrendering |
| `COMPILE_CLEANUP_TEMP_FILES` | `true` tar bort temp-filer, `false` behåller dem för debugging |

## Mappstruktur (Folder structure)

```text
/
├── tiktok-video-editor-app/     # Expo React Native-app
│   ├── app/                     # Expo Router-routes
│   ├── src/application/         # app-controllers och use-cases
│   ├── src/components/          # UI-komponenter
│   ├── src/domain/              # ren domänlogik (pure domain logic)
│   ├── src/infrastructure/      # repository-, fil-, media- och API-adaptrar
│   ├── src/store/               # edit session-state
│   └── src/types/               # delade TypeScript-typer
│
├── compile-server/              # Express/TypeScript render-server
│   ├── src/application/         # compile service och renderer-logik
│   ├── src/domain/              # payload-schema och validering
│   ├── src/http/                # Express-app och routes
│   └── src/config.ts            # runtime-config
│
├── ai-context/                  # AI-projektkontext
├── GEMINI.md                    # AI-instruktioner för detta repo
└── .gitlab-ci.yml               # GitLab-pipeline
```

## Kodstil

| Område | Konvention |
|--------|------------|
| Språk | TypeScript |
| App-framework | Expo + React Native + Expo Router |
| Backend | Node.js + Express + TypeScript |
| State | Zustand för editor session-state |
| Tester | Jest i appen, Vitest i compile-server |
| Linting | ESLint |
| Formatering | Prettier |

### Kodregler

- Håll UI, applikationslogik, domänlogik och infrastruktur separerade.
- Föredra små komponenter och rena domänhjälpare (domain helpers).
- Göm inte affärslogik inuti UI-komponenter.
- Bevara befintliga kontrakt såvida inte issuet uttryckligen ändrar dem.

  Inga secrets i kod, tester, skärmdumpar eller dokumentation.

## Arbetsflöde med AI

Använd `GEMINI.md` och `ai-context/` innan du ber AI om kod.

AI-output måste kontrolleras innan merge:

- Följer den issuet (tänk mål, acceptanskriteri och scope som definieras i issuet)?
- Bevarar den befintliga tester och kontrakt (contracts)?
- Passar den in i arkitekturen?
- Passerar `npm run verify`?
- Är koden tillräckligt förståelig för att kunna underhållas?

## Köra automatiska tester

App:

```bash
cd tiktok-video-editor-app
npm run lint:fix
npm run verify
```

Compile server:

```bash
cd compile-server
npm run lint:fix
npm run verify
```

Fullständig lokal kontroll när båda har ändrats:

```bash
cd tiktok-video-editor-app
npm run verify

cd ../compile-server
npm run verify
```

## Branching

```bash
git switch main
git pull
git switch -c <issue-number>-short-name
```

| Branch | Syfte |
|--------|-------|
| `main` | Endast stabil kod. |
| `<issue-number>-short-name` | En s.k. 'feature' branch per issue. |

Regler:

- Pusha aldrig direkt till `main`.
- Skapa alltid en branch från en uppdaterad `main`.
- Blanda inte orelaterade issues i en och samma branch.
- Om arbetet påbörjas i fel branch, stanna upp och flytta ändringarna innan commit.

## Commit-meddelanden (Commit messages)

Skriv korta commit-meddelanden i imperativform. Inled alltid med ett konventionellt prefix som beskriver syftet med din commit:

```bash
feat: add template guide page
fix: separate export download and open actions
refactor: split project overview
docs: update ai context
```

Föredra ETT tydligt syfte per commit.

## Merge till main

Innan du kan skapa en MR (Merge Request) måste du pusha din branch:

```bash
git push -u origin HEAD
```

Innan din MR kan godkännas ska följande vara uppfyllt:

- [ ] Issue finns och har ett estimat.
- [ ] Koden fungerar lokalt.
- [ ] Relevanta manuella testfall är kontrollerade.
- [ ] App-verifiering passerar om appen har ändrats.
- [ ] Compile-server-verifiering passerar om servern har ändrats.
- [ ] Inga `.env`, hemligheter (secrets) eller lokala debug-filer är commitade.
- [ ] MR-beskrivningen sammanfattar ändringarna samt länkar till och stänger issue och testfall.
- [ ] Branchen har `main` som target.

Efter att MR har blivit merged:

```bash
git switch main
git pull
```

## Tidsregistrering (Time tracking)

Varje utvecklings-issue ska ha ett estimat:

```text
/estimate 2h


```

Logga tid allt eftersom arbetet sker.

```text
Implemented import validation and updated tests.
/spend 1h 30min


```

## Versionhantering (Versioning)

_(Notering: Kontinuerlig versionhantering glömdes tyvärr bort under projektets tidigare faser. Planen är dock att implementera detta under kursens slutspurten för att visa förståelse för hur det fungerar i praktiken.)_

Projektet använder [semantisk versionering](https://semver.org/) (SemVer) via Git-tags för att tydligt markera releaser och stabila milstolpar. Formatet som används är `vMAJOR.MINOR.PATCH`.

| Del | Innebörd |
|-----|----------|
| **MAJOR** | Brytande ändringar (Breaking changes) – t.ex. när arkitekturen ändras i grunden eller ett API görs om. |
| **MINOR** | Nya funktioner (Features) – när ny funktionalitet läggs till på ett bakåtkompatibelt sätt. |
| **PATCH** | Buggfixar (Bug fixes) – mindre justeringar och patchar som inte påverkar befintlig funktionalitet. |

**Skapa och pusha en ny version:** När en ny milstolpe är nådd och mergad till `main` skapas en tag:

```bash
git switch main
git pull
git tag v1.0.0
git push origin v1.0.0
```

## Definition of Done

En task anses vara klar när följande kriterier är uppfyllda:

- [ ] Issue-kravet är fullständigt implementerat.
- [ ] Relevanta automatiserade tester passerar.
- [ ] Relevanta manuella testfall är godkända.
- [ ] Koden följer projektets överenskomna arkitektur.
- [ ] Ingen orelaterad refaktorering har blandats in i samma MR.
- [ ] Dokumentationen är uppdaterad vid behov.
- [ ] MR (Merge Request) är granskad och mergad till `main`.
- [ ] Release-tag är skapad (om iterationen kräver det)\*.

_\*Notering gällande release-taggar: Detta sista steg har utelämnats under projektets tidigare faser, men kommer att tillämpas strikt under kursens slutspurt för att praktiskt demonstrera förståelse för en fullständig och korrekt release-cykel._