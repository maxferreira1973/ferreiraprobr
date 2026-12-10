---
titulo: "Testar server-side GTM sem pagar infraestrutura de nuvem? Dá, rodando na sua própria máquina."
resumo: "Simo Ahava mostra como subir o container server-side do GTM em localhost com Docker para validar uma configuração antes de ir para produção."
data: 2026-12-10
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7536746845499293696"
typefully: 12452415
fonte:
  titulo: "Run server-side Google Tag Manager on localhost"
  autor: "Simo Ahava (simoahava.com)"
  url: "https://www.simoahava.com/analytics/run-server-side-google-tag-manager-localhost/"
  idioma: "en"
tags: ["Server-side GTM", "Google Tag Manager", "GA4", "Web Analytics", "Marketing Digital"]
---

Simo Ahava mostra como subir o container server-side do GTM em localhost, com Docker, para validar uma configuração antes de ir para produção.

O que o guia cobre:

- **O container** é uma aplicação Node.js que o Google distribui como imagem Docker; ele usa o Docker Desktop, gratuito no plano Personal segundo o autor;
- **A configuração** fica em um arquivo .env, com a configuration string do container e o ID do GA4, e a subida é feita com docker-compose;
- **O preview** do container server aponta para a URL de localhost;
- **O DataLayer Relay** (de Justus Hämäläinen) envia eventos do dataLayer para o sGTM.

Ele também avisa das limitações: o server_container_url não funciona com porta, o transport_url serve de alternativa (que ele considera defasada) e o navegador mostra avisos de certificado.

## Meu comentário

Para quem ainda não tem projeto server-side, é uma forma de entender o fluxo de requisições e o preview antes de discutir custo de hospedagem com o time.
