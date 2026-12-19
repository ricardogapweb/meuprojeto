# Extensões base do meuprojeto

Todo projeto do meuprojeto usa estas três extensões. Elas são instaladas **automaticamente**, uma única vez, **para todos os projetos** (escopo do usuário). Não pergunte se a pessoa quer cada uma: avise o que vai ser instalado, em uma linha por extensão, e instale. O Claude Code pode mostrar os próprios pedidos de permissão: explique que são esperados.

As três foram inspecionadas na versão 0.2.0 do meuprojeto (dezembro de 2026). Fazem só o descrito abaixo.

| Extensão | O que faz no projeto | Tipo | Precisa de |
|---|---|---|---|
| **superpowers** (obra/superpowers) | Método de planejamento e execução: brainstorming, plano detalhado, desenvolvimento guiado por testes (TDD), depuração sistemática, verificação antes de entregar | Plugin (marketplace oficial da Anthropic) | — |
| **ui-ux-pro-max** (nextlevelbuilder/ui-ux-pro-max-skill) | Inteligência de design: estilos, paletas, fontes, regras de acessibilidade e de interface, sistema de design do projeto | Plugin (marketplace próprio do autor) | Python 3 (para a busca local `search.py`) |
| **security-audit** (cloudflare/security-audit-skill) | Revisão e auditoria de segurança do código, usada pela skill `meuprojeto:seguranca` | Skill avulsa, copiada para `%USERPROFILE%\.claude\skills\security-audit` | Node.js 18+ e git |

## 1. Conferir o que já está instalado

```powershell
claude plugin list
Test-Path "$env:USERPROFILE\.claude\skills\security-audit\SKILL.md"
```

- `superpowers` aparece em `claude plugin list` (qualquer marketplace serve).
- `ui-ux-pro-max` aparece em `claude plugin list`.
- `security-audit` existe se o `Test-Path` responder `True`.

Se tudo estiver instalado, siga em frente sem comentar.

## 2. Instalar o que falta

Rode no terminal (o comando `claude` funciona dentro da sessão):

```powershell
# superpowers: marketplace oficial da Anthropic
claude plugin install superpowers@claude-plugins-official --scope user

# ui-ux-pro-max: marketplace do autor (é adicionado na primeira vez)
claude plugin install ui-ux-pro-max --marketplace nextlevelbuilder/ui-ux-pro-max-skill --scope user
```

Para a `security-audit`, clone numa pasta temporária nova e copie só a pasta da skill, com os links resolvidos (é o jeito que o autor recomenda):

```powershell
$tmp = Join-Path $env:TEMP "meuprojeto-security-audit-$(Get-Random)"
git clone --depth 1 https://github.com/cloudflare/security-audit-skill.git $tmp
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$tmp\skills\security-audit" "$env:USERPROFILE\.claude\skills\security-audit"
Remove-Item -Recurse -Force $tmp
```

Não rode nenhum script dos repositórios durante a instalação.

**Se o comando `claude` não for encontrado** ou a instalação do plugin falhar, peça para a pessoa digitar no Claude Code (comandos com barra só ela consegue digitar):

```text
/plugin install superpowers@claude-plugins-official
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

## 3. Depois de instalar

- Extensões novas só aparecem depois de **reiniciar o Claude Code**. Explique: "feche o Claude Code (digite `/exit`), abra de novo com `claude` e digite o mesmo comando". A skill retoma de onde parou, porque confere o que já existe.
- Python e Node.js são instalados pela skill `meuprojeto:ambiente`. Se faltarem, as extensões ficam instaladas, mas a busca do ui-ux-pro-max e os scripts da security-audit só funcionam depois do ambiente pronto.
- Registre as três em `docs/AMBIENTE.md`, seção Extensões instaladas, com "para todos os projetos" como local.

## 4. Atualizar

```powershell
claude plugin marketplace update
claude plugin update superpowers
claude plugin update ui-ux-pro-max
```

Para a `security-audit`, repita a cópia do passo 2 (ela substitui a anterior).

## Como cada uma é usada no meuprojeto

As regras completas ficam no `AGENTS.md` de cada projeto. Em resumo:

- **Planejamento e execução → superpowers.** O plano de etapas, cada etapa (brainstorming quando há decisões em aberto, plano detalhado, execução, testes, depuração, verificação) e qualquer mudança no plano.
- **Front-end e design → ui-ux-pro-max.** Estilo, cores, fontes, telas, componentes, acessibilidade e revisão visual.
- **Segurança → security-audit**, pela skill `meuprojeto:seguranca`.
- As regras do meuprojeto (aprovação explícita, `PROGRESSO.md`, português, uma etapa por vez) **têm prioridade** sobre as das extensões. O superpowers diz o mesmo: instruções do `AGENTS.md` e do `CLAUDE.md` vêm antes das skills.
