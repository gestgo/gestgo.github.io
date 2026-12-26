---
weight: 800
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "OpenAPI"
toc: true
description: "Documentation of your API, derived from the code"
publishdate: "2026-12-26T00:00:00+00:00"
---

[OpenAPI](https://www.openapis.org/) is a standard format for describing HTTP APIs. Gest derives the description from your routes and types, so it cannot fall behind the code.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/openapi
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Set-up

```go {filename="internal/app/module.go"}
var DocsModule = openapi.Module(openapi.Config{
	Title:   "Shop",
	Version: "1.0.0",
	Security: map[string]openapi.SecurityScheme{
		"token": openapi.Bearer(),
	},
})
```

Import it next to `echo.Module`. It serves:

- `GET /openapi.json`: an OpenAPI 3.1 document
- `GET /docs`: Swagger UI, which loads its scripts from unpkg.com. Set `NoUI` to turn it off

## What is derived

| From | Comes |
|---|---|
| Route methods and paths | Operations |
| `param`, `query` and `header` tags | Parameters |
| Input and output structs | Schemas |
| `validate` tags such as `required`, `min`, `max`, `email`, `oneof` | Constraints |
| `doc:"…"` and `example:"…"` tags | Descriptions and examples |

```go {filename="internal/user/dto.go"}
type CreateUserDTO struct {
	Name string `json:"name" validate:"required,max=100" doc:"Full name" example:"An"`
	Role string `json:"role" validate:"omitempty,oneof=admin user"`
}
```

## Describing routes

```go {filename="internal/user/controller.go"}
func (c *UserController) Create() gest.Route {
	return gest.Post("/users", c.create).
		Guards(AuthGuard).
		With(openapi.Summary("Adds a user"), openapi.Tags("Users"), openapi.Secure("token"))
}
```

`openapi.Secure` only documents that a token is needed. The guard is what checks it. A scheme that is not in `Config.Security` stops the application.

`openapi.Hidden()` leaves a route out. `openapi.Generate` builds the document without running the application, for example to write it to a file.
