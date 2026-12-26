---
weight: 210
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "First steps"
toc: true
description: "Create a project, run it and look around"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/getting-started/"]
---

In this set of articles, you will learn the core fundamentals of Gest. To get to know the building blocks, we will build one small application, a shop that takes orders, and add to it on every page.

## Prerequisites

You need **Go 1.26** or later.

## Setup

Install the CLI from a clone of the repository, and create a project:

```bash
git clone https://github.com/gestgo/gest
(cd gest/cmd/gest && go install .)
gest new github.com/me/shop --local ./gest
cd shop
```

> [!HINT]
> `--local` makes the project use the modules in your clone. You will not need it once they are published.

The `shop` directory now contains a few files:

```text
shop/
├── main.go
├── Dockerfile
└── internal/
    └── app/
        ├── module.go
        ├── controller.go
        └── app_test.go
```

| File | Purpose |
|---|---|
| `main.go` | The entry point. It creates the application and runs it |
| `module.go` | The **root module** of the application |
| `controller.go` | A controller with a single route |
| `app_test.go` | A test of that route |

The entry point creates the application from its root module:

```go {filename="main.go"}
package main

import (
	"log/slog"

	"github.com/me/shop/internal/app"

	"github.com/gestgo/gest/package/core/gest"
)

func main() {
	gest.New(app.Module(8080),
		gest.WithGlobal(gest.LoggingInterceptor(slog.Default())),
	).MustRun()
}
```

`gest.New` checks the modules and builds every object. `MustRun` starts the application and returns after `Ctrl+C`, once the running requests have finished. The generated file also reads the port from the `PORT` variable.

## Platform

The root module imports `echo.Module`, which serves HTTP. Gest itself knows nothing about HTTP: every **transport** is a module that you import when you need it. The same controllers can also answer [gRPC](/docs/microservices/grpc/), [GraphQL](/docs/graphql/) or [messages](/docs/microservices/basics/).

```go {filename="internal/app/module.go"}
func Module(port int) *gest.Module {
	return gest.NewModule("app",
		gest.Imports(
			echo.Module(echo.Config{Port: port}),
			openapi.Module(openapi.Config{Title: "shop", Version: "0.1.0"}),
		),
		gest.Controllers(NewController),
	)
}
```

## Running the application

```bash
go run .
```

Open <http://localhost:8080/> to see the greeting, and <http://localhost:8080/docs> to try the API in the browser.

## Adding a resource

Now add the orders that the following pages work on:

```bash
gest generate resource order
```

This creates a module with a controller, a service, the types of its inputs, and tests. It also imports the new module into the root module. Restart the application and place an order:

```bash
curl localhost:8080/orders -H 'Content-Type: application/json' -d '{"name":"tea"}'
```

```json
{ "id": "1", "name": "tea" }
```

The next pages explain what was generated, piece by piece.
