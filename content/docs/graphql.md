---
weight: 500
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "GraphQL"
toc: true
description: "A GraphQL API derived from Go types"
publishdate: "2026-12-26T00:00:00+00:00"
---

[GraphQL](https://graphql.org/) is a query language for APIs. A client asks for exactly the fields it needs, and receives them in one response.

NestJS offers a "code first" and a "schema first" approach. Gest is **code first**: your Go types and routes define the schema.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/graphql
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Resolvers

A resolver is a controller whose routes are queries and mutations:

There is no schema file and no code generation. Routes and Go types define the schema:

```go {filename="internal/user/resolver.go"}
type User struct {
	ID   string `json:"id" graphql:"ID"`
	Name string `json:"name" doc:"Full name"`
	Boss *User  `json:"boss"`
}

type FindUserDTO struct {
	ID string `json:"id" graphql:"ID" validate:"required"`
}

func (r *UserResolver) User() gest.Route {
	return graphql.Query("user", r.users.FindOne)
}

func (r *UserResolver) CreateUser() gest.Route {
	return graphql.Mutation("createUser", r.users.Create).Guards(AuthGuard)
}
```

A client can now ask for a user, and for the name of their boss:

```graphql
{ user(id: "1") { name boss { name } } }
```

> [!HINT]
> A resolver can also hold HTTP routes for the same service. 

## How types map

| Go | GraphQL |
|---|---|
| struct as output | object type |
| struct as input | arguments; nested structs become input types |
| pointer | may be null; everything else may not |
| argument with `validate:"required"` | non-null argument |
| `int`, `int32` and smaller | `Int` |
| `int64`, `uint`, `uint32`, `uint64` | `Int64`, sent as a string |
| `time.Time` | `DateTime` |
| maps, interfaces, `json.RawMessage` | `JSON` |

Fields use their JSON names. `graphql:"-"` hides a field from GraphQL only, and `json:"-"` hides it everywhere.

## Field resolvers

`graphql.Field` adds a field that is computed only when a client asks for it:

```go {filename="internal/user/resolver.go"}
func (r *UserResolver) Orders() gest.Route {
	return graphql.Field("orders", func(ctx context.Context, user *User, _ gest.Empty) ([]Order, error) {
		return r.orders.ByUser(ctx, user.ID)
	})
}
```

It runs once for every object, so a list of 100 users means 100 calls. There is no batching yet.

## Serving

`graphql.Module(graphql.Config{Port: 8081})` listens on its own port. To share the port of the HTTP server:

```go {filename="internal/app/module.go"}
var AppModule = gest.NewModule("app", gest.Imports(
	graphql.Module(graphql.Config{NoListen: true}),
	echo.ModuleFrom(func(g *graphql.Server) echo.Config {
		return echo.Config{Port: 8080, Handlers: map[string]http.Handler{"/graphql": g}}
	}),
))
```

Requests must be `POST` with `Content-Type: application/json`.

## Limits

| Field | Default |
|---|---|
| `MaxDepth` | 12 levels |
| `MaxFields` | 1000 fields, counting every use of a fragment |
| `BodyLimit` | 1 MiB; the query text itself is limited to 32 KiB |
| `NoIntrospection` | off; turn it on to hide the schema |

## Errors

The code of an [error](/docs/overview/exception-filters/) is in `extensions.code`:

```json
{ "data": { "user": null }, "errors": [{ "message": "no such user", "path": ["user"], "extensions": { "code": "not_found" } }] }
```

Subscriptions are not supported. Push data with [WebSocket](/docs/websockets/).
