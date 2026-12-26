---
weight: 485
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "File storage"
toc: true
description: "Save files on disk or in S3"
publishdate: "2026-12-26T00:00:00+00:00"
---

Uploads, exports and pictures need a place to live. The `storage` package has one small interface for a directory on disk and for S3, so you can develop with one and deploy with the other.

## Installation

```bash
go get github.com/gestgo/gest/package/technique/storage
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Using the storage

Provide the implementation as a `storage.Storage`, and inject it where it is needed:

```go {filename="internal/avatar/module.go"}
var StorageModule = gest.NewModule("storage",
	gest.Providers(gest.As[storage.Storage](func(lc fx.Lifecycle) (*storage.Local, error) {
		local, err := storage.NewLocal("./uploads")
		if err != nil {
			return nil, err
		}
		lc.Append(fx.StopHook(local.Close))
		return local, nil
	})),
	gest.Exports[storage.Storage](),
)

func (s *Avatars) Save(ctx context.Context, userID string, image io.Reader) error {
	return s.files.Save(ctx, "avatars/"+userID+".png", image)
}
```

| Method | Notes |
|---|---|
| `Save(ctx, name, reader)` | Replaces an existing file |
| `Open(ctx, name)` | The error of a missing file matches `fs.ErrNotExist` |
| `Delete(ctx, name)` | Deleting a missing file is not an error |

## On disk

Names cannot lead out of the directory, not even through symbolic links. A file appears only once it has been written completely.

## In S3

```go {filename="internal/storage/s3.go"}
func NewS3Storage(client *s3.Client) *storage.S3 {
	return storage.NewS3(client, "my-bucket")
}
```

`client` is an `*s3.Client` from the AWS SDK for Go v2. Large files are uploaded in parts.
