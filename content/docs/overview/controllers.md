---
weight: 220
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Controllers"
toc: true
description: "Handle incoming requests and return responses"
publishdate: "2026-12-26T00:00:00+00:00"
---

Controllers are responsible for handling incoming **requests** and returning **responses** to the client.

A controller groups the routes of one part of the application. The **routing** mechanism decides which controller receives each request. A controller usually has several routes, and each one performs a different action.

```mermaid
flowchart LR
  C([Client]) -->|HTTP request| A[OrderController]
  C -->|HTTP request| B[UserController]
  C -->|HTTP request| D[...]
```

## Routing

A controller is a struct that embeds `gest.Controller`. The `path` tag is the prefix of all its routes. Each exported method without parameters that returns a `gest.Route` declares one route:

```go {filename="internal/order/controller.go"}
type OrderController struct {
	gest.Controller `path:"/orders"`
}

func NewOrderController() *OrderController { return &OrderController{} }

// List handles GET /orders.
func (c *OrderController) List() gest.Route {
	return gest.Get("", func(ctx context.Context, _ gest.Empty) ([]string, error) {
		return []string{"This route returns all orders"}, nil
	})
}
```

> [!HINT]
> To create a resource with a controller, run `gest g resource order`.

`List` does not handle a request. Gest calls it **once at start-up** and registers the route that it returns. The function inside is what runs for each request.

The path of a route is the prefix of the controller, followed by the path given to `gest.Get`. The name of the method does not matter to clients. It identifies the route in logs and tests, as `OrderController.List`.

There is one function for each of the usual HTTP methods: `gest.Get`, `gest.Post`, `gest.Put`, `gest.Patch` and `gest.Delete`.

## Handlers

Every handler has the same shape. It takes a context and **one input**, and returns one output and an error:

```go
func(ctx context.Context, in In) (Out, error)
```

This shape is the same for every transport. That is why a handler can serve HTTP today and gRPC tomorrow. Use `gest.Empty` for an input or output that does not exist.

## Request payloads

Where other frameworks inject the body, the parameters and the headers one by one, Gest describes the whole input as one struct. This is a **DTO** (data transfer object). Tags name the source of each field:

```go {filename="internal/order/dto.go"}
// CreateOrderDTO is the body of POST /orders.
type CreateOrderDTO struct {
	Name string `json:"name" validate:"required,max=200"`
}
```

```go {filename="internal/order/controller.go"}
// Create handles POST /orders.
func (c *OrderController) Create() gest.Route {
	return gest.Post("", func(ctx context.Context, in CreateOrderDTO) (Order, error) {
		return Order{ID: "1", Name: in.Name}, nil
	})
}
```

| Tag | Source | In NestJS |
|---|---|---|
| `json:"name"` | The body | `@Body()` |
| `param:"id"` | The path | `@Param('id')` |
| `query:"limit"` | The query string | `@Query('limit')` |
| `header:"Accept-Language"` | A header | `@Headers('accept-language')` |

Values are converted to the type of the field, and `validate` tags are checked before the handler runs. [Pipes](/docs/overview/pipes/) explains this in detail.

## Route parameters

Put a parameter in braces, and read it with the `param` tag:

```go
type FindOrderDTO struct {
	ID string `param:"id" json:"-" validate:"required"`
}

// FindOne handles GET /orders/{id}.
func (c *OrderController) FindOne() gest.Route {
	return gest.Get("/{id}", func(ctx context.Context, in FindOrderDTO) (Order, error) {
		return Order{ID: in.ID}, nil
	})
}
```

> [!NOTICE]
> A value from the path wins over one with the same name in the body. A client therefore cannot replace the ID in the URL.

## Query parameters

```go
type ListOrderDTO struct {
	Offset int `query:"offset" validate:"min=0"`
	Limit  int `query:"limit" validate:"min=0,max=100"`
}
```

A request to `/orders?limit=ten` never reaches the handler. The client receives a `400` response instead.

## Status code

| The handler returns | Status |
|---|---|
| A value | `200`, or `201` for `POST` |
| `gest.Empty` or a nil pointer | `204` |
| An error | Depends on the [error](/docs/overview/exception-filters/) |

To choose another status, add `gest.Status`:

```go
func (c *OrderController) Import() gest.Route {
	return gest.Post("/import", c.importOrders).With(gest.Status(http.StatusAccepted))
}
```

## Getting up and running

A controller belongs to a **module**. Gest does not know that `OrderController` exists until a module lists its constructor:

```go {filename="internal/order/module.go"}
var Module = gest.NewModule("order",
	gest.Controllers(NewOrderController),
)
```

[Modules](/docs/overview/modules/) come later. First, the next page moves the logic out of the controller.

## Library-specific approach

Sometimes JSON is not enough, for example for a file. `echo.RawContext` returns Echo's own context:

```go
func (c *OrderController) Invoice() gest.Route {
	return gest.Get("/{id}/invoice", func(ctx context.Context, in FindOrderDTO) (gest.Empty, error) {
		raw, ok := echo.RawContext(ctx)
		if !ok {
			return gest.Empty{}, gest.BadInput("only available over HTTP")
		}
		return gest.Empty{}, raw.Attachment("invoices/latest.pdf", "invoice.pdf")
	})
}
```

> [!WARNING]
> This ties the handler to HTTP. Gest ignores what the handler returns once it has written a response.
