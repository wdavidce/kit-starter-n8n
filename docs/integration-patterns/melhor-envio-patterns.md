# Melhor Envio — Integration Patterns

## Auth Flow
- Bearer Token (API Token) nas Credenciais do n8n.

## Endpoints Principais (exemplos)
- `/api/v2/quotations` — cotações
- `/api/v2/shipments` — criar/gerenciar etiquetas
- `/api/v2/trackings/{code}` — rastreamento

## Webhooks
- Se habilitados, consumir eventos de atualização de envio. Alternativa: polling periódico.

## Estrutura de Dados Padrão
- Etiqueta/Envio: `{ id, tracking_code, carrier, status, price, created_at }`
- Cotação: `{ service, price, deadline, carrier }`

## Nodes n8n Recomendados
- HTTP Request (cotações, etiquetas, rastreio)
- Function (cache leve, normalização)

## Erros
- Retry em 5xx; controlar duplicidade de etiquetas por `order_id`
- Registrar `shipment_id`/`tracking_code` no Supabase

