# 🎯 Prompt Padrão - Planos de Execução N8N

## 📋 **PROMPT PARA TESTAR OUTRAS IAs**

### **COPIE E COLE ESTE PROMPT EXATO:**

---

```
@templates/plan-execution-template.md @docs/meta/sfi-methodology-rules.md

TAREFA: Refatore o arquivo plan-ecom-001-exec-woo-to-bling.md seguindo RIGOROSAMENTE o padrão de planos de execução starter-kit-n8n.

REGRAS OBRIGATÓRIAS:

1. **FORMATAÇÃO VISUAL**
   - Título: # 🔄 Plano de Execução — [NOME] (Nodes N8N)
   - Seções com emojis: ## 📋 ## ⚙️ ## 🔧 ## 🔄 ## 📊 ## 🧪 ## ⚠️ ## 🔐 ## 🚀
   - Listas sempre com bullets específicos
   - Tabela de nodes obrigatória e bem formatada

2. **ESTRUTURA HIERÁRQUICA RÍGIDA**
   - ## 📋 **Metadados**
   - ## 🎯 **Pré-condições / Dependências** 
   - ## ⚙️ **Integrações Stack Oficial**
   - ## 🔧 **Nodes e Configuração** (tabela detalhada)
   - ## 🔄 **Configuração Detalhada por Node**
   - ## 📊 **Sequência e Fluxo**
   - ## 🧪 **Testes e Casos de Uso**
   - ## ⚠️ **Erros e Tratamento**
   - ## 🔐 **Variáveis / Segredos**
   - ## 🚀 **Publicação e Versionamento**

3. **CONTEÚDO TÉCNICO ESPECÍFICO**
   - Tabela de nodes com 9 colunas: Name, Type, Purpose, Inputs, Outputs, Credentials, Retry, Idempotency, Notes
   - Mínimo 6 nodes bem detalhados
   - Configuração específica para cada node (URLs, headers, timeouts, retry)
   - Diagrama ASCII do fluxo
   - 3+ casos de teste específicos
   - Tratamento de erro com DLQ
   - Validação HMAC para webhooks

4. **PADRÕES N8N**
   - Webhook paths padronizados: /webhooks/[sistema]/[evento]
   - Idempotency-Key obrigatória para operações críticas
   - run_id único para rastreabilidade
   - Error handling com retry exponencial
   - Registry de execução obrigatório
   - Dead Letter Queue para falhas

5. **QUALIDADE SFI**
   - Texto claro e executável
   - Detalhes técnicos suficientes para implementação
   - Padronização com stack oficial (Woo+Bling+Avisos+Supabase)
   - Observabilidade completa

RESULTADO ESPERADO:
- Documento de 80-100 linhas bem estruturado
- Implementável diretamente no N8N
- Seguindo 100% os padrões starter-kit-n8n
- Com qualidade enterprise

CONTEXTO ESPECÍFICO:
- Workflow: WooCommerce → Bling (pedidos + NFe)
- Stack: WooCommerce webhooks + Bling ERP + Avisos API + Supabase
- Objetivo: Automação completa pedido E-commerce
```

---

## 🧪 **COMO TESTAR A EFICÁCIA**

### **Critérios de Aprovação:**
1. ✅ **Formatação**: 9+ emojis em títulos principais
2. ✅ **Estrutura**: 10 seções específicas presentes
3. ✅ **Tabela Nodes**: 6+ nodes com 9 colunas completas
4. ✅ **Detalhamento**: Configuração específica por node
5. ✅ **Diagrama**: ASCII flow presente
6. ✅ **Testes**: 3+ casos de uso
7. ✅ **N8N Standards**: Webhook paths, retry, idempotency
8. ✅ **Qualidade**: Executável sem dúvidas

### **Se a IA Falhar:**
- Menos de 9 emojis → **FALHOU**
- Tabela incompleta → **FALHOU**  
- Sem configuração detalhada → **FALHOU**
- Texto genérico → **FALHOU**

## 🎯 **PROMPT ALTERNATIVO MAIS RÍGIDO**

```
MODO ULTRA-RÍGIDO:

Você DEVE criar um plano de execução N8N que seja IDÊNTICO em qualidade ao template plan-execution-template.md.

CONTE antes de entregar:
- Emojis em títulos: mínimo 9
- Seções principais: exatamente 10  
- Linhas na tabela de nodes: mínimo 6
- Casos de teste: mínimo 3

SE QUALQUER NÚMERO ESTIVER ABAIXO = DOCUMENTO REJEITADO

Use EXATAMENTE esta estrutura:
# 🔄 [título]
## 📋 **Metadados**
## 🎯 **Pré-condições**
## ⚙️ **Integrações**
## 🔧 **Nodes** (TABELA OBRIGATÓRIA)
## 🔄 **Configuração Detalhada**
## 📊 **Sequência**
## 🧪 **Testes**
## ⚠️ **Erros**
## 🔐 **Segredos**
## 🚀 **Publicação**

RESULTADO: Documento de qualidade enterprise, executável no N8N.
```

---

## 📊 **VALIDAÇÃO AUTOMÁTICA**

Use este checklist para verificar se a IA seguiu as regras:

```bash
CHECKLIST_EXECUÇÃO="
✅ Título com emoji 🔄
✅ 10 seções com emojis específicos
✅ Tabela nodes com 9 colunas
✅ 6+ nodes detalhados
✅ Configuração específica por node
✅ Diagrama ASCII presente
✅ 3+ casos de teste
✅ Error handling + DLQ
✅ Padrões N8N (paths, retry, idempotency)
✅ 80-100 linhas de conteúdo técnico
"

# Se falhar em qualquer item = REFAZER
```
