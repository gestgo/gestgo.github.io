---
weight: 340
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Testing"
toc: true
description: "Test services, routes and whole applications"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/core/testing/"]
---

Gest builds an application from constructors. A test can therefore build the same application, replace what it does not want, and call the rest.

## Unit testing

A service is a plain struct. You can test it without Gest:

```go {filename="internal/order/service_test.go"}
func TestService(t *testing.T) {
	s := NewOrderService()
	order, err := s.Create(t.Context(), CreateOrderDTO{Name: "tea"})
	if err != nil || order.Name != "tea" {
		t.Errorf("order = %+v, %v", order, err)
	}
}
```

## Testing routes

A unit test skips guards, pipes and validation. `gesttest` runs them. `gesttest.New` starts a module without opening any port, and `gesttest.Call` runs one of its routes:

```go {filename="internal/order/order_test.go"}
func TestCreate(t *testing.T) {
	app := gesttest.New(t, Module)

	order, err := gesttest.Call[Order](app, "OrderController.Create", CreateOrderDTO{Name: "tea"},
		gesttest.Header("Authorization", "Bearer token"))
	if err != nil || order.Name != "tea" {
		t.Errorf("order = %+v, %v", order, err)
	}

	_, err = gesttest.Call[Order](app, "OrderController.Create", CreateOrderDTO{})
	if gest.AsError(err).Code != gest.CodeBadInput {
		t.Errorf("an order without a name: %v", err)
	}
}
```

Routes are named `Controller.Method`. The application stops by itself at the end of the test.

> [!HINT]
> `gesttest.Principal(user)` sets the caller directly, so that a guard can find them without a token.

Events and commands stay inside the process and run normally. Schedules do not fire; call their routes instead.

## Overriding providers

`gest.WithOverride` replaces a provider by its type, wherever it is in the application:

```go
type fakeMailer struct{ sent int }

func (m *fakeMailer) Send(context.Context, string, string) error { m.sent++; return nil }

func TestSendsMail(t *testing.T) {
	mailer := &fakeMailer{}
	app := gesttest.New(t, Module, gest.WithOverride(gest.As[Mailer](gest.Value(mailer))))

	if _, err := gesttest.Call[Order](app, "OrderController.Create", CreateOrderDTO{Name: "tea"}); err != nil {
		t.Fatal(err)
	}
	if mailer.sent != 1 {
		t.Errorf("sent %d mails, want 1", mailer.sent)
	}
}
```

## End-to-end testing

`gesttest.Start` runs a module as in production, with its servers. Port 0 picks a free port, and `fx.Populate` hands you the server:

```go {filename="e2e_test.go"}
func TestHTTP(t *testing.T) {
	var server *echo.Server
	root := gest.NewModule("test", gest.Imports(Module, echo.Module(echo.Config{Port: 0})))
	gesttest.Start(t, root, gest.WithFx(fx.Populate(&server)))

	res, err := http.Get("http://" + server.Addr().String() + "/orders")
	if err != nil {
		t.Fatal(err)
	}
	defer res.Body.Close()
	if res.StatusCode != http.StatusOK {
		t.Errorf("status = %d", res.StatusCode)
	}
}
```

`gesttest.Eventually` waits for something that happens in the background, such as an event handler.
