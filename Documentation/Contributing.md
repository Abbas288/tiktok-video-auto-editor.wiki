# Development

## Getting started

```bash
git clone <repo-url>
cd my-1dv613-project
```

Install dependencies:

```bash
cd tiktok-video-editor-app
npm install

cd ../compile-server
npm install
```

Run the compile server:

```bash
cd compile-server
cp .env.example .env
npm run dev
```

Run the app:

```bash
cd tiktok-video-editor-app
npm start
```

For mobile testing: 

Download Expo Go on your phone and scan the QR to test the app live on your phone 

## Environment variables

Never commit `.env`, API keys or local secrets.

### App

| Variable | Description |
|----------|-------------|
| `EXPO_PUBLIC_COMPILE_SERVER_URL` | URL to the compile server, e.g. `http://localhost:3030`. |

### Compile server

| Variable | Description |
|----------|-------------|
| `PORT` | Server port. Default: `3030`. |
| `COMPILE_PUBLIC_BASE_URL` | Public base URL used when returning compiled video links. |
| `COMPILE_RENDERER` | `ffmpeg` for real rendering, `placeholder` for fast smoke testing. |
| `COMPILE_PLACEHOLDER_VIDEO_URL` | Optional placeholder video URL. |
| `COMPILE_OUTPUT_DIR` | Folder for rendered videos. |
| `COMPILE_TEMP_DIR` | Temporary render folder. |
| `COMPILE_FFMPEG_PATH` | FFmpeg command/path. |
| `COMPILE_FFPROBE_PATH` | FFprobe command/path. |
| `COMPILE_RENDER_TIMEOUT_MS` | Render timeout in milliseconds. |
| `COMPILE_FONT_FILE` | Optional font file used by text rendering. |
| `COMPILE_CLEANUP_TEMP_FILES` | `true` removes temp files, `false` keeps them for debugging. |

## Folder structure

```text
/
├── tiktok-video-editor-app/     # Expo React Native app
│   ├── app/                     # Expo Router routes
│   ├── src/application/         # app controllers and use-cases
│   ├── src/components/          # UI components
│   ├── src/domain/              # pure domain logic
│   ├── src/infrastructure/      # repository, file, media and API adapters
│   ├── src/store/               # edit session state
│   └── src/types/               # shared TypeScript types
│
├── compile-server/              # Express/TypeScript render server
│   ├── src/application/         # compile service and renderer logic
│   ├── src/domain/              # payload schema and validation
│   ├── src/http/                # Express app and routes
│   └── src/config.ts            # runtime config
│
├── ai-context/                  # AI project context
├── GEMINI.md                    # AI instructions for this repo
└── .gitlab-ci.yml               # GitLab pipeline
```

## Coding style

| Area | Convention |
|------|------------|
| Language | TypeScript |
| App framework | Expo + React Native + Expo Router |
| Backend | Node.js + Express + TypeScript |
| State | Zustand for editor session state |
| Tests | Jest in the app, Vitest in compile-server |
| Linting | ESLint |
| Formatting | Prettier |

### Code rules

- Keep UI, application logic, domain logic and infrastructure separate.
- Prefer small components and pure domain helpers.
- Do not hide business logic inside UI components.
- Preserve existing contracts unless the issue explicitly changes them.
- No secrets in code, tests, screenshots or docs.

## AI workflow

Use `GEMINI.md` and `ai-context/` before asking AI for code.

AI output must be checked before merge:

- Does it follow the issue?
- Does it preserve existing tests and contracts?
- Does it fit the architecture?
- Does `npm run verify` pass?
- Is the code understandable enough to maintain?

## Branching

```bash
git switch main
git pull
git switch -c <issue-number>-short-name
```

| Branch | Purpose |
|--------|---------|
| `main` | Stable code only. |
| `<issue-number>-short-name` | One branch per issue. |

Rules:

- Never push directly to `main`.
- Always branch from updated `main`.
- Do not mix unrelated issues in one branch.
- If work starts in the wrong branch, stop and move the changes before commit.

## Commit messages

Use short, descriptive messages:

```bash
feat: add template guide page
fix: separate export download and open actions
refactor: split project overview
docs: update ai context
```

Prefer one clear purpose per commit.

## Merging to main

Before MR:

- [ ] Issue exists and has estimate.
- [ ] Code works locally.
- [ ] Relevant manual test cases are checked.
- [ ] App verification passes if app changed.
- [ ] Compile-server verification passes if server changed.
- [ ] No `.env`, secrets or local debug files committed.
- [ ] MR description links issue and test cases.
- [ ] Branch targets `main`.

After MR is merged:

```bash
git switch main
git pull
```

## Running tests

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

Full local check when both changed:

```bash
cd tiktok-video-editor-app
npm run verify

cd ../compile-server
npm run verify
```

## Time tracking

Every development issue should have an estimate:

```text
/estimate 2h

```

Log time as work happens:

```text
Implemented import validation and updated tests.
/spend 1h 30min

```

For learning, lectures, reading and meetings, use one standing issue per iteration:

```text
Learning & overhead - Iteration N
```

Examples:

```text
Read Sommerville chapter 4.
/spend 1h

```

```text
Watched CI/CD lecture.
/spend 45min

```

## Versioning

Use semantic versioning with Git tags:

```text
vMAJOR.MINOR.PATCH
```

| Part | Meaning |
|------|---------|
| MAJOR | Breaking changes. |
| MINOR | New backwards-compatible features. |
| PATCH | Bug fixes. |

Check current version:

```bash
git describe --tags --dirty
```

Create a tag after an iteration deliverable is merged to `main`:

```bash
git switch main
git pull
git tag v1.0.0
git push origin v1.0.0
```

## Definition of done

A task is done when:

- [ ] The issue requirement is implemented.
- [ ] Relevant automated tests pass.
- [ ] Relevant manual test cases pass.
- [ ] Code follows the architecture.
- [ ] No unrelated refactor is mixed in.
- [ ] Documentation is updated when needed.
- [ ] MR is reviewed and merged.
- [ ] Release tag exists when the iteration requires it.