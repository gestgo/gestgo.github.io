---
weight: 270
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Pipes"
toc: true
description: "Validate and transform the input"
publishdate: "2026-12-26T00:00:00+00:00"
---

A pipe works on the input of a handler, just before the handler runs. Pipes have two typical uses:

- **transformation**: change the input into the form you want
- **validation**: check the input, and refuse it if something is wrong

```mermaid
flowchart LR
  C([Client]) --> D[Decode] --> P[Pipes] --> V[Validation] --> H[Handler]
```

If one of these steps fails, the handler never runs, and the error goes to the [exception layer](/docs/overview/exception-filters/). Inside a handler, you can therefore rely on the input.

## Built-in validation

Validation needs no set-up. Add rules to the fields of a DTO with the `validate` tag:

```go {filename="internal/order/dto.go"}
type CreateOrderDTO struct {
	Name   string `json:"name" validate:"required,max=200"`
	Amount int    `json:"amount" validate:"min=1,max=100"`
	Email  string `json:"email" validate:"omitempty,email"`
}
```

An invalid request is answered with every problem at once:

```json
{
  "statusCode": 400,
  "code": "bad_input",
  "message": "validation failed",
  "details": [
    { "field": "name", "rule": "required", "message": "name failed on required" },
    { "field": "amount", "rule": "min=1", "message": "amount failed on min=1" }
  ]
}
```

The rules are those of [go-playground/validator](https://pkg.go.dev/github.com/go-playground/validator/v10). [OpenAPI](/docs/openapi/) reads them as well, so your documentation shows the same limits.

> [!HINT]
> A field that is missing and a field with its zero value look the same in Go. When you must tell them apart, as in an update, use a pointer: `Name *string`.

## Custom pipes

A pipe implements one method. It receives a **pointer** to the input and changes it in place:

```go {filename="internal/trim/pipe.go"}
// TrimPipe removes the spaces around names.
type TrimPipe struct{}

func NewTrimPipe() *TrimPipe { return &TrimPipe{} }

func (p *TrimPipe) Transform(ec *gest.ExecutionContext, in any) error {
	if dto, ok := in.(*CreateOrderDTO); ok {
		dto.Name = strings.TrimSpace(dto.Name)
	}
	return nil
}
```

Pipes run before the built-in validation, so a name that consists only of spaces is now refused as missing.

A pipe can also refuse the input itself, by returning an error:

```go
var NoWeekend = gest.PipeFunc(func(ec *gest.ExecutionContext, in any) error {
	if d := time.Now().Weekday(); d == time.Saturday || d == time.Sunday {
		return gest.BadInput("we take orders from Monday to Friday")
	}
	return nil
})
```

## Binding pipes

```go
func (c *OrderController) Create() gest.Route {
	return gest.Post("", c.service.Create).Pipes(NewTrimPipe(), NoWeekend)
}
```

As with filters, a method `Pipes() []gest.Pipe` applies to the whole controller, and `gest.WithGlobal` to the whole application.

## Custom validation rules

To add rules, configure a validator and pass it to the application:

```go {filename="main.go"}
func main() {
	v := validator.New()
	if err := v.RegisterValidation("sku", func(f validator.FieldLevel) bool {
		return strings.HasPrefix(f.Field().String(), "SKU-")
	}); err != nil {
		log.Fatal(err)
	}
	gest.New(app.Module(8080), gest.WithValidator(gest.NewValidator(v))).MustRun()
}
```

Fields can now use `validate:"sku"`. `gest.WithValidator(nil)` turns validation off.
