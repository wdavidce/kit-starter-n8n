# Bling ERP — Integration Patterns

## Auth Flow
- Token/API Key ou OAuth (dependendo da versão). Armazenar em Credenciais do n8n.

## Endpoints Principais (exemplos)
- `/api/pedidos` — criar/consultar pedidos
- `/api/produtos` — cadastrar/consultar produtos/estoque
- `/api/nfe` — emissão/consulta de notas fiscais

## Webhooks
- Se disponíveis, habilitar para mudanças de pedido/NFe; caso contrário, usar polling incremental por `updated_at`.

## Estrutura de Dados Padrão
- Pedido: `{ numero, cliente, itens[], total, situacao, referencia_externa }`
- NFe: `{ chave_acesso, status, xml_url, danfe_url }`

## Nodes n8n Recomendados
- HTTP Request (operações ERP)
- Function (normalização, geração de `Idempotency-Key`)
- If/Wait (controle de fluxos assíncronos)

## Erros
- Backoff exponencial em 429/5xx; respeitar rate limit
- Idempotência: `Idempotency-Key` ao criar pedidos
- DLQ/Supabase para falhas fiscais

