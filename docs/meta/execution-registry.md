# Registro de Execuções (Execution Registry)

Sistema para rastrear execuções de workflows. Use este template para padronizar.

## Esquema Sugerido (Supabase)
- Tabela: `execution_registry`
- Colunas principais:
  - `id` UUID (PK)
  - `plan_id` TEXT
  - `run_id` TEXT (único por execução)
  - `workflow_name` TEXT
  - `workflow_version` TEXT
  - `started_at` TIMESTAMPTZ
  - `finished_at` TIMESTAMPTZ
  - `duration_ms` INT8
  - `status` TEXT CHECK IN ('success','failed','partial')
  - `nodes_executed` INT4
  - `errors` JSONB NULL
  - `inputs` JSONB NULL
  - `outputs` JSONB NULL
  - `owner` TEXT NULL

## Template (preencher por execução)
```yaml
plan_id: Plan-001
run_id: 2025-09-12T13:00:00Z-abc123
workflow_name: "Pedidos - Woo → ERP → Avisos"
workflow_version: "1.0.0"
started_at: "2025-09-12T13:00:00Z"
finished_at: "2025-09-12T13:00:17Z"
duration_ms: 17000
status: success
nodes_executed: 9
errors: []
inputs:
  webhook:
    event: "order.created"
    order_id: 12345
outputs:
  erp:
    pedido_id: 12345
    nfe_status: "autorizada"
  avisos:
    enviado: true
owner: "operacao@exemplo.com"
```

## Exemplo Preenchido (Plan-001)
```json
{
  "plan_id": "Plan-001",
  "run_id": "2025-09-12T13:00:00Z-abc123",
  "workflow_name": "Pedidos - Woo → ERP → Avisos",
  "workflow_version": "1.0.0",
  "started_at": "2025-09-12T13:00:00Z",
  "finished_at": "2025-09-12T13:00:17Z",
  "duration_ms": 17000,
  "status": "success",
  "nodes_executed": 9,
  "errors": [],
  "inputs": {"webhook": {"event": "order.created", "order_id": 12345}},
  "outputs": {"erp": {"pedido_id": 12345, "nfe_status": "autorizada"}, "avisos": {"enviado": true}},
  "owner": "operacao@exemplo.com"
}
```

## Exemplo Preenchido (Plan-ECOM-001)
```json
{
  "plan_id": "plan-ecom-001",
  "run_id": "2025-09-12T14:30:00Z-ecom01",
  "workflow_name": "Woo → Bling → NFe → Melhor Envio → Avisos",
  "workflow_version": "1.0.0",
  "started_at": "2025-09-12T14:30:00Z",
  "finished_at": "2025-09-12T14:30:35Z",
  "duration_ms": 35000,
  "status": "success",
  "nodes_executed": 12,
  "errors": [],
  "inputs": {"webhook": {"event": "order.created", "order_id": 98765}},
  "outputs": {
    "erp": {"pedido_numero": "B-102938", "nfe_status": "autorizada"},
    "logistica": {"shipment_id": "ME-ABC123", "tracking_code": "TRK123456"},
    "avisos": {"enviado": true}
  },
  "owner": "orquestrador@exemplo.com"
}
```

## Boas Práticas
- Registrar sempre, inclusive falhas parciais.
- Usar o mesmo `run_id` em logs/headers para correlação.
- Evitar payloads enormes; guardar referências (IDs) quando possível.
