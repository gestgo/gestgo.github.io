---
weight: 600
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "WebSockets"
toc: true
description: "Real-time messages in both directions"
publishdate: "2026-12-26T00:00:00+00:00"
---

A WebSocket stays open, so the server can send something without being asked. In NestJS, a class that handles such messages is called a **gateway**. Here it is, once more, a controller with routes.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/ws
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Gateways

Each route handles one kind of message:

```go {filename="internal/chat/controller.go"}
type SendDTO struct {
	Room string `json:"room" validate:"required"`
	Text string `json:"text" validate:"required,max=500"`
}

func (c *ChatController) Join() gest.Route {
	return ws.On("chat.join", func(ctx context.Context, in JoinDTO) (gest.Empty, error) {
		if socket, ok := ws.SocketFrom(ctx); ok {
			socket.Join(in.Room)
		}
		return gest.Empty{}, nil
	})
}

func (c *ChatController) Send() gest.Route {
	return ws.On("chat.send", func(_ context.Context, in SendDTO) (gest.Empty, error) {
		return gest.Empty{}, c.sockets.ToRoom(in.Room, "chat.message", in.Text)
	})
}
```

`c.sockets` is the `*ws.Server`, which any module can inject. It also has `Broadcast`.

## Protocol

```json
{ "id": 1, "event": "chat.send", "data": { "room": "go", "text": "hi" } }
```

The reply has the same `id` and `event`, with `data` or `error`. Messages pushed by the server have no `id`. The messages of one connection are handled in order.

## Set-up

```go {filename="internal/app/module.go"}
var SocketModule = ws.Module(ws.Config{
	Port:           8081,
	AllowedOrigins: []string{"app.example.com"},
	Authenticate: func(r *http.Request) (any, error) {
		return userFromCookie(r)
	},
})
```

`Authenticate` runs once, before the connection is accepted. What it returns is the principal of every message. Pages from other hosts can connect only when listed in `AllowedOrigins`.

To share the port of the HTTP server, set `NoListen` and mount the server with `echo.Config.Handlers`, as shown for [GraphQL](/docs/graphql/#serving).

> [!NOTICE]
> Rooms and broadcasts reach the clients of one process. With several instances, send the event through a broker and broadcast it in each of them.
