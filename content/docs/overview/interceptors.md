---
weight: 290
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Interceptors"
toc: true
description: "Wrap the handler with extra logic"
publishdate: "2026-12-26T00:00:00+00:00"
---

An interceptor wraps the handler. With it, you can:

- run extra logic before and after the handler
- change the result, or the error
- skip the handler completely, for example when the answer is cached

```mermaid
flowchart LR
  C([Client]) --> I1[Interceptor: before] --> H[Handler] --> I2[Interceptor: after] --> C
```

## Basics

An interceptor receives the execution context and `next`. Calling `next()` runs the rest of the pipeline and returns what the handler returned:

```go {filename="internal/timing/interceptor.go"}
// TimingInterceptor logs how long each call takes.
type TimingInterceptor struct{ log *slog.Logger }

func NewTimingInterceptor(log *slog.Logger) *TimingInterceptor {
	return &TimingInterceptor{log: log}
}

func (i *TimingInterceptor) Intercept(ec *gest.ExecutionContext, next gest.Next) (any, error) {
	begin := time.Now()
	out, err := next()
	i.log.InfoContext(ec, "handled", "route", ec.Route().Name(), "took", time.Since(begin))
	return out, err
}
```

> [!HINT]
> NestJS returns a stream from `next.handle()`. Here there is no RxJS: `next()` is a function call, and the code after it runs when the handler is done.

## Binding interceptors

```go
func (c *OrderController) List() gest.Route {
	return gest.Get("", c.service.List).Interceptors(c.timing)
}
```

As before, a method `Interceptors() []gest.Interceptor` applies to a whole controller, and `gest.WithGlobal` or `gest.Enhancers` to the whole application.

## Response mapping

An interceptor may return something else than the handler did. This one wraps every result in a `data` field:

```go
type Envelope struct {
	Data any `json:"data"`
}

var WrapData = gest.InterceptorFunc(func(ec *gest.ExecutionContext, next gest.Next) (any, error) {
	out, err := next()
	if err != nil {
		return nil, err
	}
	return Envelope{Data: out}, nil
})
```

> [!WARNING]
> [OpenAPI](/docs/openapi/) describes the type that the handler returns, and cannot know about this change. gRPC methods must keep their message type.

## Stream overriding

To answer without the handler, do not call `next`:

```go
var Maintenance = gest.InterceptorFunc(func(ec *gest.ExecutionContext, next gest.Next) (any, error) {
	if maintenance.Load() {
		return nil, gest.Unavailable("back in a few minutes")
	}
	return next()
})
```

`maintenance` is an `atomic.Bool`.

## Built-in interceptors

```go {filename="main.go"}
func main() {
	gest.New(app.Module(8080), gest.WithGlobal(
		gest.LoggingInterceptor(slog.Default()),
		gest.TimeoutInterceptor(10*time.Second),
	)).MustRun()
}
```

`LoggingInterceptor` logs every call with its duration. `TimeoutInterceptor` cancels the context of the handler, so the handler must pass that context on for the timeout to take effect.

## The whole pipeline

You now know every step. This is the order in which they run:

```mermaid
flowchart TD
  M[1. Middleware, HTTP only] --> G[2. Guards]
  G --> I[3. Interceptors, before]
  I --> P[4. Pipes]
  P --> V[5. Validation]
  V --> H[6. Handler]
  H --> A[7. Interceptors, after]
  A --> F[8. Exception filters, if there was an error]
```

In each step, the global ones run first, then those of the controller, then those of the route. Filters run the other way round.
