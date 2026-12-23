# Berkeley Bootcamp: one website for executive and student education

## Product objective

Bring the executive and student programs under the same public website while preserving audience-specific program content and registration pathways.

## Actual implementation history

The following dates and changes come from the existing source repository's commit history. The earlier prototype repository and the standalone student site also exist; the timeline below follows the combined application's documented development.

| Date | Existing commit or artifact | Change |
| --- | --- | --- |
| Nov. 3, 2026 | `fddd1d7a34`, `1283eea64b` | Added sitemap and canonical website URLs; added analytics page tracking. |
| Nov. 4, 2026 | `41d3837d7d` | Integrated Stripe checkout links. |
| Nov. 17, 2026 | `a1642022b5` | Improved WhatsApp sharing metadata and primary image domain. |
| Dec. 1, 2026 | `4a01a4fff8` | Added a program chooser homepage, moved executive content to /executive, imported student content under /students. |
| Dec. 1, 2026 | `d82d620269` | Refined program gateway copy and executive call to action. |
| Dec. 9, 2026 | `c67cd1ff3b` | Increased text sizes and upper-left logos. |

## Architectural change

```mermaid
flowchart TD
  A[Shared program chooser] --> B[Executive program]
  A --> C[Student program]
  B --> D[Executive registration pathway]
  C --> E[Student enrollment pathway]
```

The source routes confirm this architecture. The gateway is implemented in the application's root route; the executive and student sections each have their own layout and child routes.

## Existing evidence and remaining verification

The source roadmap records completed payment-link wiring, registration form integration, confirmation/failure handling, and mobile and desktop program-page review. It separately records an outstanding task to confirm that a real registration reaches the downstream marketing system because read-back access was unavailable.

A roadmap check mark is evidence of a recorded implementation status, not an independent end-to-end test by this portfolio review. Conversion, enrollment, accessibility, payment completion and measured user outcomes are not claimed.

The live application is available at [berkeleybootcamp.ai](https://berkeleybootcamp.ai/). The existing source code includes both program routes; the exact hosting account's production repository binding has not been independently confirmed here.

## Source record

Reviewed existing combined application commit history, root and program layout routes, and `roadmap.md`. No original prompt transcript or numbered PRD was found in the reviewed material, so none has been fabricated. Private implementation files, integration settings and participant records remain private.
