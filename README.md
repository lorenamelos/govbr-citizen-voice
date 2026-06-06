# govbr-citizen-voice

> Multi-source sentiment and friction analysis of Brazil's digital government gateway.

The Brazilian gov.br app is the unified authenticator for every federal digital service — Meu INSS, CNH Digital, Carteira de Trabalho Digital, Receita Federal, ConectaSUS, and dozens more. When the authenticator fails, the citizen does not lose one app. They lose access to the State.

This project triangulates citizen feedback about that authenticator across three linguistic registers:

- **App store reviews** — formal complaints with technical code-switching (~8k texts)
- **Reclame Aqui** — structured grievances with rich service-level detail (~5k texts)
- **Twitter / X** — sarcastic, politicized public discourse (~7k texts)

The goal is to surface a taxonomy of friction points (authentication paradoxes, biometric exclusion, onboarding friction, account recovery failures) and to compare how the same underlying frustrations manifest in different registers — a question relevant to both NLP research and public-service design.

## Status

Early stage. Currently defining business rules and canonical schema. Code begins after `docs/business-rules.md` and `docs/canonical-schema.md` are stable.

## Stack

Python 3.11+, pandas, Hugging Face transformers, Plotly, DuckDB, Parquet.

## Structure

```
src/
├── ingestion/        # One package per source, all writing to a unified schema
├── canonical/        # Schema and boundary validation
├── enrichment/       # Sentiment, friction taxonomy, NER
└── analysis/         # Notebooks and figure generation
```

See `CLAUDE.md` for engineering conventions and `docs/business-rules.md` for the full scope definition.

## Authors

Built by [Lorena Melo](https://lorenamelos.github.io) at [AIRA Labs](https://aira-labs.com). Methodological lineage from the previous `Meu SUS Digital` sentiment study (UnB + Ministry of Health, 8,000+ reviews).

## License

To be defined.
