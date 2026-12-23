# Sollegria — Landing Page

Landing page premium de piscinas de fibra (padrão navy/cyan + dourado), com quiz de
qualificação de leads que direciona para o WhatsApp.

## Estrutura

```
index.html          # página completa (CSS + JS inline)
assets/img/         # imagens dos produtos
vercel.json         # {"cleanUrls":true,"trailingSlash":false}
```

## Configurar o WhatsApp

Abra `index.html`, procure por `var WHATSAPP` (perto do fim, no bloco CONFIG) e troque
pelo número real no formato DDI+DDD+número (só dígitos). Exemplo:

```js
var WHATSAPP = "5516999999999";
```

## Como o quiz qualifica o lead

São 4 perguntas. Leads com **intenção de compra** recebem o botão de WhatsApp com todas
as respostas já preenchidas na mensagem. Leads apenas **curiosos** (que escolhem
"só pesquisando preço" ou "sem previsão, só curiosidade") veem uma tela de conteúdo
(catálogo / como funciona) em vez de abrir a conversa — assim o WhatsApp recebe só lead
qualificado.

## Deploy (Vercel)

Importe o repositório na Vercel com o preset **Other** (sem build, Output Directory `./`).
O `index.html` está na raiz, então `/` resolve direto, sem 404.
