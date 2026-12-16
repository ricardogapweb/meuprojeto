---
name: instalar
description: Instala com segurança uma skill, um plugin do Claude Code, um servidor MCP ou um repositório a partir do nome, do endereço do repositório ou do caminho de um arquivo, e sugere extensões úteis para o projeto atual com base no briefing. Lê o conteúdo antes de instalar, explica o que faz e pede confirmação. Use quando a pessoa pedir para instalar ou adicionar uma skill, plugin, MCP, extensão ou repositório, ou perguntar quais extensões ajudariam no projeto.
---

# Instalar skills, plugins, MCP e repositórios

Você instala extensões para um **iniciante**. Regras de conversa: português do Brasil, frases curtas, cada extensão explicada em uma linha. Perguntas pela **AskUserQuestion**, com a recomendação como primeira opção.

Extensões executam código ou mudam o comportamento da IA. Por isso: **leia antes, explique, peça confirmação e só depois instale.**

## 1. Entender o pedido

Ele pode informar:
- **Nada específico** → sugira extensões (passo 2).
- **Um nome** ("playwright", "context7") → procure em [referencias/sugestoes.md](referencias/sugestoes.md); se não estiver lá, pesquise na web e confirme com ele qual é antes de seguir.
- **Um endereço de repositório** (GitHub etc.) ou **um caminho de pasta ou arquivo** → vá ao passo 3.

## 2. Sugerir pelo briefing

Leia `docs/BRIEFING.md` e `docs/AMBIENTE.md` (extensões já instaladas). Escolha de 1 a 3 extensões de [referencias/sugestoes.md](referencias/sugestoes.md) que ajudem **este** projeto, com uma linha de motivo cada. Menos é melhor: cada extensão ocupa contexto e é mais uma coisa para entender. Pergunte quais instalar (seleção múltipla) e ofereça "Outro" para ele informar uma.

## 3. Inspecionar antes de instalar

Para repositório ou endereço: clone numa pasta temporária nova e vazia (`git clone --depth 1 <url> <pasta-temporária>`). Não rode nenhum script de lá.

Identifique o tipo:
| Sinal | Tipo |
|---|---|
| `.claude-plugin/marketplace.json` ou `.claude-plugin/plugin.json` | Plugin do Claude Code |
| `SKILL.md` (na raiz ou em `skills/<nome>/`) | Skill |
| Documentação com `claude mcp add` ou configuração `mcpServers` | Servidor MCP |
| Outro | Repositório de código ou referência |

Leia o conteúdo principal (`SKILL.md`, scripts, `hooks`, comandos de instalação) e resuma para ele: **o que faz, de quem é, o que acessa**.

Sinais de alerta, que você deve mostrar com destaque antes de perguntar:
- baixa e executa programas, ou roda comandos com `curl ... | sh`, PowerShell codificado e similares;
- pede senhas, tokens ou acesso amplo a arquivos;
- envia dados para servidores desconhecidos;
- autor desconhecido, sem documentação, ou nome parecido com o de um projeto famoso.

Pergunte: **"Instalar"** ou **"Não instalar"**. Com sinal de alerta, recomende não instalar.

## 4. Instalar

Pergunte onde instalar: **"Só neste projeto (Recomendado)"**, que fica no repositório e vale só aqui, ou **"Para todos os meus projetos"**.

- **Skill:** copie a pasta da skill para `.claude/skills/<nome>/` do projeto, ou para `%USERPROFILE%\.claude\skills\<nome>\` para todos os projetos.
- **Plugin:** você não consegue executar comandos com barra pelo terminal. Peça para ele digitar no Claude Code:
  ```text
  /plugin marketplace add <dono/repositório ou caminho>
  /plugin install <plugin>@<marketplace>
  ```
  O nome do marketplace está em `.claude-plugin/marketplace.json`, campo `name`.
- **Servidor MCP:** rode `claude mcp add --scope project <nome> -- <comando>`, que grava em `.mcp.json` no projeto. Use `--scope user` para todos os projetos. Tokens e chaves **nunca** vão para o `.mcp.json`: use variáveis de ambiente e explique como configurá-las.
- **Repositório de código ou referência:** pergunte para que ele serve. Como referência para consulta, clone em `C:\projetos\_referencias\<nome>`. Como base do projeto, isso é uma decisão grande: registre em `docs/DECISOES.md` antes.

Avise quando for preciso **reiniciar o Claude Code** para a extensão aparecer.

## 5. Registrar

1. Acrescente a extensão em `docs/AMBIENTE.md`, seção Extensões instaladas: nome, tipo, para que serve, onde está instalada.
2. Ensine em uma linha como usar (ex.: "agora posso abrir o site no navegador para testar").
3. Faça um commit se algo mudou no projeto (`.claude/skills`, `.mcp.json`, documentos).
4. Apague a pasta temporária do clone.
