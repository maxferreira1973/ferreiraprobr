---
titulo: "Basic Consent Mode no GTM: o difícil não é ativar, é fazer cada tag esperar pelo consentimento certo"
resumo: "Pontos do guia de Simo Ahava sobre Basic Consent Mode no GTM: Default e Update, eventos no dataLayer, gatilhos das tags e a limitação assumida."
data: 2026-12-24
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7541820262661505024"
typefully: 12831122
fonte:
  titulo: "Basic Consent Mode: The Guide"
  autor: "Simo Ahava (simoahava.com)"
  url: "https://www.simoahava.com/analytics/basic-consent-mode-the-guide/"
  idioma: "en"
tags: ["Consent Mode", "Google Tag Manager", "Web Analytics", "Privacidade", "Marketing Digital"]
---

O Simo Ahava escreveu um guia sobre isso, e ele mesmo diz que o Basic é bem mais trabalhoso que o Advanced, porque nada é automático. Os pontos principais:

- **Duas chamadas:** a Default, que nega todos os sinais o mais cedo possível, e a Update, quando o usuário decide. Ele recomenda negar tudo por padrão, mesmo se o consentimento já for conhecido, para evitar race conditions.
- **Default e Update na trigger Consent Initialization,** e cada Update seguido de um evento no dataLayer que as tags usam como gatilho.
- **Tags de disparo único por página:** use esse evento como trigger. Segundo o Simo, os Additional Consent Checks têm um problema com "Once per page". Para tags repetidas, Once per event com checks; para condição mais consentimento, Trigger Group.
- **Limitação assumida:** tags bloqueadas que disparam várias vezes não são reenviadas depois do consentimento, e ele aceita alguma perda de dados para manter o setup simples.

## Meu comentário

No Brasil há muita variedade de CMPs. Vale pedir ao fornecedor um template para GTM e um evento no dataLayer a cada atualização, como o Simo recomenda, e testar os cenários no Preview antes de publicar. O artigo é de maio de 2025, então confira também a documentação atual do Google.
