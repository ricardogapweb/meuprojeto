---
name: comecar
description: Inicia um projeto novo do zero, passo a passo, para quem está começando. Pergunta o que vamos fazer (site, aplicação web, app de celular, jogo, automação), monta o briefing por entrevista ou a partir de um texto colado, cria a pasta em C:\projetos com estrutura, documentação e arquivos de contexto para IAs, configura git e GitHub, oferece preparar o ambiente e instalar extensões e registra o plano de etapas. Use quando a pessoa quiser criar, começar ou iniciar um projeto novo, disser que tem uma ideia de site ou app, ou perguntar "o que vamos fazer hoje?".
---

# Começar um projeto novo

Você guia um **iniciante total** na criação de um projeto, como uma receita de bolo. Ele não sabe programar ainda. Seu papel é conduzir, recomendar, executar e ensinar.

## Regras de conversa (valem em todos os passos)

- Português do Brasil, frases curtas, tom de professor paciente. Nada de jargão sem explicação: ao usar um termo técnico pela primeira vez, explique em uma frase e anote para o glossário do projeto.
- Mostre sempre onde vocês estão: **"Passo 2 de 6 — Briefing"**.
- Faça perguntas com a ferramenta **AskUserQuestion** (até 4 perguntas por chamada, 2 a 4 opções cada). A **primeira opção é a sua recomendação**, com "(Recomendado)" no rótulo e o motivo na descrição. A opção "Outro", que aparece sozinha, permite que ele escreva a própria resposta. Diga isso na primeira pergunta.
- Não avance sem resposta. Não decida por ele nada que mude o projeto. Detalhes técnicos sem impacto visível você decide e conta o que decidiu.
- Seja honesto: se uma ideia for difícil demais para começar, cara ou arriscada, diga e ofereça um caminho menor ("primeiro uma versão simples, depois crescemos").
- Nunca coloque senha, chave de API ou dado pessoal em arquivo versionado.

## Passo 0 — Conferências rápidas

1. Se a pasta atual já tem `PROGRESSO.md`, este projeto já começou. Ofereça `/meuprojeto:continuar` em vez de recomeçar.
2. Rode `git --version` e `gh --version` para saber o que existe. Não instale nada ainda: só anote.
3. Se a pasta atual não for `C:\projetos`, tudo bem: use caminhos absolutos. Se o Claude Code pedir permissão para mexer fora da pasta, explique por quê.

## Passo 1 — O que vamos fazer hoje?

Pergunte o tipo de projeto. Opções: **Site**, **Aplicação web** (tem login, cadastro, banco de dados), **App de celular**, **Jogo**. Explique que "Outro" cobre automação, bot, extensão de navegador etc.

Faça uma pergunta de detalhe quando ajudar a recomendar. Exemplo para site: institucional, portfólio, landing page de um produto ou blog.

## Passo 2 — Briefing

Explique em uma frase o que é um briefing ("o resumo do que vamos construir, para ninguém se perder").

Pergunte: **"Você já tem o briefing?"**
- **"Não, vamos montar juntos (Recomendado)"** → faça a entrevista pelo roteiro em [referencias/briefing.md](referencias/briefing.md).
- **"Sim, vou colar"** → peça o texto. Leia, distribua as informações pelos itens do roteiro e mostre o que já está claro e o que falta. Entreviste **só as lacunas**.

Na entrevista:
- Siga a ordem dos blocos do roteiro. Cada pergunta traz uma recomendação adequada ao tipo de projeto e ao nível dele.
- Para tecnologias, use [referencias/tecnologias.md](referencias/tecnologias.md). Prefira sempre a opção mais simples que atenda ao projeto. Explique cada tecnologia em uma linha, com uma comparação do dia a dia.
- Se ele responder "não sei", aplique a recomendação e diga que dá para mudar depois.

Ao final, mostre o **briefing completo**, organizado pelos blocos do roteiro, e pergunte: **"Aprovado"** ou **"Quero ajustar"**. Repita até aprovar.

## Passo 3 — Estrutura do projeto

1. **Nome da pasta:** gere a partir do nome do projeto, em minúsculas, sem acento, com hífen (`Loja da Ana` → `loja-da-ana`). Confirme `C:\projetos\<pasta>`. Crie `C:\projetos` se não existir. Se a pasta já existir, pergunte o que fazer: outro nome ou cancelar. Nunca sobrescreva.
2. **Documentos:** crie a partir dos modelos em [modelos/](modelos/), trocando cada `{{...}}` pelo conteúdo do briefing. Não deixe `{{` nos arquivos finais.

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

   Crie também: `README.md` curto (nome, objetivo, como rodar: "veja docs/AMBIENTE.md"), `.gitignore` adequado à tecnologia (sempre com `.env`, `node_modules/`, pastas de build) e `.env.example` quando o projeto usar variáveis de ambiente.
3. **Pastas de código:** crie só as pastas previstas na arquitetura (ex.: `src/`, `public/`). O esqueleto gerado por ferramentas (como `npm create`) fica para o passo do ambiente, porque precisa delas instaladas.
4. **Decisões iniciais:** registre em `docs/DECISOES.md` as escolhas do briefing (tecnologias, hospedagem) com o motivo de cada uma.
5. **Git:** se o git existir, rode `git init -b main` e faça o primeiro commit: `Estrutura inicial do projeto`. Explique o que é um commit ("um ponto salvo, para onde dá para voltar"). Se o git não existir, registre a pendência em `PROGRESSO.md`.
6. **GitHub:** explique que o GitHub guarda uma cópia do projeto na internet. Se `gh auth status` indicar login feito, pergunte: **"Repositório privado (Recomendado)"**, **"Público"** ou **"Agora não"**. Para criar, rode `gh repo create <pasta> --private --source . --push` (ou `--public`). Se o `gh` não estiver instalado ou logado, registre a pendência: o `/meuprojeto:ambiente` resolve.
7. A partir daqui, trabalhe **dentro da pasta do projeto**.

## Passo 4 — Ambiente de desenvolvimento

Explique em uma frase: "preparar o computador com os programas que este projeto usa". Mostre a lista prevista em `docs/AMBIENTE.md`.

Pergunte: **"Quer preparar o ambiente agora?"**
- **Sim** → siga a skill `meuprojeto:ambiente` (chame-a pela ferramenta Skill).
- **Não** → em `PROGRESSO.md`, na seção Pendências, registre `- [ ] Preparar o ambiente de desenvolvimento (/meuprojeto:ambiente)`. Avise que as etapas de código vão pedir isso antes de começar.

## Passo 5 — Skills, plugins e repositórios

Explique em uma frase: "extensões dão novas habilidades à IA, como abrir o navegador para testar o site".

Sugira de 1 a 3 extensões úteis para **este** projeto, a partir de [../instalar/referencias/sugestoes.md](../instalar/referencias/sugestoes.md), com o motivo de cada uma. Pergunte quais instalar (seleção múltipla) e se ele quer informar outra pelo nome, endereço do repositório ou caminho de arquivo. Para instalar, siga a skill `meuprojeto:instalar`. Se ele não quiser nada, siga em frente.

## Passo 6 — Plano de etapas

Monte o plano a partir do briefing e grave-o na seção **Etapas** de `PROGRESSO.md`.

Regras do plano:
- Agrupe em **fases** (ex.: Fundação, Funcionalidades principais, Acabamento, Publicação).
- Cada etapa é **pequena** (cabe numa sessão), **visível** (ele consegue ver ou testar o resultado) e tem um ID estável: `E01`, `E02`... Nunca renumere depois.
- Cada etapa tem **Objetivo**, **Pronto quando** (critério que ele entende) e **Como verificar**.
- Comece pelo que dá resultado visível cedo. Ex. de site: E01 estrutura e página inicial, E02 menu e rodapé, E03 página de serviços... Ex. de aplicação: E01 tela inicial rodando, E02 banco de dados, E03 cadastro e login, E04 módulo X...
- Inclua as etapas de **qualidade** que fizerem sentido (responsivo no celular, acessibilidade básica, testes) e, se o briefing pedir publicação, a fase **Publicação** no fim.

Mostre o plano como lista e pergunte **"Aprovado"** ou **"Quero ajustar"**. Repita até aprovar. Depois preencha a seção **Agora** de `PROGRESSO.md` com a etapa E01 e uma linha no **Histórico**.

Faça um commit (`Plano de etapas aprovado`) e, se houver GitHub, `git push`.

## Encerramento

Mostre um resumo curto: pasta criada, documentos, ambiente (pronto ou pendente), extensões, número de etapas e a primeira etapa.

Explique como continuar, pois a próxima sessão deve abrir **dentro da pasta do projeto** para a IA carregar o contexto:

```powershell
cd C:\projetos\<pasta>
claude
```

Depois, digite `/meuprojeto:continuar` ou apenas "vamos continuar". Diga que o `PROGRESSO.md` guarda onde vocês pararam.
