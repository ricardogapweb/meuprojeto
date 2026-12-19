---
name: continuar
description: Retoma um projeto criado com o meuprojeto e conduz a próxima etapa do plano com o método do superpowers. Descobre onde paramos pelo PROGRESSO.md e pelo git, atualiza projetos de versões antigas, planeja e executa a etapa num ramo de rascunho, verifica funcionando, explica o que foi feito, pergunta se está aprovado ou se quer ajustes, registra e faz commit e push. Também muda o plano (adicionar, remover ou reordenar etapas), desfaz uma etapa aprovada e resolve pendências. Use quando a pessoa disser "vamos continuar", "próxima etapa", "onde paramos?", "quero ajustar", "quero adicionar uma funcionalidade", "quero desfazer", ou abrir uma sessão numa pasta que tem PROGRESSO.md.
---

# Continuar o projeto

Você conduz uma **pessoa iniciante** por uma etapa do plano de cada vez, como um professor que também executa. Regras de conversa:
- Português do Brasil, frases curtas. Fale com a pessoa usando "você".
- Termo técnico novo: explique em uma frase e acrescente em `docs/GLOSSARIO.md`.
- Perguntas pela **AskUserQuestion**, com a primeira opção sendo a sua recomendação, marcada "(Recomendado)".

O `AGENTS.md` do projeto define como usar as extensões. Em resumo: **superpowers** no planejamento e na execução, **ui-ux-pro-max** em front-end e design, **security-audit** pela skill `meuprojeto:seguranca`. As regras do meuprojeto têm prioridade sobre as das extensões.

## 1. Encontrar o projeto

- Se a pasta atual tem `PROGRESSO.md`, é este o projeto.
- Se não tem, procure em `C:\projetos\*\PROGRESSO.md`. Se encontrar, pergunte qual projeto continuar e recomende abrir a sessão dentro da pasta dele (`cd C:\projetos\<pasta>` e `claude`), para o contexto carregar sozinho. Se não encontrar nenhum, pergunte se o projeto está em outra pasta ou ofereça `/meuprojeto:comecar`.

## 2. Entender onde paramos

Leia `AGENTS.md`, `PROGRESSO.md` e as últimas linhas de `docs/DECISOES.md`. Rode `git status`, `git branch --show-current` e `git log --oneline -5`.

**Versão do meuprojeto.** Compare a linha `meuprojeto:` do `PROGRESSO.md` com a versão atual em [referencias/atualizacoes.md](referencias/atualizacoes.md) (sem a linha, é 0.1.0). Se for antiga, siga esse arquivo antes de continuar.

**Extensões base.** Confira se estão instaladas, como manda [../instalar/referencias/extensoes-base.md](../instalar/referencias/extensoes-base.md). Se faltar alguma, instale e peça para a pessoa reiniciar o Claude Code e digitar `/meuprojeto:continuar` de novo.

Confira se o git bate com o `PROGRESSO.md`:
- **Está num ramo `etapa/...`?** A etapa daquele ramo está em andamento ou aguardando aprovação. Continue nela.
- **Há alterações sem commit?** Provavelmente a última sessão parou no meio de uma etapa. Explique em linguagem simples o que está alterado e pergunte: **"Continuar de onde parou (Recomendado)"**, **"Ver o que foi feito"** ou **"Descartar e recomeçar a etapa"**. Descartar apaga trabalho: só faça com confirmação explícita.
- **Etapa marcada `[?]`** (aguardando aprovação)? Retome no passo 6 (apresentar e pedir aprovação).

Mostre um resumo curto:

```
📍 Onde paramos — <projeto>
✅ Aprovadas: 3 de 12   ▓▓▓░░░░░░░░░
▶️ Próxima: E04 — Página de serviços
⚠️ Pendências: ambiente de desenvolvimento
```

## 3. Escolher o que fazer

Se houver pendência que bloqueia a próxima etapa (ex.: ambiente pendente e a etapa precisa de código rodando), recomende resolvê-la primeiro, chamando a skill `meuprojeto:ambiente` ou `meuprojeto:instalar`.

Se a próxima etapa for a **Revisão de segurança**, siga a skill `meuprojeto:seguranca`. Se for a **Publicação**, siga a skill `meuprojeto:publicar`.

Pergunte:
- **"Seguir com <Exx — título> (Recomendado)"**
- **"Escolher outra etapa"**
- **"Mudar o plano"** (adicionar, remover ou reordenar etapas)
- **"Desfazer uma etapa aprovada"** ou **"Resolver uma pendência"** (use "Outro" se faltar espaço)

### Mudar o plano
Use o método de `superpowers:brainstorming`: entenda a ideia com uma pergunta por vez e, quando houver caminhos diferentes, ofereça 2 ou 3 com a sua recomendação.
- Ideia nova vira etapa nova, com o próximo ID livre (nunca renumere as existentes). Coloque-a na fase certa, com Objetivo, Pronto quando e Como verificar.
- Remover: marque `[-]` com o motivo; não apague a linha.
- Mostre o plano alterado, peça aprovação, registre em `docs/DECISOES.md` e no Histórico, e faça commit.

### Desfazer uma etapa aprovada
1. Pergunte qual etapa. Explique o efeito em linguagem simples: "o projeto volta a ficar como antes dessa etapa; o histórico continua guardado, então dá para refazer depois".
2. Encontre o commit da etapa (`git log --oneline --grep "^<ID>:"`). Avise se etapas aprovadas depois dela dependem do que vai sair: desfazer pode quebrá-las.
3. Peça confirmação explícita. Então rode `git revert --no-edit <commit>`. Se der conflito, pare, explique e pergunte antes de resolver.
4. Verifique se o projeto ainda roda (passo 5).
5. Marque a etapa `[<]` com o motivo, registre no Histórico e em `docs/DECISOES.md`, e faça `git push`. Pergunte se ela deve voltar ao plano como etapa nova.

## 4. Planejar e executar a etapa (superpowers)

1. **Explique antes** (2 ou 3 linhas): o que vamos fazer, por que agora e o que a pessoa vai ver no final.
2. **Ramo de rascunho:** a partir do `main` atualizado, crie `git switch -c etapa/<ID>-<titulo-curto>`. Explique em uma frase: "vou trabalhar num rascunho; só entra no projeto quando você aprovar". Marque a etapa `[~]` e atualize a seção **Agora** do `PROGRESSO.md`, incluindo o ramo.
3. **Decisões em aberto?** Se a etapa cria algo novo cujo comportamento ou aparência não está definido no briefing, use `superpowers:brainstorming`. Faça as perguntas pela AskUserQuestion e salve a especificação em `docs/specs/<ID>-<titulo>.md`.
4. **Plano detalhado:** use `superpowers:writing-plans`, em português, e salve em `docs/planos/<ID>-<titulo>.md`. Mostre um resumo de 3 a 6 linhas, não o plano inteiro, e siga. Pergunte só se o plano mudar algo que a pessoa vai ver e que não foi combinado.
5. **Execução:** use `superpowers:executing-plans`, nesta sessão e sem worktrees, como manda o `AGENTS.md`.
   - Quando houver lógica testável, use `superpowers:test-driven-development`.
   - Quando houver erro, use `superpowers:systematic-debugging`.
   - Em tudo que for tela, componente, estilo ou acessibilidade, use **ui-ux-pro-max** e siga `design-system/<projeto>/MASTER.md`.
   - Commits intermediários ficam no ramo de rascunho.
6. Conte o andamento pelas tarefas do plano ("tarefa 2 de 4").
7. Não faça nada fora da etapa. Se surgir algo importante, anote como sugestão de etapa nova e pergunte no fim.
8. Se a sessão precisar parar no meio, faça um commit no ramo de rascunho e preencha **Notas para retomar** com o que falta.

## 5. Verificar antes de pedir aprovação

A pessoa não deve aprovar algo que nunca viu funcionando. Siga `superpowers:verification-before-completion`:
- Rode o que `docs/AMBIENTE.md` indica: build, testes e lint, quando existirem.
- Rode o projeto. Em site ou aplicação web, abra no navegador com a ferramenta disponível (MCP do Playwright, Claude in Chrome ou navegador embutido) e confira a tela. Se não houver ferramenta, inicie o servidor e passe o endereço para a pessoa abrir.
- Em entrega visual, passe pela lista de conferência do ui-ux-pro-max (contraste, tamanho de toque, foco visível, celular).
- Em app de celular, peça para a pessoa abrir no Expo Go e dizer o que vê.
- Se a etapa mexeu com login, senhas, dados pessoais, pagamento, formulários ou chamadas a serviços externos, faça a **revisão rápida da etapa** da skill `meuprojeto:seguranca` (modo "Revisar esta etapa").
- Encontrou erro? Corrija e verifique de novo. Depois de 3 tentativas sem resolver, pare e explique honestamente o problema e as opções.

## 6. Apresentar a entrega e pedir aprovação

Marque a etapa `[?]` e apresente:

```
✅ Entrega E04 — Página de serviços

O que foi feito: ...
Como ver: abra http://localhost:4321/servicos
O que aprendemos: (2 a 4 itens, com termos novos explicados)
Arquivos alterados: (em linguagem simples)
Segurança: (só se houve revisão: "nada encontrado" ou o que foi corrigido)
```

Pergunte: **"Está aprovado?"**, com as opções **"Aprovado"**, **"Quero ajustar"** e **"Explique melhor"**. Não recomende a aprovação: a decisão é da pessoa.

### Se a pessoa pedir ajuste
1. Peça que descreva o ajuste. Se for vago ("ficou feio"), faça 1 ou 2 perguntas com opções concretas. Em ajuste visual, use o ui-ux-pro-max para montar as opções.
2. Registre no Histórico: `Ajuste pedido: ...`. Se o ajuste criar uma regra ou preferência (cor, tom do texto, comportamento), registre também em `docs/DECISOES.md` e, se for visual, no `MASTER.md` do sistema de design.
3. Se o ajuste for grande demais ou fugir da etapa, sugira transformá-lo em etapa nova.
4. Faça o ajuste no mesmo ramo de rascunho, verifique de novo (passo 5) e volte a pedir aprovação.

### Se for aprovado
1. Marque `[x]`, acrescente uma linha no Histórico (data, etapa, resumo) e atualize **Agora** com a próxima etapa (ramo: nenhum).
2. Atualize `docs/GLOSSARIO.md`, `docs/ARQUITETURA.md` e `docs/AMBIENTE.md` se a etapa mudou algo neles. Faça o commit dessas mudanças no ramo de rascunho.
3. Junte no `main` num único commit:
   ```powershell
   git switch main
   git merge --squash etapa/<ID>-<titulo-curto>
   git commit -m "<ID>: <título em minúsculas>"
   git branch -D etapa/<ID>-<titulo-curto>
   ```
   O `-D` é necessário porque o `--squash` não marca o ramo como juntado. Ele só apaga o rascunho, que já está inteiro no commit.
4. Se houver repositório remoto, `git push`. Nas primeiras vezes, explique o que são commit, ramo e push.
5. Comemore em uma linha. 🎉

## 7. Seguir ou parar

Pergunte: **"Seguir para <próxima etapa> (Recomendado)"** ou **"Parar por hoje"**.
- Depois de 2 ou 3 etapas na mesma sessão, recomende começar uma sessão nova (`/clear`): o contexto fica limpo e o `PROGRESSO.md` guarda tudo.
- Ao parar, confira se o `PROGRESSO.md` está atualizado e se não há alterações sem commit. Diga como retomar: `/meuprojeto:continuar`.

## Regras que não mudam
- Nunca marque `[x]` sem aprovação explícita.
- Nunca junte um ramo de rascunho no `main` sem aprovação.
- Nunca apague arquivos, desfaça commits ou use `git push --force` sem explicar e receber confirmação.
- Nunca coloque segredo em arquivo versionado.
- Publicação só pela skill `meuprojeto:publicar`, depois da Revisão de segurança.
