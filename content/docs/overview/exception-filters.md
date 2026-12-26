---
weight: 260
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Exception filters"
toc: true
description: "Turn errors into responses"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/core/errors/"]
---

Gest has a built-in layer that handles every error your code does not handle itself. It turns the error into a response that suits the transport: a status and a JSON body for HTTP, a status code for gRPC, and so on.

```mermaid
flowchart LR
  C([Client]) --> P[Pipeline] --> H[Handler]
  H -. error .-> F[Filter]
  P -. error .-> F
  F -. response .-> C
```

An error that Gest does not recognise becomes an "internal error". A panic is treated the same way:

```json
{ "statusCode": 500, "code": "internal", "message": "internal error" }
```

> [!HINT]
> The client never sees the original message, because it may contain secrets such as a connection string. You find it in the log.

## Throwing standard errors

In Go, a handler returns its errors. To tell the client what went wrong, return one of Gest's own:

```go {filename="internal/order/service.go"}
func (s *OrderService) FindOne(ctx context.Context, in FindOrderDTO) (Order, error) {
	order, err := s.load(ctx, in.ID)
	if errors.Is(err, sql.ErrNoRows) {
		return Order{}, gest.NotFound("order %s not found", in.ID)
	}
	return order, err
}
```

The client receives:

```json
{ "statusCode": 404, "code": "not_found", "message": "order 7 not found" }
```

The service says **what** happened and knows nothing about HTTP. Each transport translates the code:

| Constructor | Code | HTTP | gRPC |
|---|---|---|---|
| `gest.BadInput` | `bad_input` | 400 | `InvalidArgument` |
| `gest.Unauthorized` | `unauthorized` | 401 | `Unauthenticated` |
| `gest.Forbidden` | `forbidden` | 403 | `PermissionDenied` |
| `gest.NotFound` | `not_found` | 404 | `NotFound` |
| `gest.Conflict` | `conflict` | 409 | `AlreadyExists` |
| `gest.NewError(gest.CodeTooManyRequests, …)` | `too_many_requests` | 429 | `ResourceExhausted` |
| `gest.Unavailable` | `unavailable` | 503 | `Unavailable` |
| `gest.NewError(gest.CodeTimeout, …)` | `timeout` | 504 | `DeadlineExceeded` |
| Any other error, or a panic | `internal` | 500 | `Internal` |

## Details and causes

`WithDetails` sends more information to the client. `Wrap` keeps the cause for the log, and never sends it:

```go
func outOfStock(left int) error {
	return gest.Conflict("not enough stock").WithDetails(map[string]int{"left": left})
}

func paymentDown(cause error) error {
	return gest.Unavailable("payment is down").Wrap(cause)
}
```

## Exception filters

The built-in layer is enough for most cases. Write a **filter** when you want control over the errors of a route, for example to translate those of a library in one place instead of in every service:

```go {filename="internal/database/filter.go"}
// NotFoundFilter reports missing rows as "not found".
type NotFoundFilter struct{}

func NewNotFoundFilter() *NotFoundFilter { return &NotFoundFilter{} }

func (f *NotFoundFilter) Catch(ec *gest.ExecutionContext, err error) (any, error) {
	if errors.Is(err, sql.ErrNoRows) {
		return nil, gest.NotFound("no such record")
	}
	return nil, err
}
```

`Catch` returns the error to report. If it returns a nil error, its first result is sent as if the handler had succeeded.

> [!HINT]
> `gest g filter <name>` creates the file. For something this small, `gest.FilterFunc` turns a function into a filter.

## Binding filters

A filter can apply to one route, to a controller, or to the whole application.

For one route:

```go
func (c *OrderController) FindOne() gest.Route {
	return gest.Get("/{id}", c.service.FindOne).Filters(NewNotFoundFilter())
}
```

For every route of a controller, add a method named `Filters`:

```go
func (c *OrderController) Filters() []gest.Filter {
	return []gest.Filter{NewNotFoundFilter()}
}
```

For every route of the application:

```go {filename="main.go"}
func main() {
	gest.New(app.Module(8080), gest.WithGlobal(NewNotFoundFilter())).MustRun()
}
```

Filters run from the inside out: first those of the route, then those of the controller, then the global ones. All other parts of the pipeline run in the opposite order.

## Errors without a caller

Events and jobs have nobody to answer. For them, the code decides whether to **try again**. `internal`, `unavailable`, `timeout` and `too_many_requests` may pass, so the work is retried. The other codes would fail again, so it is not.
