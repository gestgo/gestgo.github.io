---
weight: 230
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Providers"
toc: true
description: "Move logic into services and inject them"
publishdate: "2026-12-26T00:00:00+00:00"
---

Providers are a core concept in Gest. Services, repositories, factories and clients can all be providers. The key idea is that a provider can be **injected** as a dependency: objects say what they need, and Gest creates and connects them.

```mermaid
flowchart LR
  A[OrderController] --> S[OrderService]
  B[ReportController] --> S
  S --> D[Database]
```

Controllers should handle requests and delegate the complex work. That work belongs in providers.

## Services

Let's start with a simple `OrderService`, which stores and returns orders. The controller will use it.

```go {filename="internal/order/service.go"}
type OrderService struct {
	mu     sync.Mutex
	orders []Order
}

func NewOrderService() *OrderService { return &OrderService{} }

func (s *OrderService) Create(_ context.Context, in CreateOrderDTO) (Order, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	order := Order{ID: strconv.Itoa(len(s.orders) + 1), Name: in.Name}
	s.orders = append(s.orders, order)
	return order, nil
}

func (s *OrderService) List(_ context.Context, _ gest.Empty) ([]Order, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	return slices.Clone(s.orders), nil
}
```

`OrderService` is an ordinary struct with an ordinary constructor. There is nothing like `@Injectable()`: **any constructor function can be a provider**.

> [!WARNING]
> Requests run at the same time, in different goroutines. Protect the state that a service keeps in memory, here with a mutex.

## Dependency injection

The controller asks for the service in its constructor:

```go {filename="internal/order/controller.go"}
type OrderController struct {
	gest.Controller `path:"/orders"`
	service         *OrderService
}

func NewOrderController(s *OrderService) *OrderController {
	return &OrderController{service: s}
}

// Create handles POST /orders.
func (c *OrderController) Create() gest.Route { return gest.Post("", c.service.Create) }

// List handles GET /orders.
func (c *OrderController) List() gest.Route { return gest.Get("", c.service.List) }
```

Gest looks at the parameter types of `NewOrderController`, finds the provider of `*OrderService`, and passes it in.

The methods of the service have the shape of a handler, so the routes point straight at them. The controller only says **where** each action is available.

## Provider registration

Now that there is a provider and a consumer, register both in the module:

```go {filename="internal/order/module.go"}
var Module = gest.NewModule("order",
	gest.Providers(NewOrderService),
	gest.Controllers(NewOrderController),
)
```

If you forget the first line, the application does not start. The error names the constructor, the type that it needs, and the module.

## Constructors that fail

A constructor may return an error as its last result. This stops the application before it accepts any request:

```go
func NewPriceList(path string) (*PriceList, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("read prices: %w", err)
	}
	return ParsePriceList(data)
}
```

## Scopes

Every provider is created once, when the application starts, and lives until it stops. There are no request-scoped providers. What belongs to one request, such as the current user, travels in the `context.Context`; see [Execution context](/docs/fundamentals/execution-context/).

## What's next

To inject an interface, a configuration value or something that opens a connection, see [Custom providers](/docs/fundamentals/custom-providers/).
