---
alwaysApply: true
description: Padrões de Integração - Práticos para Kommo, WooCommerce, Bling, Melhor Envio, Avisos API e Supabase
---

# 🎯 Padrões de Integração - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Kommo CRM** → OAuth2/API Key, webhooks via node Webhook, leitura incremental
- **WooCommerce E-commerce** → HMAC validation, paginação respeitosa, mapeamento ERP
- **Bling ERP** → Modelo assíncrono, backoff exponencial, referência externa
- **Melhor Envio Logística** → Cache 5-15min, persistir shipment_id, polling 24-72h
- **Avisos API Notificações** → Templates com variáveis, DLQ para falhas
- **Supabase Database** → RLS policies, tabelas padronizadas, Realtime opcional

## ❌ PROIBIDO - Nunca Use
- Autenticação sem validação → Credenciais expostas e vulnerabilidades
- Webhooks sem HMAC → Dados não autenticados e falsificados
- Polling sem rate limit → Bloqueio de API e custos excessivos
- Cache infinito → Dados desatualizados e inconsistências
- Logs com tokens → Vazamento de credenciais em logs
- PII sem mascaramento → Violação de privacidade e LGPD

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Configurar Autenticação
- **Kommo** → OAuth2 ou API Key conforme conta, armazenar em credenciais n8n
- **WooCommerce** → Consumer Key/Secret, validar HMAC em webhooks
- **Bling** → API Key com rate limit, usar backoff exponencial
- **Melhor Envio** → Token Bearer, respeitar limites da API

### 2️⃣ Implementar Webhooks
- **Validação HMAC** → Sempre verificar assinatura de webhooks
- **Node Webhook** → Configurar endpoints específicos por integração  
- **Tratamento de erro** → DLQ para falhas, retry com backoff

### 3️⃣ Gerenciar Estado
- **Leitura incremental** → `updated_at` + `integrations_state`
- **Cache inteligente** → 5-15min para cotações, persistir em Supabase
- **Idempotência** → `entity_id` + ação para evitar duplicatas

### 4️⃣ Cross-cutting Concerns
- **Normalização** → Nodes Function padronizam shapes entre plataformas
- **Observabilidade** → Correlacionar `run_id` em todas as chamadas
- **Segurança** → Mascarar PII, nunca logar tokens/segredos

## 📋 CHECKLIST - Validação
- [ ] Autenticação configurada com credenciais n8n
- [ ] Webhooks com validação HMAC implementados
- [ ] Rate limits respeitados com backoff exponencial
- [ ] Cache configurado com TTL apropriado
- [ ] Estado incremental mantido no Supabase
- [ ] Idempotência implementada para operações CRUD
- [ ] PII mascarado em logs e registros
- [ ] DLQ configurado para tratamento de falhas

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Integração Kommo
```json
{
  "name": "HTTP - Kommo - Get Leads [idempotent]",
  "parameters": {
    "authentication": "kommo_oauth2",
    "url": "https://{{$credentials.subdomain}}.kommo.com/api/v4/leads",
    "options": {
      "timeout": 20000,
      "retry": {
        "count": 3,
        "backoff": "exponential"
      }
    }
  }
}
```

### ❌ INCORRETO - Integração sem padrão
```json
{
  "name": "get-leads", 
  "parameters": {
    "url": "https://mycrm.kommo.com/api/v4/leads",
    "headers": {
      "Authorization": "Bearer abc123"
    }
  }
}
```

