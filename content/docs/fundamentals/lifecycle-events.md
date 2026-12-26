---
weight: 330
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Lifecycle events"
toc: true
description: "What happens at start-up and shutdown"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/core/lifecycle/"]
---

An application goes through three phases: it starts, it runs, and it stops. Gest lets you run code at each of the points in between.

## Lifecycle sequence

```mermaid
flowchart TD
  A[Check modules and create providers] --> B[Start hooks: connect]
  B --> C[Transports start: ports open]
  C --> D([Running])
  D -->|SIGINT, SIGTERM| E[BeforeShutdown]
  E --> F[Shutdown delay: still serving]
  F --> G[Transports stop: running handlers finish]
  G --> H[Stop hooks: disconnect]
```

If a step of the start-up fails, everything that was already started is stopped again, and `Run` returns the error.

## Running

```go {filename="main.go"}
func main() {
	application := gest.New(app.Module(8080))
	if err := application.Run(); err != nil { // returns after SIGINT or SIGTERM
		log.Fatal(err)
	}
}
```

`MustRun` does the same, and exits with status 1 on an error.

## Start and stop hooks

A provider that opens something adds hooks to `fx.Lifecycle`:

```go
func NewDatabase(lc fx.Lifecycle) *Database {
	db := &Database{}
	lc.Append(fx.StartStopHook(db.Connect, db.Close))
	return db
}
```

This corresponds to `onModuleInit` and `onApplicationShutdown` in NestJS.

## Before shutdown

A controller with a `BeforeShutdown` method is told as soon as shutdown begins, while requests are still being served:

```go
func (c *OrderController) BeforeShutdown(ctx context.Context) {
	c.log.InfoContext(ctx, "shutting down")
}
```

## Zero-downtime deployments

When a platform such as Kubernetes stops an instance, its load balancer needs a moment to notice. Requests that arrive in the meantime would fail. A shutdown delay avoids this:

```go {filename="main.go"}
func main() {
	gest.New(app.Module(8080),
		gest.WithShutdownDelay(5*time.Second),
		gest.WithStopTimeout(40*time.Second),
	).MustRun()
}
```

Combine it with the [health checks](/docs/recipes/health-checks/), whose readiness turns false at the same moment.

> [!WARNING]
> The stop timeout covers the whole shutdown, including the delay. The default is 30 seconds. Keep it below the time that your platform waits before it kills the process.

## Application options

| Option | Purpose |
|---|---|
| `WithGlobal(enhancers...)` | Guards, interceptors, pipes and filters for every route |
| `WithLogger(*slog.Logger)` | The logger of the framework. The default is `slog.Default()` |
| `WithValidator(v)` | Replaces the validator; `nil` turns validation off |
| `WithStartTimeout`, `WithStopTimeout`, `WithShutdownDelay` | Time limits |
| `WithTransport(t...)` | Adds a transport that needs no injection |
| `WithOverride(ctors...)` | Replaces providers, for tests |
| `WithFx(options...)` | Passes options to Uber Fx |
