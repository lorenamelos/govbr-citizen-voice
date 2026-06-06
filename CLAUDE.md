# CLAUDE.md — Project Context for Claude Code

> This file is automatically loaded by Claude Code at the start of every session.
> Keep it concise and operational. Strategic narrative belongs in `README.md`.
> Detailed business logic belongs in `docs/business-rules.md`.

---

## 1. Project identity

**Name:** `govbr-citizen-voice`

**One-liner:** Multi-source sentiment and friction analysis of Brazil's gov.br app — the unified federal authenticator that gates access to every digital public service.

**Why this project exists.** The gov.br app is the single point of failure for Brazilian digital government. When it fails, the citizen does not lose one app; they lose access to the State. This project quantifies how that failure is experienced and articulated by citizens across three distinct linguistic registers: formal app store reviews, structured Reclame Aqui complaints, and sarcastic public discourse on Twitter/X.

**Three downstream deliverables drive design decisions:**

1. **Academic paper** — continuation of the University of Brasília + Ministry of Health collaboration on the previous `Meu SUS Digital` work. Requires reproducibility, ethics statement, and defensible anonymization.
2. **Portfolio piece** — public Medium write-up and dashboard targeting international AI-engineering recruiters. Requires polished figures and a clear narrative.
3. **AIRA Labs case study** — reusable pipeline asset demonstrating a productionizable NLP system. Requires versioned schema, idempotent ingestion, and clean separation of public vs. derived data.

---

## 2. Architecture philosophy: defensive by default

Every module written in this repo follows these principles. Treat them as hard constraints, not aspirations.

- **Single responsibility.** One module, one job. Ingestion modules do not enrich. Enrichment modules do not visualize.
- **Validate at boundaries.** Raw external data is validated against a Pydantic schema before entering the canonical layer. No exceptions.
- **Fail gracefully.** A failure in one ingestion source must not break the pipeline for the others. Each source runs independently and writes structured failure logs.
- **Idempotent by default.** Re-running any ingestion or transformation step is safe. Use deterministic IDs (content hash + source) for deduplication.
- **Instrument everything.** Every pipeline step emits counters (records in, records out, records dropped with reason). Logs are structured (JSON), not free-text.

If you find yourself writing code that violates one of these, stop and document the trade-off as an ADR under `docs/decisions/`.

---

## 3. Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.11+ | Type hints required on all signatures |
| DataFrames | pandas (default), polars (when scale demands) | |
| Validation | Pydantic v2 | At every boundary |
| NLP | Hugging Face transformers, sentence-transformers, scikit-learn | |
| Storage (canonical) | Parquet, partitioned by `source` and `collected_at_month` | |
| Storage (analytics) | DuckDB on top of Parquet | |
| Visualization | Plotly | Mandatory for all charts |
| Testing | pytest | Coverage target: 80%+ on `src/canonical/` and `src/ingestion/` |
| Orchestration | Plain Python scripts initially; Prefect if complexity demands | |

---

## 4. Repository structure

```
src/
├── ingestion/        # One subpackage per source, all writing to the canonical schema
│   ├── app_stores/
│   ├── reclame_aqui/
│   └── twitter/
├── canonical/        # Unified schema definition, validation, deduplication
├── enrichment/       # Sentiment, friction taxonomy classification, NER
└── analysis/         # Finalized notebooks, figure-generation scripts
```

Each `ingestion/<source>/` package exposes the same interface: a `collect()` function returning records that conform to `canonical.schema.CitizenFeedback`. This uniformity is what makes the pipeline defensive — a new source can be added without touching downstream code.

---

## 5. Conventions

- **Comments and docstrings: English.** All of them.
- **Documentation that describes business rules or domain logic: Portuguese.** This is a Brazilian-domain project; forcing English on domain vocabulary loses nuance.
- **Variable and function names: English, snake_case.**
- **Pydantic models for any data crossing a module boundary.** No dictionaries flying around.
- **Logs: structured JSON via `structlog`.** No `print()` outside notebooks.
- **Secrets: `.env`, never committed.** Twitter API tokens, Reclame Aqui session cookies, etc.

---

## 6. Common commands

```bash
# Setup
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

# Run a single ingestion source
python -m src.ingestion.app_stores.run --start 2024-06-01 --end 2026-06-01

# Run full pipeline (ingestion → canonical → enrichment)
python -m src.pipeline.run_all

# Tests
pytest tests/ -v

# Lint and format
ruff check . && ruff format .
```

*(These commands will be filled out as the implementation progresses. Keep this section updated.)*

---

## 7. Where to find what

- **Why we made a decision:** `docs/decisions/`
- **What counts as "in scope":** `docs/business-rules.md`
- **How sources map to the canonical schema:** `docs/canonical-schema.md` (to be created)
- **Reference data and lookup tables:** `data/reference/`

---

## 8. Hard constraints

- **No scraping of Instagram or TikTok.** Out of scope by deliberate decision (see `docs/decisions/`).
- **No storage of raw user identifiers in the canonical layer.** Hash deterministically at the boundary. See anonymization policy in `business-rules.md`.
- **No commit of any file under `data/`.** Always gitignored.
- **No Twitter API key, Reclame Aqui session, or any credential in code.** Always `.env`.
