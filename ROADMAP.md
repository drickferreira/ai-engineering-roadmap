# Roadmap de Engenharia de IA — 40 semanas

Trilha prática, gratuita sempre que possível, voltada a profissionais de desenvolvimento de software que desejam projetar, construir, avaliar e operar sistemas baseados em modelos de linguagem (LLMs).

## Ritmo sugerido

- **Duração:** 40 semanas.
- **Carga:** aproximadamente 1 hora por dia, 6 dias por semana.
- **Total estimado:** 240 horas.
- **Método:** estudar, implementar, testar, registrar aprendizados e revisar semanalmente.

A duração é uma referência, não um prazo obrigatório. Ajuste o ritmo à sua disponibilidade e aos pré-requisitos.

## Módulos

| Semanas | Módulo | Entrega prática | Status |
|---|---|---|---|
| 1–4 | Fundamentos de IA e LLMs | Glossário, experimentos e avaliação inicial | **Concluído (4/4 semanas)** |
| 5–7 | Prompt engineering e saídas estruturadas | Prompts versionados, contratos estruturados e validação automatizada | **Em andamento (Semanas 5 e 6 concluídas)** |
| 8–11 | APIs e integração com aplicações | Serviço de API com tratamento de erros | Planejado |
| 12–16 | Retrieval-Augmented Generation (RAG) | Busca com respostas fundamentadas e citações | Planejado |
| 17–20 | Ferramentas, workflows e agentes | Fluxo com ferramentas e limites explícitos | Planejado |
| 21–23 | Model Context Protocol (MCP) | Servidor ou cliente MCP experimental | Planejado |
| 24–28 | Arquitetura de sistemas de IA | ADRs, diagramas e análise de trade-offs | Planejado |
| 29–32 | Avaliação, observabilidade e operação | Dataset de avaliação, métricas e logs | Planejado |
| 33–35 | Fine-tuning e adaptação de modelos | Análise de decisão e experimento opcional | Planejado |
| 36–38 | Segurança, privacidade e governança | Threat model e checklist de controles | Planejado |
| 39–40 | Projeto integrador | Versão consolidada do AI Operations Assistant | Planejado |

## Módulo 1 — Fundamentos de IA e LLMs

**Status: concluído.** As quatro semanas foram estudadas e documentadas com conteúdo, exercícios, respostas, resultados e correções conceituais.

- [Visão geral do Módulo 1](modules/module-01/README.md)
- [Semana 1 — Fundamentos de LLMs](modules/module-01/week-01.md)
- [Semana 2 — Tokens, embeddings, contexto e RAG](modules/module-01/week-02.md)
- [Semana 3 — Transformers, Attention e geração](modules/module-01/week-03.md)
- [Semana 4 — Limitações, alucinações, avaliação e confiabilidade](modules/module-01/week-04.md)

## Módulo 2 — Prompt engineering e saídas estruturadas

**Status: em andamento — Semanas 5 e 6 concluídas.**

- [Semana 5 — Prompt engineering: estrutura, exemplos e avaliação](modules/module-02/week-05.md)
- [Semana 6 — Structured Outputs, JSON Schema e validação](modules/module-02/week-06.md)

**Próxima atividade:** Semana 7 — consolidar os conceitos em um projeto TypeScript com contratos estruturados, validação em runtime, testes automatizados e avaliação de cenários sintéticos.

## Projeto integrador: AI Operations Assistant

Evolua um assistente experimental para apoiar tarefas operacionais de engenharia. O projeto deve avançar gradualmente:

1. Receber uma solicitação e produzir uma saída estruturada validada.
2. Consultar uma base de conhecimento com respostas fundamentadas e referências.
3. Usar ferramentas com permissões mínimas e entradas validadas.
4. Exigir aprovação humana para ações de impacto.
5. Integrar-se a ferramentas por meio de MCP, quando fizer sentido.
6. Incluir avaliação, observabilidade, testes de segurança e documentação de limitações.

Comece com dados sintéticos e ambientes de teste. Não conecte o protótipo a sistemas de produção nem forneça credenciais reais sem controles adequados.

## Critérios de conclusão

Cada módulo deve gerar um artefato verificável: código, experimento, relatório, diagrama, ADR, conjunto de testes ou retrospectiva. A conclusão é baseada em evidências práticas, não apenas em horas assistidas ou conteúdo lido.

Veja também:
- [Metodologia de estudo](docs/learning-methodology.md)
- [Framework de OKRs](docs/okr-framework.md)
- [Política de recursos gratuitos](docs/free-resources-policy.md)
- [Como contribuir](CONTRIBUTING.md)
