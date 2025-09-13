---
alwaysApply: true
description: Backend API Endpoint Guide - Implementação de endpoints seguros para n8n workflows
---

# 🎯 Backend API Endpoint Guide - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **n8n Webhook/HTTP Trigger** → Endpoints para receber dados de sistemas externos
- **Function/Code nodes** → Validação server-side com Zod schemas
- **Credenciais n8n** → Autenticação segura sem hardcode
- **HTTP Request nodes** → Integração com Supabase e APIs externas
- **Error handling estruturado** → Set/Function nodes para tratamento padronizado
- **Rate limiting** → Proteção contra abuse e DDoS
- **Logs seguros** → Sem exposição de dados sensíveis

## ❌ PROIBIDO - Nunca Use

- Credenciais hardcoded → Usar credenciais do n8n sempre
- Endpoints sem validação → Vulnerabilidades de injection
- Logs com dados sensíveis → Violação de privacidade
- Timeouts infinitos → Travamento de workflows
- Responses sem estrutura → Dificulta integração

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Configuração de Endpoints N8N

#### **Webhook Configuration**
- **Node**: Webhook Trigger
- **Path**: `/api/[integration]/[action]`
- **Method**: GET, POST, PUT, DELETE conforme necessário
- **Authentication**: HMAC validation quando possível

### 2️⃣ Validação e Autenticação

#### **Function/Code Node para Validação**
```javascript
// n8n Function Node - Validação de entrada
const { z } = require('zod');

const schema = z.object({
  pedido_id: z.string().min(1),
  cliente_email: z.string().email(),
  valor_total: z.number().positive()
});

const validationResult = schema.safeParse($input.all()[0].json);

if (!validationResult.success) {
  return [{
    json: {
      error: true,
      code: 'VALIDATION_FAILED',
      message: 'Dados inválidos',
      details: validationResult.error.errors
    }
  }];
}

return [{ json: validationResult.data }];
```

#### **Autenticação via Credenciais N8N**
- **Setup**: Configurar credenciais no n8n (API Key, OAuth2, etc.)
- **Uso**: Referenciar credenciais em HTTP Request nodes
- **Validação**: Verificar tokens/assinaturas em Function nodes

### 3️⃣ Integração com Supabase

#### **HTTP Request Node para Supabase**
- **URL**: `{{$credentials.supabase.host}}/rest/v1/[table]`
- **Headers**: 
  - `Authorization: Bearer {{$credentials.supabase.anon_key}}`
  - `apikey: {{$credentials.supabase.anon_key}}`
  - `Content-Type: application/json`

#### **CRUD Operations Pattern**
```javascript
// Function Node - Preparar dados para Supabase
const dados = $input.all()[0].json;

const supabasePayload = {
  pedido_id: dados.id,
  cliente_nome: dados.cliente?.nome || '',
  valor_total: parseFloat(dados.total),
  created_at: new Date().toISOString(),
  // RLS automaticamente aplicado
};

return [{ json: supabasePayload }];
```

### 4️⃣ Error Handling Estruturado

#### **Set Node para Padronizar Errors**
```json
{
  "error": true,
  "code": "{{$node['Function'].json.code || 'UNKNOWN_ERROR'}}",
  "message": "{{$node['Function'].json.message || 'Erro interno'}}",
  "details": "{{$node['Function'].json.details || {}}}",
  "timestamp": "{{new Date().toISOString()}}",
  "workflow": "{{$workflow.name}}",
  "run_id": "{{$runId}}"
}
```

#### **Response Format Padrão**
```javascript
// Success Response
{
  success: true,
  data: result,
  message: 'Operação realizada com sucesso',
  timestamp: new Date().toISOString()
}

// Error Response  
{
  error: true,
  code: 'ERROR_CODE',
  message: 'Mensagem amigável',
  details: {}, // opcional
  timestamp: new Date().toISOString()
}
```

## 📋 CHECKLIST - Validação

- [ ] **Webhook/HTTP Trigger** configurado com path correto
- [ ] **Function/Code nodes** implementam validação Zod
- [ ] **Credenciais n8n** configuradas (não hardcoded)
- [ ] **HTTP Request nodes** para Supabase funcionando
- [ ] **Error handling** estruturado com Set nodes
- [ ] **Rate limiting** implementado quando necessário
- [ ] **Response format** padronizado
- [ ] **Logs seguros** sem dados sensíveis
- [ ] **Timeout** configurado (máximo 30s)
- [ ] **Retry logic** implementado para failures temporárias
- [ ] **HMAC validation** implementada para webhooks
- [ ] **RLS policies** aplicadas no Supabase

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Endpoint n8n Completo

#### **Webhook Trigger Setup**
```json
{
  "node": "Webhook",
  "type": "webhook",
  "parameters": {
    "httpMethod": "POST",
    "path": "/api/woocommerce/order-created",
    "responseMode": "responseNode",
    "responseContentType": "application/json"
  }
}
```

#### **Function Node - Validação + Processamento**
```javascript
// Validação de entrada com Zod
const { z } = require('zod');

const wooOrderSchema = z.object({
  id: z.number(),
  total: z.string(),
  customer: z.object({
    email: z.string().email(),
    first_name: z.string()
  }),
  billing: z.object({
    phone: z.string().optional()
  })
});

try {
  const orderData = $input.all()[0].json;
  const validated = wooOrderSchema.parse(orderData);
  
  // Transformar para padrão interno
  const normalizedOrder = {
    pedido_id: validated.id.toString(),
    valor_total: parseFloat(validated.total),
    cliente_nome: validated.customer.first_name,
    cliente_email: validated.customer.email,
    cliente_telefone: validated.billing?.phone || null,
    origem: 'woocommerce',
    created_at: new Date().toISOString()
  };
  
  return [{ json: normalizedOrder }];
  
} catch (error) {
  return [{
    json: {
      error: true,
      code: 'VALIDATION_FAILED',
      message: 'Dados do pedido inválidos',
      details: error.errors || error.message
    }
  }];
}
```

#### **HTTP Request - Supabase Insert**
```json
{
  "node": "Supabase Insert",
  "type": "httpRequest",
  "parameters": {
    "url": "={{$credentials.supabase.host}}/rest/v1/pedidos",
    "method": "POST",
    "headers": {
      "Authorization": "Bearer {{$credentials.supabase.service_key}}",
      "apikey": "{{$credentials.supabase.anon_key}}",
      "Content-Type": "application/json",
      "Prefer": "return=representation"
    },
    "body": "={{JSON.stringify($json)}}"
  }
}
```

### ❌ INCORRETO - Endpoint Sem Padrão

#### **Problemas Identificados**
```javascript
// ❌ INCORRETO - Múltiplas vulnerabilidades
{
  "webhook": {
    "path": "/webhook",  // Muito genérico
    "auth": "none"       // Sem proteção
  },
  "validation": "none",  // Dados não validados
  "credentials": {
    "api_key": "sk-1234567890"  // Hardcoded
  },
  "error_handling": "basic"      // Sem estrutura
}
```

#### **Falhas Críticas**
- ❌ **Sem validação** de entrada (injection risk)
- ❌ **Credenciais expostas** no workflow
- ❌ **Path genérico** facilita ataques
- ❌ **Sem error handling** estruturado
- ❌ **Logs com dados sensíveis**
- ❌ **Response inconsistente**

**RESULTADO ESPERADO**: Qualquer IA que ler este documento criará endpoints n8n seguros, validados e observáveis automaticamente.