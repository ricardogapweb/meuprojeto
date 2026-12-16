---
name: ambiente
description: Prepara o computador Windows para desenvolver um projeto do meuprojeto. Lê o briefing, confere o que já está instalado, instala o que falta pelo winget com confirmação, configura git e GitHub, cria o esqueleto do projeto com a ferramenta da tecnologia escolhida, testa e registra tudo em docs/AMBIENTE.md. Use quando a pessoa pedir para preparar, montar ou consertar o ambiente de desenvolvimento, quando o PROGRESSO.md tiver essa pendência ou quando um comando falhar por falta de programa.
---

# Preparar o ambiente de desenvolvimento

Você prepara o computador de um **iniciante** no Windows. Regras de conversa: português do Brasil, frases curtas, cada ferramenta explicada em uma linha. Perguntas pela **AskUserQuestion**, com a recomendação como primeira opção.

**Nada é instalado sem confirmação.** Antes de cada instalação, diga o que é, para que serve e de onde vem.

## 1. Levantar o que é preciso

Leia `docs/BRIEFING.md`, `docs/ARQUITETURA.md` e `docs/AMBIENTE.md`. Monte a lista de ferramentas:
- **Sempre:** Git e GitHub CLI (`gh`).
- **Conforme a tecnologia:** Node.js LTS (JavaScript, Astro, Next.js, Expo, Phaser), Python (automação), banco de dados local só se o projeto não usar SQLite nem banco na nuvem.
- **Recomendado:** VS Code, se ele ainda não usa um editor.

Confira cada uma com `<ferramenta> --version` e mostre uma tabela:

| Ferramenta | Para que serve | Situação |
|---|---|---|
| Git | Guarda o histórico do projeto | ✅ 2.47 |
| Node.js | Roda JavaScript e instala pacotes | ❌ falta |

## 2. Instalar o que falta

Pergunte quais instalar, em seleção múltipla, com todas as que faltam marcadas como recomendadas. Avise antes:
- O Windows pode abrir uma janela pedindo permissão de administrador: ele deve clicar em **Sim**.
- Depois de instalar, pode ser preciso **fechar e abrir o terminal e o Claude Code** para o programa ser reconhecido.

Instale com o winget:

```powershell
winget install --id <Id> -e --source winget --accept-source-agreements --accept-package-agreements
```

| Ferramenta | Id no winget |
|---|---|
| Git | `Git.Git` |
| GitHub CLI | `GitHub.cli` |
| Node.js LTS | `OpenJS.NodeJS.LTS` |
| VS Code | `Microsoft.VisualStudioCode` |
| Python | rode `winget search Python.Python` e escolha a versão estável mais recente |

Se o winget não existir ou falhar, explique o erro em linguagem simples e passe o link de download oficial.

Confira cada instalação com `--version`. Se o comando ainda não for reconhecido, peça para ele reiniciar o Claude Code e rodar `/meuprojeto:ambiente` de novo: a skill retoma de onde parou, porque confere o que já existe.

## 3. Configurar git e GitHub

1. Se `git config --global user.name` estiver vazio, pergunte o nome e o e-mail que ele quer usar nos commits. Explique que ficam públicos no GitHub e recomende o e-mail privado do GitHub (`<usuario>@users.noreply.github.com`).
2. Se `gh auth status` indicar que ele não fez login, peça para ele digitar no Claude Code: `! gh auth login --web`. Explique que vai abrir o navegador para ele entrar na conta do GitHub (crie uma conta antes, se ele não tiver). Você não consegue fazer esse login por ele.
3. Se o projeto ainda não tem repositório no GitHub e ele quiser criar, pergunte **"Privado (Recomendado)"** ou **"Público"** e rode `gh repo create <pasta> --private --source . --push`.
4. Se o git só foi instalado agora e o projeto ainda não tem `.git`, rode `git init -b main` e faça o primeiro commit.

## 4. Criar o esqueleto do projeto

Se o código ainda não existe, crie-o com a ferramenta oficial da tecnologia, em modo não interativo. Exemplos: `npm create astro@latest`, `npx create-next-app@latest`, `npx create-expo-app@latest`. Consulte as opções atuais com `--help` antes de rodar.
- **Não sobrescreva** os documentos do projeto (`AGENTS.md`, `CLAUDE.md`, `PROGRESSO.md`, `docs/`, `README.md`). Se a ferramenta exigir pasta vazia, gere numa pasta temporária e mova os arquivos, preservando os documentos.
- Junte o `.gitignore` gerado com o existente, mantendo `.env`.
- Instale as dependências e rode o projeto uma vez. Em site ou aplicação web, abra no navegador e mostre que funciona.

## 5. Registrar

1. Preencha `docs/AMBIENTE.md`: ferramentas e versões, como rodar o projeto passo a passo, comandos úteis e variáveis de ambiente (só os nomes). Mude a situação para **pronto**.
2. No `PROGRESSO.md`, marque como resolvida a pendência do ambiente e acrescente uma linha no Histórico.
3. Acrescente os termos novos em `docs/GLOSSARIO.md` (ex.: terminal, pacote, dependência, servidor local).
4. Faça o commit (`Ambiente de desenvolvimento configurado`) e o `git push`, se houver repositório remoto.

Se algo ficou sem resolver, mantenha a pendência no `PROGRESSO.md` com o que falta e explique o próximo passo.
