---
weight: 310
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Custom providers"
toc: true
description: "Inject values, interfaces and connections"
publishdate: "2026-12-26T00:00:00+00:00"
---

[Providers](/docs/overview/providers/) introduced the simplest case: a constructor that returns a pointer to a struct. This page covers the other cases.

## DI fundamentals

Providers are found **by type**. When a constructor asks for a `*OrderService`, Gest looks for the one provider in reach that returns a `*OrderService`. There are no names or injection tokens.

Two consequences follow:

- Two providers of the same type in one application are an error. Give them different types instead, for example `type ReadDB struct{ *sql.DB }`.
- The order of registration does not matter.

## Value providers

`gest.Value` provides something that already exists, such as settings:

```go
type Settings struct {
	Region string
}

var SettingsModule = gest.NewModule("settings",
	gest.Global(),
	gest.Providers(gest.Value(Settings{Region: "eu"})),
	gest.Exports[Settings](),
)
```

## Interface providers

To depend on an interface, wrap the constructor of the implementation in `gest.As`:

```go {filename="internal/mail/module.go"}
type Mailer interface {
	Send(ctx context.Context, to, text string) error
}

var Module = gest.NewModule("mail",
	gest.Providers(gest.As[Mailer](NewSMTPMailer)),
	gest.Exports[Mailer](),
)
```

Consumers ask for a `Mailer`, and never learn that it uses SMTP. A test can [replace it](/docs/fundamentals/testing/#overriding-providers) with a fake.

## Factory providers

A provider is a function, so it can decide what to create:

```go
func NewMailer(s Settings) Mailer {
	if s.Region == "local" {
		return &LogMailer{}
	}
	return &SMTPMailer{}
}
```

## Connections

Some objects must be opened and closed. Ask for `fx.Lifecycle`, and add a hook:

```go {filename="internal/database/database.go"}
func NewDatabase(lc fx.Lifecycle) *Database {
	db := &Database{}
	lc.Append(fx.StartStopHook(db.Connect, db.Close))
	return db
}
```

`Connect` runs at start-up, before the first request. `Close` runs at shutdown, after the last one.

> [!WARNING]
> Do not connect in the constructor and forget the hook. Connections would then stay open when a later step of the start-up fails.
