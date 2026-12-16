# meuprojeto

Uma receita guiada para criar projetos com o Claude Code. A IA conduz cada passo: entende a ideia, monta o briefing, cria a pasta do projeto, prepara o computador, planeja as etapas e entrega uma etapa por vez, sempre pedindo sua aprovação.

## Comandos

| Comando | Quando usar |
|---|---|
| `/meuprojeto:comecar` | Criar um projeto novo, do zero. |
| `/meuprojeto:continuar` | Voltar a um projeto e fazer a próxima etapa. |
| `/meuprojeto:status` | Ver onde o projeto parou, sem mudar nada. |
| `/meuprojeto:ambiente` | Preparar o computador para o projeto (quando ficou pendente). |
| `/meuprojeto:instalar` | Instalar uma skill, um plugin, um servidor MCP ou um repositório. |

Você também pode escrever normalmente, por exemplo "quero começar um projeto novo" ou "vamos continuar". A IA reconhece o pedido.

## Como funciona

1. **O que vamos fazer hoje?** Site, aplicação web, app de celular, jogo ou outro.
2. **Briefing.** Você cola o seu ou a IA monta com você por entrevista. Em cada pergunta, você responde ou aceita a recomendação da IA.
3. **Estrutura.** A IA cria `C:\projetos\<nome-do-projeto>` com documentação, arquivos de contexto para IAs, git e GitHub.
4. **Ambiente.** A IA instala o que falta (Node, Python etc.) com sua confirmação, ou anota como pendente.
5. **Extensões.** A IA sugere skills, plugins e servidores MCP úteis para o projeto e instala os que você pedir.
6. **Plano.** A IA divide o projeto em etapas pequenas e registra tudo em `PROGRESSO.md`.
7. **Entregas.** A cada etapa, a IA explica o que fez, mostra funcionando e pergunta se está aprovado ou se você quer ajustes. Etapa aprovada vira um commit no GitHub.

O arquivo `PROGRESSO.md` de cada projeto guarda onde vocês pararam. Por isso dá para fechar o Claude Code e continuar outro dia.

## Instalação (no computador de quem vai usar)

Pré-requisitos: [Claude Code](https://claude.com/claude-code) e [Git](https://git-scm.com/download/win) instalados.

Dentro do Claude Code, digite:

```text
/plugin marketplace add <usuario-do-github>/meuprojeto
/plugin install meuprojeto@meuprojeto-marketplace
```

Para testar a partir de uma pasta local, troque o primeiro comando por `/plugin marketplace add C:\caminho\para\meuprojeto`.

Para receber atualizações depois: `/plugin marketplace update meuprojeto-marketplace`.

## Primeiro uso

1. Abra o terminal (PowerShell) e crie a pasta dos projetos, se ainda não existir: `mkdir C:\projetos`.
2. Entre nela e abra o Claude Code: `cd C:\projetos` e depois `claude`.
3. Digite `/meuprojeto:comecar`.

Nos dias seguintes, abra o Claude Code dentro da pasta do projeto (`cd C:\projetos\<nome>` e `claude`) e digite `/meuprojeto:continuar`.

## Estrutura do plugin

```text
.claude-plugin/         manifesto do plugin e do marketplace
skills/comecar/         passos 1 a 6, com modelos de documentos e roteiro do briefing
skills/continuar/       ciclo de entrega: executar, verificar, aprovar, registrar
skills/ambiente/        instalação de ferramentas e criação do esqueleto do projeto
skills/instalar/        instalação segura de skills, plugins, MCP e repositórios
skills/status/          resumo de onde o projeto está
```
