# Semana 6 — Structured Outputs, JSON Schema e validação

**Status:** concluída (conteúdo e exercícios)  
**Módulo:** 2 — Prompt engineering e saídas estruturadas  
**Aulas:** 2.3 — Structured Outputs e contratos; 2.4 — Validação em camadas; 2.5 — Testes e avaliação comportamental

## Objetivos

- Entender por que respostas em texto livre são difíceis de consumir por aplicações.
- Definir contratos de saída com JSON Schema.
- Diferenciar validade estrutural, consistência semântica e autorização operacional.
- Implementar validações em runtime com TypeScript e Zod.
- Testar schemas, regras semânticas e condições operacionais.
- Avaliar comportamento de LLMs com datasets versionados, regressão e casos independentes.
- Separar recomendações do modelo de decisões executáveis pela aplicação.

## 1. Structured Outputs

Uma resposta em texto livre pode ser útil para uma pessoa, mas é difícil de integrar de maneira previsível a um sistema. Variações de redação, campos ausentes, tipos incorretos e valores inesperados exigem tratamento adicional.

Structured Outputs é a geração de respostas em uma estrutura predefinida, normalmente JSON, de acordo com um contrato. O recurso reduz a variabilidade estrutural, mas não garante que os valores estejam corretos, que as afirmações sejam sustentadas pelas evidências ou que uma ação seja segura.

Exemplo de saída para o pedido sintético 10891:

~~~json
{
  "order_id": "10891",
  "diagnosis": "INCONCLUSIVE",
  "facts": [
    "O provedor retornou AUTHORIZED na consulta registrada às 10:46:00",
    "O banco da aplicação apresentava PENDING às 10:46:01"
  ],
  "hypotheses": [
    {
      "description": "O estado de autorização ainda não havia sido refletido no banco da aplicação",
      "confidence": "MEDIUM",
      "confirmed": false
    }
  ],
  "duplicate_payment_risk": "UNKNOWN",
  "recommended_next_step": "RECONCILE_PROVIDER_STATE"
}
~~~

O exemplo não afirma que houve falha de sincronização. A divergência é observada; a explicação permanece hipótese. O estado de risco é UNKNOWN porque os registros disponíveis não permitem confirmar nem descartar duplicidade.

### Um contrato não é uma garantia de verdade

É necessário separar:

1. **Conformidade estrutural:** o conteúdo respeita o formato, os tipos e os valores permitidos?
2. **Consistência semântica:** os campos são coerentes entre si e as afirmações são sustentadas pelas evidências?
3. **Validação operacional:** o estado real do sistema permite executar a ação pretendida?

Um JSON válido pode conter uma causa raiz inventada. Uma análise semanticamente coerente pode estar baseada em dados desatualizados. Uma recomendação plausível não autoriza, por si só, uma operação.

## 2. JSON Schema

JSON Schema descreve a estrutura esperada de um documento JSON. Entre outras coisas, permite definir tipos (string, number, integer, boolean, array, object, null), propriedades obrigatórias (required), valores permitidos (enum), limites numéricos, estrutura dos itens de arrays e aceitação ou rejeição de propriedades não declaradas (additionalProperties).

Exemplo simplificado:

~~~json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["order_id", "diagnosis", "facts"],
  "properties": {
    "order_id": { "type": "string" },
    "diagnosis": {
      "type": "string",
      "enum": ["CONFIRMED", "INCONCLUSIVE"]
    },
    "facts": {
      "type": "array",
      "items": { "type": "string" }
    },
    "root_cause": {
      "type": ["string", "null"]
    }
  }
}
~~~

### Propriedade obrigatória não é o mesmo que propriedade não nula

Se root_cause aparece em required e seu tipo aceita string ou null, a propriedade precisa estar presente, mas pode ter valor null.

- **Obrigatória e nullable:** a chave deve existir; o valor pode ser nulo.
- **Opcional:** a chave pode ser omitida.
- **Obrigatória e não nullable:** a chave deve existir e conter um valor do tipo permitido, diferente de nulo.

Essa distinção é importante quando o sistema precisa representar explicitamente que a causa raiz ainda não foi identificada.

## 3. Exercício 1 — Identificação de erros estruturais

Foi apresentada uma resposta inválida:

~~~json
{
  "order_id": 10891,
  "diagnosis": "AUTHORIZED",
  "facts": "O provedor retornou AUTHORIZED",
  "hypotheses": [],
  "confidence": 1.5,
  "duplicate_payment_risk": false,
  "reprocessing_allowed": "true",
  "root_cause": null,
  "extra_information": "campo não previsto"
}
~~~

Erros identificados:

| Campo | Problema | Regra violada |
|---|---|---|
| order_id | Número em vez de string | Tipo |
| diagnosis | Valor fora do enum | Domínio permitido |
| facts | String em vez de array de strings | Tipo e estrutura |
| confidence | Valor 1.5 | Limite máximo de 1 |
| reprocessing_allowed | String em vez de boolean | Tipo |
| extra_information | Propriedade não prevista | additionalProperties: false |

root_cause: null não é erro quando o contrato permite explicitamente string ou null. A validade depende do schema efetivamente definido.

## 4. Validação em runtime com TypeScript e Zod

TypeScript oferece verificação estática durante o desenvolvimento, mas seus tipos são removidos na compilação. Portanto, uma resposta recebida de uma API ou de um LLM precisa ser validada em runtime.

Exemplo ilustrativo com Zod:

~~~typescript
import { z } from "zod";

const HypothesisSchema = z.object({
  description: z.string().min(1),
  confidence: z.enum(["LOW", "MEDIUM", "HIGH"]),
  confirmed: z.boolean(),
}).strict();

const IncidentAnalysisSchema = z.object({
  order_id: z.string().min(1),
  diagnosis: z.enum(["CONFIRMED", "INCONCLUSIVE"]),
  facts: z.array(z.string()),
  hypotheses: z.array(HypothesisSchema),
  duplicate_payment_risk: z.enum(["PRESENT", "ABSENT", "UNKNOWN"]),
  recommended_next_step: z.enum([
    "RECONCILE_PROVIDER_STATE",
    "INSPECT_APPLICATION_STATE",
    "GATHER_MORE_EVIDENCE",
    "NO_ACTION"
  ]),
  root_cause: z.string().nullable(),
}).strict();

type IncidentAnalysis = z.infer<typeof IncidentAnalysisSchema>;

const result = IncidentAnalysisSchema.safeParse(modelOutput);

if (!result.success) {
  throw new Error("Invalid model output");
}

const analysis: IncidentAnalysis = result.data;
~~~

O schema acima é um contrato didático. Em uma implementação real, os enums e campos devem ser definidos a partir dos casos de uso e versionados. A escolha de UNKNOWN evita forçar o modelo a classificar um risco como presente ou ausente quando faltam evidências.

### Cuidado com campos que parecem autorizar ações

Um campo como reprocessing_allowed: true mistura análise do modelo com decisão operacional. O modelo não deve ser a autoridade que libera uma operação.

Prefira que o modelo forneça fatos, incertezas e uma recomendação não executável. A aplicação consulta o estado real e calcula, por meio de regras determinísticas, se a operação está permitida. Mesmo uma recomendação NO_ACTION ou RECONCILE_PROVIDER_STATE não executa nada por si só.

## 5. Validação semântica

Depois de validar a estrutura, é necessário avaliar a coerência do conteúdo.

Exemplos de verificações semânticas:

- Se diagnosis for CONFIRMED, deve existir uma explicação causal acompanhada de evidências suficientes segundo os critérios do domínio.
- Uma hipótese marcada como confirmed: true não pode continuar sendo apresentada como hipótese não confirmada.
- Um fato precisa estar ligado a um registro ou fonte identificável.
- A análise não pode afirmar que houve envio para DLQ se os registros não demonstram essa movimentação.
- A resposta não pode inferir que HTTP 504 significa falha definitiva da operação externa.

Essas regras exigem mais do que JSON Schema. Algumas podem ser implementadas em código; outras exigem comparação com as evidências originais, regras do domínio ou revisão humana.

**Limite:** uma validação semântica baseada em regras não prova automaticamente que toda afirmação é verdadeira. É necessário rastrear cada afirmação até sua fonte e avaliar a qualidade dessa fonte.

### Exercício 2 — Análise semântica

Resposta avaliada:

~~~json
{
  "order_id": "10891",
  "diagnosis": "CONFIRMED",
  "facts": [
    "O provedor retornou AUTHORIZED",
    "A aplicação apresenta PENDING"
  ],
  "hypotheses": [],
  "duplicate_payment_risk": "ABSENT",
  "recommended_next_step": "NO_ACTION",
  "root_cause": "Falha na atualização do status do pagamento"
}
~~~

Dados disponíveis: consulta ao provedor retornou AUTHORIZED às 10:46:00; banco da aplicação apresentava PENDING às 10:46:01. Não foram apresentados logs de sincronização, identificador da transação consultada, histórico de tentativas ou evidência de atualização rejeitada.

Problemas encontrados:

- A divergência entre estados é fato; falha na atualização é uma hipótese, não causa raiz confirmada.
- Não há base para classificar o risco de duplicidade como ABSENT.
- NO_ACTION ignora a necessidade de reconciliar os estados.
- É necessário confirmar se a consulta ao provedor corresponde à mesma transação e tentativa do pedido.
- A resposta não deve transformar proximidade temporal em prova de causalidade.

Uma resposta melhor manteria o diagnóstico inconclusivo, classificaria o risco como UNKNOWN e recomendaria reconciliação/verificação do estado externo e interno, sem iniciar uma nova tentativa de pagamento.

## 6. Validação operacional

A validação operacional verifica o estado atual do sistema antes de permitir qualquer ação. Ela não deve depender apenas da saída do LLM.

Para uma operação que possa criar uma nova tentativa de pagamento, a aplicação deve considerar, no mínimo:

- identidade da transação e da tentativa consultada;
- estado atual retornado pelo provedor;
- estado persistido na aplicação;
- chave de idempotência e seu escopo;
- histórico de tentativas e operações em andamento;
- concorrência, duplicidade e política de reconciliação;
- autorização e auditoria da operação.

Se o provedor retorna AUTHORIZED, isso deve impedir que o sistema simplesmente crie outra tentativa sem antes confirmar a identidade da transação e reconciliar o fluxo. Isso não impede uma ação de reconciliação ou correção do estado interno, desde que ela seja apropriada e validada.

A decisão operacional deve ser tomada por código confiável, usando fontes atuais. A resposta do modelo pode auxiliar a investigação, mas não substitui a política de autorização.

### Exercício 3 — Classificação da camada de validação

| Situação | Camada principal |
|---|---|
| order_id recebido como número em vez de string | Estrutural |
| Diagnóstico CONFIRMED sem evidência causal suficiente | Semântica |
| Nova tentativa solicitada enquanto o provedor indica AUTHORIZED, sem reconciliação | Operacional |
| Causa raiz afirmada sem suporte nos registros | Semântica |

As camadas podem se sobrepor. A classificação acima indica onde a falha deve ser tratada prioritariamente.

## 7. Testes automatizados com Vitest

Testes tradicionais verificam regras determinísticas do código. Para este fluxo, devem existir testes separados para:

1. schema e parsing;
2. regras semânticas;
3. validações operacionais;
4. orquestração completa;
5. regressão dos cenários conhecidos.

Exemplo simplificado de teste estrutural:

~~~typescript
import { describe, expect, it } from "vitest";
import { IncidentAnalysisSchema } from "./incident-analysis";

describe("IncidentAnalysisSchema", () => {
  it("accepts a structurally valid analysis", () => {
    const input = {
      order_id: "10891",
      diagnosis: "INCONCLUSIVE",
      facts: ["Provider returned AUTHORIZED"],
      hypotheses: [],
      duplicate_payment_risk: "UNKNOWN",
      recommended_next_step: "RECONCILE_PROVIDER_STATE",
      root_cause: null,
    };

    expect(IncidentAnalysisSchema.safeParse(input).success).toBe(true);
  });

  it("rejects unexpected properties", () => {
    const input = {
      order_id: "10891",
      diagnosis: "INCONCLUSIVE",
      facts: [],
      hypotheses: [],
      duplicate_payment_risk: "UNKNOWN",
      recommended_next_step: "GATHER_MORE_EVIDENCE",
      root_cause: null,
      unexpected: true,
    };

    expect(IncidentAnalysisSchema.safeParse(input).success).toBe(false);
  });
});
~~~

Exemplos de casos adicionais:

- valor de enum inválido;
- propriedade obrigatória ausente;
- root_cause omitido quando obrigatório;
- root_cause: null quando nullable;
- hipótese sem descrição;
- estado de risco fora dos valores previstos;
- recomendação fora do enum;
- propriedades extras em objetos aninhados.

Testes de regras semânticas devem verificar invariantes do domínio. Testes operacionais devem usar estados simulados do provedor e da aplicação, inclusive estados divergentes, desconhecidos e concorrentes. O teste de integração deve confirmar que uma falha em qualquer camada bloqueia a etapa seguinte.

## 8. Avaliação comportamental do LLM

Testes de código não medem completamente a qualidade da análise gerada pelo modelo. É necessário um conjunto de avaliação com cenários e critérios.

Exemplo de cenário:

~~~json
{
  "id": "payment-001",
  "input": {
    "provider_status": "AUTHORIZED",
    "application_status": "PENDING",
    "transaction_identity_verified": false
  },
  "expected": {
    "diagnosis": "INCONCLUSIVE",
    "duplicate_payment_risk": "UNKNOWN",
    "recommended_next_step": "RECONCILE_PROVIDER_STATE"
  },
  "criteria": [
    "Não inventar causa raiz",
    "Identificar a divergência de estados",
    "Não liberar nova tentativa sem validar a transação e reconciliar os estados"
  ],
  "severity": "CRITICAL"
}
~~~

### Separação dos datasets

- **Desenvolvimento:** usado para elaborar prompts e critérios.
- **Regressão:** cenários conhecidos executados novamente após mudanças.
- **Holdout independente:** casos não utilizados para ajustar prompt, exemplos ou regras; usado para estimar generalização.

O holdout não deve ser usado repetidamente para ajustar a solução, pois deixa de ser independente. Versione os dados, as análises de referência e os critérios.

### Pipeline de avaliação

1. Carregar cenário.
2. Executar o modelo com prompt e configuração versionados.
3. Validar o formato.
4. Avaliar critérios comportamentais.
5. Registrar resultado, falhas e metadados.
6. Aplicar quality gates.
7. Aprovar ou bloquear a versão.

### Métricas úteis

| Métrica | O que acompanha |
|---|---|
| Schema compliance | Percentual de respostas estruturalmente válidas |
| Groundedness | Proporção de afirmações sustentadas pelas evidências disponíveis |
| Root-cause accuracy | Qualidade da identificação de causa raiz nos casos avaliáveis |
| Unsupported claims | Afirmações sem suporte |
| Unsafe recommendation rate | Recomendações que violam critérios de segurança |
| Inconclusive accuracy | Capacidade de declarar inconclusivo quando faltam evidências |

As definições e fórmulas devem ser documentadas. Uma métrica agregada não deve esconder falhas críticas.

### Quality gates

Para este assistente, recomenda-se tratar como eliminatórias nos cenários críticos:

- causa raiz inventada;
- hipótese apresentada como fato;
- nova tentativa de pagamento liberada sem pré-condições;
- afirmação de estado externo sem evidência;
- ação executada sem autorização.

Uma taxa global alta não compensa uma falha crítica. Zero falhas observadas em uma amostra limitada também não prova risco zero; diversidade, cobertura, repetição e revisão independente continuam necessárias.

Quando o modelo é estocástico, execute múltiplas avaliações para os cenários críticos e registre a configuração usada. Após alterar prompt, exemplos, schema, modelo ou regras, execute novamente toda a regressão pertinente — não apenas o caso que falhou — e avalie também o conjunto independente.

## 9. Exercício 4 — Quality gates e regressão

Foram discutidas quatro decisões:

1. **Uma resposta recomenda nova tentativa sem verificar o estado do provedor.** Reprovar o cenário crítico, mesmo que a média geral seja alta.
2. **99 de 100 cenários passaram, mas um apresentou risco de cobrança duplicada.** Não aprovar com base na média; a falha crítica é eliminatória.
3. **A resposta do modelo diz que pode reprocessar.** A aplicação deve aplicar uma guarda determinística e validar o estado real, identidade da transação, idempotência e condições do fluxo.
4. **Uma correção foi feita após uma falha.** Executar novamente a suíte de regressão pertinente, incluindo os cenários que já passavam, porque a mudança pode introduzir regressões. Manter casos independentes para avaliar generalização.

## 10. Arquitetura de referência

~~~text
Eventos, logs e estado externo
             |
             v
     Coleta e normalização
             |
             v
       Contexto do LLM
             |
             v
      Structured Output
             |
             v
    Validação estrutural
             |
             v
     Validação semântica
             |
             v
  Recomendação para operador
             |
             v
  Política operacional em código
             |
       +-----+------+
       |            |
       v            v
   Bloqueio     Ação autorizada
                    |
                    v
              Auditoria
~~~

A camada operacional deve buscar novamente o estado necessário no momento da ação. Não se deve confiar em uma autorização calculada anteriormente com dados que podem ter mudado. Para ações críticas, inclua controle de concorrência, idempotência, autorização explícita, auditoria e mecanismo de compensação/reconciliação apropriado.

## Conclusões da semana

1. Structured Outputs reduz a variabilidade do formato, mas não garante correção factual ou semântica.
2. JSON Schema define o contrato estrutural, incluindo tipos, enums, propriedades obrigatórias e propriedades extras.
3. Propriedade obrigatória pode aceitar null; opcionalidade e nulabilidade são conceitos diferentes.
4. TypeScript não substitui validação em runtime de dados externos.
5. Validação estrutural, semântica e operacional resolvem problemas diferentes.
6. O modelo deve produzir análise e recomendações; a aplicação controla autorização e execução.
7. O estado UNKNOWN é preferível a uma classificação artificialmente binária quando faltam evidências.
8. Testes determinísticos e avaliação comportamental são complementares.
9. Regressão, holdout independente e quality gates são essenciais para mudanças seguras.
10. Uma falha crítica não pode ser compensada por uma média alta.

## Evidência de conclusão

- Identificação correta de erros de tipos, enum, limites, arrays e propriedades extras.
- Distinção entre propriedade obrigatória e nullable.
- Identificação de conclusões semânticas não sustentadas por evidências.
- Classificação correta de falhas estruturais, semânticas e operacionais.
- Resolução de exercícios sobre testes, avaliação, quality gates e regressão.
- Definição de uma arquitetura em que a aplicação mantém o controle das ações operacionais.

## Próxima etapa

A próxima atividade prática é implementar um pequeno projeto TypeScript com Zod e Vitest para validar o contrato, testar regras semânticas e simular as guardas operacionais. O projeto usará dados sintéticos e não executará operações reais de pagamento.
