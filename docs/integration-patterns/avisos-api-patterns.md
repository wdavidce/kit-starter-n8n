# Avisos API — Integration Patterns

## Auth Flow
- Bearer/API Key via header `Authorization: Bearer <token>`.

## Endpoints Principais (exemplos)
- `POST /api/notifications/send` — enviar notificação
- `GET /api/notifications/templates` — listar templates

## Webhooks
- Opcional: `delivery.updated` para status de entrega/abertura.

## Estrutura de Dados Padrão
- Envio: `{ topic, recipient, template, payload, run_id }`
- Resposta: `{ success, message, id }`

## Nodes n8n Recomendados
- HTTP Request (envio e templates)
- Function (seleção de template, merge de variáveis)

## Erros
- Retry controlado; DLQ para falhas definitivas
- Correlação por `run_id` e logs estruturados

