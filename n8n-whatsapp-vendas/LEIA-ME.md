# Fluxo n8n: agente de vendas no WhatsApp (Evolution API)

O cliente escreve no WhatsApp, o agente (Claude) responde com base no catálogo, conduz até o pedido e avisa você quando precisa de um humano.

## Como funciona

```
Cliente escreve → Evolution API → Webhook (n8n) → Config → Extrair mensagem
→ Agente de vendas (Claude + memória por cliente) → Processar resposta
→ Enviar ao cliente → [precisa de humano ou pedido?] → Avisar o dono
```

- Responde só quem escreve primeiro. Ignora grupos e status.
- Memória de 20 mensagens por cliente.
- Se você responder manualmente a um cliente, o agente pausa naquela conversa por 12 horas (campo `pausa_horas`).
- Áudio e imagem: o agente pede para o cliente escrever em texto.
- O agente termina a mensagem com uma tag interna que o fluxo remove antes de enviar:
  - `[PEDIDO]`: resumo e Pix enviados, você recebe o aviso para confirmar o pagamento.
  - `[HUMANO]`: desconto, reclamação, troca, dúvida de saúde ou algo fora do catálogo.

## Instalação

1. No n8n: **Workflows → Import from file** e escolha `fluxo-whatsapp-vendas.json`.
2. Abra o nó **Config** e preencha:
   - `evo_url`, `evo_instance`, `evo_apikey`: dados da sua Evolution API.
   - `dono_numero`: seu WhatsApp com DDI+DDD (ex.: `5511999999999`), onde chegam os avisos.
   - `pix_chave`, `nome_loja`.
   - `catalogo`: complete os campos `[PREENCHER]` de cada produto e as condições da loja.
3. Abra o nó **Modelo Claude** e selecione a sua credencial da Anthropic (API key). Se o nome do modelo não aparecer, escolha outro Claude disponível na lista.
4. Ative o workflow e copie a **Production URL** do nó Webhook.
5. Aponte a Evolution API para essa URL (troque os valores):

```bash
curl -X POST "https://SEU-SERVIDOR-EVOLUTION.com/webhook/set/NOME_DA_INSTANCIA" \
  -H "apikey: SUA_APIKEY" -H "Content-Type: application/json" \
  -d '{"webhook":{"enabled":true,"url":"URL_DO_WEBHOOK_DO_N8N","webhookByEvents":false,"webhookBase64":false,"events":["MESSAGES_UPSERT"]}}'
```

O formato desse comando pode variar conforme a versão da Evolution API. Confira na documentação da sua versão.

## Teste antes de usar com cliente

1. Use um chip separado e mande mensagens de outro número.
2. Teste: pergunta de preço, pergunta fora do catálogo, pedido de desconto, dúvida de saúde ("posso tomar na gravidez?"), compra completa e envio de áudio.
3. Responda manualmente a uma conversa e confirme que o agente se cala.

## Limites desta versão

- Se o cliente mandar várias mensagens seguidas, o agente responde cada uma. Dá para juntar mensagens com uma espera de alguns segundos (próxima melhoria).
- O pagamento é confirmado por você, manualmente.
- O histórico de pausas fica na memória do n8n. Se o n8n for reiniciado, as pausas são zeradas.
- Número não oficial (QR Code) tem risco de banimento da Meta. Não faça disparo em massa e não use o número principal da loja nos testes.
