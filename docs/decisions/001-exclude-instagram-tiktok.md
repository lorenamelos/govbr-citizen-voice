# ADR 001 — Exclusão de Instagram e TikTok do escopo de coleta

**Data:** 06/06/2026
**Status:** Aceito
**Decisor:** Lorena Melo

## Contexto

A proposta inicial do projeto considerava incluir Instagram e TikTok como fontes para capturar o registro linguístico mais sarcástico e político associado a redes sociais de imagem e vídeo curto.

## Decisão

Excluir Instagram e TikTok do escopo. Substituí-los por Twitter/X como fonte de registro linguístico sarcástico/político.

## Razões

1. **Inviabilidade técnica defensiva.** As medidas anti-*scraping* da Meta tornam qualquer coletor próprio frágil por construção: contas são banidas, IPs entram em *blacklist*, seletores DOM mudam sem aviso. Construir sobre essa base contraria os princípios de arquitetura defensiva do projeto.

2. **Restrições de API oficial.** A Graph API do Instagram apenas concede acesso a contas *business* sob controle do desenvolvedor, inviável para análise de discurso público de terceiros. A *Research API* do TikTok exige afiliação acadêmica formal específica e tem fila de aprovação.

3. **Custo de alternativa paga.** A única forma sustentável seria contratar serviço externo de *scraping* (Apify, Bright Data), o que adiciona custo recorrente e dependência externa sem ganho proporcional de valor analítico.

4. **Risco LGPD elevado.** Para uso comercial via AIRA Labs, o tratamento de dados pessoais de Instagram/TikTok carrega risco superior ao tratamento de plataformas com termo de uso público mais favorável a pesquisa.

5. **Twitter/X cobre o registro desejado.** No contexto brasileiro, o discurso político sarcástico sobre serviços públicos circula intensamente no Twitter/X. A perda analítica é menor do que o ganho de viabilidade.

## Consequências

- Pipeline mais simples e sustentável.
- Diversidade de registros mantida (três fontes, três registros distintos).
- Possível ponto cego: discurso visual (memes em formato de imagem) não é capturado. Aceito como limitação documentada no paper.

## Decisão para reconsideração

Caso seja necessário cobrir explicitamente discurso visual em uma iteração futura, considerar contratação de Apify para coleta delimitada e custosa de Instagram, com escopo justificado.
