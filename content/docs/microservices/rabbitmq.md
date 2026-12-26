---
weight: 730
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "RabbitMQ"
toc: true
description: "Requests and durable events through RabbitMQ"
publishdate: "2026-12-26T00:00:00+00:00"
---

[RabbitMQ](https://www.rabbitmq.com/) is a widely used message broker with flexible routing.

> [!WARNING]
> This driver is experimental. It passes the same tests as the NATS driver, but has not been used in production.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/msg/rabbitmq
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Getting started

```go {filename="internal/app/module.go"}
var BrokerModule = msg.Module(msg.Config{
	Service: "orders",
	Driver:  rabbitmq.New(rabbitmq.Config{URL: "amqp://guest:guest@localhost:5672/"}),
})
```

| Field | Meaning |
|---|---|
| `URL` | Address of the server |
| `Exchange` | The topic exchange for events. The default is `gest` |
| `AMQP` | TLS, heartbeats and authentication |
| `ReconnectDelay` | Wait between attempts to reconnect. The default is two seconds |

## How events travel

All events go through one topic exchange. Each group has its own quorum queue for each subject. A failed event waits in a separate retry queue, and then returns to its own.

After a lost connection, the driver reconnects and restores its queues and consumers.
