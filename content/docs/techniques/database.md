---
weight: 420
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Database"
toc: true
description: "Store data with GORM or MongoDB"
publishdate: "2026-12-26T00:00:00+00:00"
---

Gest does not care which database you use. A connection is a [provider](/docs/fundamentals/custom-providers/) like any other, so every Go library works.

For the two most common cases there is a **repository**: a small, generic interface for storing and finding records. It works the same for SQL databases, through [GORM](https://gorm.io/), and for MongoDB.

## Installation

```bash
go get github.com/gestgo/gest/package/technique/gorm    # SQL databases
go get github.com/gestgo/gest/package/technique/mongo   # MongoDB
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

Both implement `repository.Repository[T]` from `core/repository`.

## Step 1: provide the connection

Create a global module that opens the database once. This example uses SQLite; for another database, change the argument of `gorm.Open`:

```go {filename="internal/database/module.go"}
var DatabaseModule = gest.NewModule("database",
	gest.Global(),
	gest.Providers(func(lc fx.Lifecycle) (*gorm.DB, error) {
		db, err := gorm.Open(sqlite.Open("app.db"), &gorm.Config{})
		if err != nil {
			return nil, err
		}
		conn, err := db.DB()
		if err != nil {
			return nil, err
		}
		lc.Append(fx.StopHook(conn.Close)) // after the last handler
		return db, nil
	}),
	gest.Exports[*gorm.DB](),
)
```

## Step 2: use a repository

A service creates the repository for its own type, and keeps it as the interface:

> [!HINT]
> The package has the same name as GORM itself. Import it as `gestgorm "github.com/gestgo/gest/package/technique/gorm"`.

```go {filename="internal/user/service.go"}
type ListDTO struct {
	Offset int64 `query:"offset" validate:"min=0"`
	Limit  int64 `query:"limit" validate:"min=1,max=100"`
}

type UserService struct{ users repository.Repository[User] }

func NewUserService(db *gorm.DB) *UserService {
	return &UserService{users: gestgorm.New[User](db)}
}

func (s *UserService) FindOne(ctx context.Context, in FindUserDTO) (*User, error) {
	user, err := s.users.FindOne(ctx, map[string]any{"id": in.ID})
	if errors.Is(err, repository.ErrNotFound) {
		return nil, gest.NotFound("no such user")
	}
	return user, err
}

func (s *UserService) List(ctx context.Context, in ListDTO) ([]*User, error) {
	return s.users.FindAll(ctx, nil, repository.FindOptions{
		Offset: in.Offset,
		Limit:  in.Limit,
		Sort:   []repository.Order{{Field: "name"}, {Field: "id", Desc: true}},
	})
}
```

For MongoDB, create it with `gestmongo.New[User](collection)` and use `bson.M` as the query.

## Repository methods

| Method | Notes |
|---|---|
| `CreateOne`, `CreateMany` | |
| `FindOne`, `FindAll`, `Count` | `FindOne` returns `repository.ErrNotFound` |
| `UpdateOne` | Changes the first match and returns it as stored. With GORM, zero fields of a struct are not written; pass a map to write them |
| `Upsert` | Replaces the first match, or inserts |
| `DeleteOne` | Deletes the first match and returns it |
| `UpdateMany`, `DeleteMany` | Refuse an empty query, which would match everything |

## Transactions

A transaction makes several changes together, or none of them. `WithTx` returns the same repository inside a transaction:

```go {filename="internal/transfer/service.go"}
func (s *Transfers) Move(ctx context.Context, from, to string) error {
	return s.db.Transaction(func(tx *gorm.DB) error {
		accounts := s.accounts.WithTx(tx)
		if _, err := accounts.UpdateOne(ctx, map[string]any{"id": from}, map[string]any{"open": false}); err != nil {
			return err
		}
		_, err := accounts.UpdateOne(ctx, map[string]any{"id": to}, map[string]any{"open": true})
		return err
	})
}
```

`WithTx` belongs to `*gestgorm.Repository[T]`, so keep that type rather than the interface where you need it.

## Filters from clients

Do not pass client input as a query. Use the [query builder](/docs/techniques/filtering/), which only allows the fields you mark.
