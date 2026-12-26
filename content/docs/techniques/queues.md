---
weight: 450
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Queues"
toc: true
description: "Do slow work in the background, with retries"
publishdate: "2026-12-26T00:00:00+00:00"
---

Queues solve two common problems. They move slow work out of a request, so the user does not wait for it. And they smooth out peaks: jobs wait until a worker has time.

A **producer** adds jobs to a queue, and a **consumer** processes them:

```mermaid
flowchart LR
  A[Producer: your API] -->|enqueue| R[(Redis)]
  R -->|process| B[Consumer: a job route]
  B -. retry .-> R
```

## Installation

```bash
go get github.com/gestgo/gest/package/extension/queue
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Set-up

Jobs are stored in Redis and processed with [asynq](https://github.com/hibiken/asynq):

```go {filename="internal/app/module.go"}
var JobsModule = queue.Module(queue.Config{
	Redis:       asynq.RedisClientOpt{Addr: "localhost:6379"},
	Concurrency: 20,
	Queues:      map[string]int{"default": 1, "urgent": 5},
})
```

An application without job routes only enqueues, so the API and the workers can be separate processes.

## Consumers

A job route receives every job of one type:

```go {filename="internal/image/controller.go"}
func (c *ImageController) Resize() gest.Route {
	return queue.Process("image.resize", func(ctx context.Context, in ResizeDTO) error {
		return c.images.Resize(ctx, in)
	})
}
```

Failed jobs are retried with growing delays, 25 times by default. Errors that cannot pass, such as `gest.BadInput`, archive the job at once. A job may run twice after a crash, so handlers must tolerate that.

## Producers

Inject the client, and add a job to a queue:

```go {filename="internal/upload/service.go"}
func (s *Uploads) Finish(ctx context.Context, file string) error {
	_, err := s.jobs.Enqueue(ctx, "image.resize", ResizeDTO{File: file},
		queue.On("urgent"),
		queue.Delay(10*time.Second),
		queue.MaxRetry(3),
		queue.Unique(time.Hour),
	)
	return err
}
```

`s.jobs` is the `*queue.Client`.

| Option | Effect |
|---|---|
| `On(queue)` | Chooses the queue |
| `Delay(d)`, `At(t)` | Runs the job later |
| `MaxRetry(n)` | Limits retries |
| `Timeout(d)` | Cancels the handler's context after `d` |
| `ID(id)` | Refuses a second job with this ID, with `conflict` |
| `Unique(ttl)` | Refuses an identical job for `ttl`, with `conflict` |
| `Header(name, value)` | Adds a header for guards |

Keep `Config.ShutdownTimeout` (25 seconds) below the [stop timeout](/docs/fundamentals/lifecycle-events/#zero-downtime-deployments) of the application. Jobs that are not finished by then go back to the queue.
