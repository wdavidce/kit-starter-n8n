---
alwaysApply: true
description: Plan Execution Template - Modelo padrão para documentar execução de workflows N8N compatível com AI-Guards
id: EXEC-TEMPLATE
methodology: starter-kit-n8n
---

# 🔧 Plan Execution Template - Padrão SFI (starter-kit-n8n)

## ✅ OBRIGATÓRIO - Use Sempre

- **Metadados completos** → Workflow, versão, Plan ID e owner definidos
- **Pré-condições claras** → Dependências e credenciais documentadas
- **Stack oficial** → Integrações padronizadas selecionadas
- **Nodes configurados** → Tabela completa com parâmetros
- **Sequência definida** → Fluxo de execução documentado
- **Tratamento de erro** → DLQ e retry configurados
- **Observabilidade** → Registry de execução implementado

## ❌ PROIBIDO - Nunca Use

- Metadados incompletos → Impossibilita rastreamento
- Workflows sem retry → Falhas permanentes desnecessárias
- Credenciais hardcoded → Vazamento de segredos
- Nodes sem idempotência → Duplicação de operações
- Erros sem estrutura → Debug complicado
- Execução sem registry → Perda de telemetria

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Metadados
- Workflow: <nome>
- Versão: 1.0.0
- Plan ID: PLAN-XXX
- Owner: <email>

## Pré-condições / Dependências
- Webhooks configurados com HMAC/secret quando aplicável.
- Credenciais no n8n: WooCommerce, Kommo, Bling, Melhor Envio, Avisos API, Supabase.
- Supabase: tabelas `execution_registry`, `dead_letter_queue`, `integrations_state` criadas.

## Integrações Stack Oficial (selecionar)
- [ ] Kommo — contatos/negócios (webhook/polling)
- [ ] WooCommerce — pedidos (webhook)
- [ ] Bling — ERP pedidos/NFe (HTTP)
- [ ] Melhor Envio — cotações/etiquetas/rastro (HTTP)
- [ ] Avisos API — notificações (HTTP)
- [ ] Supabase — telemetria/estado (HTTP/PG)

## Nodes e Configuração
| Name | Type | Purpose | Inputs | Outputs | Credentials | Retry | Idempotency | Notes |
|------|------|---------|--------|---------|-------------|-------|-------------|-------|
| Webhook - Order Created | Webhook | Entrada de evento | body | evento normalizado | — | — | run_id | validar assinatura |
| Function - Validate & Normalize | Function | validar/normalizar | evento | payload padronizado | — | — | chave determinística | schema zod opcional |
| HTTP - ERP (Bling) | HTTP Request | criar pedido | payload | resposta ERP | Bling | 3x expo | Idempotency-Key | mapear códigos |
| HTTP - Avisos API | HTTP Request | notificar cliente | dados | status | Avisos API | 3x | run_id | templates |
| Function - Registry | Function | consolidar registro | exec | registro | Supabase | — | — | insert no execution_registry |

### Configuração Detalhada por Node
1) Webhook - Order Created
   - Path: `/woo/order-created`
   - Methods: `POST`
   - Response: `lastNode`
   - Security: validar HMAC do WooCommerce (header + secret)

2) Function - Validate & Normalize
   - Gera `run_id` único, valida campos obrigatórios (id, total, cliente)
   - Cria `dedup_key = sha1(pedido_id + 'create:v1')`

3) HTTP - ERP (Bling)
   - URL: `<base>/pedidos`
   - Auth: Credencial Bling
   - Headers: `Idempotency-Key: {{$json.dedup_key}}`
   - Retry: 3x exponencial; timeouts 20s

4) HTTP - Avisos API
   - URL: `<base>/send`
   - Body JSON: `{ topic: 'pedido_criado', payload: $json }`
   - Auth: Credencial Avisos API

5) Function - Registry
   - Consolida: `plan_id`, `run_id`, `workflow`, `status`, `duration_ms`, `nodes_executed`
   - Insere via Supabase (REST/PG) em `execution_registry`

## Sequência
`Webhook → Validate & Normalize → HTTP ERP → HTTP Avisos → Registry`

## JSON Template para Importação
- Usar `templates/workflow-json-template.json` como base.
- Ajustar `path` do Webhook, URLs de APIs e nomes de credenciais.

## Diagrama (ASCII)
```
[Webhook] -> [Validate] -> [ERP] -> [Avisos]
                              |            
                              v            
                           [Registry]      
```

## Testes
- Caso 1: pedido válido, notificação enviada.
- Caso 2: payload inválido → erro 400 e DLQ.
- Caso 3: falha ERP → retry + erro registrado.

## Erros e Tratamento
- Padrão `{error:true, code, message, details}`.
- DLQ: inserir payload bruto + metadados.

## Variáveis / Segredos
- Configurar credenciais no n8n: Woo, Kommo, Bling, Melhor Envio, Avisos, Supabase.

### 2️⃣ Pré-condições / Dependências
- **Webhooks configurados** → HMAC/secret quando aplicável
- **Credenciais n8n** → WooCommerce, Kommo, Bling, Melhor Envio, Avisos API, Supabase
- **Tabelas Supabase** → `execution_registry`, `dead_letter_queue`, `integrations_state`

### 3️⃣ Configuração de Nodes
- **Tabela completa** → Name, Type, Purpose, Inputs, Outputs, Credentials, Retry, Idempotency
- **Configuração detalhada** → Parâmetros específicos por node
- **Sequência definida** → Fluxo de execução documentado

### 4️⃣ Publicação e Versionamento
- **Versionamento semântico** → Controle de mudanças
- **Rollback preparado** → Versão anterior mantida

## 📋 CHECKLIST - Validação

- [ ] Frontmatter com alwaysApply: true presente
- [ ] Emojis visuais em todos os títulos principais
- [ ] Metadados completos (workflow, versão, plan ID, owner)
- [ ] Pré-condições e dependências documentadas
- [ ] Stack oficial com integrações selecionadas
- [ ] Tabela de nodes completa e configurada
- [ ] Sequência de execução definida
- [ ] JSON template para importação preparado
- [ ] Testes documentados (casos válidos e inválidos)
- [ ] Tratamento de erros estruturado
- [ ] Variáveis e segredos configurados
- [ ] Versionamento semântico implementado

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Workflow Bem Estruturado

```json
{
  "name": "WooCommerce → ERP → Avisos",
  "meta": { "plan_id": "PLAN-001", "version": "1.0.0" },
  "nodes": [
    {
      "name": "Webhook - Order Created",
      "type": "n8n-nodes-base.webhook",
      "parameters": {
        "path": "/woo/order-created",
        "methods": ["POST"],
        "responseMode": "lastNode"
      }
    }
  ],
  "connections": {
    "Webhook - Order Created": {
      "main": [[{
        "node": "Function - Validate & Normalize",
        "type": "main",
        "index": 0
      }]]
    }
  }
}
```

#### Configuração Node Webhook
- **Path**: `/woo/order-created`
- **Security**: Validar HMAC do WooCommerce
- **Response**: lastNode para retorno adequado

#### Configuração Node Function
- **Validação**: Campos obrigatórios (id, total, cliente)
- **Normalização**: Estrutura padronizada
- **Idempotência**: `dedup_key = sha1(pedido_id + 'create:v1')`

### ❌ INCORRETO - Workflow Mal Estruturado

```json
{
  "name": "workflow",
  "nodes": [
    {
      "name": "webhook",
      "type": "n8n-nodes-base.webhook",
      "parameters": {
        "path": "/test"
      }
    }
  ]
}
```

#### Problemas Identificados
- ❌ Nome genérico sem contexto
- ❌ Metadados ausentes (plan_id, version)
- ❌ Configuração incompleta (methods, responseMode)
- ❌ Sem validação de segurança
- ❌ Sem tratamento de erro
- ❌ Sem idempotência

**RESULTADO ESPERADO**: Qualquer IA que ler este documento criará workflows N8N estruturados, seguros e observáveis automaticamente.

---

*Template alinhado com metodologia starter-kit-n8n*  
*Compatible com AI-Guards implícito*  
*Princípio: SFI (Simples, Fácil, Inteligente)*
