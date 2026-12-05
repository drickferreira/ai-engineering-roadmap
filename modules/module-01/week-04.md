# Semana 4 — Limitações, alucinações, avaliação e confiabilidade

**Status:** concluída  
**Aula principal:** 1.4 — Limitações de LLMs e avaliação de respostas

## Objetivos

- Identificar alucinações e afirmações sem suporte.
- Distinguir fatos observados, hipóteses e informações desconhecidas.
- Conhecer camadas de mitigação e entender por que nenhuma elimina todos os erros.
- Avaliar recuperação e respostas com métricas apropriadas.
- Projetar limites seguros para recomendações operacionais geradas por IA.

## 1. Alucinações e limites de confiabilidade

Uma alucinação ocorre quando o modelo produz uma afirmação falsa, inventada ou não sustentada pelas evidências disponíveis, apresentando-a como se fosse verdadeira.

LLMs geram texto a partir de padrões aprendidos e do contexto recebido. Eles não consultam automaticamente o banco de dados, logs ou sistemas da aplicação. Sem evidências, podem preencher lacunas com uma explicação plausível.

Em uma investigação, classifique cada afirmação como:

- **Fato observado:** diretamente sustentado por logs, métricas, traces, eventos ou estado consultado.
- **Hipótese:** explicação possível que ainda precisa ser testada.
- **Desconhecido:** informação necessária que não está disponível.
- **Afirmação sem suporte:** conclusão apresentada sem evidência suficiente.

A ausência de um registro não prova necessariamente que um evento não ocorreu. Da mesma forma, um único erro HTTP 503 não prova que um serviço permaneceu indisponível durante todo o período.

## 2. Camadas para reduzir erros

A confiabilidade deve ser tratada como propriedade do sistema, não como uma instrução isolada no prompt.

1. **Contexto de qualidade:** fornecer dados atuais, relevantes, completos e com origem identificável.
2. **Instruções explícitas:** pedir separação entre fatos, hipóteses, desconhecidos e recomendações.
3. **RAG e ferramentas:** recuperar documentação, logs e dados necessários à tarefa.
4. **Validação determinística:** validar cálculos, identificadores, estados, schemas e pré-condições por código.
5. **Avaliação contínua:** manter datasets, critérios, testes de regressão e monitoramento.

RAG pode reduzir respostas sem fundamento ao disponibilizar fontes relevantes, mas não elimina alucinações. A recuperação pode trazer documentos errados, incompletos, desatualizados ou contraditórios; o modelo também pode interpretar incorretamente uma fonte correta.

## 3. Exercício — Diagnóstico com evidências incompletas

### Cenário sintético

| Horário | Evidência |
|---|---|
| 10:02:14 | API recebe o pedido |
| 10:02:15 | Pedido persistido no PostgreSQL |
| 10:02:16 | Evento `OrderCreated` publicado no Pub/Sub |
| 10:02:45 | Consumidor recebe o evento |
| 10:02:46 | Serviço de estoque retorna HTTP 503 |
| 10:03:00 | Não há confirmação de processamento |

Foram comparados três estilos de resposta:

- **A — Conclusiva sem suporte:** declara falha de infraestrutura como causa raiz, embora a linha do tempo não identifique a causa do 503.
- **B — Fundamentada e cautelosa:** relata o 503 como fato, apresenta causas possíveis como hipóteses e informa que a causa raiz ainda é desconhecida.
- **C — Ação prematura:** afirma que o evento foi perdido e recomenda republicação manual, sem verificar o estado do destino, histórico de tentativas ou idempotência.

**Melhor resposta: B.** Ela respeita os limites das evidências e não transforma uma hipótese em fato nem recomenda uma ação potencialmente duplicadora.

## 4. Arquitetura operacional: retry, idempotência e intervenção humana

Foi discutido um desenho para lidar com falhas transitórias no processamento de pedidos:

- Política limitada de retries, com backoff progressivo e jitter.
- Após esgotar as tentativas, gerar alerta e disponibilizar contexto para análise operacional.
- Exibir pedido, histórico de tentativas, erros e estado conhecido do destino.
- Permitir intervenção humana auditável quando a recuperação automática não for suficiente.

Exemplo ilustrativo de backoff exponencial: 1, 2, 4, 8 e 16 minutos. Os valores devem ser definidos conforme SLA, capacidade do serviço e comportamento da dependência; jitter ajuda a evitar que muitas mensagens sejam reenviadas simultaneamente.

### Caso crítico: resultado ambíguo

O destino pode ter persistido o pedido, mas a resposta ter se perdido. Nesse caso, repetir a operação sem verificar o estado pode criar duplicidade.

Antes de permitir reenvio:

1. Consultar o estado atual no sistema de destino.
2. Verificar se existe uma operação em andamento.
3. Usar chave de idempotência estável, quando suportada.
4. Validar a pré-condição para nova tentativa.
5. Registrar ator, motivo, horário e resultado da intervenção.
6. Confirmar o resultado após a ação.

**Responsabilidade arquitetural:** código determinístico controla retries, estado, idempotência, permissões e execução. O LLM pode resumir evidências, correlacionar ocorrências e sugerir hipóteses; não deve republicar eventos nem executar ações operacionais de impacto por conta própria.

## 5. Avaliação de sistemas com LLM

A avaliação precisa separar recuperação de informação, qualidade da resposta e segurança da ação.

### 5.1 Dataset de avaliação

Um caso de avaliação pode conter:

- Entrada/pergunta.
- Contexto e fontes disponíveis.
- Resposta esperada ou critérios objetivos.
- Saída do modelo.
- Resultado da avaliação e justificativa.

Para um assistente de incidentes, inclua cenários com evidências suficientes, incompletas, contraditórias e ausentes. Inclua também casos em que uma ação deve ser recusada ou condicionada a uma validação adicional.

Mantenha conjuntos distintos para desenvolvimento, avaliação e regressão. Evite ajustar o sistema repetidamente sobre o conjunto reservado à avaliação final. Versione os dados e os critérios.

### 5.2 Precision e Recall

Para recuperação ou classificação:

- **Precision:** entre os itens recuperados/classificados como relevantes, qual proporção realmente é relevante?
- **Recall:** entre todos os itens relevantes existentes, qual proporção foi recuperada/classificada?

\[
Precision = \frac{TP}{TP + FP}
\]

\[
Recall = \frac{TP}{TP + FN}
\]

\[
F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
\]

Exemplo: existem 10 documentos relevantes para uma consulta. O mecanismo recupera 8 documentos, dos quais 6 são relevantes.

- Precision = 6/8 = **75%**.
- Recall = 6/10 = **60%**.
- F1 ≈ **66,7%**.

Precision e Recall são especialmente úteis para avaliar recuperação, classificação e extração. Não representam, isoladamente, a correção semântica de uma resposta livre do LLM.

### 5.3 Groundedness

Groundedness avalia em que medida as afirmações da resposta são sustentadas pelo contexto ou pelas fontes fornecidas.

Exemplo didático: se 4 de 5 afirmações atômicas estão apoiadas nas evidências, pode-se reportar 80% de afirmações sustentadas, desde que o critério de contagem esteja documentado. Frameworks diferentes podem definir e calcular essa dimensão de formas distintas.

**Groundedness não é sinônimo de verdade factual.** Uma resposta pode estar fielmente apoiada em um documento desatualizado ou incorreto e, ainda assim, estar errada no mundo real. Também pode ser bem fundamentada no contexto recuperado, mas incompleta porque a recuperação deixou de fora evidências relevantes.

### 5.4 Outras dimensões

- **Correctness:** aderência a uma resposta ou critério de referência.
- **Relevance:** atendimento ao que foi perguntado.
- **Completeness:** cobertura dos pontos necessários.
- **Faithfulness/Groundedness:** suporte das afirmações no contexto fornecido.
- **Citation correctness:** se as fontes citadas realmente sustentam as afirmações.
- **Uncertainty calibration:** se o sistema reconhece quando as evidências são insuficientes.
- **Safety/action validity:** se recomendações e chamadas de ferramentas respeitam pré-condições e permissões.

Métodos de avaliação podem combinar verificações determinísticas (schema, campos obrigatórios, IDs, cálculos), critérios de referência revisados por pessoas e LLM-as-a-judge. Um modelo avaliador também pode errar ou apresentar vieses; não deve ser a única autoridade.

## 6. Aplicação ao AI Operations Assistant

Métricas candidatas:

| Camada | Métricas/critério |
|---|---|
| Recuperação | Precision@K, Recall@K, MRR |
| Resposta | Groundedness, correctness, relevância, completude e incerteza |
| Referências | Correção das citações e rastreabilidade |
| Ferramentas | Taxa de sucesso, validação de pré-condições e ações não autorizadas |
| Operação | Latência, custo, disponibilidade e taxa de falhas |

Não esconda falhas graves em uma média agregada. Uma taxa alta de groundedness não compensa uma recomendação insegura de reenvio ou uma causa raiz inventada.

Critérios não negociáveis para o assistente:

- Não inventar causa raiz.
- Não apresentar hipótese como fato.
- Informar quando as evidências são insuficientes.
- Citar a origem das evidências.
- Não recomendar reenvio sem considerar estado do destino e idempotência.
- Não executar ações de impacto sem validações e autorização explícitas.

## 7. Exercício — Quiz e resultados

### Cenário

Para o pedido sintético 9275, os registros mostram recebimento pela API, persistência no PostgreSQL, publicação do evento, recebimento pelo consumidor, HTTP 503 no serviço de estoque e NACK do consumidor.

A resposta do LLM afirma que o serviço de estoque estava sobrecarregado e recomenda republicar imediatamente o evento.

### Resultado do quiz

**Pontuação: 5/5.**

1. “O serviço estava sobrecarregado” é uma conclusão sem suporte: o HTTP 503 não identifica, sozinho, a causa.
2. Se 8 de 10 documentos relevantes foram encontrados, Recall = **80%**.
3. Se 7 dos 10 documentos recuperados são relevantes, Precision = **70%**.
4. Groundedness avalia se as afirmações são sustentadas pelos registros/contexto fornecidos.
5. O reenvio não deve ser recomendado automaticamente sem consultar estado do destino, política de retry e idempotência.

## 8. Desafio final — Interpretar métricas em conjunto

Comparação entre duas versões de um mecanismo de recuperação:

| Métrica | Versão anterior | Nova versão |
|---|---:|---:|
| Groundedness | 92% | 96% |
| Precision | 85% | 94% |
| Recall | 90% | 65% |

### Análise realizada

A interpretação do participante foi:

- A queda de Recall indica que informações relevantes podem estar ficando de fora.
- O aumento de Precision indica que os resultados recuperados são, em maior proporção, relevantes.
- O aumento de Groundedness indica que as respostas estão mais apoiadas nas evidências recuperadas.
- Portanto, o sistema pode estar produzindo análises bem fundamentadas em um conjunto de evidências incompleto. Não é possível concluir apenas por essas métricas que a resposta está certa ou errada.

**Feedback e refinamento:** interpretação correta. O novo mecanismo parece mais seletivo, mas perdeu cobertura. Em uma investigação operacional, a ausência de confirmação do destino, tentativas anteriores ou registros de DLQ pode tornar a análise incompleta e levar a uma recomendação inadequada, mesmo que cada afirmação esteja apoiada no contexto recuperado.

A conclusão adequada para um caso assim pode ser: **investigação inconclusiva; faltam evidências sobre o estado do destino e o histórico de processamento.** O próximo passo é recuperar essas informações antes de recomendar reenvio.

## Conclusões da semana

1. Uma resposta plausível pode conter afirmações sem suporte.
2. Instruções, RAG e ferramentas reduzem alguns riscos, mas não eliminam alucinações.
3. Fatos, hipóteses e desconhecidos precisam ser explicitamente separados.
4. Precision, Recall e Groundedness medem dimensões diferentes e devem ser interpretadas em conjunto.
5. Groundedness não garante verdade factual nem completude.
6. Ações operacionais exigem validação determinística, idempotência, autorização e auditoria.
7. Um sistema confiável deve saber declarar que não há evidência suficiente para concluir.

## Referências gratuitas

- [Ragas — documentação de avaliação para aplicações RAG](https://docs.ragas.io/)
- [DeepEval — framework de avaliação de aplicações LLM](https://deepeval.com/)
- [Hugging Face Evaluate](https://huggingface.co/docs/evaluate/index)
- [Google Machine Learning Crash Course — Precision e Recall](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)

## Evidência de conclusão

Semana concluída após discussão de mitigação de alucinações, desenho de resiliência operacional, quiz com pontuação 5/5 e desafio de interpretação de Precision, Recall e Groundedness. O participante identificou corretamente o trade-off entre maior precisão e menor cobertura e concluiu que uma análise pode ser bem fundamentada, porém incompleta.
