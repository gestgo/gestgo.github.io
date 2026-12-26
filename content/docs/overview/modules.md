---
weight: 240
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Modules"
toc: true
description: "Organise the application into features"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/core/modules/"]
---

A module groups the controllers and providers of one feature. Every application has at least one, the **root module**, which is where Gest starts to build the application.

```mermaid
flowchart TD
  App[app] --> Order[order]
  App --> User[user]
  Order --> Database[database]
  User --> Database
```

Small applications can live with the root module alone. For most, one module for each group of related capabilities keeps the code easy to find and to change.

`gest.NewModule` takes a name and any of these options:

| Option | Meaning |
|---|---|
| `gest.Providers` | Constructors of the providers in this module |
| `gest.Controllers` | Constructors of the controllers in this module |
| `gest.Imports` | Modules whose exported providers this module uses |
| `gest.Exports` | A provider that is available to modules that import this one |

A module **encapsulates** its providers. Another module can inject a provider only if it was exported and the module was imported. You can think of the exports as the public API of a module.

## Feature modules

`OrderController` and `OrderService` belong together, so they share a module:

```go {filename="internal/order/module.go"}
// Package order manages orders.
package order

import "github.com/gestgo/gest/package/core/gest"

var Module = gest.NewModule("order",
	gest.Providers(NewOrderService),
	gest.Controllers(NewOrderController),
)
```

Then import it into the root module:

```go {filename="internal/app/module.go"}
func Module(port int) *gest.Module {
	return gest.NewModule("app",
		gest.Imports(
			order.Module,
			echo.Module(echo.Config{Port: port}),
		),
	)
}
```

> [!HINT]
> `gest g resource` and `gest g module` create the module and add this import for you.

## Shared modules

Modules are singletons. When two modules import `order.Module`, both receive the same `OrderService`.

To let other modules inject the service, export it:

```go {filename="internal/order/module.go"}
var Module = gest.NewModule("order",
	gest.Providers(NewOrderService),
	gest.Controllers(NewOrderController),
	gest.Exports[*OrderService](),
)
```

Any module that imports `order.Module` can now ask for `*order.OrderService` in its constructors.

> [!WARNING]
> A module is identified by its pointer. Create it once, in a package variable, and import that variable everywhere. Two calls of `gest.NewModule` make two modules.

## Module re-exporting

A module can export a provider that it imports itself. Here, everything that imports `CoreModule` also receives the database:

```go
var CoreModule = gest.NewModule("core",
	gest.Imports(DatabaseModule),
	gest.Exports[*Database](),
)
```

## Global modules

Some things are needed everywhere, such as the database. Instead of importing them in every module, make the module global:

```go
var DatabaseModule = gest.NewModule("database",
	gest.Global(),
	gest.Providers(NewDatabase),
	gest.Exports[*Database](),
)
```

It must still be imported **once**, usually by the root module.

> [!HINT]
> Global modules save some typing, but hide what a module depends on. Prefer imports for everything that is not needed in most places.

## Dynamic modules

A module that needs settings is a function that returns one. This is how the extensions of Gest work:

```go
func MailModule(sender string) *gest.Module {
	return gest.NewModule("mail",
		gest.Providers(func() *Mailer { return NewMailer(sender) }),
		gest.Exports[*Mailer](),
	)
}
```

When the settings come from another provider, use the `ModuleFrom` function that every extension has. Its first argument is a constructor, so its parameters are injected:

```go
var HTTPModule = echo.ModuleFrom(func(s Settings) echo.Config {
	return echo.Config{Port: s.Port}
}, SettingsModule)
```

The modules after the constructor are the imports it needs.
