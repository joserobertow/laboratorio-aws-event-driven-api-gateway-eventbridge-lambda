# Laboratório AWS — Arquitetura Orientada a Eventos (API Gateway + EventBridge + Lambda)

Projeto de aprendizado prático sobre **arquitetura orientada a eventos (EDA)** na AWS, conectando **Amazon API Gateway**, **Amazon EventBridge** e **AWS Lambda**. O laboratório mostra como publicar eventos por uma API HTTP, rotear mensagens com regras no barramento de eventos e acionar funções Lambda de forma desacoplada.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras, com apoio em pesquisa de documentação oficial e materiais públicos de referência, sem reproduzir texto protegido do material original. Nenhuma credencial, ID de conta ou identificador sensível é publicado aqui.

## Objetivos

- Expor uma API HTTP no **API Gateway** para receber requisições da aplicação.
- Publicar eventos no **EventBridge** usando integração direta (PutEvents).
- Criar um **event bus** e regras com padrões de evento (*event patterns*) para filtrar/rotear mensagens.
- Acionar funções **Lambda** como alvos das regras para processar cada tipo de evento.
- Entender o fluxo de desacoplamento: produtor não conhece os consumidores.
- (Extensão comum do lab) Encadear eventos e retornar atualizações ao cliente via WebSocket.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Event-Driven Architecture (EDA)** | Comunicação assíncrona por eventos, com baixo acoplamento |
| **Amazon EventBridge** | Event bus, regras, padrões de evento e roteamento para alvos |
| **Amazon API Gateway (HTTP API)** | Endpoint HTTP integrado ao EventBridge (ação `PutEvents`) |
| **AWS Lambda** | Funções serverless como consumidores/alvos das regras |
| **Event pattern** | Filtro JSON (ex.: `detail-type`/campos do evento) para direcionar ao alvo certo |
| **Desacoplamento** | Produtor publica evento sem depender diretamente dos consumidores |

## Cenário

Uma aplicação precisa disparar ações diferentes conforme o tipo de evento (por exemplo, etapas de um fluxo de pedido). Em vez de chamar cada serviço de forma síncrona, a API publica um evento no barramento; o EventBridge avalia as regras e invoca apenas as funções Lambda que correspondem ao padrão daquele evento. Isso facilita escalar, adicionar novos consumidores e isolar falhas.

## Arquitetura

![Arquitetura orientada a eventos com API Gateway, EventBridge e Lambda](images/arquitetura-event-driven-eventbridge.svg)

Fluxo resumido:

1. O cliente envia uma requisição HTTP para o **API Gateway**.
2. O API Gateway encaminha o evento ao **EventBridge** (integração `PutEvents` no event bus).
3. O **EventBridge** avalia as **regras** (event patterns) no barramento.
4. Cada regra que corresponde ao evento dispara seu **alvo** (uma função **Lambda** específica).
5. A função processa o evento; em fluxos encadeados, pode publicar novos eventos no barramento para a próxima etapa.

## Passo a passo (resumo da prática)

### 1) Funções Lambda (consumidores)

1. Criar as funções Lambda que irão processar os eventos (uma por tipo/etapa do fluxo).
2. Definir permissões para que o EventBridge possa invocar as funções (`lambda:InvokeFunction` via permissão do serviço/regra).

### 2) Event bus e regras no EventBridge

1. Criar um **event bus** customizado (ex.: barramento do lab).
2. Criar **regras** associadas ao bus, cada uma com um **event pattern** (JSON) filtrando o tipo de evento (ex.: campo `detail-type` ou atributo em `detail`).
3. Definir o **alvo** (*target*) de cada regra como a função Lambda correspondente.
4. (Opcional) Configurar uma regra com múltiplos alvos/padrões para demonstrar fan-out.

Exemplo de padrão de evento (ilustrativo):

```json
{
  "detail-type": ["order.created"]
}
```

### 3) API Gateway (produtor)

1. Criar uma **HTTP API** no API Gateway.
2. Criar rota (ex.: `POST`) com integração do tipo **Amazon EventBridge / PutEvents**.
3. Mapear os campos da requisição para o evento (ex.: `Detail`, `DetailType`, `Source`, `EventBusName`).
4. Usar uma role de execução que permita `events:PutEvents` no barramento.
5. Implantar a API e obter a URL de invocação.

### 4) Teste do fluxo

1. Enviar uma requisição POST para a rota da API com o payload do evento.
2. Confirmar no EventBridge/CloudWatch Logs que a regra correspondeu e a Lambda foi invocada.
3. Variar o tipo de evento para validar que cada regra roteia para a função correta.

### 5) (Opcional) Retorno em tempo real

- Usar uma API WebSocket (API Gateway) + Lambda para notificar o cliente conforme os eventos são processados (padrão usado em workshops de EDA).

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Requisição à API | Resposta de sucesso do PutEvents (evento aceito) |
| Regra do EventBridge | Evento corresponde ao pattern configurado |
| Lambda alvo | Invocação registrada em logs e lógica executada |
| Desacoplamento | Novos consumidores podem ser adicionados com novas regras, sem mudar o produtor |

## Boas práticas

- Usar **event bus** separado por domínio/aplicação (não depender só do bus default para eventos customizados).
- Definir padrões de evento específicos para evitar correspondências acidentais.
- Aplicar **menor privilégio** na role do API Gateway (apenas `PutEvents` no bus necessário) e nas roles das Lambdas.
- Configurar **DLQ/retry** e idempotência nos consumidores (entrega pode ser *at-least-once*).
- Registrar logs/métricas (CloudWatch) para rastrear falhas de roteamento/invocação.
- Versionar/validar esquema de eventos (Schema Registry) em cenários maiores.

## Limpeza

Em conta própria:

1. Remover regras/targets e o event bus customizado no EventBridge.
2. Excluir a API (HTTP/WebSocket) no API Gateway.
3. Excluir funções Lambda e logs do CloudWatch.
4. Remover roles/policies IAM criadas para o lab.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-event-driven-eventbridge.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, com base na prática e em pesquisa de documentação/material público de referência, sem reproduzir conteúdo protegido do material original.

Referências consultadas (públicas):
- Documentação AWS — Amazon EventBridge: https://docs.aws.amazon.com/eventbridge/
- Documentação AWS — API Gateway (integração com EventBridge/PutEvents): https://docs.aws.amazon.com/apigateway/
- Documentação AWS — AWS Lambda: https://docs.aws.amazon.com/lambda/
- Guia de arquitetura orientada a eventos (AWS): https://aws.amazon.com/event-driven-architecture/

---

**Data da atividade:** 08 de outubro de 2026.
