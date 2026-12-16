# Sugestões de extensões

Lista de partida. Extensões mudam: antes de instalar, confira se o projeto ainda existe e se o comando continua valendo (pesquise na web ou leia o repositório). Inspecione sempre, como manda o passo 3 da skill.

| Extensão | Tipo | Ajuda em | Por que sugerir | Como instalar (conferir antes) |
|---|---|---|---|---|
| Playwright MCP | MCP | Site, aplicação web, jogo web | A IA abre o navegador, clica e tira prints para verificar a entrega antes de pedir aprovação | `claude mcp add --scope project playwright -- npx @playwright/mcp@latest` |
| Context7 | MCP | Qualquer projeto com framework | A IA consulta a documentação atual das bibliotecas em vez de lembrar versões antigas | `claude mcp add --scope project context7 -- npx -y @upstash/context7-mcp` |
| frontend-design | Plugin oficial da Anthropic | Site, aplicação web | Ajuda a criar telas com visual caprichado, fugindo do "cara de modelo pronto" | Marketplace oficial: `/plugin install frontend-design@claude-plugins-official` |
| Supabase MCP | MCP | Aplicação web com Supabase | A IA consulta e cria tabelas no banco do projeto | Ver documentação do Supabase; exige token, que fica fora do repositório |

## Como escolher
- **Site:** Playwright MCP; frontend-design se o visual for importante.
- **Aplicação web:** Playwright MCP e Context7; MCP do banco só quando o banco na nuvem existir.
- **App de celular (Expo):** Context7. A verificação é feita no celular dele, pelo Expo Go.
- **Jogo web:** Playwright MCP para ver o jogo rodando.
- **Automação em Python:** Context7, se usar bibliotecas.

Sugira no máximo 3. Ele pode instalar mais depois com `/meuprojeto:instalar`.
