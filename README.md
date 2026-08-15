# O que é o Amazon Bedrock? 🪨

Se você já tentou colocar um modelo de IA generativa (tipo GPT, Claude, Llama...) para funcionar dentro de um sistema real, sabe que a parte "chamar o modelo" é só 10% do trabalho. Os outros 90% são: escolher o modelo certo, gerenciar prompts, conectar com seus dados, controlar custos, colocar guardrails para o modelo não falar besteira, orquestrar múltiplas chamadas... e por aí vai.

O **Amazon Bedrock** é o serviço da AWS que tenta resolver justamente essa dor. Em vez de você contratar API da OpenAI, outra da Anthropic, outra da Meta, e ficar fazendo malabarismo entre elas, o Bedrock te dá **um único ponto de acesso** para dezenas de modelos de fundação (foundation models) de várias empresas — Anthropic (Claude), Meta (Llama), Amazon (Nova), Mistral, OpenAI, entre outros — tudo dentro da infraestrutura da AWS, com a mesma API, o mesmo billing, e as mesmas ferramentas de segurança.

Ou seja: o Bedrock não é um modelo, é uma **plataforma para construir aplicações e agentes de IA generativa** em cima de vários modelos, sem você precisar gerenciar servidor, GPU ou infraestrutura de ML.

---

## Principais funcionalidades

Aqui vão as peças mais importantes que o Bedrock oferece hoje:

- **Acesso a múltiplos modelos (Foundation Models)** — você troca de modelo trocando um parâmetro na chamada, sem reescrever a aplicação inteira. Ótimo para comparar custo x qualidade.
- **Knowledge Bases (RAG)** — conecta o modelo aos seus próprios dados (documentos, PDFs, bancos de dados) para ele responder com base em informação real da sua empresa, e não só no que aprendeu no treinamento.
- **Agents** — permite criar agentes que não só respondem texto, mas executam ações: chamar APIs, consultar sistemas, executar tarefas em múltiplas etapas de forma autônoma.
- **Guardrails** — camada de segurança para filtrar conteúdo indesejado, tópicos proibidos, dados sensíveis (PII) etc. Essencial quando a aplicação vai para produção e vai lidar com usuários reais.
- **Flows** — ferramenta visual (baixo código) para orquestrar workflows de IA generativa, encadeando prompts, agentes, bases de conhecimento e guardrails sem precisar escrever tudo na mão.
- **Model Evaluation** — compara automaticamente o desempenho de diferentes modelos para o seu caso de uso específico, ajudando a escolher o melhor custo-benefício.
- **AgentCore** — plataforma mais recente focada em levar agentes complexos para produção com segurança e escala, independente do framework ou modelo usado.
- **Fine-tuning e customização** — dá para ajustar modelos com dados próprios quando o comportamento padrão não é suficiente.

---

## Exemplo bem básico

Nada mais simples do que mandar uma pergunta para um modelo via Bedrock usando o AWS SDK em Python (boto3):

```python
import boto3
import json

# Cliente do Bedrock Runtime (região onde o modelo está disponível)
client = boto3.client("bedrock-runtime", region_name="us-east-1")

response = client.invoke_model(
    modelId="anthropic.claude-3-5-sonnet-20240620-v1:0",
    body=json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 200,
        "messages": [
            {"role": "user", "content": "Explique o que é serverless em uma frase."}
        ]
    })
)

result = json.loads(response["body"].read())
print(result["content"][0]["text"])
```

É basicamente isso: você escolhe o `modelId`, monta o corpo da requisição no formato esperado pelo modelo e recebe a resposta. Simples assim — a complexidade toda (infraestrutura, escalabilidade, segurança) fica por conta da AWS.

---

## E o Workflow Studio / ASL, onde entram nisso?

Aqui vale um esclarecimento, porque é fácil confundir:

- **Workflow Studio** é uma ferramenta visual (drag-and-drop) do **AWS Step Functions**, o serviço de orquestração de workflows da AWS. Nele você monta um fluxo arrastando "caixinhas" que representam etapas — chamar uma Lambda, invocar o Bedrock, esperar uma condição, chamar uma API, etc. — sem precisar escrever tudo manualmente.
- **ASL (Amazon States Language)** é a linguagem por trás disso tudo: um formato baseado em JSON que descreve o "state machine" (máquina de estados) do seu workflow. Quando você desenha o fluxo no Workflow Studio, ele gera o ASL automaticamente por baixo dos panos — e você também pode editar o ASL direto, se preferir código a interface visual.

**Onde o Bedrock entra?** O Step Functions é frequentemente usado para orquestrar workflows que envolvem o Bedrock: por exemplo, um pipeline que recebe um documento, chama o Bedrock para resumir, chama de novo para classificar, salva o resultado num banco e dispara uma notificação — tudo isso definido como um workflow visual no Workflow Studio, com o ASL como "código-fonte" desse desenho.

Vale mencionar que o próprio Bedrock também tem sua ferramenta visual de orquestração equivalente, chamada **Bedrock Flows**, pensada especificamente para encadear componentes de IA generativa (prompts, agentes, knowledge bases, guardrails). Então, dependendo do caso:

- Se o workflow é **focado em IA generativa** (prompt → agente → base de conhecimento → guardrail), faz mais sentido usar **Bedrock Flows**.
- Se o workflow é **mais amplo**, envolvendo vários serviços da AWS além do Bedrock (Lambda, Fargate, APIs HTTP, etc.), o **Step Functions com Workflow Studio/ASL** é a ferramenta mais indicada.

---

## Resumindo

O Amazon Bedrock existe para tirar de você o trabalho pesado de infraestrutura de IA generativa, deixando você focar no que realmente importa: o problema que está tentando resolver. Ele te dá acesso a vários modelos, ferramentas para conectar dados, criar agentes, garantir segurança e orquestrar workflows — tudo dentro do ecossistema AWS.

Se você está começando, o caminho mais tranquilo costuma ser:
1. Testar modelos direto no console (playground) para entender qual serve melhor.
2. Rodar chamadas simples via SDK (como no exemplo acima).
3. Ir incrementando com Knowledge Bases, Guardrails e Agents conforme a aplicação cresce.

---

### Referências úteis
- [Documentação oficial do Amazon Bedrock](https://aws.amazon.com/bedrock/)
- [Amazon Bedrock Flows](https://aws.amazon.com/bedrock/)
- [AWS Step Functions – Workflow Studio](https://aws.amazon.com/step-functions/)
