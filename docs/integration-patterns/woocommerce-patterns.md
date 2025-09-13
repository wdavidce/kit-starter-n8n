# WooCommerce — Integration Patterns

## Auth Flow
- REST API Key (Consumer Key/Secret) com permissões de leitura/escrita.
- Enviar por Basic Auth ou query conforme configuração segura (preferir header básica/https).

## Endpoints Principais (exemplos)
- `/wp-json/wc/v3/orders` (GET/POST/PUT)
- `/wp-json/wc/v3/products` (GET/POST/PUT)
- `/wp-json/wc/v3/customers` (GET/POST/PUT)

## Webhooks
- Eventos: `order.created`, `order.updated`, `product.updated`, `customer.created`.
- Assinatura: `X-WC-Webhook-Signature` — validar HMAC no node Webhook.

## Estrutura de Dados Padrão
- Pedido: `{ id, status, total, line_items[], billing{}, shipping{}, date_created }`
- Produto: `{ id, name, sku, price, stock_status, updated_at }`
- Cliente: `{ id, email, first_name, last_name, meta_data[] }`

## Nodes n8n Recomendados
- Webhook (eventos Woo)
- HTTP Request (REST)
- Function (normalização)

## Erros
- Retry 3x em 429/5xx; respeitar rate limit
- DLQ no Supabase; idempotência ao criar em sistemas externos

