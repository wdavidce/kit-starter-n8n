---
alwaysApply: true
description: Especificações de Nodes n8n - Padrões para criação, manutenção e documentação de nodes
---

# 🎯 Especificações de Nodes n8n - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Convenção de nome padrão** → `Categoria - Ação - Contexto` (ex: `HTTP - WooCommerce - Get Order`)
- **Tags funcionais obrigatórias** → `[idempotent]`, `[retry]`, `[critical]` entre colchetes
- **Inputs documentados** → Declarar campos esperados e tipos no node
- **Outputs padronizados** → Documentar shape JSON em comentário ou node Set
- **Erros estruturados** → Formato `{ error: true, code, message, details? }`

## ❌ PROIBIDO - Nunca Use
- Nomes genéricos sem contexto → Impossibilita identificação rápida
- Nodes sem documentação → Dificulta manutenção e debug  
- Erros sem estrutura → Complica tratamento e logs
- Secrets hardcoded → Vazamento de credenciais
- Timeouts infinitos → Travamento de workflows

## 🔧 COMO FAZER - Step by Step

### 1️⃣ HTTP Request Nodes
- **Timeout máximo 20s** → Retries 3 (exponencial) quando seguro
- **Header Idempotency-Key** → Quando API suportar, senão `X-Idempotency-Key`
- **Paginação completa** → Laço com `next_page`/`page` até esgotar

### 2️⃣ Function/Code Nodes  
- **Validação obrigatória** → Payloads com Zod, erros com `code` e `message`
- **Sem secrets** → Usar `getNodeParameter`/credenciais
- **Pureza funcional** → Efeitos explícitos quando necessário

### 3️⃣ Set/If/Switch/Merge Nodes
- **Legibilidade total** → Documentar no campo `notes`
- **Fluxo claro** → Facilitar compreensão visual

### 4️⃣ Wait/Rate Limit Nodes
- **Respeitar limites API** → Usar `Wait` para backoff

### 5️⃣ Idempotência e Estado
- **Chaves determinísticas** → `hash(entidade_tipo + entidade_id + ação + versão)`
- **Persistir execuções** → `execution_registry` (Supabase), pular duplicatas
- **Manter estado** → `integrations_state` para cursores e `updated_at`

### 6️⃣ Logs e Telemetria
- **Registro consolidado** → Enviar ao final (ou em erros) para Supabase
- **Campos mínimos** → `plan_id`, `run_id`, `workflow`, `status`, `duration_ms`, `nodes_executed`, `errors`

## 📋 CHECKLIST - Validação
- [ ] Nome segue padrão `Categoria - Ação - Contexto`
- [ ] Tags funcionais aplicadas quando necessário
- [ ] Inputs e outputs documentados
- [ ] Erros estruturados implementados
- [ ] Timeouts e retries configurados
- [ ] Secrets via credenciais (não hardcoded)
- [ ] Idempotência configurada onde necessário
- [ ] Telemetria para Supabase implementada

## 🚀 EXEMPLOS PRÁTICOS

```ts
// ✅ CORRETO - Normalização com idempotência
import { createHash } from 'crypto';

interface PedidoIn {
  id: string; total: number; cliente: { nome: string; email?: string };
}
interface PedidoOut {
  pedido_id: string; valor_total: number; cliente_nome: string; 
  cliente_email?: string; dedup_key: string;
}

function dedupKey(p: PedidoIn) {
  return createHash('sha1').update(`pedido:${p.id}:v1`).digest('hex');
}

return items.map(i => {
  const p = i.json as PedidoIn;
  const out: PedidoOut = {
    pedido_id: p.id,
    valor_total: p.total,
    cliente_nome: p.cliente?.nome ?? '',
    cliente_email: p.cliente?.email,
    dedup_key: dedupKey(p)
  };
  return { json: out };
});
```

### ❌ INCORRETO - Node sem padrão
```ts
// ❌ INCORRETO - Sem tipagem nem idempotência
const data = items[0].json;
return [{
  json: {
    id: data.id,
    total: data.total,
    customer: data.billing.first_name
  }
}];
```

