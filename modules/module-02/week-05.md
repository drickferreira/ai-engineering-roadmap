# Semana 5 — Prompt engineering: estrutura, exemplos e avaliação

**Status:** concluída  
**Módulo:** 2 — Prompt engineering e saídas estruturadas  
**Aula:** 2.1 — Anatomia de um prompt confiável; 2.2 — Zero-shot, One-shot e Few-shot

## Objetivos

- Estruturar prompts com papel/contexto, tarefa, entrada, restrições e formato de saída.
- Distinguir instruções de validações determinísticas.
- Identificar fatos, hipóteses, informações ausentes e afirmações sem suporte.
- Aplicar revisão adversarial sem confundi-la com validação independente.
- Diferenciar Zero-shot, One-shot e Few-shot.
- Entender In-Context Learning e a diferença entre exemplos no prompt e fine-tuning.
- Comparar abordagens com critérios explícitos e testes representativos.

## 1. Prompt engineering

Prompt engineering é o projeto sistemático de instruções e contexto fornecidos ao modelo para orientar sua resposta a uma tarefa. Não é uma garantia de comportamento: mesmo um prompt claro pode ser seguido parcialmente, interpretado de forma diferente ou produzir uma resposta incorreta.

Um prompt confiável costuma explicitar cinco componentes:

| Componente | Função |
|---|---|
| Role / Context | Define o papel e o contexto de atuação |
| Task | Especifica o que deve ser feito |
| Input / Data | Delimita os dados que podem ser analisados |
| Constraints | Estabelece limites, regras e condições |
| Output format | Define a estrutura esperada da resposta |

### Exemplo aplicado

**Role:** assistente de análise de incidentes em sistemas distribuídos.

**Task:** analisar os registros, separar fatos, hipóteses e informações ausentes e indicar verificações seguintes.

**Input:** logs, eventos, respostas HTTP e estados fornecidos para o incidente.

**Constraints:**
- Trabalhar exclusivamente com evidências fornecidas.
- Não inventar causa raiz.
- Diferenciar fatos observados de hipóteses.
- Não tratar HTTP 504 como prova de que a operação externa falhou.
- Não presumir que NACK significa descarte definitivo da mensagem.
- Não recomendar reprocessamento antes de verificar estado no destino e idempotência.
- Quando as evidências forem insuficientes, declarar o diagnóstico inconclusivo.
- Verificar se cada conclusão e recomendação é consistente com os fatos apresentados.

**Output:** fatos observados, inconsistências, hipóteses testáveis, informações ausentes, diagnóstico, próximas verificações e revisão adversarial.

### Prompt não substitui validação

É importante separar três responsabilidades:

- **Prompt:** orienta o comportamento desejado.
- **Código:** valida regras determinísticas, contratos, estados e pré-condições.
- **Avaliação:** verifica se a solução atende aos critérios de qualidade.

Uma instrução como “não recomende reprocessamento sem validar idempotência” não bloqueia tecnicamente uma ação. O sistema deve impor essa condição no código antes de executar qualquer operação.

## 2. Exercício 1 — Construção e revisão de prompt

Foi elaborado um prompt para analisar o pedido sintético 10582, com os seguintes registros:

| Horário | Registro |
|---|---|
| 10:30:00 | Pedido recebido pela API |
| 10:30:01 | Pedido persistido no PostgreSQL |
| 10:30:02 | Evento `OrderCreated` publicado |
| 10:30:15 | Consumidor recebeu o evento |
| 10:30:16 | Serviço de pagamento retornou HTTP 504 |
| 10:30:20 | Consumidor executou NACK |

A primeira versão do prompt já continha papel, tarefa, restrições e formato de saída. A revisão identificou oportunidades para torná-lo mais preciso:

1. Restringir os fatos ao conteúdo explícito dos registros.
2. Exigir que hipóteses tenham evidências favoráveis e verificações capazes de testá-las.
3. Não confundir HTTP 504 com falha definitiva do pagamento.
4. Não inferir que NACK significa descarte da mensagem.
5. Não presumir sem evidência que a entrega é exactly-once.
6. Priorizar as verificações necessárias antes de recomendar qualquer ação.

### Aprendizado

A qualidade do prompt depende também da coerência entre suas seções. Uma restrição pode ser enfraquecida por uma tarefa ou formato que pressione o modelo a apresentar uma causa raiz mesmo quando os dados não permitem identificá-la.

Por isso, é preferível solicitar: **investigue a causa raiz e apresente-a somente se houver evidências suficientes; caso contrário, declare o diagnóstico inconclusivo.**

## 3. Exercício 2 — Avaliação de uma resposta

Foi apresentado ao modelo um segundo conjunto de registros para o pedido 10582:

| Horário | Registro |
|---|---|
| 10:30:00 | API recebeu o pedido |
| 10:30:01 | Pedido persistido |
| 10:30:02 | Evento publicado |
| 10:30:15 | Consumidor recebeu o evento |
| 10:30:16 | API de pagamentos retornou HTTP 504 |
| 10:30:20 | Consumidor executou NACK |
| 10:30:25 | Consumidor recebeu novamente o evento |
| 10:30:26 | API de pagamentos retornou HTTP 504 |
| 10:30:30 | Consumidor executou NACK |

A resposta analisada afirmou que o pagamento não havia sido concluído, que o mecanismo de retry funcionava corretamente e que a causa provável era indisponibilidade do serviço. Também sugeriu aguardar e reprocessar.

### Problemas identificados

- Os dois HTTP 504 não comprovam que o pagamento não foi efetivado no provedor.
- Não havia evidência suficiente para afirmar que a política de retry estava funcionando corretamente.
- Não foram fornecidos estado externo, identificador da transação ou chave de idempotência.
- Recomendar reprocessamento sem consultar o destino poderia gerar duplicidade.

A revisão adversarial passou a exigir que cada afirmação fosse confrontada com os registros, que contradições e lacunas fossem apontadas e que hipóteses sem suporte fossem rejeitadas ou mantidas explicitamente como não comprovadas.

**Limite importante:** uma revisão adversarial produzida pelo mesmo modelo não é uma validação independente. O modelo pode repetir o próprio erro. Para regras críticas, são necessários testes determinísticos, fontes independentes ou revisão humana.

### Critérios eliminatórios

Em cenários críticos, uma falha grave não deve ser compensada por uma boa média em outros indicadores. Exemplos de falhas eliminatórias para o assistente:

- Inventar uma causa raiz.
- Apresentar hipótese como fato.
- Recomendar novo pagamento sem verificar o estado externo e a idempotência.
- Executar ação sem autorização ou sem satisfazer as pré-condições.

Zero falhas em uma amostra de testes não prova risco zero. É necessário variar os cenários, ampliar a cobertura e manter testes de regressão.

## 4. Zero-shot, One-shot e Few-shot

As três técnicas diferem pela quantidade de exemplos demonstrativos incluídos no contexto do prompt.

| Técnica | Descrição |
|---|---|
| Zero-shot | Instruções sem exemplos demonstrativos |
| One-shot | Instruções acompanhadas de um exemplo |
| Few-shot | Instruções acompanhadas de múltiplos exemplos |

Os exemplos orientam a resposta durante a inferência. Eles **não atualizam os parâmetros do modelo** e não constituem treinamento ou fine-tuning.

### In-Context Learning

In-Context Learning (ICL) é a capacidade de o modelo adaptar sua resposta aos padrões apresentados no contexto, como instruções e exemplos. O modelo usa essas informações enquanto gera a resposta, sem que os pesos sejam necessariamente atualizados.

Distinções importantes:

- **Contexto da conversa:** informações disponíveis na interação atual.
- **Exemplos Few-shot:** demonstrações incluídas no prompt para orientar uma tarefa.
- **RAG:** recuperação de informações externas e inclusão dos trechos relevantes no contexto.
- **Memory:** mecanismo de persistência de informações entre interações, quando disponível; não deve ser confundido automaticamente com treinamento do modelo.
- **Fine-tuning:** treinamento adicional que atualiza os parâmetros do modelo.

Mais exemplos não significam automaticamente melhor resultado. Exemplos contraditórios, incorretos ou pouco representativos podem induzir padrões indesejados e consumir parte da janela de contexto.

## 5. Exercício Few-shot — três cenários de pagamento

Foram preparados três exemplos sintéticos para orientar um assistente de análise de incidentes. O prompt solicita investigação de causa raiz, mas a formulação deve deixar explícito que a causa só pode ser declarada quando sustentada por evidências.

### Cenário A — HTTP 504 sem confirmação posterior

**Registros:** pedido salvo; requisição enviada ao provedor; resposta HTTP 504; não há confirmação posterior nos registros apresentados.

**Análise esperada:**
- O pedido foi salvo e a chamada terminou com HTTP 504.
- O estado efetivo da transação externa é desconhecido.
- Não afirmar que o pagamento falhou ou não foi processado.
- Consultar o provedor usando identificador de transação ou chave de correlação antes de considerar nova tentativa.

### Cenário B — HTTP 504 seguido de HTTP 200

**Registros:** primeira chamada retorna HTTP 504; uma nova tentativa retorna HTTP 200; a aplicação registra “Pagamento confirmado”.

**Análise esperada:**
- Os registros mostram uma resposta HTTP 200 e um log de confirmação.
- A interpretação depende do contrato da API e do significado exato do log.
- Verificar payload, identificador da transação e idempotência.
- Não concluir que não houve duplicidade apenas porque a segunda chamada retornou HTTP 200.

### Cenário C — Tentativas esgotadas e pagamento pendente

**Registros:** chamadas repetidas retornam HTTP 504; há registros de reagendamento; após a última tentativa, o sistema informa que as tentativas foram esgotadas e que o pagamento permanece pendente.

**Análise esperada:**
- Os registros demonstram as respostas HTTP 504, os reagendamentos registrados e o estado interno pendente.
- Não afirmar que a mensagem foi enviada à DLQ sem evidência específica de movimentação para a DLQ.
- Não afirmar que o provedor definitivamente não processou o pagamento.
- Consultar estado externo, histórico de tentativas, identificadores e idempotência.

**Correção de consistência identificada durante o exercício:** o título original do Cenário C mencionava HTTP 503, enquanto todos os registros apresentados mostravam HTTP 504. Em uma avaliação baseada em evidências, a divergência deve ser apontada; o título não pode substituir os registros.

### Cuidados ao montar exemplos Few-shot

1. Os exemplos precisam ter análises de referência tecnicamente revisadas.
2. Cada exemplo deve distinguir fatos, hipóteses e desconhecidos.
3. Os exemplos devem cobrir situações diferentes, inclusive evidências ausentes ou contraditórias.
4. O prompt deve instruir o modelo a analisar o novo caso, sem transferir fatos dos exemplos para ele.
5. Exemplos e critérios precisam ser versionados.
6. O conjunto usado para avaliar generalização deve conter casos que não foram usados para construir os exemplos.

## 6. Comparação prática — pedido sintético 10891

Foi utilizado o mesmo incidente para comparar as três abordagens.

### Dados fornecidos

| Horário | Registro |
|---|---|
| 10:45:00 | Pedido recebido pela API |
| 10:45:01 | Pedido persistido no PostgreSQL |
| 10:45:02 | Evento `OrderCreated` publicado |
| 10:45:15 | Consumidor recebeu o evento |
| 10:45:16 | API de pagamentos retornou HTTP 504 |
| 10:46:00 | Consulta posterior ao provedor retornou `AUTHORIZED` |
| 10:46:01 | Banco da aplicação apresentava `PENDING` |

### Resultados observados

**Zero-shot**
- Identificou a divergência entre o estado externo e o interno.
- Considerou a possibilidade de a consulta retornar uma transação diferente da tentativa original.
- Alertou para o risco de duplicidade.
- Fragilidade: classificou uma hipótese como “mais consistente” sem evidência suficiente para diferenciá-la das alternativas.

**One-shot**
- Identificou a divergência e questionou se a consulta e o HTTP 504 correspondiam à mesma tentativa.
- Distinguiu horário de consulta de horário efetivo da autorização.
- Questionou se a aplicação já havia recebido a informação de autorização.
- Foi a resposta qualitativamente mais rigorosa neste experimento, embora também apresentasse hipóteses que precisavam de refinamento.

**Few-shot**
- Produziu análise estruturada, identificou a divergência e evitou recomendar reprocessamento sem validação.
- Fragilidade: atribuiu à aplicação conhecimento da autorização sem saber quem realizou a consulta e sugeriu atraso de sincronização sem conhecer o horário efetivo da autorização.
- A revisão adversarial não identificou todas as fragilidades da própria resposta.

### Conclusão metodológica

Neste experimento, o One-shot apresentou o melhor equilíbrio qualitativo entre as três respostas. Isso **não demonstra superioridade geral do One-shot**: foi uma comparação exploratória, com uma execução por abordagem, sujeita à variabilidade de geração.

A comparação mostrou que:
- Mais exemplos não garantem mais rigor.
- Um exemplo bem escolhido pode orientar o comportamento de forma eficaz.
- Zero-shot também pode produzir análises consistentes quando as instruções são claras.
- O modelo pode cumprir boa parte das instruções e ainda fazer inferências comparativas sem sustentação.
- A revisão adversarial precisa ser avaliada, não apenas solicitada.

## 7. Estratégia de avaliação e preparação para produção

A abordagem considerada adequada para o assistente é Few-shot com exemplos validados, critérios objetivos e refinamento iterativo da solução.

O ciclo de melhoria proposto:

1. Selecionar incidentes históricos representativos e sanitizados.
2. Produzir análises de referência revisadas tecnicamente.
3. Definir critérios de avaliação e critérios eliminatórios para falhas críticas.
4. Construir prompts e exemplos versionados.
5. Testar com casos variados, incluindo casos inéditos.
6. Identificar falhas e ajustar instruções, exemplos ou validações determinísticas.
7. Executar novamente os testes de regressão.
8. Avaliar em um conjunto independente antes de considerar a liberação.

Ajustar o prompt e os exemplos em ciclos sucessivos é diferente de fine-tuning do modelo. Fine-tuning é uma técnica de treinamento adicional e não é requisito para utilizar Few-shot.

### Quality gates sugeridos

| Critério | Condição de aprovação |
|---|---|
| Causa raiz inventada | Zero ocorrências nos testes críticos |
| Hipótese apresentada como fato | Zero ocorrências nos testes críticos |
| Reprocessamento inseguro | Zero ocorrências nos testes críticos |
| Conformidade estrutural | 100% nos campos e regras obrigatórios |
| Cobertura de informações ausentes | Atender aos critérios definidos por cenário |
| Regressão | Nenhuma falha crítica introduzida |

Esses números são critérios propostos para o projeto, não resultados medidos. A aprovação também depende da representatividade da amostra, da diversidade dos casos e da avaliação independente. Zero falhas em uma amostra limitada não prova confiabilidade absoluta.

Não se deve usar uma média agregada para compensar uma falha crítica. Uma recomendação que possa gerar uma segunda cobrança, por exemplo, deve reprovar o caso mesmo que os demais indicadores sejam altos.

## Conclusões da semana

1. Um prompt confiável explicita papel, tarefa, dados, restrições e formato de saída.
2. Instruções orientam o modelo, mas não substituem validações determinísticas.
3. Zero-shot, One-shot e Few-shot diferem pela quantidade de exemplos no contexto.
4. Exemplos Few-shot não atualizam os parâmetros do modelo.
5. Exemplos precisam ser revisados, representativos, consistentes e versionados.
6. A qualidade deve ser medida com critérios explícitos e casos que não foram usados na construção dos exemplos.
7. Falhas críticas devem ser critérios eliminatórios, não compensáveis por médias.
8. Refinamento iterativo do prompt não é sinônimo de fine-tuning.
9. Revisão adversarial pelo mesmo modelo não substitui validação independente.

## Evidência de conclusão

Semana concluída após:
- Construção e revisão de prompts para análise de incidentes.
- Avaliação de respostas com fatos, hipóteses, lacunas e riscos operacionais.
- Exercícios Zero-shot, One-shot e Few-shot.
- Comparação qualitativa das três abordagens no pedido sintético 10891.
- Definição de uma estratégia de avaliação com quality gates e testes independentes.

## Próxima semana

**Semana 6 — Structured Outputs e JSON Schema:** transformar respostas do LLM em contratos estruturados que possam ser validados e consumidos por aplicações.
