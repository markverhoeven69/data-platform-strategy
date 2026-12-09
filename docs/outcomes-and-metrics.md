# Outcomes and Metrics

> Part of [Data Platform Strategy & Adoption](../README.md). Status: **proposed
> metrics**. No baselines were measured and no targets were set.

## North Star (proposed)

> **How quickly can a team go from a data need to trusted data in production?**

## Platform product scorecard (proposed)

| Dimension | Proposed metrics |
|---|---|
| **Adoption** | Platform adoption rate · Golden Path adoption · reduction of unnecessary local solutions |
| **Speed and experience** | Time to onboard · time to first data · self-service rate · developer and user satisfaction |
| **Trust** | Reliability · data quality · governance compliance · critical data products with an owner and lineage |
| **Efficiency** | Reuse rate · engineering effort per onboarded team · cost to serve · reduction of unnecessary duplication |

**Intended direction:** adoption ↑ · time to value ↓ · reliability ↑ · reuse ↑ · cost to serve ↓

> **100% adoption is not success if teams dislike using the platform.**

## Making the North Star operational

*Portfolio refinement, added after the presentation.* The presented North Star
question becomes one measurable metric:

> **Median elapsed time from an accepted data need to an available, governed,
> production-ready data product.**

| Element | Definition |
|---|---|
| **Start point** | A data need is *accepted*: a team's request is triaged, in scope and has an owner. Time spent waiting before acceptance is tracked separately, so the metric cannot be improved by delaying acceptance |
| **End point** | The data product is *available*: published in production with an owner, definition, quality checks, lineage and an access policy, and discoverable in the catalogue |
| **Statistic** | The median, reported together with the 80th percentile, so a few outliers neither hide nor dominate the trend |
| **Work types** | Measured separately: (1) onboarding a new source, (2) a new data product from existing sources, (3) a change to an existing data product, (4) access to an existing data product. Mixing them would make the trend meaningless |
| **Baseline first** | Establish a baseline per work type in days 0–30 before setting any target. **No baseline or target exists yet** |

**Complementary measures**, read alongside the North Star so that speed is not
gained at the expense of trust:

- **Adoption:** share of new data use cases delivered on the platform; Golden Path usage.
- **Quality:** data products meeting their quality and freshness checks.
- **Governance compliance:** critical data products with an owner, lineage and
  an access policy; Escape Hatches documented and reviewed.
- **Experience:** developer and user satisfaction.

## How the metrics would be used

*Portfolio refinement, added after the presentation:* read adoption together
with satisfaction and time-to-value metrics, never on its own, and use the
scorecard across the roadmap as follows.

1. **Days 0–30:** establish the baseline scorecard during discovery.
2. **Days 60–120:** agree success criteria for each pilot before it starts.
3. **Days 120–180:** use measured results to decide what to standardise and
   scale.

## What is not claimed

- No baseline values, targets or improvements were measured.
- No pilot was run and no adoption change was observed.
