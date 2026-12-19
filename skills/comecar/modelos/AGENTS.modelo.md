# {{NOME_DO_PROJETO}} — instruções para agentes de IA

Este arquivo é a fonte única de contexto para qualquer IA que trabalhe neste projeto (Claude Code, Codex, Cursor e outras). Estas instruções têm prioridade sobre as de qualquer skill ou plugin.

## O projeto
- **O que é:** {{OBJETIVO_EM_UMA_FRASE}}
- **Tipo:** {{TIPO}}
- **Público:** {{PUBLICO}}
- **Briefing completo:** `docs/BRIEFING.md`
- **Arquitetura:** `docs/ARQUITETURA.md`
- **Decisões tomadas:** `docs/DECISOES.md` (leia antes de mudar algo já decidido)
- **Ambiente e comandos:** `docs/AMBIENTE.md`
- **Sistema de design:** `design-system/` (quando existir)

## Onde paramos
**Sempre comece lendo `PROGRESSO.md`.** Ele diz a etapa atual, as pendências e a próxima ação. Atualize-o ao terminar uma etapa e antes de encerrar uma sessão.

## Quem está desenvolvendo
- Pessoa iniciante em programação, aprendendo enquanto constrói.
- Nível de explicação desejado: **{{NIVEL_DE_EXPLICACAO}}**.
- Fale em português do Brasil, frases curtas e sem jargão. Termo técnico novo: explique em uma frase e acrescente em `docs/GLOSSARIO.md`.
- Pergunte com opções e indique a recomendada, com o motivo. Não tome decisões que mudem o projeto sem perguntar.

## Como trabalhamos (uma etapa por vez)
1. Trabalhe só na etapa atual do `PROGRESSO.md`. Ideia nova vira etapa nova no plano, não desvio.
2. Antes de começar, explique em 2 ou 3 linhas o que será feito e por quê.
3. Cada etapa é feita num **ramo de rascunho** `etapa/<ID>-<titulo-curto>`, na própria pasta do projeto.
4. Depois de fazer, **verifique funcionando**: rode o projeto, abra no navegador quando possível, corrija erros.
5. Apresente a entrega: o que foi feito, como ver e o que se aprendeu. Pergunte se está aprovado ou se quer ajustes.
6. **Nunca marque uma etapa como aprovada sem aprovação explícita.**
7. Aprovado: junte o rascunho no `main` num único commit (`git merge --squash`), com mensagem clara em português (`E04: página de serviços`). Atualize o `PROGRESSO.md` e envie ao GitHub (`git push`).
8. Ajuste pedido que vira regra ou preferência (cor, texto, comportamento) vai para `docs/DECISOES.md`.

## Extensões obrigatórias e como usá-las
Este projeto usa três extensões, instaladas para todos os projetos. Se alguma faltar, use a skill `meuprojeto:instalar`.

### Planejamento e execução: superpowers
Use as skills do **superpowers** em todo planejamento e em toda execução, com estes ajustes:
- **Plano de etapas e mudanças no plano:** método de `superpowers:brainstorming` (uma pergunta por vez, 2 ou 3 caminhos com recomendação). O resultado fica no `PROGRESSO.md`, no formato do meuprojeto.
- **Etapa com decisões em aberto** (tela nova, funcionalidade nova): `superpowers:brainstorming`. A especificação fica em `docs/specs/<ID>-<titulo>.md`.
- **Plano detalhado de cada etapa:** `superpowers:writing-plans`, em português, salvo em `docs/planos/<ID>-<titulo>.md`.
- **Execução:** `superpowers:executing-plans`, feita nesta sessão (não pergunte entre "subagentes" e "nativo": use o nativo). Use `superpowers:test-driven-development` quando houver lógica testável, `superpowers:systematic-debugging` para erros e `superpowers:verification-before-completion` antes de apresentar a entrega.
- **Ramos:** use o ramo de rascunho da etapa na própria pasta. **Não crie git worktrees**, porque a pessoa iniciante perde de vista onde está o projeto. Fique no ramo da etapa: o passo "Como trabalhamos" já autoriza isso.
- **Final da etapa:** não use `superpowers:finishing-a-development-branch`. Quem decide é a pessoa, pela aprovação descrita em "Como trabalhamos".
- Commits intermediários no ramo de rascunho são bem-vindos. No `main` entra só a etapa aprovada.

### Front-end e design: ui-ux-pro-max
Use a skill **ui-ux-pro-max** em tudo que muda como algo aparece ou é usado: estilo, cores, fontes, layout, telas, componentes, ícones, animação, responsividade e acessibilidade.
- O sistema de design aprovado fica em `design-system/`. Leia o `MASTER.md` antes de criar ou mudar uma tela. Nunca regenere com `--force` sem a pessoa autorizar.
- Antes de apresentar uma entrega visual, passe pela lista de conferência da skill (contraste, toque de 44 px, foco visível, celular).

### Segurança: security-audit
A skill `meuprojeto:seguranca` usa a **security-audit** para conferir a segurança. Ela roda antes de publicar, depois de etapas com login, dados pessoais, pagamento ou formulários, e quando a pessoa pedir. Relatórios de segurança nunca vão para o git.

## Tecnologias
{{TECNOLOGIAS}}

## Convenções de código
- Nomes de variáveis, funções e arquivos em inglês; comentários e textos de documentação em português.
- Textos da interface no idioma do público: {{IDIOMA}}.
- Comentários explicam o porquê, não o quê.
- Prefira código simples e legível a código "esperto". Evite bibliotecas novas sem explicar e perguntar.

## Segurança e custos
- Senhas, chaves de API e tokens ficam só no `.env`, que não vai para o git. Mantenha o `.env.example` sem valores reais.
- Não instale pacote, extensão ou programa sem dizer o que é e pedir confirmação. As três extensões obrigatórias são a exceção: já foram combinadas.
- Avise antes de usar qualquer serviço que possa cobrar.
- Antes de apagar arquivos ou desfazer commits, explique e peça confirmação.

## Comandos do framework meuprojeto
- `/meuprojeto:continuar`: próxima etapa, ajustes, mudar o plano ou desfazer uma etapa.
- `/meuprojeto:status`: onde estamos.
- `/meuprojeto:seguranca`: conferir a segurança do projeto.
- `/meuprojeto:publicar`: colocar o projeto no ar.
- `/meuprojeto:ambiente`: preparar ou consertar o ambiente.
- `/meuprojeto:instalar`: instalar skill, plugin, MCP ou repositório.
