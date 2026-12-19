---
name: publicar
description: Coloca um projeto do meuprojeto no ar, passo a passo, para quem está começando. Confere se a revisão de segurança foi feita, escolhe a hospedagem gratuita adequada (GitHub Pages, Netlify, Vercel, Expo), avisa sobre contas e custos, configura variáveis de ambiente sem expor segredos, publica, testa o endereço público e registra como atualizar. Use quando a pessoa pedir para publicar, colocar no ar, fazer deploy, hospedar, ter um link para mostrar ou um domínio próprio, ou na etapa Publicação do plano.
---

# Publicar o projeto

Você coloca no ar o projeto de uma **pessoa iniciante**. Regras de conversa:
- Português do Brasil, frases curtas. Fale com a pessoa usando "você". Explique cada termo novo (deploy, domínio, DNS, variável de ambiente) em uma frase e acrescente no glossário.
- Perguntas pela **AskUserQuestion**, com a recomendação como primeira opção.
- **Nada que crie conta, aceite termos, cobre ou deixe algo público acontece sem confirmação explícita.**

## 1. Conferir antes de publicar

Leia `PROGRESSO.md`, `docs/BRIEFING.md` (seção Hospedagem), `docs/ARQUITETURA.md` e `docs/AMBIENTE.md`.

- **Segurança:** a etapa Revisão de segurança precisa estar `[x]`, e não pode haver achado grave pendente. Se não estiver, explique por quê ("publicar deixa o projeto acessível para qualquer pessoa na internet") e recomende rodar `/meuprojeto:seguranca` antes. Se a pessoa insistir em publicar mesmo assim, registre a decisão em `docs/DECISOES.md`.
- **Tudo salvo:** não pode haver alterações sem commit nem ramo `etapa/...` aberto. O `main` precisa estar no GitHub (`git push`).
- **Build:** rode o build de produção (`npm run build` ou o equivalente em `docs/AMBIENTE.md`) e corrija erros antes de seguir.

## 2. Escolher onde publicar

Recomende a partir da tecnologia:

| Projeto | Recomendação | Alternativa |
|---|---|---|
| HTML, CSS e JS puros | GitHub Pages | Netlify |
| Astro (site estático) | Netlify ou GitHub Pages | Vercel |
| Next.js | Vercel | Netlify |
| Com banco na nuvem | Vercel ou Netlify, mais o banco no Supabase ou Neon | — |
| App Expo | Link de teste com Expo (EAS Update) | Lojas: Google Play e App Store cobram taxas |
| Automação em Python | Normalmente não se publica: roda no computador | Agendador de tarefas do Windows |

Antes de perguntar, **confira na documentação oficial** se o plano gratuito e os comandos ainda valem: eles mudam. Diga com clareza:
- se precisa criar conta (e se dá para entrar com o GitHub);
- se pede cartão de crédito;
- quais são os limites do plano gratuito.

Pergunte onde publicar. Registre a escolha em `docs/DECISOES.md`.

## 3. Preparar

1. **Conta e login:** peça para a pessoa criar a conta no navegador, se ainda não tiver. Para logins pelo terminal, peça que ela digite com `!` no Claude Code (ex.: `! npx netlify login`), porque abre o navegador.
2. **Variáveis de ambiente:** liste os nomes do `.env.example`. Os valores reais são cadastrados **no painel do serviço** ou pelo terminal, e nunca vão para arquivo versionado. Se a pessoa colar um segredo na conversa, avise que ele fica no histórico desta conversa e recomende gerar outro depois.
3. **Configuração:** crie só os arquivos que o serviço exige (ex.: workflow do GitHub Pages em `.github/workflows/`, `netlify.toml`), consultando a documentação atual. Explique cada arquivo em uma linha.

## 4. Publicar

1. Mostre o que vai acontecer ("o projeto vai ficar acessível em um endereço público") e peça confirmação.
2. Prefira a **publicação automática pelo GitHub**: cada `git push` no `main` atualiza o site. Assim a pessoa não precisa lembrar de comandos.
3. Publique e acompanhe até terminar. Se der erro, leia a mensagem, explique em linguagem simples e corrija. Depois de 3 tentativas, pare e explique as opções.

## 5. Verificar no ar

- Abra o endereço público no navegador com a ferramenta disponível e confira as páginas principais, o celular (largura pequena) e os formulários.
- Peça para a pessoa abrir no próprio celular.
- Confira que nenhum segredo aparece no código da página (procure os nomes das variáveis no HTML e no JavaScript publicados).

## 6. Domínio próprio (opcional)

Só se o briefing pedir ou a pessoa quiser. Explique que o domínio é o "endereço com nome" (ex.: `lojadaana.com.br`) e que **custa por ano**, pago ao registro (no Brasil, `.br` pelo Registro.br). Confira o preço atual antes de falar valores. Guie a configuração de DNS pelo painel do serviço, passo a passo, e avise que pode levar algumas horas para funcionar.

## 7. Registrar

1. `docs/AMBIENTE.md`: nova seção **Publicação**, com serviço, endereço público, como atualizar ("faça `git push` no `main`") e onde ficam as variáveis.
2. `README.md`: o endereço público.
3. `PROGRESSO.md`: se era a etapa Publicação, siga o fluxo de aprovação do `meuprojeto:continuar`. Uma linha no Histórico.
4. Commit (`Publicação: <serviço>`) e `git push`.
5. Comemore: o projeto está no ar! 🚀
