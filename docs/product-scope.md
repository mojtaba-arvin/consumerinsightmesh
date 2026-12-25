# Product scope

## Product boundary

ConsumerInsightMesh is intended to support FMCG marketing and brand teams by combining consumer, market, sales, campaign, promotion, distribution, brand-tracking, competitor, and social evidence into a coherent view for performance analysis and marketing decisions.

The product focus is marketing and consumer intelligence. It is not a CRM, account-level sales execution system, order-management platform, field-sales workflow, or advertising activation authority.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Consumer and audience insight | Organize consumer, shopper, and market-research signals. | Part of the stated concept; research sources, sampling, and rights remain open. |
| Sales and market context | Interpret relevant sales and market-performance indicators. | Part of the stated concept; source, granularity, and definitions remain open. |
| Campaign analysis | Review campaign activity alongside available response and market evidence. | Intended capability; causal attribution is not established. |
| Promotion analysis | Examine promotional activity and relevant performance context. | Part of the stated concept; promotion metrics and source coverage remain open. |
| Distribution context | Consider availability and distribution signals when interpreting performance. | Part of the stated concept; measures and granularity remain open. |
| Brand tracking | Review brand-related indicators over time. | Intended capability; brand definitions and measurement sources remain open. |
| Competitor context | Include relevant competitor signals in marketing analysis. | Intended capability; source coverage and update cadence remain open. |
| Social signals | Consider public social and digital conversation as contextual evidence. | Intended capability; representativeness, permissions, and limits remain open. |
| Decision support | Help teams reason about brand, budget, campaign, and channel decisions. | Intended capability; approval and action boundaries remain human-owned. |

## Product-level expectations

Future outputs should:
- identify source, period, market, audience, channel, and relevant definitions;
- distinguish measured observations from interpretations and hypotheses;
- make incomplete coverage, sampling, and data-quality limits visible;
- avoid treating correlation as campaign causality;
- explain assumptions behind attribution, incrementality, or ROI analysis;
- distinguish representative research from public social conversation; and
- preserve human review and approval for strategy, budgets, and campaign execution.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human and organizational authority boundary

Marketing and brand teams retain responsibility for interpreting evidence, defining strategy, setting targets, approving budgets, choosing audiences and channels, designing campaigns, and authorizing activation.

ConsumerInsightMesh is not documented as an autonomous marketing decision-maker. It does not independently change budgets, launch advertising, send consumer communications, negotiate commercial terms, or alter brand policy.

## Non-goals and boundaries

- **Not a CRM.** The product focus is consumer and market intelligence, not customer-account relationship management.
- **Not field-sales execution.** It does not manage sales-representative visits, customer calls, or sales tasks.
- **Not order or payment management.** It does not manage orders, invoices, collections, or account payments.
- **Not a media-buying platform.** It does not independently purchase media or activate advertising.
- **Not guaranteed attribution.** Correlation between activity and outcomes is not proof of causal impact.
- **Not universal market coverage.** Data sources, markets, categories, and channels may be incomplete.
- **Not representative by default.** Social and digital signals are not automatically representative of the consumer population.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, or measured marketing outcomes.

## Scope still to be resolved

Initial buyer/user workflow; target FMCG categories and regions; authorized data sources; consumer research and audience definitions; sales and market metrics; campaign and promotion definitions; brand-tracking methodology; competitor source coverage; social listening permissions and representativeness; attribution and incrementality methods; budget and approval controls; privacy and retention; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe analytics architecture, data warehouse, identity graph, marketing-mix model, attribution algorithm, social listening vendor, CRM integration, databases, data schemas, APIs, programming languages, model providers, or deployment topology.
