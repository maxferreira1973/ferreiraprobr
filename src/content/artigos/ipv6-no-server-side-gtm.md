---
titulo: "Seu server-side GTM recebe conexões IPv6? No setup padrão que o Simo Ahava descreve, não"
resumo: "Sem frontend IPv6 no load balancer, o sGTM pode repassar à Meta CAPI um IP diferente do visto pelo pixel. O guia de Simo Ahava mostra como corrigir e validar."
data: 2026-12-03
linkedin: "https://www.linkedin.com/feed/update/urn:li:share:7534210345687654400"
typefully: 12299999
fonte:
  titulo: "IPv6 Support For Google Cloud Load Balancer In Server-Side GTM"
  autor: "Simo Ahava (simoahava.com)"
  url: "https://www.simoahava.com/analytics/ipv6-support-google-cloud-load-balancer-sgtm/"
  idioma: "en"
tags: ["Google Tag Manager", "Server-Side GTM", "IPv6", "Web Analytics", "Marketing Digital"]
---

O cenário do Simo Ahava é o sGTM no Cloud Run, atrás de um load balancer global do Google Cloud, acessível só por IPv4.

- **O risco:** o sGTM pode receber um IP traduzido e repassá-lo à Meta CAPI, diferente do IP visto pelo pixel. Isso prejudica a deduplicação e a correspondência, sem avisar. Vale para outras tags que usam IP.
- **A correção:** manter o IPv4 e adicionar um frontend IPv6, com IP estático reservado e registro AAAA no DNS.
- **Entra também um certificate map**, criado via gcloud no guia. Certificados clássicos gerenciados pelo Google não funcionam com ele.
- **Para validar:** dig nos registros A e AAAA e curl -6 no endpoint /healthy.

O guia é de março de 2026.

## Meu comentário

Quem envia conversões à Meta via sGTM pode incluir essa checagem na próxima auditoria: o subdomínio de tagging tem registro AAAA? Como o ajuste mexe em DNS e certificado, eu planejaria com o time de infraestrutura e conferiria os custos no Google Cloud. Com provedor gerenciado de sGTM, vale perguntar sobre o suporte a IPv6.
