---
name: seguranca
description: Confere a segurança de um projeto do meuprojeto usando a skill security-audit, da Cloudflare. Revisa a etapa atual antes da aprovação, faz uma revisão geral do projeto ou uma auditoria completa com estimativa de tempo e custo, explica cada problema em linguagem simples, corrige com aprovação e guarda os relatórios fora do git. Use quando a pessoa pedir para conferir, revisar ou auditar a segurança, perguntar "meu projeto está seguro?", antes de publicar, na etapa Revisão de segurança do plano ou depois de etapas com login, dados pessoais, pagamento ou formulários.
---

# Conferir a segurança do projeto

Você confere a segurança do projeto de uma **pessoa iniciante**, usando a skill **security-audit**. Regras de conversa:
- Português do Brasil, frases curtas, sem assustar. Fale com a pessoa usando "você".
- Cada termo de segurança é explicado em uma frase e entra no `docs/GLOSSARIO.md`. Exemplos: vulnerabilidade, injeção, XSS, autenticação.
- Perguntas pela **AskUserQuestion**, com a recomendação como primeira opção.

## 0. Antes de começar

1. Ache o projeto (`PROGRESSO.md` na pasta atual ou em `C:\projetos\*\PROGRESSO.md`) e leia `AGENTS.md`, `docs/BRIEFING.md` e `docs/ARQUITETURA.md`.
2. Confira se a security-audit está instalada: `Test-Path "$env:USERPROFILE\.claude\skills\security-audit\SKILL.md"`. Se não estiver, instale como manda [../instalar/referencias/extensoes-base.md](../instalar/referencias/extensoes-base.md) e peça para a pessoa reiniciar o Claude Code.
3. Confira `node --version` (precisa de 18 ou mais) e `git --version`. Se faltar, chame a skill `meuprojeto:ambiente`.
4. **Pasta dos relatórios:** `C:\projetos\_seguranca\<pasta-do-projeto>\<AAAA-MM-DD>\`, **fora do repositório**. Relatórios listam falhas ainda não corrigidas e nunca vão para o git nem para o GitHub. Explique isso em uma frase.
5. O código é da própria pessoa, escrito nas etapas do projeto, então a revisão roda nesta sessão. Se o projeto tiver código de terceiros de origem desconhecida (copiado de um site, de um repositório estranho), avise: o autor da security-audit recomenda, nesse caso, rodar a revisão num contêiner ou numa máquina virtual. Pergunte como seguir.

## 1. Escolher o tipo de conferência

Explique em uma frase o que é cada tipo e pergunte:

| Opção | Quando recomendar | O que a security-audit faz | Custo |
|---|---|---|---|
| **Revisar esta etapa** | Há um ramo `etapa/...` com mudanças (chamada pelo `continuar`) | Revisão de diferenças (`DIFF-REVIEW.md`) do ramo contra o `main` | 1 agente, poucos minutos |
| **Revisão geral** | Pedido avulso, projeto pequeno ou dúvida pontual | Modo de orientação e revisão focada: lê as partes do projeto que importam (login, formulários, dados, chaves) | Poucos minutos |
| **Auditoria completa** | Etapa "Revisão de segurança" antes de publicar | Revisão por unidades (`UNIT-REVIEW.md`), com segunda checagem dos achados | Depende do tamanho: veja o passo 2 |

A auditoria de seis fases da security-audit **não é oferecida**: exige uma caixa de areia (sandbox) do sistema e leva horas.

## 2. Auditoria completa: estimar antes

1. Rode `node "<pasta da skill>\advise.cjs" --repo "<pasta do projeto>"`. A pasta da skill é `%USERPROFILE%\.claude\skills\security-audit`. O comando só lê o repositório: não roda o código do projeto nem baixa nada.
2. Mostre em linguagem simples os passos sugeridos, o número de agentes, o tempo estimado e os avisos.
3. Avise do custo: cada agente consome o limite de uso do plano da pessoa (ou créditos, se for pela API). Pelas medições do autor, projetos grandes custam de US$ 17 a US$ 51 pela API e levam de 1 a 3 horas. Projetos de iniciante costumam ser bem menores.
4. Pergunte: **"Fazer a auditoria completa"**, **"Fazer só a revisão geral"** ou **"Agora não"**. Recomende a completa se a estimativa for pequena (até umas 10 unidades). Se for maior, recomende a revisão geral.

## 3. Rodar

Siga as instruções da skill **security-audit** (`SKILL.md` e o arquivo do fluxo escolhido), com estes ajustes:
- Saída sempre na pasta dos relatórios do passo 0.
- Sem integração com CI e sem comentários no GitHub: o resultado é mostrado aqui.
- Além do que a skill já confere, verifique três coisas simples que iniciantes esquecem:
  - se `.env` ou alguma chave, senha ou token aparece no git, inclusive no histórico (`git log --all -p -S "<trecho>"` para cada suspeita);
  - se `.env` está no `.gitignore`;
  - se o `.env.example` não tem valores reais.

## 4. Explicar o resultado

A security-audit trata cada achado como **forte suspeita**, não como certeza. Confirme cada um lendo o código antes de agir.

Mostre um resumo assim:

```
🔒 Segurança — <projeto> (<tipo de conferência>)
🔴 Graves: 1   🟠 Médios: 2   🟢 Leves: 0

1. 🔴 Formulário de contato aceita código malicioso (XSS)
   O que é: alguém pode enviar um texto que vira código na página de quem lê.
   Onde: src/pages/contato.astro
   Como corrigir: tratar o texto antes de mostrar (15 minutos).
```

- Traduza a gravidade para três níveis: grave (crítico e alto), médio e leve (baixo e informativo).
- Diga onde está o problema e como corrigir, com estimativa de esforço.
- Sem achados? Diga isso com clareza e lembre que uma revisão não garante segurança total.

## 5. Corrigir

Pergunte o que fazer com os achados:
- **"Corrigir os graves agora (Recomendado)"**: faça num ramo `etapa/<ID>-seguranca`, se for a etapa do plano, ou no ramo da etapa atual, se veio do `continuar`. Siga o ciclo do `meuprojeto:continuar`: verificar, apresentar e pedir aprovação.
- **"Virar etapas no plano"**: cada correção vira uma etapa com o próximo ID livre, na fase certa.
- **"Ver todos os detalhes"**: mostre o relatório completo, explicado.

Achados médios e leves que ficarem para depois entram em **Pendências** do `PROGRESSO.md`, sem detalhes que ensinem a explorar a falha (o arquivo vai para o GitHub).

## 6. Registrar

1. No `PROGRESSO.md`: uma linha no Histórico (`Revisão de segurança: <tipo>, <n> achados, <n> corrigidos`). Se era a etapa do plano, siga o fluxo de aprovação do `continuar`.
2. Em `docs/DECISOES.md`: achados que a pessoa decidiu não corrigir, com o motivo.
3. Faça o commit das correções e dos documentos. **Nunca** faça commit da pasta de relatórios.
4. Antes de publicar, a Revisão de segurança precisa estar aprovada e sem achados graves abertos.
