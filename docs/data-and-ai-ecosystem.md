# Data & AI Ecosystem

> Part of [Data Platform Strategy & Adoption](../README.md). Status: proposed.
> The retail flow is **illustrative**. It does not describe any organisation's
> actual architecture or implementation.

![Connected Data & AI ecosystem](../assets/data-and-ai-ecosystem.svg)

## From trusted retail data to faster business decisions

Illustrative flow:

1. **Source domains:** sales, inventory, product, promotion, store.
2. **Trusted data products:** governed, reusable and discoverable, with lineage
   and quality.
3. **Central data platform.**
4. **Consumption:**
   - analytics: BI, reporting, self-service analytics;
   - AI platform: ML, GenAI, forecasting, recommendations.
5. **Business value:** demand forecasting, on-shelf availability, promotion
   effectiveness, waste reduction, supply-chain optimisation, margin
   improvement.

> Illustrative test question: *can a team combine trusted sales, inventory and
> promotion data for a forecasting use case in days rather than weeks?*

## Trusted data products

The proposal moves from datasets to reusable, discoverable data products.
Important data products should have:

**owner · definition · quality · freshness · lineage · access policy · usage visibility**

Retail examples: sales · inventory · product · store · price · promotion ·
supplier · customer.

> **Publish once. Discover once. Consume many times.**

## Connected Data & AI ecosystem

- **Starting principle:** distinct platform responsibilities, one connected
  ecosystem.
- AI should consume trusted data products wherever appropriate.
- **Avoid a second source of truth.** If AI-generated information becomes
  reusable business data, it should return to the governed data-product
  lifecycle.
- This is about preventing parallel data *truths*, not necessarily parallel
  technical storage. Feature stores, vector stores and intermediate
  transformations are fine.
