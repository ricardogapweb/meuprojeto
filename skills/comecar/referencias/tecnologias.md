# Recomendações de tecnologia para iniciantes

Princípio: **a opção mais simples que atende ao projeto**. Menos peças significa menos erros e mais aprendizado. Estas são recomendações de partida. Antes de fixar versões, confira a versão estável atual na documentação oficial: elas mudam com o tempo.

| Tipo de projeto | Recomendação | Quando escolher outra |
|---|---|---|
| Site de uma página (landing, cartão de visitas) | HTML + CSS + JavaScript puros, sem instalação | Se forem várias páginas ou blog, use Astro |
| Site com várias páginas, portfólio ou blog | **Astro** + Tailwind CSS | Se precisar de login ou banco, é uma aplicação web |
| Aplicação web (login, cadastro, painel) | **Next.js** (React + TypeScript) + Tailwind; banco **SQLite** com Prisma no início | Banco na nuvem (Supabase ou Neon, PostgreSQL) quando for publicar com vários usuários |
| App de celular | **Expo** (React Native + TypeScript), testado no celular pelo app Expo Go | Só web? Faça um site responsivo, que é mais simples |
| Jogo 2D no navegador | **Phaser** (JavaScript) | Jogo para instalar no PC ou 3D: Godot |
| Automação, robô, script | **Python** | Automação dentro do navegador ou de planilhas: JavaScript |

## Explicações de uma linha (para usar com a pessoa)
- **HTML/CSS/JavaScript:** o esqueleto, a roupa e os movimentos de uma página.
- **Framework (Astro, Next.js):** um kit pronto que organiza o projeto e evita reinventar a roda.
- **TypeScript:** JavaScript com "etiquetas" nos dados, que pega erros antes de rodar.
- **Tailwind:** estilos prontos escritos direto no HTML.
- **Banco de dados:** o arquivo organizado onde o sistema guarda as informações.
- **Prisma:** o tradutor entre o código e o banco de dados.
- **API / back-end:** a cozinha do restaurante; o front-end é o salão.

## Hospedagem (publicação)
| Projeto | Opção gratuita para começar |
|---|---|
| Site estático (HTML, Astro) | GitHub Pages, Netlify ou Vercel |
| Next.js | Vercel |
| Banco na nuvem | Supabase ou Neon (planos gratuitos com limites) |
| App Expo | Expo Go para testar; publicar nas lojas tem taxas (Google Play e Apple). Avise antes e confira os valores atuais |

## Evite no começo
- Docker, microsserviços, Kubernetes: desnecessários para o primeiro projeto.
- Muitas bibliotecas: cada uma é mais uma coisa para entender e atualizar.
- Serviços pagos sem combinar antes.
