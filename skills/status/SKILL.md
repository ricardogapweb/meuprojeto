---
name: status
description: Mostra onde um projeto do meuprojeto está, sem mudar nada. Resume as etapas aprovadas, a etapa atual, as pendências, as últimas atividades e os comandos disponíveis. Use quando a pessoa perguntar "como está o projeto?", "o que falta?", "quais são os comandos?" ou pedir o status ou a ajuda do meuprojeto.
---

# Status do projeto

Somente leitura: não altere arquivos nem faça commit.

1. Ache o projeto: `PROGRESSO.md` na pasta atual ou, se não houver, em `C:\projetos\*\PROGRESSO.md`. Com mais de um, mostre um resumo de uma linha por projeto. Sem nenhum, explique como começar com `/meuprojeto:comecar`.
2. Leia `PROGRESSO.md` e rode `git status --short` e `git log --oneline -3`.
3. Mostre, em português e de forma curta:

```
📊 <Projeto> — <tipo>
✅ Aprovadas: 5 de 12   ▓▓▓▓▓░░░░░░░ 42%
▶️ Etapa atual: E06 — Formulário de contato (em andamento)
➡️ Próxima ação: ...
⚠️ Pendências: ...
💾 Alterações sem commit: sim/não
🕑 Últimas atividades: (3 linhas do Histórico)
```

Se o git tiver alterações sem commit e o `PROGRESSO.md` não indicar etapa em andamento, avise que algo ficou pela metade e sugira `/meuprojeto:continuar`.

4. Termine com os comandos:

| Comando | Para quê |
|---|---|
| `/meuprojeto:continuar` | Fazer a próxima etapa, ajustar ou mudar o plano |
| `/meuprojeto:ambiente` | Preparar ou consertar o ambiente |
| `/meuprojeto:instalar` | Instalar skill, plugin, MCP ou repositório |
| `/meuprojeto:comecar` | Criar outro projeto |
