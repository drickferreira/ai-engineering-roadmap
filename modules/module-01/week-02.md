# Semana 2 — Tokens, embeddings, contexto e fundamentos de RAG

**Status:** concluída  
**Aula principal:** 1.2 — Tokens, embeddings e context window

## Objetivos

- Entender o que é um token e por que token não equivale necessariamente a palavra.
- Compreender embeddings como representações vetoriais.
- Entender a janela de contexto e seus impactos.
- Introduzir chunking, busca vetorial e Retrieval-Augmented Generation (RAG).
- Propor uma arquitetura inicial de recuperação para documentação técnica legada.

## Conteúdo estudado

### 1. Tokens

Tokens são unidades produzidas pelo tokenizer do modelo. Podem corresponder a palavras, partes de palavras, pontuação, números ou outros fragmentos.

Consequências:
- Uma palavra pode ser dividida em vários tokens.
- O número de tokens depende do tokenizer e do modelo.
- Contagem de palavras ou caracteres não substitui uma estimativa de tokens.

### 2. Embeddings

Embeddings são representações numéricas (vetores) de conteúdo. Em modelos de embedding, conteúdos semanticamente relacionados tendem, em determinadas condições, a ocupar regiões próximas no espaço vetorial.

A similaridade de cosseno é uma medida comum para comparar vetores.

**Limite importante:** similaridade vetorial alta indica proximidade segundo a representação e a métrica usadas; não prova que duas afirmações sejam verdadeiras, equivalentes ou intercambiáveis.

### 3. Context window

A janela de contexto limita a quantidade de tokens que o modelo pode considerar em uma chamada. Ela pode incluir:
- Instruções de sistema e desenvolvedor.
- Histórico relevante da conversa.
- Documentos recuperados.
- Pergunta atual.
- Espaço reservado para a geração da resposta.

Enviar todo o conteúdo disponível não garante qualidade. Pode elevar custo e latência, exceder limites e diluir informações relevantes.

Uma estratégia melhor é selecionar e recuperar apenas o contexto necessário à tarefa.

### 4. Fundamentos de RAG

Pipeline conceitual:
1. Ingerir fontes.
2. Extrair e normalizar conteúdo.
3. Dividir o conteúdo em chunks.
4. Associar metadados.
5. Gerar embeddings.
6. Indexar os vetores e, quando aplicável, índices lexicais.
7. Recuperar trechos relevantes para a consulta.
8. Construir o contexto da chamada ao LLM.
9. Gerar resposta fundamentada nas fontes recuperadas.
10. Avaliar recuperação e resposta separadamente.

## Exercício 1 — Quiz

### Perguntas

1. Para processar um conjunto de aproximadamente 20 mil palavras, o que deve ser considerado antes de enviá-lo ao modelo?
2. Para encontrar trechos semanticamente relacionados a uma pergunta, quais técnicas podem ser usadas?
3. O que significa uma similaridade vetorial alta?
4. Como reduzir o histórico enviado ao modelo sem perder o contexto relevante?

### Resultado

**Pontuação: 4/4.**

Respostas demonstraram que o participante compreendeu:
- A necessidade de estimar tokens e verificar a janela de contexto.
- O uso de embeddings e busca vetorial para recuperação semântica.
- Que similaridade não comprova verdade ou equivalência.
- Que recuperação seletiva e controle do histórico podem reduzir contexto desnecessário.

Na questão aberta, o participante observou que enviar tudo não garante qualidade e pode aumentar consumo de contexto, latência e custo.

## Exercício 2 — Desenho de RAG para documentação PHP legada

### Cenário proposto

Uma base de aproximadamente 500 páginas contendo:
- Código PHP.
- Diagramas.
- Exemplos JSON.
- Documentação de diferentes domínios funcionais.

O desafio foi propor uma estratégia de chunking, metadados, relações entre domínios e avaliação.

### Proposta inicial do participante

1. Separar a documentação por domínios: Produtos, Clientes, Distribuidores, Pedidos e Faturamento.
2. Considerar sobreposição entre conteúdos relacionados, especialmente quando Pedidos depende de Produtos, Clientes e Distribuidores.
3. Manter código e explicação juntos.
4. Usar inicialmente o arquivo como metadado.
5. Avaliar perguntas dentro de cada domínio e cenários que cruzem domínios; considerar latência e custo na análise de custo-benefício.

### Feedback técnico e refinamentos

#### Domínio não é necessariamente unidade de chunking

A classificação por domínio é útil, mas cada domínio pode precisar de subdivisão por módulo, funcionalidade, classe, método ou seção documental.

#### Overlap e relações entre domínios são coisas diferentes

Overlap serve para preservar continuidade entre chunks adjacentes de um mesmo conteúdo. Dependências entre domínios devem ser representadas por metadados, referências explícitas ou um grafo de relações, e não por sobreposição indiscriminada.

#### Código e explicação

Manter código e explicação juntos é uma boa regra inicial quando ambos formam uma unidade compreensível. Classes e métodos muito grandes podem exigir divisão syntax-aware, preservando nome da classe, método e contexto relacionado.

#### Metadados

O nome do arquivo isoladamente é insuficiente. Campos candidatos:

- `chunk_id`
- `source_file`
- `domain`
- `module`
- `artifact_type`
- `language`
- `class_name`
- `method_name`
- `section`
- `version` ou `commit`
- `chunk_index`
- `related_domains`
- `parent_id`

Quando necessário, incluir metadados de autorização e visibilidade para respeitar controle de acesso.

#### Estratégia de busca

Busca vetorial é útil para consultas semânticas. Busca lexical (por exemplo, BM25) é importante para símbolos exatos de código, nomes de classes, métodos, identificadores e mensagens de erro. Uma abordagem híbrida pode combinar as duas, seguida de reranking quando houver benefício mensurável.

#### Avaliação

Separar qualidade da recuperação da qualidade da resposta:

- **Recall@K:** proporção dos documentos relevantes recuperados entre os K primeiros.
- **Precision@K:** proporção dos K resultados que são relevantes.
- **MRR:** posição do primeiro resultado relevante, em média recíproca.
- **Groundedness:** quanto a resposta está sustentada nas fontes recuperadas.
- **Citation correctness:** se as referências realmente sustentam as afirmações.
- **Latência e custo:** desempenho operacional e custo por consulta.

Como ponto de partida experimental, foram discutidos chunks na faixa de 300–800 tokens e overlap de 10–15%. Esses valores são hipóteses para teste, não parâmetros universais.

### Arquitetura de referência consolidada

1. Ingestão das fontes.
2. Parsing e normalização por tipo de artefato.
3. Classificação por domínio e módulo.
4. Chunking semântico e sensível à sintaxe.
5. Enriquecimento com metadados e relações.
6. Geração de embeddings.
7. Indexação vetorial e lexical.
8. Recuperação híbrida.
9. Reranking, se justificado.
10. Construção controlada do contexto.
11. Geração com referências às fontes.
12. Avaliação automatizada de recuperação e resposta.

## Conclusões da semana

- Tokenização, embeddings e contexto são conceitos distintos.
- A qualidade do RAG depende tanto da ingestão e recuperação quanto do modelo generativo.
- Chunking deve respeitar a estrutura semântica e técnica das fontes.
- Overlap não substitui modelagem de relações entre entidades e domínios.
- Metadados são essenciais para filtragem, rastreabilidade, versionamento e controle de acesso.
- A avaliação deve medir recuperação, fundamentação, referências, latência e custo.

## Referências gratuitas

- [Hugging Face — LLM Course (português)](https://huggingface.co/learn/llm-course/pt/chapter1/1)
- [OpenAI Help Center — What are tokens?](https://help.openai.com/en/articles/4936856-what-are-tokens)

## Evidência de conclusão

Semana concluída com quiz 4/4 e exercício de arquitetura RAG revisado. A proposta inicial foi refinada para distinguir chunking, overlap, relações entre domínios, metadados e avaliação.
