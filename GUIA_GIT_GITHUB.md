# 🚀 Guia Rápido: Git e GitHub

## ✅ Status Atual

Seu projeto **CreatorHub** está configurado e sincronizado com o GitHub!

- **Repositório**: https://github.com/victorghion-spec/Creatorhub.git
- **Branch principal**: `main`
- **Status**: ✅ Sincronizado

## 📋 Comandos Git Essenciais

### **Verificar Status**
```bash
git status
```

### **Adicionar Arquivos**
```bash
# Adicionar arquivo específico
git add nome-do-arquivo

# Adicionar todos os arquivos modificados
git add .
```

### **Fazer Commit**
```bash
git commit -m "Descrição das mudanças"
```

### **Enviar para GitHub**
```bash
git push origin main
```

### **Baixar Atualizações do GitHub**
```bash
git pull origin main
```

### **Ver Histórico de Commits**
```bash
git log --oneline -10
```

## 🔄 Fluxo de Trabalho Diário

### **1. Antes de Começar a Trabalhar**
```bash
cd C:\CreatorHub
git pull origin main
```

### **2. Fazer Suas Mudanças**
- Editar arquivos
- Testar
- Salvar

### **3. Enviar para GitHub**
```bash
# Ver o que mudou
git status

# Adicionar mudanças
git add .

# Fazer commit
git commit -m "feat: Adicionar nova funcionalidade"

# Enviar para GitHub
git push origin main
```

## 📝 Tipos de Commits (Convenções)

Use prefixos para organizar seus commits:

- `feat:` - Nova funcionalidade
- `fix:` - Correção de bug
- `docs:` - Documentação
- `style:` - Formatação (não afeta código)
- `refactor:` - Refatoração
- `test:` - Testes
- `chore:` - Tarefas de manutenção

**Exemplos:**
```bash
git commit -m "feat: Adicionar sistema de busca"
git commit -m "fix: Corrigir erro de login"
git commit -m "docs: Atualizar README"
git commit -m "chore: Atualizar dependências"
```

## 🔍 Comandos Úteis

### **Ver Diferenças**
```bash
# Ver mudanças não commitadas
git diff

# Ver mudanças de um arquivo específico
git diff nome-do-arquivo
```

### **Desfazer Mudanças**
```bash
# Desfazer mudanças em um arquivo (antes de git add)
git restore nome-do-arquivo

# Desfazer git add (mas manter mudanças)
git restore --staged nome-do-arquivo
```

### **Ver Branches**
```bash
# Listar branches locais
git branch

# Listar branches remotas
git branch -r

# Criar nova branch
git checkout -b nome-da-branch
```

## ⚠️ Arquivos que NÃO vão para o GitHub

O arquivo `.gitignore` já está configurado para ignorar:
- `node_modules/` - Dependências
- `.next/` - Build do Next.js
- `dist/` - Arquivos compilados
- `*.exe`, `*.zip` - Executáveis e arquivos grandes
- `.env` - Variáveis de ambiente (segurança)

## 🆘 Problemas Comuns

### **Erro: "Your branch is ahead of 'origin/main' by X commits"**
```bash
# Significa que você tem commits locais não enviados
git push origin main
```

### **Erro: "Your branch is behind 'origin/main'"**
```bash
# Significa que há atualizações no GitHub
git pull origin main
```

### **Conflito de Merge**
Se houver conflitos ao fazer `git pull`:
1. Git vai marcar os arquivos com conflito
2. Edite os arquivos e resolva os conflitos
3. Depois:
```bash
git add .
git commit -m "fix: Resolver conflitos de merge"
git push origin main
```

### **Arquivo Grande Bloqueando Push**
Se tentar fazer push de arquivo > 100MB:
1. Adicione ao `.gitignore`
2. Remova do Git:
```bash
git rm --cached nome-do-arquivo
git commit -m "chore: Remover arquivo grande"
git push origin main
```

## 🔗 Links Úteis

- **Seu Repositório**: https://github.com/victorghion-spec/Creatorhub
- **Documentação Git**: https://git-scm.com/doc
- **GitHub Docs**: https://docs.github.com

## 📱 Próximos Passos

1. ✅ Projeto no GitHub - **CONCLUÍDO**
2. 📱 Ver guia: `GUIA_GOOGLE_PLAY_STORE.md` para publicar na Play Store
3. 🚀 Continuar desenvolvimento do CreatorHub

---

**Dica**: Sempre faça `git pull` antes de começar a trabalhar para ter a versão mais recente!

