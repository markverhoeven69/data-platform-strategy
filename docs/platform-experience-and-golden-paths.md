# Platform Experience and Golden Paths

> Part of [Data Platform Strategy & Adoption](../README.md). Status: proposed
> in a recruitment case; not implemented.

![Golden Paths and Escape Hatches](../assets/golden-paths-and-escape-hatches.svg)

## Make the right way the easy way

The proposal describes **one end-to-end user journey** across the platform:

**Connect → Build → Govern → Publish → Discover → Access → Share → Consume → Observe**

Governance and guardrails (policies, security, compliance, quality and
observability) run through every step rather than sitting at the end.

Underneath, the platform foundation covers ingestion, data storage and
processing, and governance. **Users should experience one platform product, not
a set of separate technical teams.**

## Golden Paths

Golden Paths are standardised, increasingly automated routes for common data
journeys. They should be easier, faster, safer and cheaper than building a
custom solution.

Proposed Golden Paths:

1. Onboard a data source
2. Create a trusted data product
3. Discover and access data
4. Share a data product
5. Consume trusted data for analytics or AI

## Escape Hatches

An Escape Hatch is for legitimate exceptions that cannot follow the standard
path. Every Escape Hatch should be:

- **intentional:** a conscious choice, not a workaround;
- **documented:** the reason is recorded;
- **owned:** someone is accountable;
- **transparent in cost and risk;**
- **periodically reviewed:** exceptions can become new platform capabilities.

> **A Golden Path should not become a golden prison.**

## Platform priorities that support the experience

**1. Platform experience:** make common journeys simple and increasingly
self-service, through Golden Paths, automation, documentation, developer
experience and observability. Automate repetitive platform work so engineers
can focus on scalability, reliability and innovation.

**2. Trusted data products and sharing:** see
[Data & AI ecosystem](data-and-ai-ecosystem.md).

**3. Governance by design:** embed governance into workflows instead of adding
a gate afterwards. That covers ownership, classification, metadata, access,
quality, monitoring and policy enforcement, automated where possible.

**4. Connected Data & AI ecosystem:** see
[Data & AI ecosystem](data-and-ai-ecosystem.md).
