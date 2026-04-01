# Development Guide

## Getting started

*How do I clone and run this project locally?*

```bash
git clone <repo-url>
# add steps here
```

## Branching strategy

- `main` — stable, deployable code only
- `feature/your-feature` — one branch per issue
- Merge to main via merge request, not direct push

## Commit messages

Keep them short and descriptive. Reference the issue number:

```
Add login form (#12)
Fix broken redirect on logout (#15)
```

## CI/CD

*Describe your pipeline here once it's set up. Link to `.gitlab-ci.yml`.*
