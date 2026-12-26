---
weight: 480
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "HTTP server"
toc: true
description: "Configure the server, and reach Echo itself"
publishdate: "2026-12-26T00:00:00+00:00"
---

The `echo` package serves your HTTP routes with [Echo](https://echo.labstack.com/). This page lists its settings. Routes are described in [Controllers](/docs/overview/controllers/), and middleware in [Middleware](/docs/overview/middleware/).

## Installation

```bash
go get github.com/gestgo/gest/package/extension/echo
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Set-up

```go {filename="internal/app/module.go"}
var AppModule = gest.NewModule("app", gest.Imports(
	UserModule,
	echo.Module(echo.Config{
		Port:       8080,
		Prefix:     "/api",
		Middleware: []labstack.MiddlewareFunc{middleware.CORS()},
	}),
))
```

Here `labstack` is `github.com/labstack/echo/v4` and `middleware` is its `middleware` package.

| Field | Meaning |
|---|---|
| `Host`, `Port` | Address to listen on. Port 0 picks a free one; see `Server.Addr` |
| `Prefix` | Put before every route |
| `BodyLimit` | Largest request body. The default is `4M` |
| `Middleware` | Echo middleware for every request |
| `Handlers` | Plain `http.Handler`s on fixed paths |
| `Configure` | Access to `*echo.Echo` itself |

## Configuration from a provider

Every extension has `ModuleFrom`, for settings that depend on injected values:

```go {filename="internal/app/module.go"}
var HTTPModule = echo.ModuleFrom(func(s Settings) echo.Config {
	return echo.Config{Port: s.Port}
}, SettingsModule)
```

## Files and streams

For responses that are not JSON, use Echo's context. What the handler returns is ignored once it has written a response:

```go {filename="internal/file/controller.go"}
func (c *FileController) Download() gest.Route {
	return gest.Get("/report", func(ctx context.Context, _ gest.Empty) (gest.Empty, error) {
		raw, ok := echo.RawContext(ctx)
		if !ok {
			return gest.Empty{}, gest.BadInput("only available over HTTP")
		}
		return gest.Empty{}, raw.Attachment("report.pdf", "report.pdf")
	})
}
```
