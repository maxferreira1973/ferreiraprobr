---
titulo: "Landing page \"(not set)\" no GA4 quase nunca é defeito do relatório"
resumo: "Himanshu Sharma trata o \"(not set)\" como problema de ordem dos eventos e lista 10 correções, de tag disparando cedo a page_view no server-side."
data: 2026-12-07
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7535659893228351488"
typefully: 12452414
fonte:
  titulo: "10 Methods to Fix (not set) Landing Page Issues in GA4"
  autor: "Himanshu Sharma (Optimize Smart)"
  url: "https://optimizesmart.com/blog/10-methods-to-fix-not-set-landing-page-issues-in-ga4/"
  idioma: "en"
tags: ["GA4", "Google Tag Manager", "Web Analytics", "Análise de Dados", "Marketing Digital"]
---

Himanshu Sharma trata o problema como uma questão de ordem dos eventos: se a sessão começa com algo diferente de page_view (um user_engagement, por exemplo), o GA4 não tem o que registrar como página de entrada.

Entre as 10 correções que ele lista, destaco:

- **Intervalo de datas:** não incluir hoje e ontem (ele cita 24 a 48 horas de atraso no processamento).
- **Tag do Google:** fazer disparar cedo, antes dos demais eventos.
- **Redirecionamentos:** evitar os que acontecem antes do page_view.
- **Server-side e Measurement Protocol:** enviar o page_view como primeiro evento da sessão, com page_location correto.

Ele ainda fala de timeout de sessão e de filtrar tráfego de spambots. Segundo o autor, zerar o "(not set)" é improvável, mas dá para reduzi-lo bastante.

## Meu comentário

Antes de mexer no GTM, quebre o "(not set)" por origem/mídia. Se ele se concentrar em campanhas com links encurtados ou redirecionamentos, você já sabe qual dos 10 itens atacar primeiro.
