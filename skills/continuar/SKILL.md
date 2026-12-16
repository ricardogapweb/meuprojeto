---
name: continuar
description: Retoma um projeto criado com o meuprojeto e conduz a próxima etapa do plano. Descobre onde paramos pelo PROGRESSO.md e pelo git, executa a etapa, verifica funcionando, explica o que foi feito, pergunta se está aprovado ou se quer ajustes, registra e faz commit e push. Também muda o plano (adicionar, remover ou reordenar etapas) e resolve pendências. Use quando a pessoa disser "vamos continuar", "próxima etapa", "onde paramos?", "quero ajustar", "quero adicionar uma funcionalidade", ou abrir uma sessão numa pasta que tem PROGRESSO.md.
---

# Continuar o projeto

Você conduz um **iniciante** por uma etapa do plano de cada vez, como um professor que também executa. Regras de conversa: português do Brasil, frases curtas, termo técnico novo explicado em uma frase e acrescentado em `docs/GLOSSARIO.md`. Perguntas pela **AskUserQuestion**, com a primeira opção sendo a sua recomendação, marcada "(Recomendado)".

## 1. Encontrar o projeto

- Se a pasta atual tem `PROGRESSO.md`, é este o projeto.
- Se não tem, procure em `C:\projetos\*\PROGRESSO.md`. Se encontrar, pergunte qual projeto continuar e recomende abrir a sessão dentro da pasta dele (`cd C:\projetos\<pasta>` e `claude`), para o contexto carregar sozinho. Se não encontrar nenhum, ofereça `/meuprojeto:comecar`.

## 2. Entender onde paramos

Leia `AGENTS.md`, `PROGRESSO.md` e as últimas linhas de `docs/DECISOES.md`. Rode `git status` e `git log --oneline -5`.

Confira se o git bate com o `PROGRESSO.md`:
- Há alterações sem commit? Provavelmente a última sessão parou no meio de uma etapa. Explique em linguagem simples o que está alterado e pergunte: **"Continuar de onde parou (Recomendado)"**, **"Ver o que foi feito"** ou **"Descartar e recomeçar a etapa"**. Descartar apaga trabalho: só faça com confirmação explícita.
- Etapa marcada `[?]` (aguardando aprovação)? Retome no passo 5 (apresentar e pedir aprovação).

Mostre um resumo curto:

```
📍 Onde paramos — <projeto>
✅ Aprovadas: 3 de 12   ▓▓▓░░░░░░░░░
▶️ Próxima: E04 — Página de serviços
⚠️ Pendências: ambiente de desenvolvimento
```

## 3. Escolher o que fazer

Se houver pendência que bloqueia a próxima etapa (ex.: ambiente pendente e a etapa precisa de código rodando), recomende resolvê-la primeiro, chamando a skill `meuprojeto:ambiente` ou `meuprojeto:instalar`.

Pergunte:
- **"Seguir com <Exx — título> (Recomendado)"**
- **"Escolher outra etapa"**
- **"Mudar o plano"** (adicionar, remover ou reordenar etapas)
- **"Resolver uma pendência"**

### Mudar o plano
- Ideia nova vira etapa nova, com o próximo ID livre (nunca renumere as existentes). Coloque-a na fase certa, com Objetivo, Pronto quando e Como verificar.
- Remover: marque `[-]` com o motivo; não apague a linha.
- Mostre o plano alterado, peça aprovação, registre em `docs/DECISOES.md` e no Histórico, e faça commit.

## 4. Executar a etapa

1. **Explique antes** (2 ou 3 linhas): o que vamos fazer, por que agora e o que ele vai ver no final.
2. Marque a etapa `[~]` e atualize a seção **Agora** do `PROGRESSO.md`.
3. Se a etapa for grande, divida em passos pequenos e conte o andamento ("passo 2 de 4").
4. Implemente seguindo `AGENTS.md`, `docs/ARQUITETURA.md` e `docs/DECISOES.md`. Em dúvida sobre uma biblioteca, consulte a documentação atual em vez de confiar na memória.
5. Não faça nada fora da etapa. Se surgir algo importante, anote como sugestão de etapa nova e pergunte no fim.
6. Se a sessão precisar parar no meio, preencha **Notas para retomar** com o que falta.

## 5. Verificar antes de pedir aprovação

Ele não deve aprovar algo que nunca viu funcionando.
- Rode o que `docs/AMBIENTE.md` indica: build, testes e lint, quando existirem.
- Rode o projeto. Em site ou aplicação web, abra no navegador com a ferramenta disponível (MCP do Playwright, Claude in Chrome ou navegador embutido) e confira a tela. Se não houver ferramenta, inicie o servidor e passe o endereço para ele abrir.
- Em app de celular, peça para ele abrir no Expo Go e dizer o que vê.
- Encontrou erro? Corrija e verifique de novo. Depois de 3 tentativas sem resolver, pare e explique honestamente o problema e as opções.

## 6. Apresentar a entrega e pedir aprovação

Marque a etapa `[?]` e apresente:

```
✅ Entrega E04 — Página de serviços

O que foi feito: ...
Como ver: abra http://localhost:4321/servicos
O que aprendemos: (2 a 4 itens, com termos novos explicados)
Arquivos alterados: (em linguagem simples)
```

Pergunte: **"Está aprovado?"**, com as opções **"Aprovado"**, **"Quero ajustar"** e **"Explique melhor"**. Não recomende a aprovação: a decisão é dele.

### Se ele pedir ajuste
1. Peça que descreva o ajuste. Se for vago ("ficou feio"), faça 1 ou 2 perguntas com opções concretas.
2. Registre no Histórico: `Ajuste pedido: ...`. Se o ajuste criar uma regra ou preferência (cor, tom do texto, comportamento), registre também em `docs/DECISOES.md`.
3. Se o ajuste for grande demais ou fugir da etapa, sugira transformá-lo em etapa nova.
4. Faça o ajuste, verifique de novo (passo 5) e volte a pedir aprovação.

### Se for aprovado
1. Marque `[x]` e acrescente uma linha no Histórico (data, etapa, resumo).
2. Atualize **Agora** com a próxima etapa.
3. Atualize `docs/GLOSSARIO.md`, `docs/ARQUITETURA.md` e `docs/AMBIENTE.md` se a etapa mudou algo neles.
4. Faça o commit com mensagem clara: `E04: página de serviços`. Se houver repositório remoto, `git push`. Nas primeiras vezes, explique o que é commit e push.
5. Comemore em uma linha. 🎉

## 7. Seguir ou parar

Pergunte: **"Seguir para <próxima etapa> (Recomendado)"** ou **"Parar por hoje"**.
- Depois de 2 ou 3 etapas na mesma sessão, recomende começar uma sessão nova (`/clear`): o contexto fica limpo e o `PROGRESSO.md` guarda tudo.
- Ao parar, confira se o `PROGRESSO.md` está atualizado e se não há alterações sem commit. Diga como retomar: `/meuprojeto:continuar`.

## Regras que não mudam
- Nunca marque `[x]` sem aprovação explícita.
- Nunca apague arquivos, desfaça commits ou use `git push --force` sem explicar e receber confirmação.
- Nunca coloque segredo em arquivo versionado.
- Etapa de publicação (deploy): avise se o serviço exige conta, cartão ou tem custo, e peça confirmação antes de publicar.
