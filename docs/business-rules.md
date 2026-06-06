# Regras de Negócio — govbr-citizen-voice

> Documento vivo. Atualizar sempre que uma decisão de escopo, critério ou política mudar.
> Decisões arquiteturais (como armazenar, como modelar) vão para `docs/decisions/`.
> Este documento responde *o que* e *por que*. Não responde *como*.

**Última revisão:** 06/06/2026
**Estado:** rascunho inicial — revisar com Lorena antes da primeira coleta

---

## 1. Objeto de estudo

O escopo deste projeto é deliberadamente estreito: **apenas o aplicativo gov.br**, o autenticador federal unificado. Não inclui Meu INSS, CNH Digital, Carteira de Trabalho Digital, Receita Federal, ConectaSUS, ou qualquer outro serviço *downstream*.

### Justificativa do escopo estreito

O gov.br não é mais um app entre muitos. É o *gateway*: todo serviço federal digital exige autenticação por meio dele. Quando o gov.br falha no login, o cidadão perde acesso ao Estado digital inteiro. Estudar o gateway é estudar o ponto único de falha sistêmico do governo digital brasileiro — o que torna o foco mais defensável academicamente do que uma varredura superficial de múltiplos apps.

Profundidade analítica virá das camadas de análise (taxonomia de friction points, análise temporal, triangulação de registros linguísticos), não da quantidade de apps.

### Identificadores por plataforma

| Plataforma | Identificador | Validação |
|---|---|---|
| Google Play | `br.gov.meugovbr` | A confirmar antes da primeira coleta |
| App Store | A confirmar | Buscar "gov.br" e validar bundle ID |
| Reclame Aqui | Página oficial "Gov.br" / categoria correlata | URL exata a confirmar |
| Twitter / X | Hashtags `#govbr`, `#appgovbr`, `#meugovbr` + buscas livres por "gov.br" + menções a `@govbr` | — |

---

## 2. Janela temporal

**Recorte de análise:** 24 meses retroativos a partir de junho/2026 (julho/2024 a junho/2026).

### Justificativa

- Cobre dois ciclos completos de declaração do Imposto de Renda — período de pico documentado de uso do gov.br
- Inclui múltiplos *releases* de versão do app, permitindo análise temporal de impacto
- Volume suficiente sem incluir discussões já cristalizadas em iterações anteriores do app
- Período recente o bastante para que o vocabulário sarcástico do Twitter ainda seja contemporâneo (memes envelhecem rápido)

### Especificidades por fonte

- **App stores:** coleta histórica completa dentro da janela. Reviews antigas permanecem acessíveis indefinidamente.
- **Reclame Aqui:** coleta histórica completa dentro da janela, na ordem do mais recente para o mais antigo.
- **Twitter/X:** após mudanças na API pós-2023, o acesso histórico via API oficial é caro e limitado. Estratégia híbrida — captura em tempo real a partir do início da implementação (extrapola a janela retrospectiva) + tentativa via `snscrape` para período retrospectivo (*best-effort*, sem garantia de cobertura completa).

---

## 3. Critérios de inclusão e exclusão por fonte

### 3.1 App stores (Google Play + App Store)

**Inclusão:**
- Todas as reviews do app gov.br publicadas dentro da janela temporal
- Reviews com avaliação por estrelas e/ou texto
- Idioma: português brasileiro como primário; *code-switching* PT/EN mantido (é uma característica linguística relevante do registro técnico de usuários)

**Exclusão:**
- Reviews em línguas estrangeiras puras (inglês, espanhol etc.)
- Reviews idênticas vinculadas a múltiplas contas em curto intervalo (potencial *review farming*)
- Reviews compostas apenas por emojis ou pontuação

### 3.2 Reclame Aqui

**Inclusão:**
- Queixas na página oficial Gov.br / Governo Federal dentro da janela
- Queixas que mencionam o app gov.br especificamente, mesmo se postadas em página de outro serviço

**Exclusão:**
- Queixas sobre serviços *downstream* (Meu INSS, CNH, etc.) que **não** mencionam falha de autenticação, login, ou o app gov.br
- Queixas marcadas pela plataforma como spam ou duplicadas

**Filtro temático obrigatório:** retenção apenas quando o texto contém pelo menos um termo do seguinte conjunto (lista a refinar):

```
autentic*, login, entrar, acessar, código, verificação, biometria,
reconhecimento facial, selfie, app gov.br, aplicativo gov.br,
cadastro, senha, conta gov.br
```

### 3.3 Twitter / X

**Inclusão:**
- Posts originais com hashtags `#govbr`, `#appgovbr`, `#meugovbr`
- Posts com menção a `@govbr`
- Posts encontrados em busca livre por "gov.br" combinada com termos de falha (lista igual à do Reclame Aqui)

**Exclusão:**
- Retweets puros (sem comentário adicional)
- Posts da conta oficial `@govbr` ou de órgãos federais
- Posts identificados como originados por contas-bot (heurística: alta frequência, conteúdo repetitivo, conta recente sem foto)
- Posts em outras línguas

**Filtro temático obrigatório:** mesmo conjunto de termos do Reclame Aqui.

---

## 4. Política de anonimização e LGPD

A combinação de uso acadêmico, portfólio público e potencial uso comercial pela AIRA Labs exige tratamento conservador de dados pessoais.

### 4.1 Princípios

- **Identificadores diretos nunca atravessam a camada canônica.** Nomes, *handles* de Twitter, nomes de usuário do Reclame Aqui ficam na camada de captura (`data/raw/`) e são substituídos por *hash* determinístico (SHA-256 com *salt* do projeto) ao entrar no canônico.
- **Texto é preservado integralmente.** Não censurar, não mascarar. O conteúdo linguístico é o objeto de estudo.
- **Metadados sensíveis são abandonados.** Foto de perfil, biografia, geolocalização granular, lista de seguidores — nada disso é coletado.

### 4.2 Base legal (LGPD)

- Para o paper acadêmico: art. 7º, IV (estudos por órgão de pesquisa, com pseudonimização) e art. 11, II, "c" (pesquisa, hipóteses de tratamento de dados sensíveis).
- Para o portfólio: dados agregados e amostras anônimas. Nenhum texto reproduzido contém identificador.
- Para uso comercial AIRA Labs: pipeline reutilizável é o produto; dados específicos do gov.br não são revendidos. Cliente que contratasse análise similar traria os próprios dados.

### 4.3 Retenção

- `data/raw/` (com identificadores): retenção máxima de 12 meses após conclusão do paper. Depois, descarte permanente.
- `data/canonical/` (pseudonimizado): retenção indefinida, com revisão anual.

---

## 5. Taxonomia preliminar de friction points

Lista *a priori*, construída a partir de observação informal e literatura de *e-government*. Será refinada por *clustering* não-supervisionado durante a análise; o resultado final pode adicionar, fundir ou eliminar categorias.

| Código | Categoria | Descrição | Exemplo concreto |
|---|---|---|---|
| `AUTH_PARADOX` | Paradoxo de autenticação | App exige código de verificação acessível apenas pelo próprio app | "Pra entrar tem que entrar primeiro" |
| `BIOMETRIC_FAIL` | Falha biométrica | Reconhecimento facial não funciona | "Já tentei 20 vezes, nunca reconhece" |
| `CONNECTIVITY` | Falhas de conexão / servidor | Erros genéricos, *timeouts*, "tente novamente" | "Erro 500", "fora do ar" |
| `ONBOARDING` | Friccão de cadastro inicial | Primeiro acesso, validação de documentos | "Não consegui nem criar conta" |
| `RECOVERY` | Recuperação de conta | Esqueci senha, conta bloqueada | "Perdi acesso e não consigo recuperar" |
| `PERFORMANCE` | Lentidão / travamento | App lento, trava, consome bateria | "Demora uma eternidade para abrir" |
| `UPDATE_FRICTION` | Atualização forçada | Versão antiga, exigência de atualizar | "Só funciona se atualizar" |
| `UX_CONFUSION` | Confusão de interface | Fluxo confuso, linguagem técnica, botões escondidos | "Não acho onde clica" |
| `OTHER` | Outros / não categorizado | Reservada para análise posterior | — |

### Notas sobre `AUTH_PARADOX`

Esta categoria merece atenção especial. É um *anti-pattern* de UX concreto, recorrente nas observações iniciais, e provavelmente vai compor uma figura central do paper. Quantificar a proporção de textos negativos que se referem especificamente a ele é uma das prioridades analíticas.

### Notas sobre `BIOMETRIC_FAIL`

Esta categoria conecta o estudo com a literatura internacional de *algorithmic fairness* em serviços públicos (*biometric exclusion*). Se houver sinal demográfico indireto na linguagem dos relatos (gíria regional, referências de idade), vale análise estratificada.

---

## 6. Métricas de sucesso por destino

Os três destinos do projeto pedem métricas levemente diferentes. Aqui ficam explicitadas para evitar desalinhamento durante a execução.

### 6.1 Paper acadêmico

- Reprodutibilidade total: código público, dados pseudonimizados disponíveis sob solicitação, *seeds* fixados
- Comparação metodológica com a literatura: pelo menos uma métrica padrão (F1 macro de classificação de sentimento) reportada
- Validação humana: amostra de N=500 textos rotulada manualmente para validar a classificação automática
- *Inter-source agreement*: medida de concordância de sentimento entre as três fontes para o mesmo período/tópico

### 6.2 Portfólio (Medium + dashboard)

- Pelo menos 3 figuras Plotly publicáveis (não apenas geradas) — qualidade editorial
- Narrativa escrita em inglês para audiência internacional
- Dashboard interativo público com filtros por fonte, período e categoria
- Repositório limpo, com README claro e instruções de reprodução

### 6.3 AIRA Labs

- Pipeline parametrizável: trocar `gov.br` por outro objeto de estudo exige editar apenas configuração, não código
- *Schema* canônico documentado e versionado (`docs/canonical-schema.md`)
- Casos de teste cobrindo os três tipos de fonte
- Estimativa de custo por execução completa

---

## 7. Decisões em aberto

Itens que ainda exigem decisão antes de avançar. Vão para `docs/decisions/` quando resolvidos.

- [ ] Confirmar bundle ID exato do gov.br no Google Play e App Store
- [ ] Definir URL canônica da página do gov.br no Reclame Aqui
- [ ] Refinar lista de termos do filtro temático após coleta exploratória (~500 textos)
- [ ] Decidir entre `snscrape` *vs.* API Basic do Twitter/X (custo *vs.* cobertura)
- [ ] Definir modelo de *sentiment classification* base (candidatos: `neuralmind/bert-base-portuguese-cased`, modelos finetuned em reviews PT-BR)
- [ ] Decidir formato do dashboard final (Streamlit, Plotly Dash, ou estático em HTML)
- [ ] Definir licença do código (sugerido: MIT)

---

## 8. Glossário

| Termo | Definição |
|---|---|
| *Friction point* | Ponto específico de fricção entre o usuário e o sistema, capaz de gerar abandono ou frustração mensurável |
| *Register* (registro linguístico) | Variedade de linguagem associada a um contexto social específico. Aqui: formal-reclamatório, estruturado-catártico, sarcástico-político |
| *Canonical layer* | Camada intermediária do pipeline onde dados de fontes heterogêneas são representados num *schema* unificado |
| *AUTH_PARADOX* | *Anti-pattern* de autenticação no qual o sistema exige autenticação prévia para receber o material necessário à própria autenticação |
| *Biometric exclusion* | Exclusão sistemática de usuários por falha de reconhecimento biométrico, frequentemente correlacionada com cor de pele, idade ou condições ambientais |
