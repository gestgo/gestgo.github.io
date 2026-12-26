---
weight: 250
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Middleware"
toc: true
description: "Run code before the route handler"
publishdate: "2026-12-26T00:00:00+00:00"
---

Middleware runs **before** Gest looks at a request. It belongs to the HTTP server, so it can change the request and the response, or end the request on its own.

```mermaid
flowchart LR
  C([Client]) --> M[Middleware] --> P[Gest pipeline] --> H[Handler]
```

Gest does not add its own kind of middleware. The HTTP transport uses Echo, and accepts any **Echo middleware**.

## Applying middleware

Pass it to `echo.Module`. It then runs for every request, in the given order:

```go {filename="internal/app/module.go"}
import (
	"github.com/gestgo/gest/package/core/gest"
	"github.com/gestgo/gest/package/extension/echo"
	labstack "github.com/labstack/echo/v4"
	"github.com/labstack/echo/v4/middleware"
)

var Module = gest.NewModule("app", gest.Imports(
	echo.Module(echo.Config{
		Port: 8080,
		Middleware: []labstack.MiddlewareFunc{
			middleware.RequestID(),
			middleware.CORS(),
			middleware.Gzip(),
		},
	}),
))
```

## Writing middleware

A middleware takes the next handler and returns a new one:

```go
func ServerHeader(next labstack.HandlerFunc) labstack.HandlerFunc {
	return func(c labstack.Context) error {
		c.Response().Header().Set("Server", "shop")
		return next(c)
	}
}
```

> [!WARNING]
> If a middleware neither calls `next` nor writes a response, the client receives an empty one.

Middleware written for `net/http` works too, through `labstack.WrapMiddleware`.

## Middleware or something else?

Middleware does not know which route will run, and it exists for HTTP only. Most of what other frameworks do in middleware is better done in a later step, where it works for every transport:

| To… | Use |
|---|---|
| Handle CORS, compression or raw requests | Middleware |
| Decide whether a caller may continue | A [guard](/docs/overview/guards/) |
| Measure, log, cache or change results | An [interceptor](/docs/overview/interceptors/) |
| Change or check the input | A [pipe](/docs/overview/pipes/) |
