## Functional requirements

Functional requirements are managed in two places depending on their nature:

- **[GitLab Requirements](../../-/requirements_management/requirements)** — formal requirements with IDs (e.g. REQ-1), status tracking, and direct links to test cases. Use this for your base requirements (BR-1, BR-2, etc.).
- **[GitLab Issues](../../-/issues)** — implementation tasks and user stories derived from requirements. Each issue should reference the requirement it implements.

Keep them in sync: when a requirement is implemented, link the issue and update the requirement status.

## Non-functional requirements

*These apply to the whole system and don't fit neatly into a single requirement or issue.*

### Quality
*Performance, reliability, usability expectations. E.g. "The app should load in under 2 seconds on a 4G connection."*

-

### Security & privacy
*How is user data handled? Any GDPR considerations?*

-

### Development standards
*Coding standard, branching strategy, languages/frameworks, target platform.*

-
