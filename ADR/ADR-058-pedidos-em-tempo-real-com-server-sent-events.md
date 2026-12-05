---
id: ADR-058
titulo: Usar Server-Sent Events para avisar o portal do lojista sobre pedidos novos e mudanças de status
status: Aceita
data: 2026-11-30
autor: Gabriel Rodrigues
decisores: Henrique Pacheco Alves e João Ehlers 
area: Back-end
substitui: —
substituida-por: —
---

# ADR-058 — Usar Server-Sent Events para avisar o portal do lojista sobre pedidos novos e mudanças de status

## Contexto e problema

A loja tem 30 minutos para aceitar um pedido. Vencido o prazo, o pedido é cancelado
automaticamente e o estoque volta (ETI-412, `ORDER_ACCEPTANCE_TIMEOUT`). Se o portal só mostrar
pedidos novos quando o lojista recarregar a página, o pedido pode expirar sem que a loja tenha
visto. O portal exibe os pedidos num Kanban e um aviso de pendentes na barra lateral (ETI-444,
ETI-448), e os dois precisam se atualizar sozinhos.

O fluxo é de mão única: o servidor precisa avisar o portal que um pedido foi criado ou mudou de
status. O portal não envia nada por esse canal; aceitar, recusar e avançar status continuam sendo
chamadas da API REST. A autenticação é por JWT no header `Authorization` (ADR-038), e o portal fala
com a API no mesmo domínio, em `/api`, atrás de um proxy HTTPS.

O índice de ADRs mantinha "Websocket" como decisão pendente, com o acompanhamento de pedido como
candidato. A pergunta em aberto era: como o portal fica sabendo de pedido novo e de mudança de
status sem recarregar a página?

## Critérios de decisão

- Atender um fluxo só do servidor para o portal, sem canal de volta que ninguém usa
- Passar pelo proxy HTTPS e autenticar com o mesmo JWT das outras rotas, sem caminho especial
- Não avisar o portal de um pedido cuja transação foi desfeita
- Exigir pouco código e pouca configuração, dentro da sprint

## Alternativas consideradas

1. **Server-Sent Events com `SseEmitter` do Spring MVC** — escolhida.
2. **WebSocket** — *perdeu porque:* entrega um canal de mão dupla que o caso não usa e cobra por
   isso. A API `WebSocket` do navegador não envia header `Authorization`, então o token teria de ir
   na URL ou numa primeira mensagem, com uma regra de autenticação só para essa rota. O proxy
   precisa liberar o upgrade da conexão, e os dois lados ganham mais código. Continua sendo a
   opção certa para um caso de mão dupla, como o chat entre consumidor e lojista (ETI-314); a
   decisão deve ser reaberta quando esse caso entrar.
3. **Polling de `GET /store/orders`** — *perdeu porque:* o pedido aparece com atraso de até um
   intervalo inteiro, o portal faz requisições mesmo sem novidade e recebe a lista inteira a cada
   consulta. Encurtar o intervalo reduz o atraso aumentando a carga.

## Decisão

O backend expõe `GET /store/orders/stream` (`text/event-stream`), restrita ao perfil STORE, no
`StoreOrderController`. Cada conexão é um `SseEmitter` sem tempo limite (`new SseEmitter(0L)`),
guardado em memória pelo `OrderStreamService`, agrupado pela loja do usuário autenticado.

- Ao abrir, a conexão recebe o evento `connected`. A cada 25 segundos recebe um comentário
  `keep-alive` (`@Scheduled(fixedRate = 25_000)`, habilitado pela `SchedulingConfig`), para o
  proxy não derrubar a conexão parada.
- Os eventos são `order_created` e `order_updated`. O corpo é o `OrderResponseDTO` em JSON e o id
  é `<id do pedido>:<updatedAt em milissegundos>`.
- O `OrderService` publica `OrderChangedEvent` no checkout (`ORDER_CREATED`) e em `updateStatus`,
  `rejectByStore`, `cancelByClient` e na expiração do aceite (`ORDER_UPDATED`). O
  `OrderStreamService` só envia depois do commit (`@TransactionalEventListener(phase =
  AFTER_COMMIT)`).
- A `SecurityConfig` libera o dispatch `ASYNC`, que o `SseEmitter` usa ao encerrar a resposta.
- No portal, o `use-orders-stream.ts` abre o stream com `fetch` e lê o corpo em stream, em vez de
  `EventSource`, porque o `EventSource` não envia o header `Authorization`. Ele reconecta com
  espera crescente de 1 s a 15 s e para em 401, 403 e 404.
- O `OrdersFeedProvider`, no `_app.tsx`, mantém uma única conexão por aba, distribui os eventos para
  as telas e avisa quando reconecta, para que as telas recarreguem a lista.
- O proxy repassa o stream sem buffer. No `deploy/Caddyfile` isso é `flush_interval -1`; qualquer
  outro proxy na frente da API precisa da configuração equivalente.

Fica de fora desta decisão o app do consumidor, que não recebe atualização em tempo real.

## Consequências

### O que ganhamos

- Pedido novo e mudança de status aparecem no portal assim que a transação termina, sem polling
- O stream usa a mesma autenticação, o mesmo domínio e o mesmo proxy das outras rotas
- O portal nunca é avisado de um pedido que não foi gravado, porque o envio acontece depois do commit

### O que aceitamos em troca

- Os emissores ficam na memória da instância. Com duas ou mais instâncias da API, cada uma só avisa
  os portais conectados nela. Gatilho de revisão: subir a segunda instância — aí entra pub/sub (por
  exemplo, Redis) ou sessão fixa no proxy
- Cada aba aberta do portal mantém uma conexão HTTP aberta com a API
- Não há reenvio: um evento emitido enquanto o portal estava desconectado se perde. O portal
  compensa recarregando a lista ao reconectar; o id do evento não é usado com `Last-Event-ID`
- O token expira em 1 hora e não há refresh. Quando ele vence, o stream recebe 401 e para sem
  avisar o lojista
- O proxy precisa de configuração própria para não acumular a resposta em buffer
- O `OrderStreamService` não tem teste automatizado; o `OrderServiceTest` cobre só a publicação dos
  eventos

## Validação

`curl -N -H "Authorization: Bearer <token de lojista>" https://parceiros.vitrynes.com/api/store/orders/stream`
recebe `event:connected` e, a cada 25 segundos, `:keep-alive`. A busca por `new SseEmitter` no
backend só encontra o `OrderStreamService`.

## Evidências

- `backend/src/main/java/com/vitryne/api/order/stream/OrderStreamService.java` — emissores por loja, envio após o commit e heartbeat
- `backend/src/main/java/com/vitryne/api/order/controller/StoreOrderController.java` — rota `GET /store/orders/stream`
- `backend/src/main/java/com/vitryne/api/order/event/OrderChangedEvent.java` — evento e nomes `order_created` e `order_updated`
- `backend/src/main/java/com/vitryne/api/order/service/OrderService.java` — pontos de publicação do evento
- `backend/src/main/java/com/vitryne/api/shared/config/SchedulingConfig.java` e `SecurityConfig.java` — agendamento do heartbeat e dispatch `ASYNC`
- `backend/src/test/java/com/vitryne/api/order/service/OrderServiceTest.java` — publicação de `ORDER_CREATED` e `ORDER_UPDATED`
- `backend/deploy/Caddyfile` — `flush_interval -1`
- `frontend/src/components/hooks/use-orders-stream.ts` — conexão por `fetch`, reconexão e leitura dos eventos
- `frontend/src/components/hooks/use-orders-feed.tsx` e `frontend/src/pages/_app.tsx` — uma conexão por aba
- ETI-444 — listagem de pedidos em tempo real (backend #59, frontend #61)
- ETI-448 — pedidos pendentes na barra lateral (frontend #71)
- ETI-412 — cancelamento automático do pedido não aceito no prazo
  