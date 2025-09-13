---
alwaysApply: true
description: Getting Started - Guia de início rápido para o Starter Kit N8N
---

# 🎯 Getting Started - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Pré-requisitos instalados** → Node.js 18+, npm/yarn, Git
- **Dependências atualizadas** → `npm install` ou `yarn install`
- **Papéis IA definidos** → Leitura de `docs/meta/` obrigatória
- **Escopo delimitado** → Configuração em `orchestration-scope.md`
- **Plano inicial criado** → Primeiro documento em `plans/`
- **Estrutura seguida** → Organização conforme padrão universal

## ❌ PROIBIDO - Nunca Use

- Início sem leitura de documentação → Perde contexto essencial
- Desenvolvimento sem plano → Código desorganizado e ineficiente
- Pulos de pré-requisitos → Ambiente instável e bugs
- Estrutura personalizada → Quebra padrões de colaboração

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Pré-requisitos
- **Node.js 18+** → Runtime JavaScript necessário
- **npm ou yarn** → Gerenciador de pacotes
- **Git** → Controle de versão obrigatório

### 2️⃣ Instalação
1. **Instalar dependências** → `npm install` ou `yarn`
2. **Ler documentação** → `docs/meta/` para entender papéis e processo
3. **Ajustar configuração** → `package.json` e scripts conforme fluxo

### 3️⃣ Próximos Passos
- **Definir escopo** → `docs/meta/orchestration-scope.md`
- **Criar plano inicial** → Documento em `plans/`
- **Iniciar desenvolvimento** → Implementação em `agents/`

## 📋 CHECKLIST - Validação

- [ ] Node.js 18+ instalado e verificado
- [ ] Dependências instaladas sem erros
- [ ] Documentação meta/ lida e compreendida
- [ ] Escopo definido em orchestration-scope.md
- [ ] Primeiro plano criado em plans/
- [ ] Estrutura de pastas compreendida
- [ ] Git configurado e funcionando

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Início Estruturado

```bash
# 1. Verificar pré-requisitos
node --version  # >= 18.0.0
npm --version   # ou yarn --version

# 2. Instalar dependências
npm install

# 3. Ler documentação essencial
cat docs/meta/ai-roles-definition.md
cat docs/meta/workflow-process.md

# 4. Definir primeiro escopo
cp docs/meta/orchestration-scope.md my-project-scope.md

# 5. Criar primeiro plano
cp templates/plan-macro-template.md plans/plan-001-meu-projeto.md
```

### ❌ INCORRETO - Início Caótico

```bash
# ❌ Pular verificações
git clone repo && cd repo && code .

# ❌ Instalar sem verificar versões
npm install  # sem verificar Node.js

# ❌ Começar codificando diretamente
mkdir meu-codigo && touch script.js

# ❌ Ignorar documentação
# Desenvolver sem ler docs/meta/
```

**RESULTADO ESPERADO**: Qualquer desenvolvedor ou IA seguirá automaticamente o processo estruturado de início.


