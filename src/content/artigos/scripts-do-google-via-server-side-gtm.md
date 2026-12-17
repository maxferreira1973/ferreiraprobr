---
titulo: "Quer servir os scripts do Google pelo seu server-side GTM?"
resumo: "Simo Ahava explica como servir gtm.js e gtag.js pelo Web Container Client do server-side GTM, com os cuidados em containers antigos e na compressão."
data: 2026-12-17
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7539283558415241217"
typefully: 12633793
fonte:
  titulo: "#GTMTips: How To Load Google Scripts From A Server Container"
  autor: "Simo Ahava (simoahava.com)"
  url: "https://www.simoahava.com/gtmtips/new-way-load-google-scripts-server-container/"
  idioma: "en"
tags: ["Google Tag Manager", "Server-side Tagging", "Web Analytics", "GA4", "Web Performance"]
---

Hoje isso se resolve em um único client.

Simo Ahava explica que, desde meados de 2025, o Web Container Client serve tanto o gtm.js quanto o gtag.js, função que no caso do gtag.js era do client de GA4.

- **Clients de GA4 criados antes de junho de 2025** ainda mostram as opções antigas, para não quebrar setups existentes.
- **O caminho mais simples**, segundo ele: informar o ID do container web no client e manter marcado o envio automático dos scripts dependentes.
- **As Google tags** continuam precisando do server_container_url apontando para o seu endpoint.
- **No Cloud Run**, a compressão das respostas precisa ser ativada. O App Engine já comprime sozinho.

## Meu comentário

Em containers mais antigos, vale conferir qual client está servindo os scripts. No DevTools, aba Network, dá para ver de qual domínio vêm gtm.js e gtag.js e se a resposta chega comprimida. Antes de investir em mais infraestrutura, compare com o Google tag gateway, que o próprio Simo cita como alternativa às vezes melhor.
