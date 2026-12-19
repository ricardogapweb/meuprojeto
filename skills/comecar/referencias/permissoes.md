# Permissões do projeto (`.claude/settings.json`)

Uma pessoa iniciante não sabe quais pedidos de permissão aprovar. Por isso o projeto já nasce com os comandos **seguros e frequentes** liberados, e os perigosos bloqueados. Antes de criar o arquivo, explique em uma frase: "vou liberar comandos do dia a dia, como salvar no git e rodar o projeto, para você não precisar aprovar um por um. Apagar coisas e mexer no GitHub de forma irreversível continua pedindo sua confirmação."

Monte o arquivo juntando o bloco **Sempre** com o bloco da tecnologia escolhida. Cada regra vem nas duas formas, `Bash(...)` e `PowerShell(...)`, porque no Windows o Claude Code usa as duas ferramentas.

## Sempre

Liberar:
- `git status *`, `git diff *`, `git log *`, `git add *`, `git commit *`, `git switch *`, `git branch *`, `git merge *`, `git push`, `git push origin *`, `git pull *`, `git revert *`
- `gh repo view *`, `gh auth status`
- `claude plugin list`

Bloquear (`deny`):
- `git push --force *`, `git push -f *`, `git reset --hard *`, `git clean *`
- `gh repo delete *`

## Por tecnologia

| Tecnologia | Liberar |
|---|---|
| HTML, CSS e JS puros | — |
| Astro, Next.js, Phaser (Node) | `npm install *`, `npm run *`, `npm test *`, `npx astro *` ou `npx next *` (conforme o caso) |
| Expo | `npm install *`, `npm run *`, `npx expo *` |
| Python | `python -m pytest *`, `python -m pip install *`, `python *.py` |

## Formato

```json
{
  "permissions": {
    "allow": [
      "Bash(git status *)",
      "PowerShell(git status *)",
      "Bash(npm run *)",
      "PowerShell(npm run *)"
    ],
    "deny": [
      "Bash(git push --force *)",
      "PowerShell(git push --force *)",
      "Bash(git reset --hard *)",
      "PowerShell(git reset --hard *)"
    ]
  }
}
```

- Use sempre o espaço antes do `*` (`git status *`), e o `*` depois do subcomando. `Bash(git *)` liberaria qualquer comando do git, inclusive os perigosos.
- O arquivo vai para o git: vale para quem abrir o projeto em outro computador. Preferências pessoais ficam em `.claude/settings.local.json`, que não vai para o git.
- Registre em `docs/AMBIENTE.md`, seção Permissões, e em `docs/DECISOES.md`.
