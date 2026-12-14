# Decision log
## Agreed product direction
- Continuous discovery, evidence-driven human selection, separate later OpportunityLab.
- Industry-agnostic architecture; limited configurable initial communities.
- Supabase is ready; Codex implementation; documentation first; sequential owner-approved validation gates.
- API-first LLM with later local Gemma/Qwen.
## Proposed implementation decisions (review at V0.0)
- Hosted Supabase development DB; local Windows app; modular monolith; Streamlit and FastAPI; dedicated scheduler worker.
- Version numbering, evaluation thresholds and dataset sizes in ROADMAP/QUALITY are proposed defaults.
## Open decisions
- Reddit permissions/access and initial community list.
- Initial LLM API provider/model, budget, embedding model and dimensions.
- Supabase connection mode, role permissions and environment separation.
- Collection cadence, retention and always-on hosting plan.
- Ranking weights and final evaluation targets.
