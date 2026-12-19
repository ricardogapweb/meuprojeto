# Atualizar projetos criados com versões antigas do meuprojeto

Versão atual do meuprojeto: **0.2.0**.

A versão que criou o projeto fica no topo do `PROGRESSO.md` (`meuprojeto: x.y.z`). Se a linha não existir, o projeto é da **0.1.0**.

Quando a versão do projeto for menor que a atual:
1. Explique em uma frase: "o meuprojeto ganhou novidades desde que este projeto foi criado".
2. Liste as mudanças que se aplicam, em linguagem simples, a partir das seções abaixo.
3. Pergunte: **"Atualizar agora (Recomendado)"** ou **"Depois"**. Com "Depois", registre a pendência `- [ ] Atualizar o projeto para o meuprojeto <versão> (/meuprojeto:continuar)` e siga.
4. Aplique as mudanças de cada versão, em ordem. **Nunca apague conteúdo escrito no projeto:** acrescente ou substitua só as seções indicadas.
5. Atualize a linha `meuprojeto:` do `PROGRESSO.md`, registre no Histórico e faça o commit `Projeto atualizado para o meuprojeto <versão>`.

## 0.1.0 → 0.2.0

1. **Extensões base:** confira e instale superpowers, ui-ux-pro-max e security-audit ([../../instalar/referencias/extensoes-base.md](../../instalar/referencias/extensoes-base.md)). Acrescente as três em `docs/AMBIENTE.md`, seção Extensões instaladas.
2. **`AGENTS.md`:** substitua as seções "Como trabalhamos", "Segurança e custos" e "Comandos do framework meuprojeto" pelas do modelo atual ([../../comecar/modelos/AGENTS.modelo.md](../../comecar/modelos/AGENTS.modelo.md)). Acrescente a seção "Extensões obrigatórias e como usá-las". Mantenha as demais seções como estão.
3. **`PROGRESSO.md`:** acrescente a linha `> meuprojeto: 0.2.0` no topo, a linha "Ramo de rascunho" na seção Agora e o `[<] desfeita` na legenda.
4. **Pastas:** crie `docs/specs/` e `docs/planos/` com `.gitkeep`.
5. **Permissões:** crie `.claude/settings.json` ([../../comecar/referencias/permissoes.md](../../comecar/referencias/permissoes.md)). Se o arquivo já existir, só acrescente as regras que faltam.
6. **Plano:** se ainda não houver, proponha a etapa **Revisão de segurança** antes da Publicação, com o próximo ID livre.
7. **Glossário:** acrescente o termo "Ramo (branch)".
8. **Sistema de design:** se o projeto tem telas e ainda não tem `design-system/`, ofereça gerá-lo com o ui-ux-pro-max a partir do estilo já registrado no briefing.

<!-- Ao lançar uma nova versão: acrescente uma seção "x.y.z → nova" acima desta linha e atualize a versão atual no topo, em comecar/SKILL.md, em status/SKILL.md, em .claude-plugin/plugin.json e em .claude-plugin/marketplace.json. -->
