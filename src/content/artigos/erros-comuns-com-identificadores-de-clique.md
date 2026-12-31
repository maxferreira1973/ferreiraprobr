---
titulo: "O gclid que chega na landing page nem sempre chega inteiro ao seu CRM ou ao seu relatório."
resumo: "Guest post no blog do Simo Ahava lista erros comuns com gclid, fbclid e outros identificadores de clique, de maiúsculas e minúsculas a cookies e consentimento."
data: 2026-12-31
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7544356983768862720"
typefully: 13015335
fonte:
  titulo: "Common mistakes with click identifiers"
  autor: "Jude Nwachukwu Onyejekwe (blog de Simo Ahava)"
  url: "https://www.simoahava.com/analytics/common-mistakes-click-identifiers/"
  idioma: "en"
tags: ["Google Tag Manager", "Web Analytics", "Google Ads", "Rastreamento de Conversão", "Marketing Digital"]
---

O blog do Simo Ahava publicou um guest post de Jude Nwachukwu Onyejekwe sobre erros comuns com identificadores de clique (gclid, fbclid, ttclid, msclkid e outros). Os pontos principais:

- **Os valores diferenciam maiúsculas de minúsculas.** Mudar o case do gclid quebra a atribuição. Os nomes dos parâmetros também: no exemplo do artigo, ScCid não casa com sccid na variável de URL do GTM.
- **O próprio site pode remover parâmetros desconhecidos.** O teste sugerido é simular o clique de um anúncio, recarregar a página e ver se o parâmetro some.
- **Ler só da URL não basta.** Guarde o valor em cookie na raiz do domínio, só quando ele existir, e sobrescreva quando chegar um clique mais novo.
- **Cookies podem ser encurtados ou bloqueados** (como no Safari). O localStorage entra como reserva. O artigo lembra que, na UE, guardar esses dados exige consentimento.

## Meu comentário

Antes da próxima campanha, abra uma landing com um gclid de teste e acompanhe o valor até o formulário ou o CRM. Alinhe o armazenamento ao seu consentimento de cookies; o artigo fala da UE, e vale checar a LGPD com o jurídico.
