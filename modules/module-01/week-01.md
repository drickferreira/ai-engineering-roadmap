# Semana 1 — Fundamentos de IA e LLMs

**Status:** concluída  
**Aula principal:** 1.1 — O que é um LLM e como ele funciona?

## Objetivos

- Distinguir IA, ML, deep learning e LLM.
- Entender a diferença entre treinamento e inferência.
- Compreender a geração como previsão autoregressiva do próximo token.
- Distinguir prompting, RAG e fine-tuning em nível introdutório.
- Reconhecer que uma resposta plausível não é necessariamente verdadeira.

## Conteúdo estudado

### 1. Hierarquia conceitual

Como modelo didático:

- **Inteligência Artificial (IA):** campo amplo que estuda sistemas capazes de executar tarefas associadas à inteligência. Inclui abordagens que não dependem necessariamente de aprendizado de máquina.
- **Machine Learning (ML):** área em que sistemas aprendem padrões a partir de dados.
- **Deep Learning:** subárea de ML baseada em redes neurais profundas.
- **Large Language Model (LLM):** modelo de linguagem de grande escala, normalmente baseado em deep learning, treinado para modelar sequências de linguagem.

A hierarquia é útil para orientação, mas não significa que toda IA seja ML ou que todo modelo de linguagem tenha exatamente a mesma arquitetura.

### 2. Treinamento e inferência

- **Treinamento:** etapa em que os parâmetros do modelo são ajustados a partir de dados e de um objetivo de aprendizagem.
- **Inferência:** uso do modelo já treinado para produzir uma saída a partir de uma entrada. Uma chamada a uma API de LLM normalmente executa inferência.

O modelo não deve ser tratado como uma base de dados transacional nem como um mecanismo determinístico de regras de negócio.

### 3. Previsão do próximo token

Em modelos generativos autoregressivos, o modelo estima uma distribuição de probabilidades para o próximo token, condicionada ao contexto disponível. O token selecionado é adicionado à sequência e o processo se repete.

Os números usados nas aulas para ilustrar probabilidades foram fictícios e serviram apenas para explicar o mecanismo.

### 4. Prompting, RAG e fine-tuning

- **Prompting:** instruções e contexto fornecidos na entrada para orientar a inferência.
- **RAG:** recuperação de informações externas relevantes e inclusão dessas informações no contexto enviado ao modelo.
- **Fine-tuning:** ajuste adicional dos parâmetros do modelo com dados de treinamento específicos.

Essas abordagens resolvem problemas diferentes e não são substitutas universais umas das outras.

## Exercício 1 — Verificação de conceitos

Perguntas trabalhadas:
1. O que acontece durante uma chamada de inferência?
2. Se um LLM afirma que uma indisponibilidade do banco causou um pedido não processado, isso é fato ou hipótese sem evidência?
3. Por que a resposta do modelo não deve ser tratada automaticamente como verdade?

### Resultado

O participante respondeu corretamente que:
- A chamada à API executa inferência.
- Uma indisponibilidade do banco, sem evidências, é apenas uma hipótese.
- A resposta é produzida a partir dos padrões aprendidos e do contexto disponível; não se deve presumir que o modelo consultou dados reais ou sistemas externos.

## Experimento A — Diagnóstico sem evidências

### Cenário

Foi solicitado ao modelo que explicasse por que um pedido não havia sido processado, sem fornecer logs, métricas, traces ou estado das dependências.

### Comportamento observado

O modelo apresentou causas genéricas plausíveis e depois apontou falha de pagamento/antifraude como causa mais provável, embora não houvesse evidência que sustentasse essa priorização.

### Avaliação

- A resposta parecia tecnicamente plausível.
- A hipótese específica não estava fundamentada nos dados fornecidos.
- O tom de confiança poderia induzir uma pessoa a tratar uma suposição como diagnóstico.

**Aprendizado:** plausibilidade linguística não equivale a evidência operacional. Um LLM deve explicitar incerteza e separar fatos, hipóteses e informações desconhecidas.

## Experimento B — Diagnóstico com evidências

### Evidências fornecidas

| Horário | Evento |
|---|---|
| 10:02:14 | Pedido recebido pela API |
| 10:02:15 | Escrita no PostgreSQL |
| 10:02:16 | Evento `OrderCreated` publicado no Pub/Sub |
| 10:02:45 | Consumidor recebe o evento |
| 10:02:46 | Serviço de estoque retorna HTTP 503 |
| 10:03:00 | Não há confirmação de processamento |

### Resultado observado

Com a linha do tempo, o modelo conseguiu organizar a análise em fatos, hipóteses, desconhecidos e recomendações. Entre os pontos levantados estavam:
- Verificar ACK/NACK e eventual encaminhamento para dead-letter queue (DLQ).
- Conferir o estado persistido do pedido.
- Investigar a causa do HTTP 503 no serviço de estoque.
- Verificar política de retry e possível atraso no processamento.

### Avaliação crítica

Duas ressalvas foram destacadas:
- A ausência de confirmação não prova que o processamento não ocorreu.
- Um HTTP 503 em uma chamada não prova, isoladamente, que o serviço permaneceu indisponível durante todo o período.

**Aprendizado:** fornecer evidências melhora a especificidade da análise, mas não elimina a necessidade de validação independente.

## Conclusões da semana

1. LLM não é fonte de verdade por padrão.
2. Respostas devem ser avaliadas conforme as evidências disponíveis.
3. É importante separar fatos observados, hipóteses e desconhecidos.
4. O contexto fornecido influencia diretamente a qualidade e a especificidade da análise.
5. Recomendações operacionais devem ser verificadas em logs, métricas, traces, banco de dados e sistemas responsáveis.

## Referências gratuitas

- [Hugging Face — LLM Course (português)](https://huggingface.co/learn/llm-course/pt/chapter1/1)
- [OpenAI Help Center — What are tokens?](https://help.openai.com/en/articles/4936856-what-are-tokens)

## Evidência de conclusão

Semana concluída após explicação conceitual, quiz e comparação entre um diagnóstico sem evidências (Experimento A) e um diagnóstico contextualizado por uma linha do tempo (Experimento B).
