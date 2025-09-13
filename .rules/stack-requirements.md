---
alwaysApply: true
description: Requisitos de Stack Oficial - Escopo mínimo obrigatório para projetos starter-kit-n8n
---

# 🎯 Requisitos de Stack Oficial - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Kommo CRM** → Origem/destino de contatos, negócios e atividades
- **WooCommerce E-commerce** → Produtos, pedidos, clientes, webhooks comerciais
- **Bling ERP** → Emissão NFe, estoque, faturamento (referência fiscal primária)
- **Melhor Envio Logística** → Cotações, fretes, etiquetas, rastreamento
- **Avisos API Notificações** → E-mail/SMS/WhatsApp/Push padronizado
- **Supabase Database** → Dados, auditoria, telemetria, storage, Realtime
- **n8n Orquestração** → Fluxos, integração e automação

- **Autenticação segura** → Credenciais no n8n, nunca em variáveis de nodes
- **Versionamento semântico** → Workflows com `version` no nome e metadados
- **Observabilidade total** → Registrar execuções no Supabase (execution-registry)
- **Idempotência garantida** → Chave de deduplicação em integrações CRUD
- **Reprocessamento robusto** → Retry exponencial + DLQ para falhas

## ❌ PROIBIDO - Nunca Use
- Credenciais hardcoded em nodes → Use credenciais do n8n
- Workflows sem versionamento → Dificulta manutenção e rollback
- Execuções sem registro → Impossibilita auditoria e debug
- Operações sem idempotência → Causa duplicações e inconsistências
- Falhas sem retry → Perde dados por erros temporários

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Configurar Webhooks e Eventos
- **WooCommerce → n8n Webhook** → Pedidos criados/atualizados, status pago/cancelado
- **Kommo → n8n Webhook** → Contatos/negócios criados/atualizados, mudanças de estágio  
- **Bling → n8n Polling/Webhook** → Webhook quando disponível, senão polling incremental
- **Melhor Envio → n8n Polling** → Rastreamento por código/ID
- **Avisos API → HTTP** → Endpoint unificado para notificações com template

- **Assinatura de webhooks** → Validar HMAC/secret (WooCommerce, Kommo)
- **Sanitização obrigatória** → Validar schemas no node Function/Code (Zod)
- **Proteção PII** → Mascarar dados sensíveis em logs e registros

### 3️⃣ Definir Tópicos de Dados Mínimos
- **Contato** → id_externo, nome, email, telefone, origem
- **Pedido** → id_pedido, itens, valores, status pagamento, cliente
- **Logística** → etiqueta, transportadora, código rastreio, status
- **Fiscal** → NFe, status, chave acesso, série, data

## 📋 CHECKLIST - Validação
- [ ] Webhooks configurados e validados (assinatura/HMAC)
- [ ] Tabelas Supabase criadas: `execution_registry`, `dead_letter_queue`, `integrations_state`
- [ ] Mapeamentos de campos entre plataformas documentados
- [ ] Políticas de retry e idempotência implementadas
- [ ] Rastreabilidade ponta-a-ponta (pedido → ERP → logística → notificação)

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Workflow com Padrão
```json
{
  "name": "WooCommerce-to-Bling-v1.2.0",
  "version": "1.2.0",
  "metadata": {
    "idempotency": "enabled",
    "observability": "supabase",
    "retry_policy": "exponential"
  }
}
```

### ❌ INCORRETO - Workflow Sem Padrão
```json
{
  "name": "woo-integration",
  "nodes": [
    {
      "credentials": {
        "api_key": "sk-1234567890abcdef"
      }
    }
  ]
}
```

