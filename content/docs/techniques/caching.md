---
weight: 430
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Caching"
toc: true
description: "Keep results that are expensive to compute"
publishdate: "2026-12-26T00:00:00+00:00"
---

Caching is a simple way to improve performance. Results that are expensive to compute are kept for a while in a place that is fast to read.

## Installation

```bash
go get github.com/gestgo/gest/package/technique/cache
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Using the cache

A `cache.Cache` holds values of one type. `GetOrLoad` returns the stored value, or calls your function and stores its result:

```go {filename="internal/product/service.go"}
type Products struct{ cache *cache.Cache[Product] }

func NewProducts(client *redis.Client) *Products {
	return &Products{cache: cache.New[Product](cache.NewRedis(client, "shop:"))}
}

func (p *Products) Find(ctx context.Context, id string) (Product, error) {
	return p.cache.GetOrLoad(ctx, "product:"+id, 5*time.Minute, func(ctx context.Context) (Product, error) {
		return p.load(ctx, id)
	})
}

func (p *Products) Changed(ctx context.Context, id string) error {
	return p.cache.Delete(ctx, "product:"+id)
}
```

`GetOrLoad` loads a missing value once, even when many requests in the process ask for it at the same time. Errors are not cached. If Redis is down, the value is loaded as if it were missing.

`Get`, `Set` and `Delete` give direct access. A lifetime of 0 keeps a value until it is deleted.

## Stores

| Store | Shared by instances |
|---|---|
| `cache.NewMemory(cleanup)` | no |
| `cache.NewRedis(client, prefix)` | yes |

Implement `cache.Store` for another one. Values are stored as JSON, so unexported fields are lost.
