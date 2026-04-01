# Welcome

*This is your project's wiki home page. Replace this text with a short intro to your project — what it is, who it's for, and what it does. A screenshot or demo GIF works great here.*

> ⚠️ Remove all placeholder text written in *italics* across every wiki page - including this line. They are instructions, not content.

## Quick links

> **Setup:** Replace `1dv613/template/project` in the links below with your own project path (e.g. `1dv613/students/en999xx/projekt`).

| | |
|---|---|
| Issues | [View all issues](https://gitlab.lnu.se/1dv613/template/project/-/issues) |
| Milestones | [View milestones](https://gitlab.lnu.se/1dv613/template/project/-/milestones) |
| Repository | [Browse code](https://gitlab.lnu.se/1dv613/template/project/-/tree/main) |
| Demo | [Demo film](Demonstrationsfilm) |


## How the documentation connects

Each artefact builds on the previous one:

```
Project Vision            → high-level goals and base requirements
  ├─ Project Plan & Risks → milestones, scope, risks
  ├─ Architecture         → how the system is structured
  └─ Design               → user personas, wireframes, user flows
       └─ Requirements         → one requirement per user flow (BR-X)
            └─ Test Specification   → test cases that verify each requirement (TC1.1)
                 └─ Test Report     → results from running those tests
```

Fill these in roughly in order — you don't need everything upfront, but Vision should exist before you write design, and requirements before test cases. Architecure should be an educated guess derived from design and requirements, but can change through iterations. 

**These are living documents.** Return to them every iteration as your understanding of the problem and solution evolves. A requirement you wrote in iteration 1 may need updating in iteration 3 — that is expected, not a mistake.