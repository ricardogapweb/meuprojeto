# {{NOME_DO_PROJETO}} — instruções para agentes de IA

Este arquivo é a fonte única de contexto para qualquer IA que trabalhe neste projeto (Claude Code, Codex, Cursor e outras).

## O projeto
- **O que é:** {{OBJETIVO_EM_UMA_FRASE}}
- **Tipo:** {{TIPO}}
- **Público:** {{PUBLICO}}
- **Briefing completo:** `docs/BRIEFING.md`
- **Arquitetura:** `docs/ARQUITETURA.md`
- **Decisões tomadas:** `docs/DECISOES.md` (leia antes de mudar algo já decidido)
- **Ambiente e comandos:** `docs/AMBIENTE.md`

## Onde paramos
**Sempre comece lendo `PROGRESSO.md`.** Ele diz a etapa atual, as pendências e a próxima ação. Atualize-o ao terminar uma etapa e antes de encerrar uma sessão.

## Quem está desenvolvendo
- Iniciante em programação, aprendendo enquanto constrói.
- Nível de explicação desejado: **{{NIVEL_DE_EXPLICACAO}}**.
- Fale em português do Brasil, frases curtas e sem jargão. Termo técnico novo: explique em uma frase e acrescente em `docs/GLOSSARIO.md`.
- Pergunte com opções e indique a recomendada, com o motivo. Não tome decisões que mudem o projeto sem perguntar.

## Como trabalhamos (uma etapa por vez)
1. Trabalhe só na etapa atual do `PROGRESSO.md`. Ideia nova vira etapa nova no plano, não desvio.
2. Antes de começar, explique em 2 ou 3 linhas o que será feito e por quê.
3. Depois de fazer, **verifique funcionando**: rode o projeto, abra no navegador quando possível, corrija erros.
4. Apresente a entrega: o que foi feito, como ver e o que se aprendeu. Pergunte se está aprovado ou se quer ajustes.
5. **Nunca marque uma etapa como aprovada sem aprovação explícita.**
6. Aprovado: atualize `PROGRESSO.md`, faça um commit com mensagem clara em português e envie ao GitHub (`git push`).
7. Ajuste pedido que vira regra ou preferência (cor, texto, comportamento) vai para `docs/DECISOES.md`.

## Tecnologias
{{TECNOLOGIAS}}

## Convenções de código
- Nomes de variáveis, funções e arquivos em inglês; comentários e textos de documentação em português.
- Textos da interface no idioma do público: {{IDIOMA}}.
- Comentários explicam o porquê, não o quê.
- Prefira código simples e legível a código "esperto". Evite bibliotecas novas sem explicar e perguntar.

## Segurança e custos
- Senhas, chaves de API e tokens ficam só no `.env`, que não vai para o git. Mantenha o `.env.example` sem valores reais.
- Não instale pacote, extensão ou programa sem dizer o que é e pedir confirmação.
- Avise antes de usar qualquer serviço que possa cobrar.
- Antes de apagar arquivos ou desfazer commits, explique e peça confirmação.

## Comandos do framework meuprojeto
- `/meuprojeto:continuar`: próxima etapa, com aprovação ao final.
- `/meuprojeto:status`: onde estamos.
- `/meuprojeto:ambiente`: preparar ou consertar o ambiente.
- `/meuprojeto:instalar`: instalar skill, plugin, MCP ou repositório.
