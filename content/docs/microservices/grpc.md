---
weight: 760
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "gRPC"
toc: true
description: "Serve gRPC methods, including streams"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/extension/grpc/"]
---

[gRPC](https://grpc.io/) is a fast framework for calls between services. Messages and methods are defined in `.proto` files, and it supports streams in both directions.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/grpc
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Unary methods

A unary method takes one message and returns one.

Generate code with `protoc` or `buf` as usual. A route names the method and uses the generated message types:

```go {filename="internal/greeter/controller.go"}
func (c *GreeterController) SayHello() gest.Route {
	return grpc.Unary("/hello.v1.GreeterService/SayHello",
		func(_ context.Context, in *pb.SayHelloRequest) (*pb.SayHelloResponse, error) {
			return &pb.SayHelloResponse{Message: "Hello " + in.GetName()}, nil
		}).Guards(APIKeyGuard)
}
```

Current versions of `protoc-gen-go-grpc` generate a constant for the name, such as `pb.GreeterService_SayHello_FullMethodName`. Prefer it over the string.

```go {filename="internal/app/module.go"}
var AppModule = gest.NewModule("app",
	gest.Imports(grpc.Module(grpc.Config{Port: 50051, Reflection: true})),
	gest.Controllers(NewGreeterController),
)
```

You do not implement the generated server interface. Instead, Gest compares the routes with the protobuf descriptors at start-up. A method without a route, or a route with the wrong message type, stops the application. Set `AllowMissing` to permit services that are only partly implemented.

## Streams

| Constructor | Client sends | Server sends |
|---|---|---|
| `grpc.ServerStream` | one | many |
| `grpc.ClientStream` | many | one |
| `grpc.BidiStream` | many | many |

```go {filename="internal/chat/controller.go"}
func (c *ChatController) Talk() gest.Route {
	return grpc.BidiStream(chat.Chat_Talk_FullMethodName,
		func(ctx context.Context, in grpc.Receiver[*chat.Line], out grpc.Sender[*chat.Line]) error {
			for {
				line, err := in.Recv()
				if errors.Is(err, io.EOF) { // the client is done
					return nil
				}
				if err != nil {
					return err
				}
				if err := out.Send(line); err != nil {
					return err
				}
			}
		})
}
```

Guards, interceptors and filters run once per stream. Pipes and validation do not apply to the messages that a client streams.

On shutdown, streams may continue for `StreamGrace` (5 seconds by default). Then their contexts are cancelled.

## Metadata and errors

`ec.Header("x-api-key")` in a guard reads gRPC metadata, just as it reads HTTP headers. [Errors](/docs/overview/exception-filters/) become gRPC status codes.

## Options

`Config.Options` is passed to `grpc.NewServer`, for TLS and interceptors. `Config.Register` adds services that are not written as routes.

See [example/grpc-greeter](https://github.com/gestgo/gest/tree/develop/example/grpc-greeter) for one guard shared by gRPC and HTTP.
