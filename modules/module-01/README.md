# Módulo 1 — Fundamentos de IA e LLMs

**Duração:** semanas 1–4 · **Carga prevista:** 24 horas  
**Status:** <badge>Concluído — 4/4 semanas</badge>

## Objetivo

Construir uma compreensão operacional de como modelos de linguagem funcionam, quais são seus limites e como avaliar suas respostas. O foco é conectar os fundamentos a decisões de engenharia de software e à construção futura do **AI Operations Assistant**.

## Resultados de aprendizagem

Ao concluir o módulo, a pessoa deverá conseguir:

- Diferenciar IA, aprendizado de máquina, deep learning e LLMs.
- Explicar treinamento, inferência e geração autoregressiva.
- Entender tokens, embeddings, janela de contexto e busca semântica.
- Projetar uma estratégia inicial de chunking e recuperação para RAG.
- Descrever, em nível conceitual, Transformers, self-attention, Q/K/V e multi-head attention.
- Explicar temperature e top-p sem confundi-los com attention ou veracidade.
- Identificar limitações, alucinações e necessidades de avaliação.
- Interpretar Precision, Recall e Groundedness sem confundir fundamentação com verdade factual ou completude.
- Separar análise probabilística por LLM de validações e ações determinísticas em sistemas operacionais.

## Progresso

| Semana | Tema | Status | Evidência |
|---|---|---|---|
| 1 | Fundamentos de IA e LLMs | Concluída | Glossário conceitual, quiz e dois experimentos de análise de incidentes |
| 2 | Tokens, embeddings e contexto | Concluída | Quiz 4/4 e proposta de arquitetura RAG para documentação PHP legada |
| 3 | Transformers, Attention e geração | Concluída | Experimento de geração e avaliação conceitual |
| 4 | Limitações, alucinações e avaliação | Concluída | Quiz 5/5, análise de retry/idempotência e interpretação de métricas |

## Organização

- [Semana 1 — Fundamentos de LLMs](week-01.md)
- [Semana 2 — Tokens, embeddings, contexto e RAG](week-02.md)
- [Semana 3 — Transformers, Attention e geração](week-03.md)
- [Semana 4 — Limitações, alucinações, avaliação e confiabilidade](week-04.md)

## Principais aprendizados do módulo

1. LLMs geram respostas a partir de padrões aprendidos e do contexto; não são fontes de verdade nem bancos transacionais.
2. A qualidade de um sistema RAG depende da ingestão, chunking, metadados, recuperação e avaliação, não apenas do modelo generativo.
3. Multi-Head Attention e geração autoregressiva são conceitos diferentes; temperature e top-p afetam a seleção de tokens, não a veracidade.
4. Respostas devem distinguir fatos observados, hipóteses e desconhecidos.
5. Precision, Recall e Groundedness medem dimensões distintas. Uma resposta pode estar fundamentada no contexto recuperado e ainda ser incompleta ou factualmente incorreta.
6. Em fluxos operacionais, código determinístico deve controlar estado, retries, idempotência, permissões e execução. O LLM pode apoiar análise e priorização, sem assumir autoridade sobre ações de impacto.

## Método de trabalho

Cada semana registra:

1. Objetivos e conceitos estudados.
2. Conteúdo e referências.
3. Exercícios e experimentos realizados.
4. Respostas e resultados observados.
5. Feedback, correções conceituais e aprendizados.
6. Evidências de conclusão.

Os resultados descrevem o trabalho efetivamente realizado. Exemplos numéricos explicitamente ilustrativos não devem ser interpretados como medições reais de um modelo.

**Próximo módulo:** [Prompt engineering e saídas estruturadas](../../ROADMAP.md#modulos), semanas 5–7.
