# Berkeley Bootcamp | Applied AI Education

**Status:** Public website; implementation source remains private.

[Visit the website](https://berkeleybootcamp.ai/)

## Problem

Executives and students need different entry points into applied AI education. The website provides one clear program gateway while preserving distinct learning experiences and enrollment pathways.

## Solution

- **Executive education:** The Orchestration Age, focused on AI adoption, organizational workflows and human judgment.
- **Student education:** AI Leadership, focused on hands-on exploration of the AI ecosystem and project-based learning.

## Architecture

The combined React and TypeScript application uses TanStack Start and Router, Vite and Lovable. A shared gateway routes visitors to executive and student sections. Registration and marketing integrations support the program experience.

```mermaid
flowchart TD
  A[Berkeley Bootcamp homepage] --> B[Executive education]
  A --> C[Student education]
  B --> D[Registration pathways]
  C --> D
```

## Engineering decisions

Maintain one clear entry point and separate the program content. Keep payment and registration configuration under review. Preserve the public experience when consolidating overlapping historical implementations.

## Demonstration and evaluation

[Read the implementation and acceptance-test case study](case-study/README.md). Three public route/content checks passed on December 23, 2026; two content issues were identified. Registration delivery, payments, accessibility and business outcomes remain unverified.

The live homepage is available and matches the combined source application as of December 23, 2026. Registration delivery, conversion, accessibility, and end-to-end tests have not been independently verified for this case study. A portfolio evaluation should show how those flows are tested and what remains unresolved.

## My role

Jeff Eyet leads program direction and applied AI education at The Berkeley Innovation Group. The website uses AI-assisted development tooling. Specific development contributions should be credited accurately; the case study does not imply sole code authorship.

Programs are offered by The Berkeley Innovation Group, not by or on behalf of the University of California, Berkeley.

[Jeff Eyet's GitHub portfolio](https://github.com/jeffeyet) · [LinkedIn](https://www.linkedin.com/in/jeffeyet/)
