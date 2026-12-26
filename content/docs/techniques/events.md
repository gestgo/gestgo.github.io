---
weight: 470
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Events"
toc: true
description: "Decouple the parts of one application"
publishdate: "2026-12-26T00:00:00+00:00"
---

Events let one part of an application react to another without a direct dependency. When an order is created, a mail should go out and a statistic should change, but the order service should know about neither.

```mermaid
flowchart LR
  S[OrderService] -->|order.created| B{{Event bus}}
  B --> M[MailController]
  B --> T[StatisticsController]
```

## Installation

```bash
go get github.com/gestgo/gest/package/extension/event
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Dispatching events

Inject the `*event.Bus`, and emit an event with a name and a payload:

```go {filename="internal/order/service.go"}
type OrderCreated struct{ ID string }

func (s *OrderService) Create(ctx context.Context, in CreateOrderDTO) (Order, error) {
	order := Order{ID: "1", Item: in.Item}
	return order, s.bus.Emit(ctx, "order.created", OrderCreated{ID: order.ID})
}
```

## Listening to events

A listener is a route with the name of the event. The payload has the type that was emitted:

```go {filename="internal/mail/controller.go"}
func (c *MailController) OnOrderCreated() gest.Route {
	return event.On("order.created", func(ctx context.Context, e OrderCreated) error {
		return c.mail.Confirm(ctx, e.ID)
	})
}
```

Import `event.Module(event.Config{})` once, in the root module.

- `Emit` returns without waiting. Errors of handlers are logged and do not reach the emitter.
- Several handlers may listen to one event.
- The authenticated caller is passed on to the handlers.
- Emitting a payload of the wrong type is an error.
- Shutdown waits for events that are being handled.

> [!WARNING]
> Events live in memory and are lost if the process dies. Use a message broker or a job queue for work that must not be lost.

## Events, messages or jobs?

| Need | Use |
|---|---|
| Decouple modules of one service | `event` |
| Tell other services | [`msg.Event`](/docs/microservices/basics/) |
| Do slow work later, with retries | [`queue`](/docs/techniques/queues/) |
