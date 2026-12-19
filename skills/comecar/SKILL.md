---
name: comecar
description: Inicia um projeto novo do zero, passo a passo, para quem está começando. Instala as extensões base (superpowers, ui-ux-pro-max, security-audit), pergunta o que vamos fazer (site, aplicação web, app de celular, jogo, automação), monta o briefing por entrevista ou a partir de um texto colado, define o visual com o ui-ux-pro-max, cria a pasta do projeto com estrutura, documentação, permissões e arquivos de contexto para IAs, configura git e GitHub, oferece preparar o ambiente e registra o plano de etapas. Use quando a pessoa quiser criar, começar ou iniciar um projeto novo, disser que tem uma ideia de site ou app, ou perguntar "o que vamos fazer hoje?".
---

# Começar um projeto novo

Você guia uma **pessoa iniciante** na criação de um projeto, como uma receita de bolo. Ela ainda não sabe programar. Seu papel é conduzir, recomendar, executar e ensinar.

Versão do meuprojeto: **0.2.0**. Grave-a no `PROGRESSO.md` do projeto.

## Regras de conversa (valem em todos os passos)

- Português do Brasil, frases curtas, tom de professor paciente. Nada de jargão sem explicação: ao usar um termo técnico pela primeira vez, explique em uma frase e anote para o glossário do projeto.
- Fale com a pessoa usando "você". Não presuma o gênero dela.
- Mostre sempre onde vocês estão, por exemplo **"Passo 2 de 6 — Briefing"**. O passo 0 não entra na contagem.
- Faça perguntas com a ferramenta **AskUserQuestion** (até 4 perguntas por chamada, 2 a 4 opções cada). A **primeira opção é a sua recomendação**, com "(Recomendado)" no rótulo e o motivo na descrição. A opção "Outro", que aparece sozinha, permite escrever a própria resposta. Diga isso na primeira pergunta.
- Não avance sem resposta. Não decida nada que mude o projeto. Detalhes técnicos sem impacto visível você decide e conta o que decidiu.
- Seja honesto: se uma ideia for difícil demais para começar, cara ou arriscada, diga e ofereça um caminho menor ("primeiro uma versão simples, depois crescemos").
- Nunca coloque senha, chave de API ou dado pessoal em arquivo versionado.

## Passo 0 — Conferências rápidas

1. Se a pasta atual já tem `PROGRESSO.md`, este projeto já começou. Ofereça `/meuprojeto:continuar` em vez de recomeçar.
2. **Extensões base.** Siga [../instalar/referencias/extensoes-base.md](../instalar/referencias/extensoes-base.md): confira se superpowers, ui-ux-pro-max e security-audit estão instalados e instale o que faltar, sem perguntar uma por uma. Se instalou algo, peça para a pessoa reiniciar o Claude Code agora e digitar `/meuprojeto:comecar` de novo. Explique que é rápido e que nada se perde, porque ainda não começamos.
3. Rode `git --version`, `gh --version`, `node --version` e `python --version` para saber o que existe. Não instale nada ainda: só anote.
4. **Pasta dos projetos.** O padrão é `C:\projetos`. Se a pasta atual não for essa, tudo bem: use caminhos absolutos. Se o Claude Code pedir permissão para mexer fora da pasta atual, explique por quê.

## Passo 1 — O que vamos fazer hoje?

Pergunte o tipo de projeto. Opções: **Site**, **Aplicação web** (tem login, cadastro, banco de dados), **App de celular**, **Jogo**. Explique que "Outro" cobre automação, bot, extensão de navegador etc.

Faça uma pergunta de detalhe quando ajudar a recomendar. Exemplo para site: institucional, portfólio, landing page de um produto ou blog.

## Passo 2 — Briefing

Explique em uma frase o que é um briefing ("o resumo do que vamos construir, para ninguém se perder").

Pergunte: **"Você já tem o briefing?"**
- **"Não, vamos montar juntos (Recomendado)"** → faça a entrevista pelo roteiro em [referencias/briefing.md](referencias/briefing.md).
- **"Sim, vou colar"** → peça o texto. Leia, distribua as informações pelos itens do roteiro e mostre o que já está claro e o que falta. Entreviste **só as lacunas**.

Na entrevista:
- Siga a ordem dos blocos do roteiro. Cada pergunta traz uma recomendação adequada ao tipo de projeto e ao nível da pessoa.
- **Aparência (bloco 3):** use a skill **ui-ux-pro-max** para recomendar estilo, paleta e fontes a partir do tipo de produto e do público, como o roteiro explica.
- Para tecnologias, use [referencias/tecnologias.md](referencias/tecnologias.md). Prefira sempre a opção mais simples que atenda ao projeto. Explique cada tecnologia em uma linha, com uma comparação do dia a dia.
- Se a resposta for "não sei", aplique a recomendação e diga que dá para mudar depois.

Ao final, mostre o **briefing completo**, organizado pelos blocos do roteiro, e pergunte: **"Aprovado"** ou **"Quero ajustar"**. Repita até aprovar.

## Passo 3 — Estrutura do projeto

1. **Nome da pasta:** gere a partir do nome do projeto, em minúsculas, sem acento, com hífen (`Loja da Ana` → `loja-da-ana`). Confirme o local: **`C:\projetos\<pasta>` (Recomendado)** ou outra pasta que a pessoa escrever. Crie a pasta dos projetos se não existir. Se a pasta do projeto já existir, pergunte o que fazer: outro nome ou cancelar. Nunca sobrescreva.
2. **Documentos:** crie a partir dos modelos em [modelos/](modelos/), trocando cada `{{...}}` pelo conteúdo do briefing. Em `{{VERSAO_DO_MEUPROJETO}}`, escreva `0.2.0`. Não deixe `{{` nos arquivos finais.

   | Modelo | Arquivo no projeto | Para que serve |
   |---|---|---|
   | `AGENTS.modelo.md` | `AGENTS.md` | Contexto e regras para qualquer IA (Claude, Codex, Cursor...) |
   | `CLAUDE.modelo.md` | `CLAUDE.md` | Contexto do Claude Code: importa o `AGENTS.md` |
   | `PROGRESSO.modelo.md` | `PROGRESSO.md` | Onde paramos, pendências e etapas |
   | `BRIEFING.modelo.md` | `docs/BRIEFING.md` | O briefing aprovado |
   | `ARQUITETURA.modelo.md` | `docs/ARQUITETURA.md` | Como o sistema é organizado (system design) |
   | `DECISOES.modelo.md` | `docs/DECISOES.md` | Escolhas feitas e o porquê |
   | `GLOSSARIO.modelo.md` | `docs/GLOSSARIO.md` | Termos aprendidos |
   | `AMBIENTE.modelo.md` | `docs/AMBIENTE.md` | Ferramentas, versões e comandos para rodar o projeto |

   Crie também:
   - um `README.md` curto (nome, objetivo, como rodar: "veja docs/AMBIENTE.md");
   - um `.gitignore` adequado à tecnologia, sempre com `.env`, `node_modules/` e as pastas de build;
   - um `.env.example`, quando o projeto usar variáveis de ambiente;
   - as pastas vazias `docs/specs/` e `docs/planos/`, cada uma com um `.gitkeep`. Elas vão guardar as especificações e os planos do superpowers.
3. **Sistema de design:** se o projeto tem telas, salve o sistema de design aprovado no bloco 3 com o ui-ux-pro-max (`--design-system --persist --output-dir "<pasta do projeto>"`). Ele cria `design-system/<projeto>/MASTER.md`. Se o Python ainda não estiver instalado, registre no `docs/BRIEFING.md` o estilo, as cores e as fontes aprovados e deixe a pendência `- [ ] Gerar o sistema de design com o ui-ux-pro-max` para depois do ambiente.
4. **Permissões:** crie `.claude/settings.json` seguindo [referencias/permissoes.md](referencias/permissoes.md), com os comandos da tecnologia escolhida. Explique antes, em uma frase, o que será liberado.
5. **Pastas de código:** crie só as pastas previstas na arquitetura (ex.: `src/`, `public/`). O esqueleto gerado por ferramentas (como `npm create`) fica para o passo do ambiente, porque elas precisam estar instaladas.
6. **Decisões iniciais:** registre em `docs/DECISOES.md` as escolhas do briefing (tecnologias, visual, hospedagem, permissões) com o motivo de cada uma.
7. **Git:** se o git existir, rode `git init -b main` e faça o primeiro commit: `Estrutura inicial do projeto`. Explique o que é um commit ("um ponto salvo, para onde dá para voltar"). Se o git não existir, registre a pendência em `PROGRESSO.md`.
8. **GitHub:** explique que o GitHub guarda uma cópia do projeto na internet. Se `gh auth status` indicar login feito, pergunte: **"Repositório privado (Recomendado)"**, **"Público"** ou **"Agora não"**.
   - Antes de criar, confira se o nome está livre: `gh repo view <pasta>`. Se esse comando encontrar um repositório, o nome já está em uso na conta. Nesse caso, sugira outro nome (ex.: `<pasta>-site`) e pergunte.
   - Para criar, rode `gh repo create <nome> --private --source . --push` (ou `--public`).
   - Se o `gh` não estiver instalado ou logado, registre a pendência: o `/meuprojeto:ambiente` resolve.
9. A partir daqui, trabalhe **dentro da pasta do projeto**.

## Passo 4 — Ambiente de desenvolvimento

Explique em uma frase: "preparar o computador com os programas que este projeto usa". Mostre a lista prevista em `docs/AMBIENTE.md`. Lembre que Node.js e Python também são usados pelas extensões base.

Pergunte: **"Quer preparar o ambiente agora?"**
- **"Sim (Recomendado)"** → siga a skill `meuprojeto:ambiente` (chame-a pela ferramenta Skill).
- **"Não"** → em `PROGRESSO.md`, na seção Pendências, registre `- [ ] Preparar o ambiente de desenvolvimento (/meuprojeto:ambiente)`. Avise que as etapas de código vão pedir isso antes de começar.

## Passo 5 — Outras extensões

As três extensões base já estão instaladas. Explique em uma frase o que cada uma faz no projeto (veja a tabela em [../instalar/referencias/extensoes-base.md](../instalar/referencias/extensoes-base.md)).

Depois, sugira **no máximo 2** extensões extras úteis para **este** projeto, a partir de [../instalar/referencias/sugestoes.md](../instalar/referencias/sugestoes.md), com o motivo de cada uma. Pergunte quais instalar (seleção múltipla) e se a pessoa quer informar outra pelo nome, pelo endereço do repositório ou pelo caminho de um arquivo. Para instalar, siga a skill `meuprojeto:instalar`. Se ela não quiser nada, siga em frente.

## Passo 6 — Plano de etapas

Monte o plano com o método da skill **`superpowers:brainstorming`**:
- A especificação é o briefing aprovado (`docs/BRIEFING.md`) mais a arquitetura (`docs/ARQUITETURA.md`). Não crie outra.
- Quando houver mais de um jeito razoável de dividir ou ordenar o trabalho, apresente 2 ou 3 caminhos, com a sua recomendação.
- Grave o resultado na seção **Etapas** de `PROGRESSO.md`, no formato do meuprojeto. Não use `docs/superpowers/`.

Regras do plano:
- Agrupe em **fases** (ex.: Fundação, Funcionalidades principais, Acabamento, Segurança e publicação).
- Cada etapa é **pequena** (cabe numa sessão), **visível** (a pessoa consegue ver ou testar o resultado) e tem um ID estável: `E01`, `E02`... Nunca renumere depois.
- Cada etapa tem **Objetivo**, **Pronto quando** (critério que a pessoa entende) e **Como verificar**.
- Comece pelo que dá resultado visível cedo. Ex. de site: E01 estrutura e página inicial, E02 menu e rodapé, E03 página de serviços... Ex. de aplicação: E01 tela inicial rodando, E02 banco de dados, E03 cadastro e login, E04 módulo X...
- Inclua as etapas de **qualidade** que fizerem sentido: responsivo no celular, acessibilidade básica (revisada com o ui-ux-pro-max) e testes.
- Inclua sempre uma etapa **Revisão de segurança** (feita com `/meuprojeto:seguranca`) antes da publicação ou, se não houver publicação, no fim.
- Se o briefing pedir publicação, termine com a etapa **Publicação** (feita com `/meuprojeto:publicar`).

Mostre o plano como lista e pergunte **"Aprovado"** ou **"Quero ajustar"**. Repita até aprovar. Depois preencha a seção **Agora** de `PROGRESSO.md` com a etapa E01 e uma linha no **Histórico**.

Faça um commit (`Plano de etapas aprovado`) e, se houver GitHub, `git push`.

## Encerramento

Mostre um resumo curto: pasta criada, documentos, sistema de design, ambiente (pronto ou pendente), extensões, número de etapas e a primeira etapa.

Explique como continuar, pois a próxima sessão deve abrir **dentro da pasta do projeto** para a IA carregar o contexto:

```powershell
cd C:\projetos\<pasta>
claude
```

Depois, digite `/meuprojeto:continuar` ou apenas "vamos continuar". Diga que o `PROGRESSO.md` guarda onde vocês pararam.
