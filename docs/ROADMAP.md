# Roadmap and release gates
All milestones are sequential; owner approval is mandatory. Thresholds below are proposed engineering targets, not achieved results. Approve evaluation thresholds before running held-out evaluation.

| Version | Deliverables | Required validation |
|---|---|---|
| V0.0 | Product, architecture, roadmap, governance, Codex instructions | Owner approves documentation and unresolved decisions are recorded |
| V0.1 | Package skeleton, environment, DB connection, migration, health endpoint, CI | Clean setup, health check, TLS DB connection, vector extension, migration tests, lint/type/test checks |
| V0.2 | Source adapter, registry, checkpoint, evidence store, job log | Authorized access/data use; fixture replay produces zero duplicate IDs; failure recovery and pagination tests |
| V0.3 | Provider abstraction, structured extraction, prompt versions, labeled evaluation | Proposed precision >=85%, recall >=75% on held-out labeled examples; 100% accepted outputs schema-valid; evidence audit; no unsupported claims in audited sample |
| V0.4 | Embeddings, similarity, canonical problems, merge/split | Proposed match precision >=90%, recall >=75% on labeled pairs; no lost evidence; idempotent replay |
| V0.5 | Metrics, trends, segmentation, explainable ranking | Fixture counts reconcile exactly; unknowns preserved; trend denominator and score components visible; ranking reviewed by owner |
| V0.6 | Dashboard and API, explorer, evidence, comparison, watchlist, jobs | End-to-end user scenarios pass; no privileged secrets exposed; owner usability review |
| V0.7 | Scheduler, incremental updates, recovery, refresh, cost telemetry | At least 7 scheduled cycles over 7 days on approved source or fixture mode; no duplicate inflation; injected failure recovery; freshness visible |
| V1.0 | Integrated MVP, security, operational docs, backup/restore | Prior gates approved; end-to-end demo; backup restoration tested; security review and owner acceptance |

Fixture-only validation does not establish live Reddit readiness. V1.0 live release requires permitted real-source operation. If access is blocked, report blocked status and seek owner decision; do not bypass.

Post-MVP: V1.1 local Gemma/Qwen benchmark; V1.2 advanced clustering; V1.3 additional permitted sources; V1.4 alerts; V2.0 OpportunityLab (separate scope). No later implementation without approval.
