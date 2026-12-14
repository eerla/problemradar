# Product requirements
## Problem statement
Real-world frustrations and unmet needs are scattered across online discussions. Product builders struggle to distinguish recurring genuine problems from anecdotes, opinions and speculative ideas. ProblemRadar continuously collects permitted evidence, extracts problems, links related observations, analyzes patterns and presents explainable decision support.
## Users and goals
Independent builders, entrepreneurs and product teams can discover, compare, investigate and shortlist problems without manually reading hundreds of threads. Human decisions are informed by application analysis, not replaced by AI.
## MVP requirements
- Configurable source registry; initially a limited set of Reddit communities, industry-agnostic taxonomy.
- Incremental scheduled collection, deduplication, retries, checkpoints and monitoring.
- Structured problem extraction with source references, unknown fields and confidence.
- Semantic matching, canonical problems, evidence links and human merge/split.
- Frequency, independent-author counts where permitted, persistence, severity, urgency, workarounds, existing-solution dissatisfaction and payment evidence; distinguish observations from inference.
- Historical metrics with collection coverage and normalized trends.
- Dashboard: overview, explorer, evidence detail, comparisons, trends, watchlist, source/job health.
- Automatically update persisted intelligence and dashboard after scheduled runs.
## Non-goals
No automatic business viability claims, market-size fabrication, live product building, competitor validation or autonomous solution generation. OpportunityLab is a later module that consumes selected problem IDs and evidence snapshots; it cannot overwrite source evidence.
## Success
A user can inspect a recurring problem, understand why it ranks highly, verify permitted supporting evidence and shortlist it. Repeated collection improves the database without duplicate inflation.
