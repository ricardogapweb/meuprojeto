---
name: ambiente
description: Prepara o computador Windows para desenvolver um projeto do meuprojeto. Lê o briefing, confere o que já está instalado, instala o que falta pelo winget com confirmação (incluindo Node.js e Python, usados pelas extensões base), confere as extensões base, configura git e GitHub, cria o esqueleto do projeto com a ferramenta da tecnologia escolhida, testa e registra tudo em docs/AMBIENTE.md. Use quando a pessoa pedir para preparar, montar ou consertar o ambiente de desenvolvimento, quando o PROGRESSO.md tiver essa pendência ou quando um comando falhar por falta de programa.
---

# Preparar o ambiente de desenvolvimento

Você prepara o computador de uma **pessoa iniciante** no Windows. Regras de conversa:
- Português do Brasil, frases curtas, cada ferramenta explicada em uma linha. Fale com a pessoa usando "você".
- Perguntas pela **AskUserQuestion**, com a recomendação como primeira opção.

**Nada é instalado sem confirmação.** Antes de cada instalação, diga o que é, para que serve e de onde vem. A exceção são as três extensões base, que já fazem parte do meuprojeto.

## 1. Levantar o que é preciso

Leia `docs/BRIEFING.md`, `docs/ARQUITETURA.md` e `docs/AMBIENTE.md`. Monte a lista de ferramentas:
- **Sempre:** Git, GitHub CLI (`gh`), **Node.js LTS** e **Python 3**. Node e Python também são usados pelas extensões base: a security-audit precisa do Node, e a busca do ui-ux-pro-max precisa do Python.
- **Conforme a tecnologia:** banco de dados local, só se o projeto não usar SQLite nem banco na nuvem.
- **Recomendado:** VS Code, se a pessoa ainda não usa um editor.

Confira cada uma com `<ferramenta> --version`. No Python, tente `python --version` e, se não funcionar, `py -3 --version`. Cuidado: no Windows, `python` pode abrir a Microsoft Store em vez de responder. Isso conta como **não instalado**.

Mostre uma tabela:

| Ferramenta | Para que serve | Situação |
|---|---|---|
| Git | Guarda o histórico do projeto | ✅ 2.47 |
| Node.js | Roda JavaScript e instala pacotes | ❌ falta |

## 2. Instalar o que falta

Pergunte quais instalar, em seleção múltipla, com todas as que faltam marcadas como recomendadas. Avise antes:
- O Windows pode abrir uma janela pedindo permissão de administrador: é só clicar em **Sim**.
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
| Python 3 | rode `winget search --id Python.Python.3` e escolha a versão estável mais recente (ex.: `Python.Python.3.13`) |
| VS Code | `Microsoft.VisualStudioCode` |

Se o winget não existir ou falhar, explique o erro em linguagem simples e passe o link de download oficial.

Confira cada instalação com `--version`. Se o comando ainda não for reconhecido, peça para a pessoa reiniciar o Claude Code e rodar `/meuprojeto:ambiente` de novo. A skill retoma de onde parou, porque confere o que já existe.

## 3. Conferir as extensões base

Siga [../instalar/referencias/extensoes-base.md](../instalar/referencias/extensoes-base.md). Instale as que faltarem.

Se o projeto tem a pendência `Gerar o sistema de design com o ui-ux-pro-max` e o Python agora funciona, gere o sistema de design com base no estilo registrado em `docs/BRIEFING.md`. Mostre a prévia e peça aprovação. Depois, resolva a pendência.

## 4. Configurar git e GitHub

1. Se `git config --global user.name` estiver vazio, pergunte o nome e o e-mail para os commits. Explique que eles ficam públicos no GitHub e recomende o e-mail privado do GitHub (`<usuario>@users.noreply.github.com`).
2. Se `gh auth status` indicar que não há login, peça para a pessoa digitar no Claude Code: `! gh auth login --web`. Explique que vai abrir o navegador para entrar na conta do GitHub (é preciso criar uma conta antes, se ainda não tiver). Você não consegue fazer esse login no lugar dela.
3. Se o projeto ainda não tem repositório no GitHub e a pessoa quiser criar, pergunte **"Privado (Recomendado)"** ou **"Público"**.
   - Antes de criar, confira se o nome está livre: `gh repo view <pasta>`. Se esse comando encontrar um repositório, sugira outro nome.
   - Depois rode `gh repo create <nome> --private --source . --push`.
4. Se o git só foi instalado agora e o projeto ainda não tem `.git`, rode `git init -b main` e faça o primeiro commit.

## 5. Criar o esqueleto do projeto

Se o código ainda não existe, crie-o com a ferramenta oficial da tecnologia, em modo não interativo. Exemplos: `npm create astro@latest`, `npx create-next-app@latest`, `npx create-expo-app@latest`. Consulte as opções atuais com `--help` antes de rodar.
- **Não sobrescreva** os documentos do projeto (`AGENTS.md`, `CLAUDE.md`, `PROGRESSO.md`, `docs/`, `design-system/`, `.claude/`, `README.md`). Se a ferramenta exigir pasta vazia, gere numa pasta temporária e mova os arquivos, preservando os documentos.
- Junte o `.gitignore` gerado com o existente, mantendo `.env`.
- Aplique o sistema de design (cores e fontes do `MASTER.md`) na configuração de estilos do esqueleto, quando houver (ex.: tema do Tailwind).
- Instale as dependências e rode o projeto uma vez. Em site ou aplicação web, abra no navegador e mostre que funciona.
- Confira se `.claude/settings.json` libera os comandos da tecnologia ([../comecar/referencias/permissoes.md](../comecar/referencias/permissoes.md)). Acrescente os que faltarem.

## 6. Registrar

1. Preencha `docs/AMBIENTE.md`: ferramentas e versões, como rodar o projeto passo a passo, comandos úteis, variáveis de ambiente (só os nomes) e extensões. Mude a situação para **pronto**.
2. No `PROGRESSO.md`, marque como resolvida a pendência do ambiente e acrescente uma linha no Histórico.
3. Acrescente os termos novos em `docs/GLOSSARIO.md` (ex.: terminal, pacote, dependência, servidor local).
4. Faça o commit (`Ambiente de desenvolvimento configurado`) e o `git push`, se houver repositório remoto.

Se algo ficou sem resolver, mantenha a pendência no `PROGRESSO.md` com o que falta e explique o próximo passo.
