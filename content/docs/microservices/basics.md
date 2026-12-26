---
weight: 710
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Basics"
toc: true
description: "Requests and events between services"
publishdate: "2026-12-26T00:00:00+00:00"
---

A microservice is an application that others reach through a message broker instead of HTTP. The concepts of this documentation apply unchanged: dependency injection, guards, pipes, filters and interceptors all work here too.

```mermaid
flowchart LR
  A[Checkout service] -->|request: orders.find| B[(Broker)]
  A -->|event: orders.events.paid| B
  B --> C[Order service]
  B --> D[Mail service]
```

## Installation

You need the `msg` package, and the **driver** for your broker:

```bash
go get github.com/gestgo/gest/package/extension/msg
go get github.com/gestgo/gest/package/extension/msg/nats
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Getting started

Import `msg.Module` with a name for your service and a driver:

```go {filename="internal/app/module.go"}
var BrokerModule = msg.Module(msg.Config{
	Service: "orders",
	Driver:  nats.New(nats.Config{URL: "nats://localhost:4222"}),
})
```

> [!HINT]
> With NATS, durable events also need a stream. [NATS](/docs/microservices/nats/) shows how to declare it.

An application can serve HTTP and messages at the same time. NestJS calls this a hybrid application; here it only means importing both modules.

## Patterns

There are two kinds of message. A **request** expects an answer. An **event** only says that something happened.

### Request-response

`msg.Request` declares a handler that answers. This is the counterpart of `@MessagePattern()`:

```go {filename="internal/order/messages.go"}
func (c *OrderMessages) Find() gest.Route {
	return msg.Request("orders.find", c.orders.FindOne)
}
```

### Event-based

`msg.Event` declares a handler that nobody waits for, like `@EventPattern()`:

```go {filename="internal/order/messages.go"}
func (c *OrderMessages) OnPaid() gest.Route {
	return msg.Event("orders.events.paid", c.orders.Ship).With(
		msg.Group("shipping"),
		msg.Retry(5),
		msg.Backoff(time.Second, time.Minute),
		msg.DeadLetter("orders.dead.paid"),
	)
}
```

- Every **group** receives each event once, and the instances of a group share the work.
- A failed event is tried again, here up to five times in total, after a growing delay.
- When it failed for good, it goes to the **dead letter** subject. Without one, it is logged and dropped.
- Errors that cannot pass, such as `bad_input`, skip the retries.

> [!WARNING]
> Events are delivered **at least once**. The same event may arrive twice, for example after a crash, so a handler must tolerate duplicates.

> [!HINT]
> Name the group yourself. The default contains the names of the controller and the method, so renaming one of them would start a new group.

## Client

Inject the `*msg.Client` to send messages to other services:

```go {filename="internal/checkout/service.go"}
func (s *Checkout) Pay(ctx context.Context, id string) error {
	order, err := msg.Send[Order](ctx, s.client, "orders.find", FindOrderDTO{ID: id})
	if err != nil {
		return err // a *gest.Error with the code of the other service
	}
	return s.client.Emit(ctx, "orders.events.paid", order, msg.ID("paid-"+id))
}
```

`msg.Send` waits for the answer, up to `RequestTimeout`, which is 5 seconds by default. An error keeps its code on the way: a `not_found` of the order service arrives as `not_found`.

`Emit` returns once the broker has accepted the event.

## Ephemeral events

Some events only matter now, such as "clear your cache". Declare the handler with `msg.Ephemeral()`, and send with `msg.NotStored()`. Such events are never stored or retried.

## Brokers

| Driver | Requests | Durable events | Ephemeral events | Status |
|---|---|---|---|---|
| [`msg/nats`](/docs/microservices/nats/) | yes | yes, with JetStream | yes | **supported** |
| [`msg/rabbitmq`](/docs/microservices/rabbitmq/) | yes | yes | yes | experimental |
| [`msg/kafka`](/docs/microservices/kafka/) | no | yes | no | experimental |
| [`msg/redis`](/docs/microservices/redis/) | no | no | yes | experimental |
| `msg.NewMemory()` | yes | yes, until the process ends | yes | for tests |

A route that needs something the broker cannot do stops the application at start-up.

## Authentication

Headers of a message come from its sender. A guard must verify a signed token in them, or the broker must restrict who may publish.
