---
weight: 320
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Execution context"
toc: true
description: "What guards, interceptors and handlers know about a call"
publishdate: "2026-12-26T00:00:00+00:00"
---

A guard or an interceptor should work for HTTP, gRPC and messages alike. It therefore cannot depend on an HTTP request. Instead, it receives a `*gest.ExecutionContext`, which describes the call in the same way for every transport.

## The ExecutionContext

It is a `context.Context`, so you can pass it to a database or a client directly. It adds these methods:

| Method | Returns |
|---|---|
| `Route()` | The route that is about to run |
| `Header(name)` | An HTTP header, gRPC metadata value or message header |
| `Principal()` | The authenticated caller, or nil |
| `SetPrincipal(p)` | Nothing. It stores the caller; call it in a guard |
| `WithValue(key, value)` | Nothing. It adds a value for later steps and the handler |
| `Raw()` | The transport's own request, such as `echo.Context` |

## The current user

A guard stores the user, as [shown earlier](/docs/overview/guards/#authentication-guard). A handler reads it from its context, with the right type:

```go {filename="internal/order/service.go"}
func (s *OrderService) Create(ctx context.Context, in CreateOrderDTO) (Order, error) {
	user, ok := gest.PrincipalFrom[User](ctx)
	if !ok {
		return Order{}, gest.Unauthorized("log in first")
	}
	return Order{Name: in.Name, Buyer: user.Name}, nil
}
```

The user also travels along to [event](/docs/techniques/events/) and [CQRS](/docs/recipes/cqrs/) handlers in the same process.

## The current route

`Route()` tells you what is being called:

```go
var Audit = gest.InterceptorFunc(func(ec *gest.ExecutionContext, next gest.Next) (any, error) {
	r := ec.Route()
	slog.InfoContext(ec, "call",
		"kind", r.Kind(),       // http, grpc, mcp, ...
		"route", r.Name(),      // OrderController.Create
		"pattern", r.Pattern(), // /orders
	)
	return next()
})
```

## Metadata

`gest.Meta` attaches a value to a route, and `Route().Value` reads it. This is the counterpart of `@SetMetadata()` and `Reflector`:

```go
type cacheKey struct{}

// CacheFor sets how long the result of a route may be cached.
func CacheFor(d time.Duration) gest.Option { return gest.Meta(cacheKey{}, d) }

func (c *OrderController) List() gest.Route {
	return gest.Get("", c.service.List).With(CacheFor(time.Minute))
}

func ttl(ec *gest.ExecutionContext) time.Duration {
	d, _ := ec.Route().Value(cacheKey{}).(time.Duration)
	return d
}
```

> [!HINT]
> Use a private type as the key, as with `context.WithValue`. Two packages can then never read each other's metadata by accident.

## In a handler

A handler receives the same object as its `context.Context`. `gest.FromContext` gives it back:

```go
func language(ctx context.Context) string {
	if ec, ok := gest.FromContext(ctx); ok {
		return ec.Header("Accept-Language")
	}
	return "en"
}
```
