---
weight: 750
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Redis"
toc: true
description: "Ephemeral events through Redis Pub/Sub"
publishdate: "2026-12-26T00:00:00+00:00"
---

Redis Pub/Sub delivers a message to everyone who is listening at that moment, and stores nothing. This suits events that only matter now, such as clearing a cache in every instance.

> [!WARNING]
> This driver is experimental. It carries [ephemeral events](/docs/microservices/basics/#ephemeral-events) only. For work that must not be lost, use a [queue](/docs/techniques/queues/) or another broker.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/msg/redis
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Getting started

Because this package has the same name as the Redis client, import it as `msgredis`:

```go {filename="internal/app/module.go"}
var BrokerModule = msg.Module(msg.Config{
	Service: "orders",
	Driver:  msgredis.New(&redis.UniversalOptions{Addrs: []string{"localhost:6379"}}),
})
```

Every instance receives every event:

```go {filename="internal/product/messages.go"}
func (c *ProductMessages) OnChanged() gest.Route {
	return msg.Event("product.changed", c.products.Forget).With(msg.Ephemeral())
}

func (s *Products) announce(ctx context.Context, id string) error {
	return s.client.Emit(ctx, "product.changed", ProductChanged{ID: id}, msg.NotStored())
}
```
