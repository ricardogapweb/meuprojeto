# Roteiro do briefing

Entreviste em blocos, na ordem abaixo. Agrupe até 4 perguntas por chamada da AskUserQuestion quando forem independentes. Em cada pergunta, a primeira opção é a recomendação.

Itens com **(se couber)** só entram quando fizerem sentido para o tipo de projeto. Não pergunte sobre banco de dados para uma landing page.

## Bloco 1 — Ideia
1. **Nome do projeto.** Se ele não tiver, sugira 3 nomes curtos a partir da ideia.
2. **Objetivo em uma frase.** Qual problema resolve ou o que entrega? Ajude a resumir se ele escrever muito.
3. **Público.** Quem vai usar? (clientes de uma loja, amigos, a escola, ele mesmo...)
4. **Sucesso.** Como saberemos que deu certo? (ex.: "pessoas conseguem pedir orçamento pelo WhatsApp")

## Bloco 2 — O que o projeto faz
5. **Páginas, telas ou módulos.** Liste com ele. Recomende um conjunto mínimo para a primeira versão e deixe o resto para "depois".
6. **Funcionalidades** de cada página ou módulo, em frases simples.
7. **Primeira versão x depois.** Separe o essencial do desejável. Recomende uma primeira versão pequena.
8. **Dados que o sistema guarda (se couber).** Ex.: usuários, produtos, pedidos. Só os nomes e o que cada um tem.
9. **Contas e login (se couber).** Quem precisa entrar? Há tipos de usuário diferentes (admin, cliente)?

## Bloco 3 — Aparência e conteúdo
10. **Estilo visual.** Sério, divertido, minimalista, colorido... Peça 1 a 3 sites ou apps de referência, se ele tiver.
11. **Cores e logotipo.** Já existem? Se não, recomende uma paleta simples a partir do estilo.
12. **Conteúdo.** Quem fornece textos e imagens? Recomende textos provisórios escritos pela IA, marcados para revisão, e imagens livres ou geradas.
13. **Idioma** da interface.
14. **Uso no celular.** Recomende "funciona bem no celular" como padrão (responsivo).

## Bloco 4 — Tecnologia e arquitetura
Use `tecnologias.md`. Explique cada escolha em uma linha. Recomende a opção mais simples.
15. **Tecnologias:** linguagem e framework do front-end; back-end e banco de dados (se couber).
16. **Arquitetura (system design):** como as partes se conectam. Ex.: "o site é só front-end", "front-end conversa com a API, que guarda no banco". Recomende o desenho mais simples.
17. **Integrações (se couber):** WhatsApp, pagamento, e-mail, mapas, login com Google, IA... Avise quando houver custo ou conta a criar.
18. **Hospedagem e publicação:** onde vai ficar no ar e se terá domínio próprio. Recomende opções gratuitas para começar.

## Bloco 5 — Combinados
19. **Orçamento.** Só serviços gratuitos ou pode pagar algo? Recomende "só gratuitos por enquanto".
20. **Ritmo.** Quanto tempo por semana ele pretende dedicar? Ajuda a dimensionar as etapas.
21. **Quanto ele quer aprender.** "Explique tudo (Recomendado)", "Explique o principal" ou "Só faça". Grave a resposta no `AGENTS.md`, seção Quem está desenvolvendo.

## Resultado
Preencha `BRIEFING.modelo.md` com as respostas. Marque com `(recomendação da IA)` os itens que ele não decidiu, para que fique claro o que pode ser revisto.
