---
weight: 490
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Internationalization"
toc: true
description: "Translate messages, including plural forms"
publishdate: "2026-12-26T00:00:00+00:00"
---

Internationalization shows each user the texts of their own language. The `i18n` package keeps them in one JSON file per language, and knows the plural rules of each.

## Installation

```bash
go get github.com/gestgo/gest/package/technique/i18n
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Translation files

Each locale has one JSON file named after it, such as `locales/en.json`:

```json
[
  { "key": "hello", "trans": "Hello {0}" },
  { "key": "days", "trans": "{0} day left", "type": "Cardinal", "rule": "One" },
  { "key": "days", "trans": "{0} days left", "type": "Cardinal", "rule": "Other" }
]
```

## Set-up

```go {filename="internal/app/i18n.go"}
package app

import (
	"os"

	"github.com/gestgo/gest/package/technique/i18n"
	"github.com/go-playground/locales"
	"github.com/go-playground/locales/en"
	"github.com/go-playground/locales/vi"
)

var I18nModule = i18n.Module(i18n.Config{
	Files:   os.DirFS("."), // or an embed.FS
	Dir:     "locales",
	Locales: []locales.Translator{en.New(), vi.New()}, // the first is the fallback
})
```

A missing file, an unknown plural rule or a missing plural form stops the application.

## Translating

```go {filename="internal/hello/controller.go"}
func (c *HelloController) Hello() gest.Route {
	return gest.Get("/hello", func(ctx context.Context, _ gest.Empty) (string, error) {
		locale := c.i18n.LocaleFrom(ctx) // from the Accept-Language header
		return c.i18n.T(locale, "hello", "An") + ", " + c.i18n.Cardinal(locale, "days", 3, 0, "3"), nil
	})
}
```

A translation that is missing in one locale is taken from the first one. If it is missing there too, the key itself is returned.
