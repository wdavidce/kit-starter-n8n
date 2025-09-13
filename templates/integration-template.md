---
alwaysApply: true
description: Template de Integração - Modelo padrão para documentar integrações com APIs externas
---

# 🎯 Template de Integração - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Identificação clara** → Nome, responsável e versão da integração
- **Authentication patterns** → Tipo, credenciais e rotação definidos
- **Webhook configuration** → Endpoints, segurança HMAC e payloads
- **Rate limiting** → Limites respeitados com backoff exponencial
- **Idempotência** → Chaves determinísticas para operações seguras
- **Error handling** → Estrutura padronizada de erros
- **Monitoring** → SLA, alertas e métricas definidas

## ❌ PROIBIDO - Nunca Use

- Credenciais hardcoded → Usar sempre credenciais n8n
- Webhooks sem HMAC → Dados não autenticados
- Polling sem rate limit → Bloqueio de API
- Erros sem estrutura → Dificulta debug e logs
- Mapeamentos sem documentação → Impossibilita manutenção

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Identificação e Configuração Base

#### **Identificação**
- **Integração**: <Kommo | WooCommerce | Bling | Melhor Envio | Avisos API | Supabase>
- **Responsável**: <nome/email>
- **Versão**: 1.0.0

#### **Visão Geral**
- **Objetivo da integração**: [Descrever propósito principal]
- **Entidades principais**: (ex.: pedido, contato, envio)
- **Fluxos relacionados**: (workflows que utilizam esta integração)

### 2️⃣ Authentication Patterns

#### **Configuração de Autenticação**
- **Tipo**: <API Key | OAuth2 | Basic | JWT>
- **Local de configuração**: Credenciais do n8n (nome: <CredentialName>)
- **Escopos/Permissões**: [Listar permissões necessárias]
- **Rotação de chaves**: <processo de renovação>

### 3️⃣ Webhook Configuration

#### **Configuração de Webhooks**
- **Suportado**: <sim/não>
- **Endpoint n8n (path)**: `/webhook-path`
- **Secret/HMAC**: <sim/não> — header: <nome>, algoritmo: <sha256/...>
- **Exemplo de payload** (resumo):
```json
{
  "event": "<event>",
  "id": "<id>",
  "updated_at": "<timestamp>"
}
```

### 4️⃣ Endpoints e Configuração HTTP

#### **Endpoints Usados (HTTP)**
| Método | URL | Propósito | Rate limit | Comentários |
|--------|-----|----------|-----------|-------------|
| GET | <base>/... | listar | 60/min | paginação page/per_page |
| POST | <base>/... | criar | 30/min | Idempotency-Key |

#### **Configuração de Idempotência**
- **Chave determinística**: `hash(<tipo> + <id> + <ação> + v1)`
- **Cabeçalho**: `Idempotency-Key` (ou `X-Idempotency-Key` personalizado)

### 5️⃣ Mapeamento e Tratamento

#### **Mapeamento de Campos** (alto nível)
| Origem | Campo | Destino | Observações |
|--------|-------|---------|------------|
| <src> | <campo> | <dst> | <obs> |

#### **Tratamento de Erros**
- **Padrão resposta erro**: `{ error: true, code, message, details? }`
- **Retries**: 3x exponencial em 429/5xx
- **DLQ**: inserir payload de entrada + metadados
- **Alertas**: via Avisos API (tópico `integracao_erro`)

### 6️⃣ Estado e Observabilidade

#### **Estado e Cursores**
- **Tabela `integrations_state`**: cursor de paginação, `last_sync`, versão do mapeamento

#### **Observabilidade**
- **Registrar execuções**: em `execution_registry` com `run_id`
- **Métricas**: taxa sucesso, p95, top erros

## 📋 CHECKLIST - Validação

- [ ] Frontmatter com alwaysApply: true presente
- [ ] Emojis visuais em todos os títulos principais
- [ ] **Identificação completa** documentada
- [ ] **Authentication patterns** configurados
- [ ] **Webhook configuration** implementada (se aplicável)
- [ ] **Endpoints HTTP** mapeados com rate limits
- [ ] **Idempotência** configurada adequadamente
- [ ] **Mapeamento de campos** documentado
- [ ] **Tratamento de erros** estruturado
- [ ] **Estado e cursores** configurados
- [ ] **Observabilidade** implementada
- [ ] **Credenciais** criadas no n8n
- [ ] **Webhook com HMAC** validado (se aplicável)
- [ ] **Paginação e rate limit** implementados
- [ ] **Retry automático** configurado
- [ ] **Registro em Supabase** funcionando

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Integração Bem Estruturada

#### **Identificação Clara**
- **Integração**: WooCommerce E-commerce
- **Responsável**: João Silva (joao@empresa.com)
- **Versão**: 1.0.0

#### **Authentication Bem Configurada**
- **Tipo**: Consumer Key/Secret (OAuth1)
- **Local**: Credenciais n8n (nome: `WooCommerce_Prod`)
- **Escopos**: read, write (orders, products)
- **Rotação**: Trimestral via painel admin

#### **Webhook Seguro**
- **Suportado**: Sim
- **Endpoint**: `/webhook/woo/order-created`
- **HMAC**: Sim — header: `X-WC-Webhook-Signature`, sha256
- **Payload exemplo**:
```json
{
  "event": "order.created",
  "order_id": "12345",
  "total": "99.90",
  "customer_email": "cliente@email.com",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### ❌ INCORRETO - Integração Mal Estruturada

#### **Problemas Identificados**
- ❌ **Identificação incompleta** (sem responsável, versão)
- ❌ **Credenciais hardcoded** no código
- ❌ **Webhook sem HMAC** (dados não verificados)
- ❌ **Rate limit ignorado** (risco de bloqueio)
- ❌ **Sem tratamento de erro** estruturado
- ❌ **Mapeamento não documentado** (manutenção impossível)

**RESULTADO ESPERADO**: Qualquer IA que ler este documento criará integrações seguras, documentadas e observáveis automaticamente.

