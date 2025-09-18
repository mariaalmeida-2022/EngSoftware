# Atividade de Git – Fluxo Gitflow com Feature, Hotfix, Cherry-pick e Reset

Este repositório foi desenvolvido como parte de uma atividade prática de **Git **.  
A proposta envolveu criar funcionalidades, corrigir bugs críticos e manipular o histórico de commits.

---

## 🚀 Cenário da Atividade

Você está trabalhando no site de uma empresa.  
As tarefas foram divididas em 3 partes:

### 1️⃣ Desenvolvendo uma Funcionalidade com Correção
- Criado o arquivo `index.html` na branch `main`.
- Criada a branch `develop`.
- Criada a branch `feature(seu-nome)/contato` com a página `contato.html`.
- Commit corrigido com `git commit --amend`.

### 2️⃣ O Hotfix e o "Bisturi Cirúrgico"
- Bug crítico simulado em `main` (erro de digitação).
- Criada a branch `hotfix/correcao-erro`.
- Correção feita e integrada em `main` e `develop`.
- Correção reaplicada em outra branch isolada usando `git cherry-pick`.

### 3️⃣ A Máquina do Tempo
- Commit ruim simulado com o arquivo `ERRO.txt`.
- Usado `git reset --hard` para **remover completamente** o commit indesejado.
- Verificação feita com `git log` e `ls`.

---

## 🗂️ Estrutura de Branches

- **main** → produção estável.  
- **develop** → branch de desenvolvimento.  
- **feature(seu-nome)/contato** → página de contato.  
- **hotfix/correcao-erro** → correção do bug crítico.  
- **feature(seu-nome)/ajuste-antigo** → simulação de cherry-pick.  
- **feature(seu-nome)/teste-reset** → commit desastroso (removido com reset).

---

## 🔧 Comandos Principais Utilizados

### Criação e correção de feature
```bash
git checkout -b feature/Maria/contato
git commit -m "feat: Adiciona pagina de contato"
git commit --amend --no-edit
