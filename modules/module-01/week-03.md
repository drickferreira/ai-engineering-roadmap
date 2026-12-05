# Semana 3 — Transformers, Attention e geração de texto

**Status:** concluída  
**Aula principal:** 1.3 — Transformers, Attention e geração autoregressiva

## Objetivos

- Entender o fluxo básico de entrada e geração em um LLM.
- Compreender embeddings e informação posicional.
- Explicar self-attention e os vetores Query, Key e Value.
- Entender Multi-Head Attention e blocos Transformer.
- Compreender causal masking e geração autoregressiva.
- Diferenciar temperature e top-p de mecanismos de attention.
- Relacionar esses fundamentos à arquitetura de aplicações de IA.

## Conteúdo estudado

### 1. Pipeline simplificado

1. Prompt e contexto são recebidos.
2. Texto é tokenizado em IDs.
3. Tokens são convertidos em representações vetoriais (embeddings), combinadas com informação posicional.
4. Blocos Transformer processam as representações.
5. A saída é projetada em logits e convertida em uma distribuição sobre possíveis próximos tokens.
6. Um token é selecionado conforme a estratégia de geração.
7. A sequência é atualizada e o processo se repete até a condição de parada.

### 2. Self-Attention

Self-attention permite que a representação de cada posição incorpore informação de outras posições permitidas no contexto. O mecanismo calcula compatibilidades e combina informações, em vez de tratar cada token de forma isolada.

A fórmula clássica de scaled dot-product attention é:

`Attention(Q,K,V) = softmax((QK^T)/sqrt(d_k))V`

Interpretação:
- **Query (Q):** vetor usado para consultar/referenciar outras posições.
- **Key (K):** vetor usado para calcular compatibilidade com a Query.
- **Value (V):** vetor de conteúdo combinado conforme os pesos calculados.

A analogia com uma busca (consulta, chave e conteúdo retornado) é didática, não uma descrição literal de um sistema de busca convencional.

### 3. Multi-Head Attention

Múltiplos mecanismos de atenção são executados em paralelo, com projeções próprias. Suas saídas são combinadas. Isso permite que o modelo aprenda diferentes padrões de relacionamento contextual.

Exemplos de relações linguísticas ou contextuais podem incluir referências entre entidades, dependências sintáticas e relações de longo alcance. Não se deve presumir que cada head tenha uma função semântica humana, fixa e facilmente interpretável.

### 4. Blocos Transformer

Um bloco típico inclui, de forma simplificada:
- Self-attention.
- Conexões residuais.
- Normalização.
- Rede feed-forward (MLP).

Os detalhes variam entre arquiteturas. Os blocos são empilhados para transformar progressivamente as representações.

A attention contextualiza representações; a rede feed-forward aplica transformações não lineares. Conexões residuais e normalização ajudam no treinamento de redes profundas.

### 5. Causal masking e autoregressão

Em modelos decoder-only autoregressivos, o causal mask impede que uma posição utilize tokens futuros durante a predição. Cada posição pode atender às posições anteriores e à própria posição, conforme a máscara.

A geração é autoregressiva: o modelo prevê o próximo token com base no contexto disponível, adiciona o token escolhido e repete o processo.

**Distinção importante:** Multi-Head Attention é um mecanismo de processamento contextual; a geração token a token decorre do objetivo e do procedimento autoregressivo. Um não é a causa conceitual do outro.

### 6. Temperature e top-p

- **Temperature:** modifica a distribuição de probabilidades usada na seleção, tornando-a mais concentrada ou mais dispersa.
- **Top-p (nucleus sampling):** restringe os candidatos ao menor conjunto cuja probabilidade acumulada atinge o limiar p, com renormalização para sampling.

Esses parâmetros atuam na estratégia de geração, não alteram diretamente os pesos de self-attention.

Uma temperature menor tende a favorecer opções de maior probabilidade, produzindo respostas mais convencionais e previsíveis — comportamento que pode parecer mais pragmático em certos contextos. Uma temperature maior tende a ampliar a diversidade e pode favorecer respostas mais criativas, mas também pode gerar ruído ou respostas piores.

**Não se pode inferir que uma resposta esteja correta apenas por usar temperature baixa.** Temperature não é um controle de verdade, inteligência ou confiabilidade.

Os valores e faixas discutidos na aula foram qualitativos; o efeito exato depende do modelo e da implementação.

## Exercício prático — Variação de geração

### Prompt fixo

```text
Você é um arquiteto de software.

Proponha 5 nomes para um serviço responsável por receber
pedidos, validar os dados, registrar o pedido e publicar
um evento OrderCreated.

Os nomes devem ser tecnicamente apropriados e concisos.
Explique brevemente cada nome.
```

### Procedimento proposto

Executar o mesmo prompt com diferentes configurações, se a interface permitir:

| Execução | Temperature | Top-p |
|---|---:|---:|
| A | 0.1 | 1.0 |
| B | 0.7 | 1.0 |
| C | 1.0 | 1.0 |

Manter o prompt e os demais parâmetros constantes para tentar isolar o efeito da temperature. Se não houver controle explícito de parâmetros, repetir chamadas permite apenas observar variação natural, não um experimento controlado.

### Resultado e observações registradas

O participante observou que os nomes sugeridos permaneceram bastante semelhantes entre execuções, enquanto as explicações apresentaram maior variação.

Interpretação discutida:
- Padrões comuns de nomenclatura técnica podem tornar algumas sugestões mais prováveis.
- A formulação das explicações pode variar mais do que a escolha dos nomes.
- Essa observação é uma hipótese sobre o comportamento visto, não uma prova sobre a organização interna do modelo.

Como refinamento experimental, foi sugerido isolar as variáveis da tarefa: fixar os nomes e pedir explicações alternativas; depois fixar a explicação e variar apenas os nomes.

## Exercício conceitual — Verificação de aprendizagem

### 1. Attention implica compreensão humana?

**Resposta do participante:** não necessariamente. O mecanismo atribui pesos às relações entre tokens e o resultado depende de como o modelo foi treinado.

**Refinamento:** temperature e top-p não determinam os pesos de attention. Atuam na seleção dos tokens durante a geração. Os pesos de attention são calculados a partir das representações e parâmetros do modelo.

### 2. Por que geração token a token?

**Resposta inicial:** relacionou a geração aos múltiplos heads e às representações mais ricas.

**Correção:** Multi-Head Attention melhora o processamento contextual, mas a geração token a token decorre da autoregressão: o modelo estima o próximo token condicionado aos anteriores, adiciona o token selecionado e repete.

### 3. O que muda ao aumentar temperature?

**Resposta do participante:** a escolha de tokens fica mais dispersa e as respostas mais imprevisíveis; isso não permite concluir se a resposta está certa ou errada.

**Refinamento:** a ideia de respostas mais pragmáticas com temperature menor e mais criativas com temperature maior é uma descrição comportamental possível, desde que não seja confundida com a definição matemática do parâmetro. Temperature altera a distribuição de seleção; pragmatismo e criatividade são efeitos observáveis possíveis, não garantias.

### 4. O que deve ser determinístico em um AI Assistant de incidentes?

**Proposta do participante — código determinístico:**
- Coletar métricas.
- Contar ocorrências e identificar picos.
- Classificar recorrência ou pontualidade.
- Determinar impacto.

**Proposta do participante — LLM:**
- Analisar código-fonte, logs e dados.
- Correlacionar informações para investigar causa raiz.
- Propor workaround e correção definitiva.

**Refinamento arquitetural:** o LLM pode correlacionar evidências e formular hipóteses, mas não deve ser a autoridade final para declarar uma causa raiz. Uma arquitetura mais robusta separa:
1. Coleta e cálculo determinísticos.
2. Retrieval de documentação, runbooks e código relevante.
3. Análise e geração de hipóteses pelo LLM.
4. Validação das hipóteses por evidências e ferramentas determinísticas.
5. Apresentação de diagnóstico, incertezas, workaround e plano de correção.

Exemplo: logs mostram que o consumidor recebeu o evento e que o serviço de estoque retornou 503. O LLM pode apontar compatibilidade com indisponibilidade ou falha de dependência, mas deve declarar que a causa específica ainda não foi confirmada.

## Conclusões da semana

- Attention é um mecanismo de cálculo contextual, não uma garantia de compreensão humana.
- Q, K e V participam do cálculo de atenção.
- Multi-Head Attention processa diferentes projeções em paralelo.
- A geração autoregressiva é distinta do mecanismo de attention.
- Temperature e top-p afetam a seleção de tokens, não a verdade da resposta nem diretamente os pesos de attention.
- Sistemas de IA em produção devem separar análise probabilística de cálculos, regras e validações determinísticas.
- O LLM deve apoiar a investigação, não substituir evidências operacionais.

## Referências gratuitas

- [Attention Is All You Need — artigo original](https://arxiv.org/abs/1706.03762)
- [Hugging Face — LLM Course (português)](https://huggingface.co/learn/llm-course/pt/chapter1/1)

## Evidência de conclusão

Semana concluída após estudo dos conceitos, experimento comparativo de geração, respostas às quatro questões conceituais e correção dos pontos sobre autoregressão, temperature/top-p e separação entre análise por LLM e validação determinística.
