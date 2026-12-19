---
name: status
description: Mostra onde um projeto do meuprojeto está, sem mudar nada. Resume as etapas aprovadas, a etapa atual, o ramo de rascunho, as pendências, as últimas atividades, a versão do meuprojeto e os comandos disponíveis. Use quando a pessoa perguntar "como está o projeto?", "o que falta?", "quais são os comandos?" ou pedir o status ou a ajuda do meuprojeto.
---

# Status do projeto

Somente leitura: não altere arquivos nem faça commit.

1. Ache o projeto: `PROGRESSO.md` na pasta atual ou, se não houver, em `C:\projetos\*\PROGRESSO.md`. Com mais de um, mostre um resumo de uma linha por projeto. Sem nenhum, explique como começar com `/meuprojeto:comecar`.
2. Leia `PROGRESSO.md` e rode `git status --short`, `git branch --show-current` e `git log --oneline -3`.
3. Mostre, em português e de forma curta:

```
📊 <Projeto> — <tipo>
✅ Aprovadas: 5 de 12   ▓▓▓▓▓░░░░░░░ 42%
▶️ Etapa atual: E06 — Formulário de contato (em andamento, rascunho etapa/E06-contato)
➡️ Próxima ação: ...
⚠️ Pendências: ...
🔒 Última revisão de segurança: <data e resultado, pelo Histórico> ou "ainda não feita"
💾 Alterações sem commit: sim/não
🕑 Últimas atividades: (3 linhas do Histórico)
```

Avisos, quando for o caso:
- Alterações sem commit e nenhuma etapa em andamento no `PROGRESSO.md`: algo ficou pela metade. Sugira `/meuprojeto:continuar`.
- Projeto criado com versão antiga do meuprojeto (linha `meuprojeto:` menor que **0.2.0**, ou ausente): diga que o `/meuprojeto:continuar` oferece a atualização.

4. Termine com os comandos:

| Comando | Para quê |
|---|---|
| `/meuprojeto:continuar` | Fazer a próxima etapa, ajustar, mudar o plano ou desfazer uma etapa |
| `/meuprojeto:seguranca` | Conferir a segurança do projeto |
| `/meuprojeto:publicar` | Colocar o projeto no ar |
| `/meuprojeto:ambiente` | Preparar ou consertar o ambiente |
| `/meuprojeto:instalar` | Instalar skill, plugin, MCP ou repositório |
| `/meuprojeto:comecar` | Criar outro projeto |
