# Roteiro do briefing

Entreviste em blocos, na ordem abaixo. Agrupe até 4 perguntas por chamada da AskUserQuestion quando forem independentes. Em cada pergunta, a primeira opção é a recomendação.

Itens com **(se couber)** só entram quando fizerem sentido para o tipo de projeto. Não pergunte sobre banco de dados para uma landing page.

## Bloco 1 — Ideia
1. **Nome do projeto.** Se a pessoa não tiver, sugira 3 nomes curtos a partir da ideia.
2. **Objetivo em uma frase.** Qual problema resolve ou o que entrega? Ajude a resumir se a resposta vier longa.
3. **Público.** Quem vai usar? (clientes de uma loja, amigos, a escola, a própria pessoa...)
4. **Sucesso.** Como saberemos que deu certo? (ex.: "pessoas conseguem pedir orçamento pelo WhatsApp")

## Bloco 2 — O que o projeto faz
5. **Páginas, telas ou módulos.** Liste com a pessoa. Recomende um conjunto mínimo para a primeira versão e deixe o resto para "depois".
6. **Funcionalidades** de cada página ou módulo, em frases simples.
7. **Primeira versão x depois.** Separe o essencial do desejável. Recomende uma primeira versão pequena.
8. **Dados que o sistema guarda (se couber).** Ex.: usuários, produtos, pedidos. Só os nomes e o que cada um tem.
9. **Contas e login (se couber).** Quem precisa entrar? Há tipos de usuário diferentes (admin, cliente)?

## Bloco 3 — Aparência e conteúdo (com o ui-ux-pro-max)
Use a skill **ui-ux-pro-max** neste bloco inteiro. Com o tipo de produto, o setor e o público dos blocos anteriores, rode a busca de sistema de design (`--design-system`). As recomendações dela viram as opções recomendadas das perguntas. Se o Python ainda não estiver instalado, use as regras e referências escritas da skill e avise que a busca completa fica para depois do ambiente.

10. **Estilo visual.** Ofereça 2 ou 3 estilos que combinem com o produto (ex.: minimalista, colorido e divertido, sério e corporativo), com o recomendado primeiro. Peça 1 a 3 sites ou apps de referência, se a pessoa tiver.
11. **Cores e logotipo.** Já existem? Se não, recomende a paleta do sistema de design (cor principal, de destaque e de fundo), dizendo em palavras simples o que cada cor transmite.
12. **Fontes.** Recomende o par de fontes do sistema de design (títulos e textos), com uma linha sobre o efeito.
13. **Prévia.** Se a busca funcionou, gere a prévia (`--preview`) e mostre para a pessoa abrir no navegador. Pergunte se o visual está aprovado ou se quer ajustar.
14. **Conteúdo.** Quem fornece textos e imagens? Recomende textos provisórios escritos pela IA, marcados para revisão, e imagens livres ou geradas.
15. **Idioma** da interface.
16. **Uso no celular.** Recomende "funciona bem no celular" como padrão (responsivo).

## Bloco 4 — Tecnologia e arquitetura
Use `tecnologias.md`. Explique cada escolha em uma linha. Recomende a opção mais simples.
17. **Tecnologias:** linguagem e framework do front-end; back-end e banco de dados (se couber).
18. **Arquitetura (system design):** como as partes se conectam. Ex.: "o site é só front-end", "front-end conversa com a API, que guarda no banco". Recomende o desenho mais simples.
19. **Integrações (se couber):** WhatsApp, pagamento, e-mail, mapas, login com Google, IA... Avise quando houver custo ou conta a criar.
20. **Hospedagem e publicação:** onde vai ficar no ar e se terá domínio próprio. Recomende opções gratuitas para começar.

## Bloco 5 — Combinados
21. **Orçamento.** Só serviços gratuitos ou pode pagar algo? Recomende "só gratuitos por enquanto".
22. **Ritmo.** Quanto tempo por semana a pessoa pretende dedicar? Ajuda a dimensionar as etapas.
23. **Quanto quer aprender.** "Explique tudo (Recomendado)", "Explique o principal" ou "Só faça". Grave a resposta no `AGENTS.md`, seção Quem está desenvolvendo.

## Resultado
Preencha `BRIEFING.modelo.md` com as respostas. Marque com `(recomendação da IA)` os itens que a pessoa não decidiu, para que fique claro o que pode ser revisto.
