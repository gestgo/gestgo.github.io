---
weight: 810
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "MCP"
toc: true
description: "Offer your services as tools to AI agents"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/extension/mcp/"]
---

The [Model Context Protocol](https://modelcontextprotocol.io/) lets AI agents such as Claude use tools. With one more route, a method of your service becomes such a tool, behind the same guards and validation as the rest of your API.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/mcp
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Tools

```go {filename="internal/order/controller.go"}
type CreateOrderDTO struct {
	Item   string `json:"item" validate:"required" jsonschema:"What to buy"`
	Amount int    `json:"amount" validate:"min=1,max=100" jsonschema:"How many"`
}

func (c *OrderController) CreateByAgent() gest.Route {
	return mcp.Tool("create_order", "Places an order", c.orders.Create).Guards(AuthGuard)
}
```

The input schema comes from the struct. The `jsonschema` tag is the description of a field, and fields without `omitempty` are required. A tag that cannot be used stops the application.

Structs are returned as structured content, and strings as text. Return `*mcp.CallToolResult` from mcp-go for images and resources. Errors are reported as tool results, so that the model can read them and react.

## Transports

For a local tool that a client such as Claude starts as a process:

```go {filename="internal/app/module.go"}
var LocalModule = mcp.Module(mcp.Config{Name: "shop", Version: "1.0.0"})
```

This talks over stdin and stdout, so nothing else may print to stdout. The application stops when the client closes stdin.

For a server, use Streamable HTTP:

```go {filename="internal/app/module.go"}
var ServerModule = mcp.Module(mcp.Config{
	Name: "shop", Version: "1.0.0",
	Transport: mcp.HTTP,
	Port:      8082, // the endpoint is /mcp
})
```

It listens on 127.0.0.1 unless `Host` is set. Tools can be powerful: add a guard before you open it to a network.

`Config.Configure` gives access to the mcp-go server, for resources and prompts.

See [example/mcp-filesystem](https://github.com/gestgo/gest/tree/develop/example/mcp-filesystem).
