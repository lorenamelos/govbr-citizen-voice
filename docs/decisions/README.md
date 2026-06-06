# Architecture Decision Records (ADRs)

Esta pasta guarda registros curtos de decisões arquiteturais e estratégicas tomadas durante o projeto. Cada ADR responde a uma pergunta de design ou escopo e fica imutável após aceito (mudanças geram um novo ADR que supersedes o anterior, nunca edição retroativa).

## Padrão de arquivo

```
NNN-kebab-case-do-titulo.md
```

Onde `NNN` é número sequencial de 3 dígitos (`001`, `002`, ...). Ordem cronológica, não hierárquica.

## Estrutura de cada ADR

- **Contexto** — qual o problema ou trade-off
- **Decisão** — o que foi decidido
- **Razões** — por que essa decisão e não outras
- **Consequências** — o que essa decisão implica daqui pra frente

## Quando criar um ADR

- Escolha entre tecnologias ou abordagens com trade-off real
- Decisão de escopo (inclusão ou exclusão)
- Política do projeto (segurança, anonimização, licença)
- Mudança em decisão prévia (criar novo ADR referenciando o anterior)

## ADRs existentes

- [001 — Exclusão de Instagram e TikTok do escopo](./001-exclude-instagram-tiktok.md)
