# Contributing

## Getting started

*How do I clone and run this project locally?*

```bash
git clone <repo-url>
# add steps here
```

## Environment variables

*Never commit secrets or API keys. Copy `.env.example` to `.env` and fill in your values.*

| Variable | Description |
|---|---|
| `DATABASE_URL` | |
| `SECRET_KEY` | |

## Folder structure

*Brief map of the repo — what lives where.*

```
/
├── src/        # application source
├── tests/      # test files
└── ...
```

## Coding style

*What conventions are you following? Link to a style guide if there is one.*

- Language/framework style guide:
- Linting tool:
- Formatting tool:

## Branching

- `main` — stable, deployable code only
- `feature/your-feature` — one branch per issue
- Never push directly to `main`

## Commit messages

Short and descriptive. Reference the issue number:

```
Add login form (#12)
Fix broken redirect on logout (#15)
```

## Merge requests

Before opening an MR:
- [ ] Code works locally
- [ ] Tests pass
- [ ] No `.env` or secrets committed
- [ ] MR linked to an issue

## Running tests

```bash
# add your test command here
```

## Versioning

This project uses [semantic versioning](https://semver.org) with Git tags: `vMAJOR.MINOR.PATCH`

- **MAJOR** — breaking changes
- **MINOR** — new features, backwards compatible
- **PATCH** — bug fixes

Each iteration ends with a tag. The tag is your deliverable - if it's not tagged, it's not done.

```bash
git describe --tags --dirty
# → v1.0.0          (exactly on a tag)
# → v1.0.0-4-gabcde (4 commits after v1.0.0)
# → v1.0.0-4-gabcde-dirty (uncommitted changes)
```

To tag a release:

```bash
git tag v1.0.0
git push origin v1.0.0
```
