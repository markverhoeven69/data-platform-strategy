# Prioritisation and Trade-offs

> Part of [Data Platform Strategy & Adoption](../README.md). Status: proposed
> in a recruitment case; not implemented.

## From stakeholder requests to transparent product choices

Comparable opportunities are prioritised with RICE:

**RICE = (Reach × Impact × Confidence) ÷ Effort**

| Factor | Definition in this context |
|---|---|
| **Reach** | Teams or use cases affected in a defined period |
| **Impact** | Expected improvement in platform or business outcomes (scale: 0.25 · 0.5 · 1 · 2 · 3) |
| **Confidence** | Strength of the evidence behind the estimate |
| **Effort** | Product and engineering effort required |

### Illustrative example

> **Illustrative only.** These numbers were created to explain the method. They
> are not real organisational data.

| Opportunity | Reach | Impact | Confidence | Effort | RICE |
|---|---|---|---|---|---|
| Self-service data access | 20 | 3 | 80% | 4 | **12.0** |
| Automated onboarding | 15 | 3 | 80% | 5 | 7.2 |
| Data Sharing Golden Path | 12 | 3 | 90% | 6 | 5.4 |
| Specialist tool for one domain | 2 | 2 | 50% | 5 | 0.4 |

In this example, Reach means teams affected per quarter. In practice the
scoring scale would be agreed with the teams.

### Guardrails on the method

- **RICE supports decisions. It does not replace judgement.**
- Security, compliance, reliability and technical health may need to be
  prioritised outside RICE.
- Product brings evidence and value; engineering brings feasibility and
  technical risk. **Priorities are shaped together.**

## Key trade-offs

| Trade-off | Proposed stance |
|---|---|
| **Speed ↔ governance** | Automate governance rather than remove it |
| **Standardisation ↔ autonomy** | Golden Paths, plus documented Escape Hatches |
| **Local need ↔ reusable capability** | Ask: is there a generic platform capability hidden inside this specific request? |
