---
alwaysApply: true
description: Development - Padrões de desenvolvimento, scripts e processo de contribuição
---

# 🎯 Development - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Código legível e modular** → Estrutura clara e reutilizável
- **Commits pequenos e descritivos** → Histórico de mudanças claro
- **Scripts padronizados** → lint, format, start disponíveis
- **PRs por fase** → Revisão estruturada de mudanças
- **Documentação atualizada** → docs/ sempre sincronizada
- **Testes implementados** → Validação de funcionalidades

## ❌ PROIBIDO - Nunca Use

- Código monolítico → Dificulta manutenção e reutilização
- Commits gigantes → Impossibilita revisão adequada
- Scripts inconsistentes → Confusão no processo de desenvolvimento
- PRs sem contexto → Revisão prejudicada
- Documentação desatualizada → Informações incorretas

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Padrões de Código
- **Código legível** → Nomes descritivos e estrutura clara
- **Modularidade** → Componentes e funções reutilizáveis

### 2️⃣ Scripts Disponíveis
- **`lint`** → Verificação estática de código
- **`format`** → Formatação automática
- **`start`** → Utilitário de desenvolvimento local

### 3️⃣ Processo de Contribuição
- **PRs por fase** → Uma funcionalidade por pull request
- **Documentação atualizada** → Manter `docs/` sincronizada

## 📋 CHECKLIST - Validação

- [ ] Código seguindo padrões de legibilidade
- [ ] Estrutura modular implementada
- [ ] Commits pequenos e descritivos
- [ ] Scripts lint, format, start funcionando
- [ ] PRs abertos por fase/funcionalidade
- [ ] Documentação atualizada conforme mudanças
- [ ] Testes implementados para novas funcionalidades

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Processo Estruturado

```bash
# Scripts padronizados
npm run lint     # Verificação de código
npm run format   # Formatação automática
npm run start    # Desenvolvimento local

# Commits descritivos
git commit -m "feat: adicionar integração WooCommerce"
git commit -m "fix: corrigir validação de webhook HMAC"
git commit -m "docs: atualizar README com novos endpoints"
```

### ❌ INCORRETO - Processo Caótico

```bash
# ❌ Scripts inconsistentes
npm run check    # Ao invés de lint
npm run pretty   # Ao invés de format

# ❌ Commits sem contexto
git commit -m "fix stuff"
git commit -m "work in progress"
git commit -m "changes"
```


