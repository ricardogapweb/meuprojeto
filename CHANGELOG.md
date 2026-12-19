# Mudanças do meuprojeto

Toda mudança publicada aumenta a versão em `.claude-plugin/plugin.json` e em `.claude-plugin/marketplace.json`. Sem isso, quem já instalou pode não receber a atualização. A versão também aparece em `skills/comecar/SKILL.md`, em `skills/status/SKILL.md` e em `skills/continuar/referencias/atualizacoes.md`, que diz o que mudar nos projetos já criados.

## 0.2.0 — 2026-12-18

### Novidades
- **Extensões base instaladas automaticamente**, para todos os projetos:
  - **superpowers**: planejamento e execução;
  - **ui-ux-pro-max**: front-end e design;
  - **security-audit**: segurança.
- **Planejamento e execução com o superpowers:** o plano de etapas usa o método de brainstorming. Cada etapa tem especificação (quando há decisões em aberto) e um plano detalhado, salvos em `docs/specs/` e `docs/planos/`. A execução usa desenvolvimento guiado por testes, depuração sistemática e verificação antes de entregar.
- **Design com o ui-ux-pro-max:** o bloco de aparência do briefing gera um sistema de design (estilo, paleta, fontes), com prévia para aprovação. Ele fica em `design-system/`, e cada entrega visual passa pela lista de conferência da skill.
- **Nova skill `/meuprojeto:seguranca`:** revisão da etapa, revisão geral ou auditoria completa com a security-audit, com estimativa de custo antes. Explica os achados em linguagem simples e guarda os relatórios fora do git. Todo plano ganha a etapa Revisão de segurança.
- **Nova skill `/meuprojeto:publicar`:** coloca o projeto no ar (GitHub Pages, Netlify, Vercel, Expo), com avisos de conta e custo, segredos fora do git e teste do endereço público.
- **Ramo de rascunho por etapa:** cada etapa é feita em `etapa/<ID>-...` e entra no `main` como um único commit, só depois de aprovada.
- **Desfazer uma etapa aprovada** pelo `/meuprojeto:continuar`, com `git revert`, sem apagar o histórico.
- **Permissões prontas:** cada projeto nasce com `.claude/settings.json`. Comandos seguros do dia a dia ficam liberados, e os perigosos ficam bloqueados.
- **Versão do meuprojeto em cada projeto:** fica no `PROGRESSO.md`. O `continuar` oferece atualizar os projetos criados com versões antigas.
- **Testes do plugin** em `evals/`, para rodar com `claude plugin eval`.

### Ajustes
- Linguagem neutra em todas as skills: "a pessoa" e "você".
- Conferência de nome livre antes de criar o repositório no GitHub.
- Pasta do projeto pode ser outra além de `C:\projetos`.
- Python e Node.js entram sempre no ambiente, porque as extensões base precisam deles.
- Comando do Playwright MCP com `-y`.
- O plugin frontend-design saiu das sugestões, substituído pelo ui-ux-pro-max.
- README: para quem é o plugin, requisitos e o que fazer quando algo dá errado.
- Licença MIT.

## 0.1.0

- Primeira versão: comecar, continuar, ambiente, instalar e status.
