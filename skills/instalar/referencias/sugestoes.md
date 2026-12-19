# Sugestões de extensões

As três extensões base (superpowers, ui-ux-pro-max e security-audit) já vêm com todo projeto: veja [extensoes-base.md](extensoes-base.md). Esta é a lista de **extras**.

Extensões mudam. Antes de instalar, confira se o projeto ainda existe e se o comando continua valendo (pesquise na web ou leia o repositório). Inspecione sempre, como manda o passo 3 da skill.

| Extensão | Tipo | Ajuda em | Por que sugerir | Como instalar (conferir antes) |
|---|---|---|---|---|
| Playwright MCP | MCP | Site, aplicação web, jogo web | A IA abre o navegador, clica e tira prints para verificar a entrega antes de pedir aprovação | `claude mcp add --scope project playwright -- npx -y @playwright/mcp@latest` |
| Context7 | MCP | Qualquer projeto com framework | A IA consulta a documentação atual das bibliotecas em vez de lembrar versões antigas | `claude mcp add --scope project context7 -- npx -y @upstash/context7-mcp` |
| Supabase MCP | MCP | Aplicação web com Supabase | A IA consulta e cria tabelas no banco do projeto | Ver a documentação do Supabase. Exige token, que fica fora do repositório |

O plugin **frontend-design** saiu da lista: o ui-ux-pro-max cobre o mesmo papel, e usar os dois ao mesmo tempo gera orientações conflitantes.

## Como escolher
- **Site:** Playwright MCP.
- **Aplicação web:** Playwright MCP e Context7; MCP do banco só quando o banco na nuvem existir.
- **App de celular (Expo):** Context7. A verificação é feita no celular da pessoa, pelo Expo Go.
- **Jogo web:** Playwright MCP para ver o jogo rodando.
- **Automação em Python:** Context7, se usar bibliotecas.

Sugira no máximo 2. A pessoa pode instalar mais depois com `/meuprojeto:instalar`.
