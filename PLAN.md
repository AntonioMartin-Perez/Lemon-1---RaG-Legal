# Vigencia — Temporal GraphRAG agent over housing law in Madrid

> Working name. "Vigencia" = the period during which a legal text is in force, which is the core problem this project solves.

**Owner:** Anton · **Plan date:** 2026-12-08 · **Revised:** 2026-12-21 (scope narrowed to housing law that applies in the Comunidad de Madrid, state + regional; labour dropped. See D1 and D8.) · **Target:** showable public demo in ~6 weeks at ~8–10 h/week (≈55 h total)

---

## 0. How to use this document (instructions for Claude Code)

- This is the source of truth for scope and design. Work **phase by phase** (section 9). At the start of each session, read this file and `docs/decisions.md`, then propose the next 1–3 tickets before coding.
- Anything marked **[VERIFY]** is an assumption from planning time. Check it against live docs/APIs before relying on it, and record what you found in `docs/decisions.md`.
- When a design decision changes, update this file **and** add an entry to `docs/decisions.md` (date, decision, why, alternatives considered).
- Prefer boring, small, tested increments. The demo must work end to end at the end of week 4, even if rough. Polish comes after.
- Anton is learning LangGraph/LangChain hands-on. When you introduce a LangGraph concept (state, reducers, conditional edges, checkpointers, tool nodes), add a 2–3 line comment explaining *why* it's used there.

---

## 1. The pitch (why this project exists)

A portfolio project only works as a signal if it's expensive to fake. "Chat with your PDFs" is cheap, so everyone has one. This project goes after a problem where **naive RAG demonstrably fails**, and **proves it with numbers**:

> *"¿Qué decía el artículo 9 de la LAU sobre la duración mínima del contrato en marzo de 2019, y qué norma lo cambió después?"*

Ordinary vector RAG over current law texts gets this wrong. It retrieves today's wording, mixes versions, and can't tell which reform changed what. Vigencia models every article version with its validity interval in a graph, so it can answer for a given date, explain what changed, and cite the exact version.

**The headline deliverable** is a results table in the README: plain RAG vs. version-aware RAG vs. the full agent, on a hand-checked set of ~100 questions, scoring correct-version accuracy, citation precision, answer correctness, abstention, latency and cost.

**Why housing in Madrid:** it's where the market pressure is, and the law is genuinely layered. A tenant or landlord in Madrid is governed by state law (LAU, Ley 12/2023 de vivienda, propiedad horizontal) *and* by regional law (suelo, vivienda protegida, the 2024–2026 urgent housing laws), and both change often. "Which rule applied on that date, and at which level?" is exactly the question naive RAG gets wrong.

**Skills covered:** LLMs in applications, Azure, agents/LangGraph, RAG in production, CI/CD, LLM evaluation, FastAPI, vector DBs, MLOps-lite (tracing, monitoring, scheduled jobs).

---

## 2. Scope

### In scope (v1)
- **Corpus:** **housing & rental law that applies in the Comunidad de Madrid**, at two levels (list in §3.3), with the full version history of every article:
  - **State** (estatal) housing and rental laws, from the BOE.
  - **Regional** (autonómica) laws of the Comunidad de Madrid. Laws that the BOE consolidates come from the BOE API like the state ones. Regional decrees that exist only in the BOCM come from the BOCM (§3.4).
- Every `Norma` carries its **level** (`estatal` / `autonomica_madrid`), so the agent can say which level a rule comes from and the eval can score it.
- Amending norms are included as **metadata nodes** (title, date, ID, relations) even when their full text isn't loaded.
- Question types: point-in-time lookup, change history and diffs, open semantic questions (optionally at a date), references between articles within a law, **"which level regulates this?"** (state vs. Madrid), and abstaining when the question is out of scope or unanswerable.
- Answers in the language of the question (Spanish expected; English supported). Code, docs and README in English.
- Public demo with rate limiting and a cost cap, plus a daily sync job that picks up new BOE consolidations and new BOCM publications on the corpus norms.

### Out of scope (v1). Say no to these.
- **Labour & Social Security** (dropped on 2026-12-21; it may come back as a later phase, see D1).
- Other autonomous communities' law, **municipal ordinances** (e.g. Ayuntamiento de Madrid planning or tourist-flat rules; stretch at best), case law (jurisprudencia), and the full LEC or Código Civil (too large; maybe a targeted subset such as desahucio procedure later).
- Legal advice. The UI and README carry a clear disclaimer (see §10).
- Fine-tuning, multi-user accounts, chat memory across sessions.
- Graphiti/Zep as the core store (see decision D2).

### Stretch (only if ahead of schedule)
- LLM-assisted extraction of references to *other* laws (v1 does regex within the same law plus obvious "Ley N/AAAA" patterns).
- A timeline UI that shows an article's versions with highlighted diffs.
- Graphiti as a comparison baseline in the eval (not required).
- Selected Ayuntamiento de Madrid ordinances published in the BOCM (e.g. the hospedaje / tourist-flat special plan), loaded the same way as BOCM-only decrees (§3.4).

---

## 3. Data sources: BOE open-data API (legislación consolidada) and the BOCM

### 3.1 What the API provides (confirmed at planning time; [VERIFY] details)
- Base: `https://boe.es/datosabiertos/api/legislacion-consolidada`. GET only. Choose XML or JSON with the `Accept` header (the `texto` endpoints are **XML only**).
- **List:** `/legislacion-consolidada?from=AAAAMMDD&to=AAAAMMDD&offset=&limit=&query=`. The `query` parameter is JSON with `query_string` (fields such as `titulo`, `texto`, `materia@codigo`, `ambito@codigo`, `rango@codigo`, `numero_oficial`, `vigencia_agotada`, `estado_consolidacion@codigo`), `range` and `sort`. `from`/`to` filter by **update date**, which is what the daily sync uses.
- **Per norm** `/id/{id}` (IDs look like `BOE-A-1994-26003`):
  - `/metadatos`: title, rango, department, dates, derogation and annulment status, `vigencia_agotada`.
  - `/analisis`: `materias` (controlled vocabulary codes), `notas`, and `referencias.anteriores` / `referencias.posteriores`, each with `id_norma`, a coded `relacion` (e.g. DEROGA, SE MODIFICA, SE AÑADE, SE SUPRIME, SE DECLARA) and free text.
  - `/texto/indice`: list of blocks (id, title, update date, URL).
  - `/texto/bloque/{id_bloque}`: one block with **all its versions**.
  - `/texto`: full text, all versions.
- **Block** (`<bloque>`): `id`, `tipo` (nota_inicial, precepto, encabezado, firma, parte_dispositiva, parte_final, preambulo, instrumento), `titulo`.
- **Version** (`<version>`): `fecha_publicacion` (publication date of the amending norm), optional `fecha_vigencia` (date it takes effect), `id_norma` (the norm that introduced this version). The content is HTML (`p`, `table`, `blockquote` for notes, base64 `img`).
- No rate limits are documented. **Be polite anyway**: about 1 request/second, retries with backoff, and a raw response cache on disk so nothing is downloaded twice.

### 3.2 Caveats that drive the design
- Consolidated texts record only **express** amendments and repeals, not implicit ones. The BOE states the texts are informative only. Show both in the UI disclaimer and treat them as known limitations in the write-up.
- `fecha_vigencia` can be missing, and deferred entry into force exists. The validity rule (D4) must handle both and be tested.
- A new consolidated version appears about 1–3 days after an amendment is published, so the daily sync is enough.

- The BOE also publishes and consolidates **autonomous-community laws**, with ELI URIs such as `https://www.boe.es/eli/es-md/l/2026/06/11/2/con` (Madrid's Ley 2/2026, `BOE-A-2026-16360`). So Madrid *laws* can come through the same API and code path, filtered by `ambito` / `departamento` [VERIFY the codes, and which Madrid laws and decrees are actually consolidated].

### 3.3 Corpus v1 (resolve exact IDs through the API: [VERIFY] each one)
Aim for about 12–18 core norms with full text. Their amending norms come along as metadata. The regional list below comes from planning-time research and press coverage, so check every entry (number, date, whether it's in force, whether the BOE consolidates it) before loading it.

**State (estatal), via the BOE API**
- Ley 29/1994, de Arrendamientos Urbanos (LAU)
- Ley 12/2023, por el derecho a la vivienda (zonas tensionadas, índices de referencia: note that their application depends on each community, which makes good "which level?" questions)
- Ley 49/1960, sobre propiedad horizontal
- Ley 5/2019, reguladora de los contratos de crédito inmobiliario
- Real Decreto-ley 7/2019, de medidas urgentes en materia de vivienda y alquiler (also an amending norm)
- Real Decreto Legislativo 7/2015, Ley de Suelo y Rehabilitación Urbana
- Ley Hipotecaria (Decreto de 8 de febrero de 1946, texto refundido). Check its size; drop it if it's huge.
- Optional: the current Plan Estatal de Vivienda royal decree (rental aid), if questions about ayudas al alquiler are in scope [VERIFY which plan is in force].

**Comunidad de Madrid (autonómica)**
- Ley 2/2026, de medidas urgentes para el incremento de la oferta de vivienda con protección pública (BOCM 15/06/2026, in force 16/06/2026; `BOE-A-2026-16360`, consolidated in the BOE).
- Ley 3/2024, de medidas urbanísticas para la promoción de vivienda protegida (office-to-housing conversions; its deadline was extended by Ley 2/2026) [VERIFY exact title and date].
- Ley 9/2001, del Suelo de la Comunidad de Madrid (heavily amended, so rich in versions; check its size) [VERIFY].
- Ley 2/1999, de Medidas para la Calidad de la Edificación de la Comunidad de Madrid.
- The "Ley LIDER" (Ley de Impulso y Desarrollo Equilibrado en la Región), passed by the Asamblea on 19/11/2026 (planning and urban renewal). Load it once it's published, mainly as an amending norm of the Ley del Suelo [VERIFY number, publication date and what it amends].
- Regional decrees, likely BOCM-only (§3.4): the Reglamento de viviendas con protección pública, the decree on fianzas (rental deposits) with the Comunidad, and the decree on viviendas de uso turístico [VERIFY numbers, current versions and whether any of them is consolidated in the BOE].

Keep the corpus in `config/corpus.yaml` (id, short name, aliases such as "LAU", "ley de alquileres", "ley de vivienda", "ley del suelo de Madrid", "ley de vivienda de Madrid", **level**, source `boe` / `bocm`). The alias table also feeds the agent's law resolver. Watch for ambiguous aliases ("ley del suelo" is both the state RDL 7/2015 and Madrid's Ley 9/2001): the resolver should ask or default by context, and the eval should test it.

### 3.4 BOCM (Boletín Oficial de la Comunidad de Madrid) [VERIFY all of this in week 1]
- Use it for Madrid norms the BOE does **not** consolidate (mostly decrees and orders), and as the official source to link for regional norms.
- At planning time no documented open-data API was found for the BOCM, only per-bulletin and per-disposition PDFs at stable URLs (e.g. `https://www.bocm.es/boletin/CM_Orden_BOCM/2024/01/03/BOCM-20240103-1.PDF`). Look for an HTML/XML version, a search endpoint, or the Comunidad's open-data portal before falling back to PDF parsing. Same etiquette as the BOE: ~1 req/s, backoff, disk cache in `data/raw/bocm/`.
- **No consolidation.** The BOCM publishes each norm and each amendment as it appears; nobody hands us the version history. For BOCM-only norms, v1 loads the **original text as one version per block** and records later amending dispositions as metadata (`Norma` + `RELATES`), with `consolidated=false` on the versions. The agent must say so in its answer ("texto original; puede haber modificaciones posteriores no consolidadas"). Building our own consolidation is a stretch goal, not v1.
- Keep BOCM-only norms few (about 3) so this doesn't eat the schedule.

---

## 4. Architecture

```
            ┌─────────────── ingestion (Container Apps Job, daily cron) ───────────────┐
 BOE API ──►│ fetch (cached, polite) → parse XML/HTML → normalise → validity intervals  │
 BOCM ─────►│ (BOCM-only norms: fetch → parse PDF/HTML → one unconsolidated version)    │
            │ → refs (analisis + regex) → embed changed versions → upsert Neo4j          │
            └───────────────────────────────────────────────────────────────────────────┘
                                                │
                                         Neo4j AuraDB
                              (graph + vector index on chunks)
                                                │
 User ─► UI (Streamlit) ─► FastAPI ─► LangGraph agent ─► tools (Cypher + vector) ─► Azure OpenAI
                                       │
                                  LangSmith traces · structured logs · cost counter
```

**Stack**
- Python 3.12, `uv` for dependency management, `ruff` + `pytest` (+ `mypy` on core modules).
- LangGraph + LangChain (`langchain-openai` with Azure OpenAI, `langchain-neo4j`).
- Neo4j AuraDB Free for the graph and its native vector index (one database, no separate vector store).
- Azure OpenAI through Azure AI Foundry [VERIFY current naming, and which models and regions are available; prefer an EU region such as Sweden Central]:
  - a **small, cheap model** for routing, query parsing and the judge-free checks;
  - a **stronger model** for final answers and for the LLM judge in evals;
  - **embeddings**: text-embedding-3-small to start (multilingual, cheap). Try -large later only if retrieval is the bottleneck.
- FastAPI backend, and Streamlit frontend for speed (it's a separate container, so it can be replaced later).
- Azure Container Apps (scale to zero) for the API and UI, a Container Apps **Job** for the daily sync, Azure Container Registry, and Key Vault or Container Apps secrets.
- IaC: `azd` + Bicep (Azure-native, least friction).
- Observability: LangSmith (free developer tier [VERIFY limits]) for traces and eval runs, plus a structured JSON log with token and cost counters per request.
- CI/CD: GitHub Actions with OIDC federated login to Azure (no long-lived secrets).

---

## 5. Graph data model

### 5.1 Nodes
| Label | Key properties |
|---|---|
| `Norma` | `id` (BOE-A-…, or the BOCM disposition id for BOCM-only norms), `titulo`, `short_name`, `aliases[]`, `rango`, `ambito`, `level` (`estatal` / `autonomica_madrid`), `source` (`boe` / `bocm`), `departamento`, `fecha_disposicion`, `fecha_publicacion`, `estado` (vigente / derogada / parcialmente), `fecha_derogacion`, `in_corpus` (bool: full text loaded?), `url` |
| `Bloque` | `uid` (= `{norma_id}#{id_bloque}`), `id_bloque`, `tipo`, `titulo` (e.g. "Artículo 9. Plazo mínimo"), `article_number` (parsed, normalised: "9", "9 bis", "DA 3ª"), `orden` |
| `Version` | `uid` (= `{bloque_uid}@{fecha_publicacion}#{n}`), `fecha_publicacion`, `fecha_vigencia`, `valid_from`, `valid_to` (null = still in force), `text` (clean plain text), `html`, `text_hash`, `is_current`, `consolidated` (false for BOCM-only texts) |
| `Chunk` | `uid`, `text`, `embedding`, `valid_from`, `valid_to`, `norma_id`, `level`, `article_number` (copied down so the vector search can filter by date without a join) |
| `Materia` | `codigo`, `nombre` |

### 5.2 Relationships
- `(Norma)-[:HAS_BLOCK]->(Bloque)-[:HAS_VERSION]->(Version)-[:HAS_CHUNK]->(Chunk)`
- `(Version)-[:NEXT_VERSION]->(Version)`: chronological chain per block.
- `(Version)-[:INTRODUCED_BY]->(Norma)`: from the version's `id_norma`. Amending norms that aren't in the corpus are created as metadata-only `Norma` nodes (`in_corpus=false`), filled from `/metadatos`.
- `(Norma)-[:RELATES {codigo, relacion, texto}]->(Norma)`: from `analisis.referencias`. Store the direction exactly as the API gives it and document the mapping.
- `(Version)-[:CITES {raw, confidence}]->(Bloque)`: references between articles found by regex ("artículo 10", "apartado 2 del artículo 9", "artículo 4 de la Ley 29/1994"). Unresolved mentions are kept on the version as `unresolved_refs[]` for later.
- `(Norma)-[:HAS_MATERIA]->(Materia)`

### 5.3 Rules
- Every load is **idempotent** (`MERGE` on uids) and keyed by `text_hash`, so the daily sync only re-embeds versions that changed.
- Constraints: unique `uid` on Bloque, Version and Chunk; unique `id` on Norma. Indexes on `Version.valid_from` / `valid_to` and `Bloque.article_number`.
- Chunking: most articles fit in one chunk. Split long ones by apartado or paragraph (~400–600 tokens, small overlap) and prefix every chunk with `"{short_name} · {titulo del bloque} · vigente {valid_from}–{valid_to}"` so it carries its context.

### 5.4 Size check [VERIFY]
AuraDB Free has node and relationship caps (historically about 200k nodes / 400k relationships) and pauses when idle. After phase 1, count blocks × versions × chunks for the corpus. Without the labour laws (LGSS was the big one) it should fit comfortably; the largest items are now the Ley Hipotecaria and Madrid's Ley del Suelo. If it's tight, drop the Ley Hipotecaria, or move to self-hosted Neo4j on a small VM (still within the €20–60/month budget). Record the result in decisions.md.

---

## 6. The agent (LangGraph)

### 6.1 State
```python
class AgentState(TypedDict):
    question: str
    lang: Literal["es", "en"]
    as_of: date | None            # parsed target date; None = today
    as_of_source: str | None      # "explicit" | "relative" ("antes de la reforma de 2021") | "default"
    laws: list[str]               # resolved norm ids (BOE or BOCM)
    level: Literal["estatal", "autonomica_madrid", "both"] | None   # level the question is about, if stated
    articles: list[str]           # normalised article refs
    intent: Literal["point_in_time", "history", "semantic", "cross_ref", "out_of_scope"]
    evidence: Annotated[list[Evidence], add]   # each item: version uid, text, valid_from/to, url
    draft: str | None
    citations: list[Citation]
    verification: VerificationResult | None
    attempts: int
```

### 6.2 Graph
```
parse_question ─► resolve_entities ─► route
   route ─► point_in_time  ─┐
   route ─► history        ─┤
   route ─► semantic       ─┼─► synthesize ─► verify ─► (ok) ─► END
   route ─► cross_ref      ─┘                    └─(fail, attempts<2)─► targeted_retry ─► synthesize
   route ─► out_of_scope ─► abstain ─► END
```
- **parse_question** (small model, structured output): language, date expressions turned into `as_of` (including relative ones: "antes de la ley de vivienda de 2023" or "antes de la ley madrileña de 2026" is resolved through the graph to the day before that norm's `fecha_vigencia`), law mentions, article mentions, level (state / Madrid), intent.
- **resolve_entities**: deterministic first (alias table plus a fuzzy match on titles), LLM fallback only if needed. Ambiguous aliases such as "ley del suelo" are resolved by the stated level or by context; otherwise retrieve both levels and say so.
- Questions that don't name a law ("¿cuánto puede durar un contrato de alquiler en Madrid?") search **both levels**, and the answer says which level each rule comes from. Rental-contract rules are mostly state law (LAU) even in Madrid; the agent should say that rather than invent a Madrid rule.
- Branch nodes call **tools** (§6.3). Keep them deterministic Cypher where possible. Semantic search is the only branch where the LLM chooses tools, with a step limit (ReAct, max 4 steps).
- **synthesize** (strong model): answer only from the evidence. Every claim carries a citation in the form `[LAU art. 9, versión vigente 06/03/2019–…, introducida por RDL 7/2019]` or `[Ley 2/2026 CM art. 3, versión vigente 16/06/2026–…]` and links to boe.es or bocm.es. Citations to unconsolidated BOCM texts carry the "texto original" warning.
- **verify** (deterministic plus a small model):
  1. every cited version uid exists in the evidence;
  2. each cited version was **in force at `as_of`** (or the question was about history);
  3. quoted passages appear verbatim in the version text;
  4. a small-model check that the claims are supported by the cited text.
  On failure: one targeted retry, then answer with an explicit uncertainty note.
- **abstain**: out of corpus, no evidence above a threshold, or a request for legal advice. Abstaining is scored in the eval, so it isn't a fallback hack.

### 6.3 Tools (plain Python functions, unit-tested, then wrapped as LangChain tools)
| Tool | Purpose |
|---|---|
| `resolve_law(name)` | alias → BOE id |
| `get_article_at(norma_id, article, as_of)` | the version in force on that date |
| `get_article_history(norma_id, article)` | all versions with intervals and the amending norm |
| `diff_versions(version_uid_a, version_uid_b)` | word-level diff (difflib) for "qué cambió" |
| `changes_by_norm(amending_norma_id)` | every version an amending norm introduced ("¿qué cambió el RDL 7/2019 en la LAU?", "¿qué cambió la Ley 2/2026 de Madrid?") |
| `semantic_search(query, as_of, laws?, level?, k)` | vector search on chunks filtered by `valid_from <= as_of < valid_to` and optionally by level |
| `expand_citations(version_uid, depth=1)` | follow `CITES` edges, at the same `as_of` |
| `norm_status(norma_id, as_of)` | in force / repealed at that date |

---

## 7. Evaluation (build it in week 3, **before** the agent)

### 7.1 Golden set (~100 questions, stored in `eval/golden.jsonl`)
| Category | n | How it's made |
|---|---|---|
| Point-in-time | 30 | **Auto-generated** from blocks with ≥2 versions: pick a date inside a non-current version's interval and template a question. The ground truth (version uid) is exact. Include some from Madrid laws. |
| History / diff | 20 | Auto-candidates from version chains and `changes_by_norm`, reviewed by Anton |
| Semantic (open) | 25 | Written by Anton (e.g. "¿Puede el arrendador subir la renta durante el contrato?", "¿Se puede convertir un local u oficina en vivienda en Madrid?"), with the expected articles annotated |
| Level (state vs. Madrid) | 10 | Written by Anton: questions whose answer depends on knowing which level regulates the matter, or that need both (e.g. zonas tensionadas under Ley 12/2023 and their application in Madrid). Scored on whether the cited norms have the right level. |
| Cross-reference | 5 | From `CITES` edges, reviewed |
| Abstain | 10 | Out of corpus (other communities' law, municipal ordinances, case law, labour law), future dates, legal-advice requests |

Every item has: `question`, `as_of`, `expected_version_uids` (or `expected_articles`), `reference_answer` (short), `should_abstain`.
Anton reviews **every** item. This human check is what makes the eval credible. Budget about 3 h for it.

### 7.2 Systems compared
- **B0 – naive RAG:** vector search over *current* text only, plus the strong model. This is what most demos do.
- **B1 – version-blind RAG:** vector search over *all* versions, no date filter.
- **B2 – version-aware RAG:** vector search with the date filter, no graph tools, no verifier.
- **Vigencia – full agent.**
- Ablation: full agent **without verify**.

### 7.3 Metrics
- **Correct-version accuracy:** the cited version uid matches the expected one (exact, cheap, the headline metric).
- **Citation precision / recall** against the expected articles.
- **Level accuracy** on the level set: the answer cites norms of the expected level(s).
- **Answer correctness:** LLM judge (strong model, written rubric, scored 0/1/2). Calibrate it by having Anton hand-score 25 answers and report the agreement.
- **Faithfulness:** every claim is supported by the cited text (judge).
- **Abstention accuracy** on the abstain set, plus the rate of wrong abstentions on answerable questions.
- **p50/p95 latency and € per query.**

### 7.4 Mechanics
- `make eval` runs the full set locally and writes `eval/results/{date}_{git_sha}.json` plus a markdown table. LangSmith dataset and experiments are optional extras.
- CI runs a **smoke eval** of 15 fixed questions on merges to main, and fails if correct-version accuracy drops below a threshold. The full eval is a manual `workflow_dispatch` to control cost.

---

## 8. Repository layout
```
vigencia/
  PLAN.md  CLAUDE.md  README.md  Makefile  pyproject.toml  azure.yaml
  config/corpus.yaml
  docs/decisions.md  docs/architecture.md  docs/limitations.md
  src/vigencia/
    boe/        client.py (cache, backoff), parse.py (XML→models), models.py (pydantic)
    bocm/       client.py (cache, backoff), parse.py (PDF/HTML→the same models, consolidated=false)
    graph/      schema.cypher, load.py, queries.py, validity.py, refs.py
    embed/      chunk.py, embed.py
    agent/      state.py, nodes.py, tools.py, graph.py, prompts/
    baselines/  b0.py, b1.py, b2.py
    api/        main.py (FastAPI: /ask, /article/{id}/history, /health), ratelimit.py, cost.py
    sync/       daily.py
  ui/           app.py (Streamlit)
  eval/         golden.jsonl, generate.py, run.py, judge.py, report.py, results/
  tests/        unit/, integration/ (Neo4j via testcontainers), fixtures/ (saved BOE XML and BOCM documents)
  infra/        main.bicep, modules/
  .github/workflows/ ci.yml, deploy.yml, eval-full.yml
  data/raw/     (gitignored BOE and BOCM cache)
```

---

## 9. Phased plan (6 weeks × ~9 h)

Each phase ends with a **demoable checkpoint**. Don't start the next phase until it works.

### Week 1: Foundations and ingestion (~9 h)
- [ ] Repo scaffold: uv, ruff, pytest, Makefile, pre-commit, `.env.example`, CLAUDE.md, decisions.md.
- [ ] `boe/client.py`: list + `/metadatos` + `/analisis` + `/texto/indice` + `/texto/bloque`, disk cache, ~1 req/s, retries.
- [ ] Resolve the corpus IDs (§3.3) through the API and fill `config/corpus.yaml`. For each Madrid norm, record whether the BOE consolidates it; that decides `source: boe` or `bocm`.
- [ ] `boe/parse.py`: Norma, Bloque, Version and relation models. HTML → clean text (keep tables as markdown; drop base64 images but keep a placeholder).
- [ ] BOCM spike (timeboxed to ~1.5 h): find the best machine-readable format (§3.4), then `bocm/client.py` + `bocm/parse.py` for the BOCM-only decrees. If it doesn't fit the box, defer BOCM-only norms to week 2 and continue with BOE-consolidated Madrid laws only.
- [ ] Save 3–4 real XML responses as test fixtures (one law with many versions, one with deferred `fecha_vigencia`, one repealed, one Madrid law), plus one BOCM document.
- **Checkpoint:** `make ingest` downloads the corpus to the cache and prints stats per level (norms, blocks, versions, versions per block).

### Week 2: Graph, validity and embeddings (~9 h)
- [ ] Local Neo4j in Docker. `schema.cypher` with constraints and indexes.
- [ ] `graph/validity.py`: compute `valid_from` / `valid_to` (decision D4) with thorough unit tests. This is the core correctness logic.
- [ ] `graph/load.py`: idempotent MERGE of every node and edge, including amending norms as metadata-only nodes.
- [ ] `graph/refs.py`: regex for references between articles within the same law. Measure precision on 30 samples by hand.
- [ ] Chunking + Azure OpenAI embeddings + Neo4j vector index. Embed only versions whose hash changed.
- [ ] `graph/queries.py`: the tool functions from §6.3 as plain Python + Cypher, unit-tested.
- [ ] Size check against AuraDB Free (§5.4).
- **Checkpoint:** `get_article_at("LAU", "9", 2019-03-01)`, `get_article_history(...)` and one Madrid-law lookup return correct results, checked by hand against boe.es / bocm.es.

### Week 3: Baselines and eval set (~9 h)
- [ ] Baselines B0, B1, B2 behind one interface: `answer(question) -> Answer(text, citations, cost, latency)`.
- [ ] `eval/generate.py`: auto-generate the point-in-time and history candidates.
- [ ] Anton writes the semantic, level and abstain questions, then reviews the whole set (~3 h of his time).
- [ ] `eval/run.py` + `judge.py` + `report.py`. First baseline results table.
- **Checkpoint:** a results table with B0–B2 that *already shows the version problem* (B0 and B1 should score badly on point-in-time questions). That's the story working.

### Week 4: The LangGraph agent (~10 h)
- [ ] State, nodes and graph (§6). Start with point_in_time + history + abstain, then add semantic and cross_ref.
- [ ] Verifier and retry loop.
- [ ] LangSmith tracing.
- [ ] Run the eval, read failures by category, iterate on prompts and tools (keep a short changelog of what moved which metric).
- **Checkpoint:** the full agent beats B2 on correct-version accuracy and abstention. Runs locally end to end through a CLI.

### Week 5: API, UI and the full eval (~9 h)
- [ ] FastAPI: `/ask` (question, optional `as_of`), `/article/{norma}/{art}/history`, `/health`. Rate limit by IP, a daily € cap (refuse requests beyond it), response cache.
- [ ] Streamlit UI: question box, optional date picker, answer with citation chips linking to boe.es, an "evidence" panel, and the article version timeline (stretch: a diff view).
- [ ] Final eval run including the no-verify ablation. Hand-score 25 answers to calibrate the judge.
- **Checkpoint:** a local demo that someone else can use without explanation.

### Week 6: Azure, CI/CD, sync and the write-up (~9 h)
- [ ] `azd` + Bicep: ACR, Container Apps environment, API and UI apps (scale to zero), Container Apps Job (daily cron) for `sync/daily.py`, secrets. AuraDB Free as an external service.
- [ ] GitHub Actions: `ci.yml` (ruff, pytest with Neo4j testcontainers, smoke eval on main), `deploy.yml` (OIDC → build → push → deploy on tag), `eval-full.yml` (manual).
- [ ] Daily sync: `from=last_sync_date`, re-ingest changed norms, re-embed changed versions, and check the day's BOCM for dispositions that amend corpus norms (record them as metadata and flag the affected unconsolidated texts). Log a summary. Alert on failure (email from GitHub, or an Azure Monitor alert).
- [ ] README: pitch, GIF of the demo, architecture diagram, **results table**, "what didn't work", limitations, cost per query, how to run it.
- [ ] Write-up for LinkedIn/Substack, in Spanish and/or English (Anton's call).
- **Checkpoint:** public URL, green CI, the sync job has run successfully on at least 3 consecutive days.

**If behind schedule**, cut in this order: diff UI → BOCM-only norms (keep BOE-consolidated Madrid laws) → cross_ref intent → LangSmith datasets (keep local eval) → IaC (deploy by CLI and script it later). **Never cut:** the eval table, the verifier, the README.

---

## 10. Non-functional requirements
- **Disclaimer** in the UI and README: not legal advice. Consolidated texts are informative only and record only express amendments; the official publication is authoritative. Attribute the BOE and the BOCM as sources and follow their reuse conditions [VERIFY the exact attribution wording on boe.es and bocm.es]. Texts loaded from the BOCM are original texts, not consolidated ones, and the UI says so.
- **Cost:** target under €0.02 per demo query, and €20–60/month in total. Log tokens and € per request. Hard daily cap in the API.
- **Security:** no secrets in the repo; OIDC for CI; Key Vault or secrets for runtime; sanitise user input before it goes into anything that builds Cypher (tools take typed parameters, and the LLM never writes raw Cypher in v1).
- **Reproducibility:** pinned dependencies, a cached BOE snapshot date recorded in eval results, and the eval tagged with its git sha.

---

## 11. Decisions already taken (seed `docs/decisions.md` with these)
- **D1 – Corpus (revised 2026-12-21):** housing & rental law that applies in the Comunidad de Madrid, state and regional levels. Labour/Social Security dropped for now. Why: Anton's current priority is the Madrid housing market and its regulation; the area is heavily amended at both levels (lots of temporal questions), and the state/regional layering is a second thing naive RAG gets wrong. Previous version: state-level housing + labour, regional law out of scope. Labour can return as a later phase with no design change.
- **D2 – A purpose-built temporal model rather than Graphiti as the core.** The BOE already provides authoritative, structured version history. Extracting temporal facts with an LLM (Graphiti's approach) would add errors to data that's already exact. Graphiti is a possible eval comparison (stretch).
- **D3 – Neo4j for both graph and vectors.** One store, and date filters live next to the vectors. Trade-off: weaker vector features than dedicated stores, which is fine at this scale.
- **D4 – Validity rule:** `valid_from = fecha_vigencia if present else fecha_publicacion`; `valid_to = next version's valid_from` (exclusive), or null if current; if the norm is repealed, close the interval at the repeal date. Edge cases (same-day versions, deferred entry into force, corrections) are handled in `validity.py` with tests. [VERIFY against real fixtures in week 1]
- **D5 – A deterministic graph over a free-roaming agent.** Routing and tools are mostly deterministic, and the LLM's freedom is limited to the semantic branch. Why: verifiability, cost and debuggability.
- **D6 – Azure OpenAI + Azure Container Apps.**
- **D7 – Build the eval before the agent.** It keeps the work honest and gives the project its headline result.
- **D8 – Sources for Madrid law (2026-12-21):** BOE consolidated legislation first, for every Madrid law the BOE consolidates (same API, same parser, real version history). The BOCM only for norms the BOE doesn't consolidate, loaded as unconsolidated original texts with amendments as metadata. Why: reusing one well-structured source keeps the schedule, and pretending to have a version history we don't have would break the project's core promise. Alternative considered: building our own consolidation from BOCM amendments (accurate history, but weeks of work and error-prone; stretch only).

## 12. Open questions for Anton (answer as they come up)
- Write-up language: Spanish, English, or both?
- Public repo from day 1, or private until week 6? (Recommendation: public from day 1. Commit history is part of the signal.)
- Custom domain for the demo, or the default `*.azurecontainerapps.io`?
- The project's name ("Vigencia" is a placeholder).
- Should the v1 corpus include rental aid (Plan Estatal de Vivienda, Madrid's rental-aid programmes) or stay with the laws that regulate contracts, protected housing and planning?
- Any Ayuntamiento de Madrid ordinance worth adding as a stretch (e.g. tourist flats)?