# Kommo CRM — Integration Patterns

## Auth Flow
- Preferir OAuth2 (Client ID/Secret); guardar em Credenciais n8n.
- Renovação automática de tokens; armazenar refresh tokens com segurança.

## Endpoints Principais (exemplos)
- GET/POST/PUT `/api/v4/contacts`
- GET/POST/PUT `/api/v4/leads`
- GET `/api/v4/events`

## Webhooks
- Eventos: `contact_added`, `contact_updated`, `lead_added`, `lead_status_changed`.
- Validar assinatura (se disponível). Rejeitar payloads sem assinatura/expirados.

## Estrutura de Dados Padrão
- Contato: `{ id, name, phones[], emails[], custom_fields[], updated_at }`
- Lead: `{ id, name, price, status_id, responsible_user, updated_at }`

## Nodes n8n Recomendados
- Webhook (entrada de eventos)
- HTTP Request (CRUD)
- Function (normalização, idempotência)

## Erros
- Retry em 429/5xx (backoff exponencial)
- DLQ no Supabase com `run_id` e payload bruto
- Idempotência por `hash(tipo+id+acao+v1)`

