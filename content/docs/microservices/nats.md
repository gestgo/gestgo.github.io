---
weight: 720
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "NATS"
toc: true
description: "The supported broker, with JetStream for durable events"
publishdate: "2026-12-26T00:00:00+00:00"
---

[NATS](https://nats.io/) is a small and fast message broker. Its JetStream part stores events until they have been handled. It is the broker that Gest supports fully, and the one to choose if you have none yet.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/msg/nats
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

To try it, start a server with JetStream:

```bash
docker run --rm -p 4222:4222 nats:2 -js
```

## Getting started

```go {filename="internal/app/module.go"}
var BrokerModule = msg.Module(msg.Config{
	Service: "orders",
	Driver: nats.New(nats.Config{
		URL: "nats://localhost:4222",
		Streams: []jetstream.StreamConfig{
			{Name: "ORDERS", Subjects: []string{"orders.events.>", "orders.dead.>"}},
		},
	}),
})
```

| Field | Meaning |
|---|---|
| `URL` | Address of the server |
| `Options` | Options of the NATS client, for example for TLS and credentials |
| `Streams` | Streams to create or update when connecting |
| `AckWait` | How soon an event is delivered again after its instance crashed. The default is 30 seconds. It does not limit running handlers |

## Streams and subjects

A **stream** is a store for the events of some subjects. Durable events and dead letters need one. Requests are answered directly, and must not be stored:

| Subject | In a stream? |
|---|---|
| `orders.events.paid`, a durable event | Yes |
| `orders.dead.paid`, a dead letter | Yes |
| `orders.find`, a request | **No** |

> [!HINT]
> Begin all events with one prefix and all dead letters with another, as above. Requests can then never fall into a stream by accident.
