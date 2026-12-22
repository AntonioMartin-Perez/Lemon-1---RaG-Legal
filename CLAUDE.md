# CLAUDE.md — Vigencia

Temporal GraphRAG agent over housing law that applies in the Comunidad de Madrid: state law from the BOE and regional law from the BOE (consolidated) or the BOCM. **Read `PLAN.md` first**: it holds the scope, architecture, data model and phased plan. Log every design decision in `docs/decisions.md`.

## Working style
- Work on the current phase in PLAN.md §9. At the start of a session, propose the next 1–3 tickets, then implement them with tests.
- Small, reviewable commits. Conventional commit messages (`feat:`, `fix:`, `test:`, `docs:`, `chore:`).
- Anton is building LangGraph/LangChain skills: briefly explain LangGraph concepts in comments where they're first used.
- Items marked [VERIFY] in PLAN.md are assumptions: check them against live docs/APIs before building on them.

## Commands (keep the Makefile in sync)
- `make setup` – uv sync + pre-commit install
- `make lint` / `make test` / `make test-integration` (needs Docker)
- `make neo4j-up` – local Neo4j in Docker
- `make ingest` – download the corpus to `data/raw/` (cached) and load it into Neo4j
- `make eval` – full eval run → `eval/results/`
- `make api` / `make ui` – run locally

## Rules
- **BOE and BOCM etiquette:** at most ~1 request/second per site, exponential backoff, always go through the disk cache in `data/raw/`. Never re-download in tests: use the fixtures in `tests/fixtures/`.
- **Correctness core:** `graph/validity.py` and `graph/queries.py` must have unit tests for every edge case found (deferred entry into force, missing `fecha_vigencia`, repealed norms, same-day versions, unconsolidated BOCM texts).
- **Never fake a version history.** BOCM-only texts are loaded as `consolidated=false`, and answers that cite them must say so.
- **No raw LLM-written Cypher.** Tools take typed parameters and run parameterised queries.
- **Secrets** only in `.env` (gitignored) locally and Key Vault/Container Apps secrets in Azure. Never commit keys; `.env.example` lists the variable names only.
- **Cost awareness:** use the small model for parsing/routing and the strong model for answers and judging; log tokens and € per call; run the full eval only on purpose.
- Code, comments and docs in English; legal texts and the Spanish test questions stay in Spanish.
- Don't change the eval golden set to make numbers look better. Changes to `eval/golden.jsonl` need a note in decisions.md.
