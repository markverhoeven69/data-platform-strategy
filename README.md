# Data Platform Strategy & Adoption

<img src="assets/cover.png" width="100%" alt="Case 01 cover: Data Platform Strategy & Adoption, from central platform to preferred platform. A governed platform where teams discover, build and publish through golden paths with escape hatches. Recruitment case, proposal.">

### From central platform to preferred platform

**Portfolio case:** 01 of 5
**Case type:** Independent recruitment case study
**My role:** Individual author of the strategic proposal
**Status:** Presented. A proposed approach, not implemented or independently validated.
**Context:** A large retail organisation (anonymised)

---

## 1. Executive summary

| | |
|---|---|
| **Challenge** | A governed central data platform existed, but teams still built around it. The problem was not technology; it was **preference**. |
| **My contribution** | I developed and presented the product strategy individually: vision, principles, priorities, a 180-day plan and a measurement approach. |
| **Key decisions** | Treat the platform as a product; make the governed path the easiest path through **Golden Paths with documented Escape Hatches**; embed governance in workflows; centralise capabilities, not every decision. |
| **Rationale** | Workarounds are product feedback. Mandating use raises adoption without satisfaction; removing friction makes the governed route the rational choice. |
| **Proposed value** | Faster, safer delivery of trusted data for analytics and AI, less duplicated effort, and one version of the truth. |
| **Evidence status** | Proposal only. No discovery, pilots or implementation took place. Scores and examples are illustrative. |

## 2. Context and my role

I prepared and presented this proposal individually during a recruitment
process for a data-platform product role in retail. It reflects the assignment
context and my own reasoning. It does not describe the organisation's actual
architecture or plans.

## 3. Business problem and desired outcomes

| | Local, fit-for-purpose solutions | Central data platform |
|---|---|---|
| **Strengths** | Fast, flexible, optimised for specific needs | Governed, trusted, reusable and scalable |
| **Weaknesses** | Duplication, fragmentation, inconsistent governance, multiple versions of the truth | Perceived as slower, onboarding friction, dependency on central teams |

**Desired outcome:** teams turn data into value quickly and safely through a
platform that is **easier to use than to work around**.

## 4. Users and stakeholders

Data engineers, tech leads, analysts, data scientists, architects, governance
and security, domain teams, and AI and ML teams. Teams working *outside* the
platform matter most: their reasons reveal the friction. The first discovery
questions would be where teams wait, which capabilities are missing, and which
local exceptions are legitimate needs.

## 5. Strategic options and trade-offs

| Trade-off | Proposed stance |
|---|---|
| **Speed ↔ governance** | Automate governance rather than remove it |
| **Standardisation ↔ autonomy** | Golden Paths, plus documented Escape Hatches |
| **Local need ↔ reusable capability** | Look for the generic platform capability inside each specific request |

Stakeholder requests become transparent product choices using RICE, which
supports judgement but does not replace it; security, compliance and technical
health may be prioritised outside it. See
[prioritisation and trade-offs](docs/prioritisation-and-tradeoffs.md).

## 6. Product recommendation

![Golden Paths and Escape Hatches: one governed journey from connect to observe, with documented exceptions](assets/golden-paths-and-escape-hatches.svg)

**Make the right way the easy way:** one end-to-end journey, from connecting a
source to observing use, with governance built into every step. Users should
experience one platform product, not separate technical teams.

**Four priorities for the next maturity phase:**

1. **Platform experience:** Golden Paths, automation, documentation and observability.
2. **Trusted data products:** each with an owner, definition, quality, lineage and access policy.
3. **Governance by design:** ownership, classification, access and quality, automated where possible.
4. **Connected Data & AI ecosystem:** distinct responsibilities within one ecosystem.

See [product vision and principles](docs/product-vision-and-principles.md) and
[platform experience and Golden Paths](docs/platform-experience-and-golden-paths.md).

## 7. Data & AI considerations

AI should consume trusted data products and must not create a **second source
of truth**. If AI-generated information becomes reusable business data, it
returns to the governed data-product lifecycle. Technical stores such as
feature or vector stores are fine; parallel *truths* are not. Illustrative
question: *can a team combine trusted sales, inventory and promotion data for a
forecasting use case in days rather than weeks?* See
[Data & AI ecosystem](docs/data-and-ai-ecosystem.md).

## 8. Governance and risks

- Governance is part of the workflow, not a gate at the end.
- Escape Hatches must be documented, owned, transparent in cost and risk, and
  reviewed. *A Golden Path should not become a golden prison.*
- **Main risk: adoption without satisfaction.** Full adoption is not success if
  teams dislike using the platform.

## 9. Roadmap and success metrics

![180-day roadmap: Understand, Prioritise, Prove, Scale](assets/180-day-roadmap.svg)

| Phase | Focus | Proposed deliverable |
|---|---|---|
| Days 0–30 | **Understand** journeys and why teams choose alternatives | Journey map, user research, baseline scorecard |
| Days 30–60 | **Prioritise** friction and opportunities | Prioritised opportunity backlog |
| Days 60–120 | **Prove** 2–3 improvements with real teams | Pilots validated against agreed criteria |
| Days 120–180 | **Scale:** standardise and automate | Evidence-based platform roadmap |

**Proposed North Star:** how quickly can a team go from a data need to trusted
data in production? As a *portfolio refinement*, this becomes an operational
metric: the **median elapsed time from an accepted data need to an available,
governed, production-ready data product**, measured per work type and baselined
before any target is set. Adoption, quality and governance compliance are read
alongside it. **No baselines or targets were set.**

**Three-year vision:** *preferred platform* (adoption, Golden Paths, developer
experience) → *self-service platform* (automation, governance by design,
reusable data products) → *data ecosystem* (trusted data products flowing
safely into analytics, ML and AI). The roadmap is a starting hypothesis, **built
together** with engineering and the teams: product brings user needs and value,
engineering brings feasibility and technical risk. See the
[180-day roadmap](docs/180-day-roadmap.md) and
[outcomes and metrics](docs/outcomes-and-metrics.md).

## 10. Evidence and validation status

| Element | Status |
|---|---|
| Central platform exists; adoption is the challenge | **Given** in the assignment context |
| Vision, principles, Golden Paths, roadmap | **Proposed** |
| RICE scores, retail use cases | **Illustrative** |
| North Star and scorecard | **Proposed metrics**, no baselines |
| Discovery, pilots, adoption improvements, implementation | **Not claimed** |

## 11. Key learnings and next steps

*Reflection added for this portfolio after the presentation:*

- Platform adoption is a product problem; workarounds are user research you
  have not done yet.
- Governance scales when it is the easiest option, not when it is enforced.
- A platform roadmap works best as a shared hypothesis, built *with* teams
  rather than presented *to* them.

**If pursued,** the first step would be the 0–30-day discovery: interview teams
inside and outside the platform and establish the baseline scorecard.

---

**Supporting documents:**
[Product vision and principles](docs/product-vision-and-principles.md) ·
[Platform experience and Golden Paths](docs/platform-experience-and-golden-paths.md) ·
[Prioritisation and trade-offs](docs/prioritisation-and-tradeoffs.md) ·
[180-day roadmap](docs/180-day-roadmap.md) ·
[Data & AI ecosystem](docs/data-and-ai-ecosystem.md) ·
[Outcomes and metrics](docs/outcomes-and-metrics.md)

**Confidentiality:** the organisation, its platform and its teams are
anonymised. The original presentation is not published.

Part of the [portfolio of Mark Verhoeven](https://github.com/markverhoeven69).

[Portfolio overview](https://github.com/markverhoeven69/markverhoeven69) · [Next: 02 AI Job Agent →](https://github.com/markverhoeven69/ai-job-agent-case-study)
