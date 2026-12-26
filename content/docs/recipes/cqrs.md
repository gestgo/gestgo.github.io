---
weight: 910
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "CQRS"
toc: true
description: "Separate changes from questions"
publishdate: "2026-12-26T00:00:00+00:00"
---

In a simple application, a controller calls a service, and the service does everything. This is fine for most. When the logic grows, **CQRS** (Command and Query Responsibility Segregation) splits it into small handlers: a **command** changes something, and a **query** answers a question.

```mermaid
flowchart LR
  C[Controller] -->|Execute| B{{Bus}}
  C -->|Ask| B
  B --> H1[Command handler]
  B --> H2[Query handler]
```

## Installation

```bash
go get github.com/gestgo/gest/package/extension/cqrs
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Commands and queries

Each command or query is a struct type with exactly one handler:

```go {filename="internal/order/handlers.go"}
type PlaceOrder struct {
	Item string `validate:"required"`
}

type CountOrders struct{}

func (h *OrderHandlers) Place() gest.Route {
	return cqrs.OnCommand(func(ctx context.Context, cmd PlaceOrder) (Order, error) {
		return h.store.Add(ctx, cmd.Item)
	})
}

func (h *OrderHandlers) Count() gest.Route {
	return cqrs.OnQuery(func(ctx context.Context, _ CountOrders) (int, error) {
		return h.store.Count(ctx)
	})
}
```

Import `cqrs.Module()` in the root module.

## Dispatching

```go {filename="internal/order/controller.go"}
func (c *OrderController) Create() gest.Route {
	return gest.Post("/orders", func(ctx context.Context, in PlaceOrder) (Order, error) {
		return cqrs.Execute[Order](ctx, c.bus, in)
	})
}

func (c *OrderController) Count() gest.Route {
	return gest.Get("/orders/count", func(ctx context.Context, _ gest.Empty) (int, error) {
		return cqrs.Ask[int](ctx, c.bus, CountOrders{})
	})
}
```

`c.bus` is the `*cqrs.Bus`. Handlers run at once, in the goroutine of the caller, and through the full pipeline. The authenticated caller and the headers are passed on.

Two handlers for one command stop the application. A command without a handler is an error when it is executed.

## Events and sagas

Use [events](/docs/techniques/events/) to announce what happened. A saga is an event handler that executes the next command:

```go {filename="internal/order/saga.go"}
func (s *OrderSaga) OnPlaced() gest.Route {
	return event.On("order.placed", func(ctx context.Context, e OrderPlaced) error {
		_, err := cqrs.Execute[gest.Empty](ctx, s.bus, ReserveStock{OrderID: e.ID})
		return err
	})
}
```
