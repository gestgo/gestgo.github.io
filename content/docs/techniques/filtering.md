---
weight: 492
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Filtering"
toc: true
description: "Safe filters from clients, for GORM and MongoDB"
publishdate: "2026-12-26T00:00:00+00:00"
---

Lists and tables in a user interface often need filters that the user puts together. The `query-builder` package turns them into a database query, without letting clients reach fields they should not see.

## Installation

```bash
go get github.com/gestgo/gest/package/common/query-builder
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Filters

Clients send conditions as JSON:

```json
{
  "condition": "and",
  "rules": [
    { "field": "age", "operator": ">=", "value": 18 },
    { "condition": "or", "rules": [
      { "field": "name", "operator": "contains", "value": "an" },
      { "field": "city", "operator": "in", "value": ["Hanoi", "Hue"] }
    ] }
  ]
}
```

## Allowing fields

Clients can only use fields marked `filterable:"true"`, by their JSON names:

```go {filename="internal/user/user.go"}
type User struct {
	Name     string `json:"name" filterable:"true"`
	Age      int    `json:"age" filterable:"true"`
	City     string `json:"city" filterable:"true"`
	Password string `json:"-"`
}
```

Operators: `=`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in` and `contains` (text, ignoring case). Values are converted to the type of the field. A filter may nest 8 levels and hold 100 rules.

## GORM

```go {filename="internal/user/service.go"}
func (s *UserService) Search(ctx context.Context, filter []byte) (users []User, err error) {
	where, err := qgorm.Parse[User](filter, s.db.NamingStrategy)
	if err != nil {
		return nil, gest.BadInput("%v", err)
	}
	db := s.db.WithContext(ctx)
	if where != nil { // nil when the filter is empty
		db = db.Where(where)
	}
	return users, db.Find(&users).Error
}
```

`qgorm` is `common/query-builder/gorm`. For MongoDB, `common/query-builder/mongo` returns a `bson.M`.

Errors caused by the client match `querybuilder.ErrInvalid`.
