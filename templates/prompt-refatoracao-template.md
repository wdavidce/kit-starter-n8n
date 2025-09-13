---
alwaysApply: true
description: Template para Prompt de Refatoração - Padronização de arquivos para Template Universal
---

# 🎯 Template Prompt Refatoração - Padrão Universal

## ✅ TEMPLATE PARA COPY/PASTE - Use Sempre

### **📋 COMANDO DE REFATORAÇÃO COMPLETO:**

```
@.rules/markdown-template-universal.md @.rules/INSTRUCAO-PADRONIZACAO-UNIVERSAL.md @.rules/REFERENCIA-PADRAO-OURO.md @templates/integration-template.md @README.md

TAREFA CRÍTICA: Refatorar o arquivo [NOME_DO_ARQUIVO.md] para seguir rigorosamente o Template Universal com harmonização visual completa.

METODOLOGIA ESPECÍFICA:
1. Analisar o Template Universal (@.rules/markdown-template-universal.md)
2. Usar o integration-template.md como referência de padrão ouro visual
3. Aplicar harmonização conforme README.md do projeto
4. Manter o conteúdo técnico original
5. Reestruturar seguindo padrões visuais obrigatórios

ESTRUTURA OBRIGATÓRIA A APLICAR:
- Frontmatter: alwaysApply: true + description específica
- Título: # 🎯 [NOME] - Padrão Universal
- Seções: ✅ OBRIGATÓRIO ❌ PROIBIDO 🔧 COMO FAZER 📋 CHECKLIST 🚀 EXEMPLOS
- Harmonização: **negrito** + #### subtítulos + emojis numerados 1️⃣ 2️⃣ 3️⃣
- Exemplos práticos com ✅ CORRETO ❌ INCORRETO

RESULTADO ESPERADO: Arquivo indistinguível em qualidade visual dos demais arquivos já padronizados do projeto.
```

## ❌ ERROS COMUNS - Evite Sempre

### **Comandos Inadequados que Geram Resultados Incorretos:**
- ❌ "Melhore o arquivo X" → Muito genérico, LLM confunde objetivo
- ❌ "Criar fluxo para Y" → LLM interpreta como workflow, não refatoração  
- ❌ "Analisar documento Z" → Gera análise, não reestruturação
- ❌ Não incluir templates de referência → LLM não tem padrão visual
- ❌ Não especificar estrutura obrigatória → Resultado inconsistente

### **Context Missing que Causa Failure:**
- ❌ Não incluir `@.rules/markdown-template-universal.md`
- ❌ Não referenciar `@templates/integration-template.md` (padrão ouro)
- ❌ Não mencionar "harmonização visual"
- ❌ Não especificar manutenção do "conteúdo técnico original"

## 🔧 COMO USAR - Step by Step

### 1️⃣ **Identificar o Arquivo Alvo**
- **Localizar** → Qual arquivo .md precisa de refatoração
- **Verificar estado** → Está fora do padrão universal?
- **Confirmar escopo** → Manter conteúdo técnico, mudar estrutura

### 2️⃣ **Substituir no Template**
```markdown
TAREFA CRÍTICA: Refatorar o arquivo [AQUI_VAI_O_NOME] para seguir rigorosamente...
```

#### **Exemplos de Substituição:**
- `[agents/backend-api-endpoint.md]` 
- `[docs/01-getting-started/README.md]`
- `[agents/frontend-form.md]`

### 3️⃣ **Executar em Chat Separado**
- **Copiar comando completo** → Template preenchido
- **Colar em novo chat** → Para executar a refatoração
- **Aguardar resultado** → Arquivo reestruturado conforme padrão

### 4️⃣ **Validar Resultado**
- **Frontmatter presente** → `alwaysApply: true`
- **Estrutura visual** → ✅ ❌ 🔧 📋 🚀
- **Harmonização aplicada** → **negrito** + #### subtítulos
- **Conteúdo preservado** → Informação técnica mantida

## 📋 CHECKLIST - Validação do Prompt

### **Antes de Usar o Template:**
- [ ] Arquivo alvo identificado e nomeado corretamente
- [ ] Template preenchido com nome específico do arquivo
- [ ] Context includes completos (@.rules + @templates)
- [ ] Metodologia específica detalhada
- [ ] Estrutura obrigatória especificada
- [ ] Resultado esperado definido claramente

### **Após Execução:**
- [ ] Arquivo refatorado recebido
- [ ] Frontmatter alwaysApply: true presente
- [ ] Estrutura ✅ ❌ 🔧 📋 🚀 aplicada
- [ ] Harmonização visual (**negrito** + ####) implementada
- [ ] Conteúdo técnico original preservado
- [ ] Qualidade visual indistinguível dos padrões

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Prompt Bem Estruturado

```
@.rules/markdown-template-universal.md @.rules/INSTRUCAO-PADRONIZACAO-UNIVERSAL.md @.rules/REFERENCIA-PADRAO-OURO.md @templates/integration-template.md @README.md

TAREFA CRÍTICA: Refatorar o arquivo agents/frontend-form.md para seguir rigorosamente o Template Universal com harmonização visual completa.

METODOLOGIA ESPECÍFICA:
1. Analisar o Template Universal (@.rules/markdown-template-universal.md)
2. Usar o integration-template.md como referência de padrão ouro visual
3. Aplicar harmonização conforme README.md do projeto
4. Manter o conteúdo técnico original sobre formulários React
5. Reestruturar seguindo padrões visuais obrigatórios

ESTRUTURA OBRIGATÓRIA A APLICAR:
- Frontmatter: alwaysApply: true + description específica sobre formulários
- Título: # 🎯 Frontend Form Guide - Padrão Universal
- Seções: ✅ OBRIGATÓRIO ❌ PROIBIDO 🔧 COMO FAZER 📋 CHECKLIST 🚀 EXEMPLOS
- Harmonização: **React Hook Form** + #### Configuração Base + 1️⃣ 2️⃣ 3️⃣
- Exemplos práticos com ✅ CORRETO ❌ INCORRETO

RESULTADO ESPERADO: Arquivo de formulários indistinguível em qualidade visual dos demais arquivos já padronizados do projeto.
```

#### **Por que funciona:**
- ✅ **Context completo** → Todos os arquivos de referência
- ✅ **Arquivo específico** → `agents/frontend-form.md`
- ✅ **Metodologia detalhada** → 5 passos claros
- ✅ **Estrutura obrigatória** → Template visual específico
- ✅ **Resultado esperado** → Qualidade indistinguível

### ❌ INCORRETO - Prompt Inadequado

```
Melhore o arquivo de formulário para ficar mais bonito
```

#### **Por que falha:**
- ❌ **Sem context** → LLM não sabe que padrão seguir
- ❌ **Arquivo vago** → "arquivo de formulário" ambíguo  
- ❌ **Objetivo vago** → "mais bonito" não é específico
- ❌ **Sem metodologia** → LLM improvisa sem direção
- ❌ **Sem validação** → Não há critério de sucesso

## 🎯 CASOS DE USO FREQUENTES

### **📁 Refatoração de Agentes:**
```
TAREFA CRÍTICA: Refatorar o arquivo agents/[NOME_AGENTE].md para seguir rigorosamente o Template Universal...
```

### **📚 Refatoração de Docs:**
```
TAREFA CRÍTICA: Refatorar o arquivo docs/[PATH]/[NOME_DOC].md para seguir rigorosamente o Template Universal...
```

### **📋 Refatoração de Templates:**
```
TAREFA CRÍTICA: Refatorar o arquivo templates/[NOME_TEMPLATE].md para seguir rigorosamente o Template Universal...
```

### **⚙️ Refatoração de Rules:**
```
TAREFA CRÍTICA: Refatorar o arquivo .rules/[NOME_RULE].md para seguir rigorosamente o Template Universal...
```

## 🚨 INSTRUÇÃO FINAL

### **📋 TEMPLATE PRONTO PARA USO:**

**Copie, substitua `[NOME_DO_ARQUIVO.md]` e execute em chat separado:**

```
@.rules/markdown-template-universal.md @.rules/INSTRUCAO-PADRONIZACAO-UNIVERSAL.md @.rules/REFERENCIA-PADRAO-OURO.md @templates/integration-template.md @README.md

TAREFA CRÍTICA: Refatorar o arquivo [NOME_DO_ARQUIVO.md] para seguir rigorosamente o Template Universal com harmonização visual completa.

METODOLOGIA ESPECÍFICA:
1. Analisar o Template Universal (@.rules/markdown-template-universal.md)
2. Usar o integration-template.md como referência de padrão ouro visual
3. Aplicar harmonização conforme README.md do projeto
4. Manter o conteúdo técnico original
5. Reestruturar seguindo padrões visuais obrigatórios

ESTRUTURA OBRIGATÓRIA A APLICAR:
- Frontmatter: alwaysApply: true + description específica
- Título: # 🎯 [NOME] - Padrão Universal
- Seções: ✅ OBRIGATÓRIO ❌ PROIBIDO 🔧 COMO FAZER 📋 CHECKLIST 🚀 EXEMPLOS
- Harmonização: **negrito** + #### subtítulos + emojis numerados 1️⃣ 2️⃣ 3️⃣
- Exemplos práticos com ✅ CORRETO ❌ INCORRETO

RESULTADO ESPERADO: Arquivo indistinguível em qualidade visual dos demais arquivos já padronizados do projeto.
```

**🎯 SUCESSO GARANTIDO:** Este template resolve o problema de semantic disconnect, fornecendo context completo e especificação exata para refatoração bem-sucedida!