---
weight: 740
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Kafka"
toc: true
description: "Ordered, durable events through Kafka"
publishdate: "2026-12-26T00:00:00+00:00"
---

[Apache Kafka](https://kafka.apache.org/) is a distributed log for large streams of events. A subject is a topic, and a group is a consumer group.

> [!WARNING]
> This driver is experimental, and has not been tested against a real Kafka cluster yet. It carries durable events only, no requests.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/msg/kafka
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Getting started

```go {filename="internal/app/module.go"}
var BrokerModule = msg.Module(msg.Config{
	Service: "orders",
	Driver: kafka.New(kafka.Config{
		Brokers: []string{"localhost:9092"},
		Topics:  []kafka.Topic{{Name: "orders.paid", Partitions: 6}},
	}),
})
```

Topics that do not exist are created when connecting.

## Order

Events with the same **key** stay in order. Set it when you send:

```go
func (s *Checkout) announce(ctx context.Context, order Order) error {
	return s.client.Emit(ctx, "orders.paid", order, msg.Key(order.ID))
}
```

The events of a partition are handled one after the other. A failing event therefore holds back those behind it while it is retried.

> [!HINT]
> Keep `msg.Backoff` short with Kafka. If all attempts take longer than `RebalanceTimeout`, one minute by default, Kafka gives the partition to another instance, and the event is handled there again.
