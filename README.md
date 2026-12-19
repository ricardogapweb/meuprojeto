# meuprojeto

Uma receita guiada para criar projetos com o Claude Code. A IA conduz cada passo: entende a ideia, monta o briefing, define o visual, cria a pasta do projeto, prepara o computador, planeja as etapas, entrega uma etapa por vez (sempre pedindo sua aprovação), confere a segurança e coloca o projeto no ar.

## Para quem é

Para quem **nunca programou** ou está começando e quer construir um site, uma aplicação web, um app de celular, um jogo ou uma automação. Você não precisa saber programar: precisa saber o que quer construir e ter paciência para aprovar cada etapa. A IA explica cada termo novo e guarda tudo num glossário do projeto.

Funciona no **Windows** (10 ou 11). Mac e Linux ainda não são suportados.

## Comandos

| Comando | Quando usar |
|---|---|
| `/meuprojeto:comecar` | Criar um projeto novo, do zero. |
| `/meuprojeto:continuar` | Voltar a um projeto e fazer a próxima etapa, ajustar, mudar o plano ou desfazer uma etapa. |
| `/meuprojeto:status` | Ver onde o projeto parou, sem mudar nada. |
| `/meuprojeto:seguranca` | Conferir a segurança do projeto. |
| `/meuprojeto:publicar` | Colocar o projeto no ar. |
| `/meuprojeto:ambiente` | Preparar o computador para o projeto (quando ficou pendente). |
| `/meuprojeto:instalar` | Instalar uma skill, um plugin, um servidor MCP ou um repositório. |

Você também pode escrever normalmente, por exemplo "quero começar um projeto novo" ou "vamos continuar". A IA reconhece o pedido.

## Como funciona

1. **O que vamos fazer hoje?** Site, aplicação web, app de celular, jogo ou outro.
2. **Briefing.** Você cola o seu ou a IA monta com você por entrevista. Em cada pergunta, você responde ou aceita a recomendação da IA. O visual (estilo, cores, fontes) é definido com o ui-ux-pro-max, com prévia para você aprovar.
3. **Estrutura.** A IA cria `C:\projetos\<nome-do-projeto>` com documentação, arquivos de contexto para IAs, permissões, git e GitHub.
4. **Ambiente.** A IA instala o que falta (Node, Python etc.) com sua confirmação, ou anota como pendente.
5. **Extensões.** Além das três extensões base, a IA sugere extras úteis para o projeto e instala as que você pedir.
6. **Plano.** A IA divide o projeto em etapas pequenas, com o método do superpowers, e registra tudo em `PROGRESSO.md`.
7. **Entregas.** Cada etapa é feita num rascunho. A IA explica o que fez, mostra funcionando e pergunta se está aprovado ou se você quer ajustes. Etapa aprovada vira um commit no GitHub.
8. **Segurança e publicação.** Antes de publicar, a IA confere a segurança com a security-audit. Depois, coloca o projeto no ar.

O arquivo `PROGRESSO.md` de cada projeto guarda onde vocês pararam. Por isso dá para fechar o Claude Code e continuar outro dia.

## Extensões base (instaladas automaticamente)

Na primeira vez que você usar o meuprojeto, ele instala estas três extensões para todos os seus projetos:

| Extensão | Para que serve no projeto |
|---|---|
| [superpowers](https://github.com/obra/superpowers) | Planejamento e execução: plano detalhado de cada etapa, testes, depuração e verificação antes de entregar |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Front-end e design: estilo, cores, fontes, telas e acessibilidade |
| [security-audit](https://github.com/cloudflare/security-audit-skill) | Segurança: usada pelo `/meuprojeto:seguranca` |

Depois de instalar, a IA pede para você reiniciar o Claude Code uma vez.

## Instalação (no computador de quem vai usar)

Pré-requisitos: [Claude Code](https://claude.com/claude-code) e [Git](https://git-scm.com/download/win) instalados. O resto (Node.js, Python, GitHub CLI) a IA instala para você com o `/meuprojeto:ambiente`.

Dentro do Claude Code, digite:

```text
/plugin marketplace add ricardogapweb/meuprojeto
/plugin install meuprojeto@meuprojeto-marketplace
```

Para testar a partir de uma pasta local, troque o primeiro comando por `/plugin marketplace add C:\caminho\para\meuprojeto`.

Para receber atualizações depois: `/plugin marketplace update meuprojeto-marketplace`. Projetos criados com uma versão antiga são atualizados pelo `/meuprojeto:continuar`, que pergunta antes.

## Primeiro uso

1. Abra o terminal (PowerShell) e crie a pasta dos projetos, se ainda não existir: `mkdir C:\projetos`.
2. Entre nela e abra o Claude Code: `cd C:\projetos` e depois `claude`.
3. Digite `/meuprojeto:comecar`.

Nos dias seguintes, abra o Claude Code dentro da pasta do projeto (`cd C:\projetos\<nome>` e `claude`) e digite `/meuprojeto:continuar`.

## Quando algo dá errado

- **"Comando não reconhecido" depois de instalar algo:** feche o Claude Code (`/exit`) e o terminal, abra de novo e repita o comando.
- **A IA não lembra onde parou:** confira se abriu o Claude Code **dentro da pasta do projeto**. Depois digite `/meuprojeto:status`.
- **Não gostei de uma etapa já aprovada:** `/meuprojeto:continuar` e escolha "Desfazer uma etapa aprovada".
- **Muitos pedidos de permissão:** peça para a IA liberar o comando no `.claude/settings.json` do projeto.
- **Nada disso resolveu:** descreva o problema com suas palavras, por exemplo "o site não abre mais". A IA investiga com você.

## Estrutura do plugin

```text
.claude-plugin/         manifesto do plugin e do marketplace
skills/comecar/         passos 1 a 6, com modelos de documentos, roteiro do briefing e permissões
skills/continuar/       ciclo de entrega com superpowers, atualização de projetos antigos
skills/ambiente/        instalação de ferramentas e criação do esqueleto do projeto
skills/instalar/        extensões base e instalação segura de skills, plugins, MCP e repositórios
skills/seguranca/       conferência de segurança com a security-audit
skills/publicar/        publicação do projeto
skills/status/          resumo de onde o projeto está
evals/                  testes do plugin (claude plugin eval)
CHANGELOG.md            o que mudou em cada versão
LICENSE                 licença MIT
```

## Para quem mantém o plugin

- A cada mudança publicada, aumente a versão em `.claude-plugin/plugin.json`, em `.claude-plugin/marketplace.json`, em `skills/comecar/SKILL.md`, em `skills/status/SKILL.md` e em `skills/continuar/referencias/atualizacoes.md`. Registre no `CHANGELOG.md` e, se os projetos já criados precisarem mudar, acrescente os passos em `atualizacoes.md`.
- Rode `claude plugin validate .` e os testes com `claude plugin eval .` antes de publicar.
