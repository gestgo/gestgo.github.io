---
weight: 280
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Guards"
toc: true
description: "Decide who may call a route"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/core/pipeline/"]
---

A guard has a **single responsibility**. It decides whether a request may reach the handler, depending on permissions, roles or other conditions. This is often called **authorization**.

```mermaid
flowchart LR
  C([Client]) --> G{Guard}
  G -->|true| H[Handler]
  G -->|false| E[403 Forbidden]
```

A guard knows which route is about to run, which middleware does not. It also works for every transport: the guard below protects an HTTP route, a gRPC method and an AI tool alike.

> [!HINT]
> Guards run **after** middleware, but **before** interceptors and pipes.

## Authentication guard

The first guard finds out who the caller is. It reads the token, verifies it, and stores the user:

```go {filename="internal/auth/guard.go"}
// User is an authenticated caller.
type User struct {
	Name string
	Role string
}

// AuthGuard lets callers with a valid token through.
type AuthGuard struct{ tokens *TokenService }

func NewAuthGuard(t *TokenService) *AuthGuard { return &AuthGuard{tokens: t} }

func (g *AuthGuard) CanActivate(ec *gest.ExecutionContext) (bool, error) {
	user, err := g.tokens.Verify(ec, ec.Header("Authorization"))
	if err != nil {
		return false, gest.Unauthorized("invalid token")
	}
	ec.SetPrincipal(user)
	return true, nil
}
```

`CanActivate` returns whether the call may continue:

- `true`: the next step runs
- `false`: the caller receives a `forbidden` error
- an error: the caller receives that error

> [!WARNING]
> Headers come from the client, and anyone can write anything into them. Trust the caller only after you have verified a token, as above.

## Execution context

The argument is a `*gest.ExecutionContext`. It is a `context.Context` that also knows the route, the headers and the authenticated caller. [Execution context](/docs/fundamentals/execution-context/) describes it in detail.

## Binding guards

For one route:

```go {filename="internal/order/controller.go"}
func (c *OrderController) Create() gest.Route {
	return gest.Post("", c.service.Create).Guards(c.auth)
}
```

`c.auth` is the `*AuthGuard`. It is a provider like any other, so the controller asks for it in its constructor.

For every route of a controller, add a method named `Guards`:

```go
func (c *OrderController) Guards() []gest.Guard {
	return []gest.Guard{c.auth}
}
```

For every route of the application, use `gest.WithGlobal`. A guard with dependencies goes into a module instead:

```go {filename="internal/auth/module.go"}
var Module = gest.NewModule("auth",
	gest.Providers(NewTokenService),
	gest.Enhancers(NewAuthGuard),
)
```

> [!NOTICE]
> `gest.Enhancers` applies to every route of the **application**, not only to those of its module. This includes events and schedules, which have no user.

## Roles per route

Let's add a guard that allows only some roles. Which ones depends on the route, so the route has to say it. First, define an option that attaches the roles as metadata:

```go {filename="internal/auth/roles.go"}
type rolesKey struct{}

// Roles lists who may call a route.
func Roles(roles ...string) gest.Option { return gest.Meta(rolesKey{}, roles) }
```

The guard reads the metadata and compares it with the caller:

```go {filename="internal/auth/roles.go"}
// RolesGuard checks the caller against Roles.
var RolesGuard = gest.GuardFunc(func(ec *gest.ExecutionContext) (bool, error) {
	roles, ok := ec.Route().Value(rolesKey{}).([]string)
	if !ok {
		return true, nil // the route is open to every role
	}
	user, ok := gest.PrincipalFrom[User](ec)
	return ok && slices.Contains(roles, user.Role), nil
})
```

Then put both together:

```go {filename="internal/order/controller.go"}
func (c *OrderController) Remove() gest.Route {
	return gest.Delete("/{id}", c.service.Remove).
		Guards(c.auth, RolesGuard).
		With(Roles("admin"))
}
```

Guards run in the given order, so `RolesGuard` finds the user that `AuthGuard` stored. A caller without the role receives:

```json
{ "statusCode": 403, "code": "forbidden", "message": "forbidden" }
```
