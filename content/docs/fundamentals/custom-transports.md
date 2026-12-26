---
weight: 350
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Custom transports"
toc: true
description: "Connect Gest to another protocol"
publishdate: "2026-12-26T00:00:00+00:00"
---

Every way into an application is a **transport**: HTTP, gRPC, a message broker, a schedule. The ones that come with Gest have no special rights. You can write your own in the same way.

## The interface

```go
type Transport interface {
	Kinds() []gest.Kind
	Mount(rt *gest.Runtime, routes []*gest.Route) error
	Start(ctx context.Context) error
	Stop(ctx context.Context) error
}
```

| Method | Task |
|---|---|
| `Kinds` | Lists the kinds of route that this transport serves |
| `Mount` | Receives all routes of those kinds, once, before the start |
| `Start` | Returns when the transport is ready, or with an error |
| `Stop` | Takes no more work, and waits for running handlers |

## Declaring routes

A package that offers a transport also offers a function that creates its routes:

```go
const KindSMS gest.Kind = "sms"

// OnSMS handles text messages that begin with a keyword.
func OnSMS[In any](keyword string, fn func(context.Context, In) error) gest.Route {
	return gest.NewRoute(KindSMS, "", keyword, func(ctx context.Context, in In) (gest.Empty, error) {
		return gest.Empty{}, fn(ctx, in)
	})
}
```

## Running handlers

For each call, the transport runs `rt.Execute`. This applies the whole pipeline, from the guards to the filters. On failure it always returns a `*gest.Error`:

```go
func (s *SMSServer) receive(ctx context.Context, route *gest.Route, body []byte) {
	if s.running.Begin() != nil {
		return // shutting down
	}
	defer s.running.End()

	_, err := s.rt.Execute(ctx, route, gest.Input{
		Decode: func(into any) error { return json.Unmarshal(body, into) },
	})
	if err != nil {
		s.reply(ctx, gest.AsError(err).Message)
	}
}
```

`s.running` is a `gest.Drainer`. It counts running calls, so `Stop` can wait for them with `s.running.Drain(ctx)`.

If a running transport breaks, for example because its connection is gone for good, `rt.Fail(err)` stops the application.

## Registering

```go
var SMSModule = gest.NewModule("sms", gest.Transports(NewSMSServer))
```

> [!HINT]
> `gesttest.TestTransport` checks that a transport treats guards, invalid input, errors, panics and shutdown like the others do. For a message broker, implement `msg.Driver` instead and check it with `msgtest.Suite`.
