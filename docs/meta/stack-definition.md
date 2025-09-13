# Definição Oficial da Stack

Componentes, contratos e padrões de integração do starter-kit-n8n. Todos os exemplos de endpoints são ilustrativos e devem ser ajustados ao ambiente (base URL, versão de API, credenciais).

## Componentes
- n8n: orquestração, integrações e automações.
- Kommo CRM: contatos, negócios (leads), atividades.
- WooCommerce: e-commerce (pedidos, produtos, clientes).
- Bling ERP: fiscal, estoque, pedidos, faturamento.
- Melhor Envio: cotações, etiquetas, rastreamento.
- Avisos API: notificações outbound (push/email/SMS/etc.).
- Supabase: database/telemetria/storage/realtime.

## Contratos de Dados (alto nível)
- Pedido: { id_externo, itens[], total, pagamento.status, cliente{id, email}, timestamps }
- Nota Fiscal: { pedido_id, chave_acesso, status, xml_url }
- Envio: { pedido_id, shipment_id, tracking_code, status }
- Contato (CRM): { id_externo, nome, email, telefone, origem }
- Notificação: { topico, destinatario, template, status }

## Fluxos Canônicos
1) Pedido criado (Woo) → Normalização → ERP (Bling) → NFe → Logística (Melhor Envio) → Aviso cliente.
2) Atualização CRM (Kommo) → Sincronização contatos/negócios → Avisos.
3) Telemetria → Supabase (execution_registry) → Relatórios/auto-aprendizado.

## Observabilidade e Segurança
- Execuções registradas com `run_id` (Supabase `execution_registry`).
- Segredos nas Credenciais do n8n; não logar PII/tokens.
- Validar assinaturas de webhooks (HMAC) quando aplicável.

---

## Kommo CRM

- Autenticação (exemplo): OAuth2 (Client ID/Secret) ou API Key por conta.
- Endpoints principais (exemplos):
  - GET/POST/PUT `/api/v4/contacts`
  - GET/POST/PUT `/api/v4/leads`
  - GET `/api/v4/events` (histórico)
- Webhooks (exemplos):
  - `contact_added`, `contact_updated`, `lead_added`, `lead_status_changed`
  - Configurar endpoint n8n (Webhook) com secret; validar assinatura se disponível.
- Estrutura de dados padrão (exemplo):
  - Contato: `{ id, name, custom_fields[], phones[], emails[], updated_at }`
  - Lead: `{ id, name, price, status_id, responsible_user, updated_at }`
- Nodes n8n recomendados:
  - `Webhook` (entrada de eventos)
  - `HTTP Request` (CRUD Kommo)
  - `Function` (normalização + idempotência)
- Tratamento de erros:
  - Retries exponenciais em 429/5xx; respeitar rate limit.
  - DLQ para payloads inválidos; registrar em Supabase.

---

## WooCommerce

- Autenticação: REST API Key (Consumer Key/Secret) por usuário/loja.
- Endpoints principais (exemplos):
  - `/wp-json/wc/v3/orders` (GET/POST/PUT)
  - `/wp-json/wc/v3/products` (GET/POST/PUT)
  - `/wp-json/wc/v3/customers` (GET/POST/PUT)
- Webhooks (exemplos):
  - `order.created`, `order.updated`, `product.updated`, `customer.created`
  - HMAC (X-WC-Webhook-Signature) — validar no node Webhook.
- Estrutura de dados padrão (exemplo):
  - Pedido: `{ id, status, total, line_items[], billing{}, shipping{}, date_created }`
  - Produto: `{ id, name, sku, price, stock_status, updated_at }`
  - Cliente: `{ id, email, first_name, last_name, meta_data[] }`
- Nodes n8n recomendados:
  - `Webhook` (eventos Woo)
  - `HTTP Request` (consulta/atualização)
  - `Function` (normalização e mapeamento para ERP/CRM)
- Tratamento de erros:
  - Retry 3x em 429/5xx; idempotência ao criar recursos externos.
  - DLQ e registro no Supabase.

---

## Bling ERP

- Autenticação: Token/API Key ou OAuth (dependendo da conta/versão de API). Ajustar conforme docs oficiais.
- Endpoints principais (exemplos):
  - `/api/pedidos` (criação/consulta de pedidos)
  - `/api/produtos` (cadastro/estoque)
  - `/api/nfe` (emissão/consulta de NFe)
- Webhooks: quando disponível, configurar para eventos de pedido/NFe. Se não houver, usar polling incremental por `updated_at`.
- Estrutura de dados padrão (exemplo):
  - Pedido ERP: `{ numero, cliente, itens[], total, situacao, referencia_externa }`
  - NFe: `{ chave_acesso, status, xml_url, danfe_url }`
- Nodes n8n recomendados:
  - `HTTP Request` (operações ERP)
  - `Function` (normalização e dedup keys)
  - `If/Wait` (controle assíncrono de emissão NFe)
- Tratamento de erros:
  - Respeitar rate limit; backoff exponencial.
  - Idempotency-Key ao criar pedidos; DLQ nas falhas fiscais.

---

## Melhor Envio

- Autenticação: Bearer Token (API Token).
- Endpoints principais (exemplos):
  - `/api/v2/quotations` (cotações)
  - `/api/v2/shipments` (criar/gerenciar etiquetas)
  - `/api/v2/trackings/{code}` (rastreio)
- Webhooks: se habilitados, configurar eventos de atualização de envio; caso contrário, polling periódico.
- Estrutura de dados padrão (exemplo):
  - Etiqueta/Envio: `{ id, tracking_code, carrier, status, price, created_at }`
  - Cotação: `{ service, price, deadline, carrier }`
- Nodes n8n recomendados:
  - `HTTP Request` (cotações/etiquetas/rastro)
  - `Function` (cache leve e normalização)
- Tratamento de erros:
  - Retry em 5xx; evitar repetições de etiqueta (idempotência por `order_id`).
  - Registrar `shipment_id` e `tracking_code` no Supabase.

---

## Avisos API

- Autenticação: Bearer/API Key via header (ex.: `Authorization: Bearer ...`).
- Endpoints principais (exemplos):
  - `POST /api/notifications/send` (envio)
  - `GET /api/notifications/templates` (listagem de templates)
- Webhooks: opcional para status de entrega (ex.: `delivery.updated`).
- Estrutura de dados padrão (exemplo):
  - Envio: `{ topic, recipient, template, payload, run_id }`
  - Resposta: `{ success, message, id }`
- Nodes n8n recomendados:
  - `HTTP Request` (envio e templates)
  - `Function` (seleção de template, merge de variáveis)
- Tratamento de erros:
  - Retry controlado para falhas temporárias; DLQ em falhas definitivas.
  - Correlação por `run_id`.

---

## Supabase

- Autenticação: Chave Anon/Service (REST) ou credencial Postgres para n8n.
- Schema recomendado (principais):
  - `execution_registry(id uuid pk, plan_id text, run_id text unique, workflow_name text, workflow_version text, started_at timestamptz, finished_at timestamptz, duration_ms int8, status text, nodes_executed int4, errors jsonb, inputs jsonb, outputs jsonb, owner text)`
  - `dead_letter_queue(id uuid pk, run_id text, source text, payload jsonb, error jsonb, created_at timestamptz default now())`
  - `integrations_state(id text pk, cursor text, last_sync timestamptz, mapping_version text)`
  - `shipments(id text pk, order_id text, tracking_code text, carrier text, status text, updated_at timestamptz)`
  - `invoices(id text pk, order_id text, chave_acesso text, status text, xml_url text, created_at timestamptz)`
- RLS: proteger PII; políticas permitindo somente serviço/servidor para tabelas de telemetria.
- Triggers: opcional para notificar via Realtime na inserção/atualização (dashboards).
- Realtime: canais para `execution_registry` e `dead_letter_queue`.

---

## Nodes Recomendados por Integração (Resumo)
- Kommo: Webhook, HTTP Request, Function
- WooCommerce: Webhook, HTTP Request, Function
- Bling: HTTP Request, Function, If/Wait
- Melhor Envio: HTTP Request, Function
- Avisos API: HTTP Request, Function
- Supabase: HTTP Request (REST) ou Postgres Node

## Tratamento de Erros Padrão
- Formato: `{ error: true, code, message, details? }` em nodes Function.
- Retries: 3x exponencial em 429/5xx; backoff com Wait quando necessário.
- Idempotência: cabeçalho `Idempotency-Key` ou chave determinística (`hash`).
- DLQ: inserir no Supabase com `run_id`, `source` e payload bruto.
