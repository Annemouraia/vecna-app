# WhatsApp automático da NANI NOIR no VECNA

Este módulo usa a **API oficial do WhatsApp Business (Cloud API)**. Ele não usa automação por QR Code e não pede a senha do WhatsApp.

## O que já está pronto no código

- Webhook em `POST /webhook/whatsapp`, com verificação oficial da Meta e assinatura `X-Hub-Signature-256`.
- Resposta automática com IA, usando as informações, horários e faixas de preço da NANI NOIR.
- Respostas de reserva sem IA para horários, localização geral, barras, ajustes, zíper, botão, elástico, rasgo e orçamento.
- Coleta gradual de nome, peça, serviço, medidas e foto.
- Transferência para Anne em reclamação, pagamento/Pix, desconto, urgência, retirada ou consulta de pedido.
- Pausa automática por 12 horas quando Anne responde pelo aplicativo em uma conta com coexistência.
- Proteção contra mensagens duplicadas e opção de a cliente pedir para parar.
- Histórico das conversas no KV `MEM` e lista protegida em `GET /api/whatsapp/leads`.

O Vecna **não confirma** valor final, prazo, endereço completo, Pix, desconto ou pedido pronto. Quem confirma continua sendo Anne.

## Escolha do número

### Mesmo número no aplicativo e no Vecna (recomendado)

Use a **coexistência** da Meta: o número continua no aplicativo WhatsApp Business e também entra na Cloud API. A conexão é feita pelo Cadastro Incorporado da Meta, normalmente por um parceiro/provedor autorizado. Não tente registrar esse mesmo número diretamente como se fosse um número novo, porque isso pode tirar o número do aplicativo.

### Número separado só para a API

Um número que não esteja no WhatsApp comum nem no WhatsApp Business pode ser registrado diretamente na Cloud API. Ele atende pelo Vecna, mas não funciona como uma conta comum no aplicativo.

## Configuração do Cloudflare Worker

Publique a versão atualizada de `worker.js` e vincule um KV Namespace chamado `MEM`.

Em **Settings → Variables and Secrets**, configure:

| Nome | Tipo | Para que serve |
|---|---|---|
| `WHATSAPP_VERIFY_TOKEN` | Secret | Texto inventado por Anne e repetido na configuração do webhook da Meta |
| `WHATSAPP_APP_SECRET` | Secret | Segredo do aplicativo da Meta, usado para validar as mensagens recebidas |
| `WHATSAPP_ACCESS_TOKEN` | Secret | Token permanente/de sistema usado para enviar respostas |
| `WHATSAPP_PHONE_NUMBER_ID` | Variable | ID do número na Cloud API (não é o telefone) |
| `WHATSAPP_GRAPH_VERSION` | Variable | Opcional; padrão `v27.0` |
| `WHATSAPP_AUTO_REPLY_ENABLED` | Variable | Comece com `false`; mude para `true` só depois do teste |
| `ANTHROPIC_API_KEY` | Secret | Opcional, para respostas com IA; sem ela, usa respostas prontas |
| `ANTHROPIC_MODEL` | Variable | Opcional; padrão `claude-sonnet-5` |
| `VECNA_TOKEN` | Secret | Protege `/api/whatsapp/leads` e as outras rotas `/api/*` |

Nunca coloque esses segredos no GitHub, no `index.html` ou no chat.

## Webhook na Meta

Use a URL pública do Worker:

```text
https://SEU-WORKER.workers.dev/webhook/whatsapp
```

Configure o mesmo `WHATSAPP_VERIFY_TOKEN`, assine o campo `messages` e, na coexistência, também os eventos de eco das mensagens enviadas pelo aplicativo quando o provedor oferecer essa opção.

## Teste seguro

1. Deixe `WHATSAPP_AUTO_REPLY_ENABLED=false`.
2. Conecte o número pelo fluxo oficial.
3. Envie uma mensagem de outro celular e confira se ela chega ao Worker sem responder.
4. Confira a conversa em `/api/whatsapp/leads` usando o `VECNA_TOKEN`.
5. Só então mude `WHATSAPP_AUTO_REPLY_ENABLED=true`.
6. Faça um novo teste pedindo preço de barra e outro pedindo para falar com Anne.

Mensagens enviadas pela API podem gerar custo da Meta e precisam respeitar a janela de atendimento e as regras de templates. Este módulo responde mensagens iniciadas pela cliente; ele não faz disparos de marketing.
