# Supabase — Integration Patterns

## Auth Flow
- REST: usar URL do projeto + Anon/Service Key (preferir Service para tarefas servidoras).
- Postgres: usar credencial dedicada (n8n Postgres Node) com permissões mínimas.

## Tabelas Recomendadas
- `execution_registry` — telemetria de execuções
- `dead_letter_queue` — falhas definitivas
- `integrations_state` — cursores/versões
- `shipments`, `invoices` — dados operacionais de logística/fiscal

## Triggers/Releis
- Triggers para auditoria e para Realtime (opcional) em `execution_registry`/`dead_letter_queue`.

## Realtime
- Canais para dashboards e monitoramento (opcional).

## Nodes n8n Recomendados
- HTTP Request (REST) com `apikey` header
- Postgres (queries parametrizadas)
- Function (transformações e validações)

## Erros
- Sanitizar dados e mascarar PII
- Re-tentativas em falhas de rede temporárias
- Validar schemas antes de inserir

