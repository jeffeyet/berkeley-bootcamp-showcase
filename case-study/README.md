# Case study: one website, two education markets

**Evidence date:** December 23, 2026. Public page inspection and read-only source review. No form submissions, payments, customer data access or production changes were performed.

## Business requirements

The Berkeley Innovation Group serves two audiences with different decisions to make. Executives need to understand how AI education applies to their organizations; students and families need to understand the learning experience, deliverables and enrollment process. The implementation provides a common entry point without forcing both audiences through the same content.

The requirements below are reconstructed from the published experience and code, not represented as a signed client brief or original discovery interviews.

| Requirement | Implementation evidence | Acceptance criterion |
| --- | --- | --- |
| Visitors can identify the appropriate program | Shared landing page with separate program links | Both program links lead to their respective content |
| Executives can compare offerings | Executive route presents session details and pricing | Program information and registration entry point are accessible |
| Families can assess fit | Student route presents learning outcomes and parent resources | Program details and enrollment entry points are accessible |
| Institutional affiliation is accurately represented | Public pages carry an affiliation disclaimer | No implication of UC Berkeley sponsorship |
| Registration reaches the appropriate downstream system | Registration and marketing integrations are documented in the private implementation | A controlled test record is received, reconciled and removed with authorization |

## Architecture and implementation decisions

The combined React/TypeScript application uses TanStack Start/Router and Vite. The gateway and program-specific layouts isolate audience content while sharing infrastructure. The implementation was developed with Lovable and AI-assisted development; the case study does not claim sole code authorship.

```mermaid
flowchart TD
  A[Shared program gateway] --> B[Student program]
  A --> C[Executive program]
  B --> D[Student enrollment and parent resources]
  C --> E[Executive registration]
  D --> F[Marketing and registration systems]
  E --> F
```

The diagram describes the user journey and intended integration boundaries, not verified end-to-end data delivery.

## Demonstration: public user journeys

| Check | Evidence | Result |
| --- | --- | --- |
| Gateway content loads | [Homepage](https://berkeleybootcamp.ai/) | Pass |
| Student link leads to program content | [Student program](https://berkeleybootcamp.ai/students) | Pass |
| Executive link leads to program content | [Executive program](https://berkeleybootcamp.ai/executive) | Pass |
| Student program dates are current | Student page advertises summer 2026 on the evidence date | Needs content review |
| Executive prerequisites are fully specified | Executive page still contains a bracketed placeholder for the supported AI platform and plan | Needs content review |
| End-to-end registration delivery | No controlled submission performed | Not tested |
| Payment and confirmation | No transaction performed | Not tested |
| Responsive layout and accessibility | Text retrieval is not an interactive browser audit | Not tested |

Three route/content checks passed and two content issues were observed. These are point-in-time observations, not production uptime, user satisfaction, conversion or accessibility metrics.

## Outcomes and evaluation plan

Observed delivery: a public website with distinct program experiences. The advertised learning outcomes are program objectives, not independently measured student or executive outcomes.

To evaluate the website, track gateway-to-program click-through by audience, registration completion among visitors who start registration, confirmed downstream record delivery, mobile task completion and accessibility audit findings. Report the numerator, denominator, measurement window and privacy constraints. Do not publish participant records. No measured conversion improvement or enrollment result is claimed.

## FDE lesson

A deployed interface is only one part of delivery. An engineer should trace a user requirement through implementation, test the real workflow, document failures and identify who owns remediation. The two content issues above are examples of why launch does not end verification.

## Next steps

1. Confirm approved student program dates and executive platform requirements with the program owner before changing copy.
2. Run a controlled, authorized registration test using synthetic test data; verify the downstream record and remove it.
3. Establish a baseline for each user journey and assess changes against the baseline.
4. Confirm the hosting provider's linked repository before archiving older implementations.

Programs are offered by The Berkeley Innovation Group, not by or on behalf of the University of California, Berkeley.
