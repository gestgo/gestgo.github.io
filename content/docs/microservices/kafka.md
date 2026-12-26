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
> This driver is experimental. It is tested against a single Kafka 4.1 broker, but has not been used in production. It carries durable events only, no requests.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/msg/kafka@v0.1.0-rc.2
```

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

> [!HINT]
> The first events may take a few seconds to arrive. Kafka waits for the members of a new group before it hands out partitions. The broker setting `group.initial.rebalance.delay.ms` controls this.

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
