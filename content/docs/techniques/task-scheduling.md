---
weight: 440
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Task scheduling"
toc: true
description: "Run code at fixed times or intervals"
publishdate: "2026-12-26T00:00:00+00:00"
---

Task scheduling runs code at a fixed time, or again and again after an interval. On Linux, `cron` does this for commands. The `schedule` package does it for handlers, inside your application.

## Installation

```bash
go get github.com/gestgo/gest/package/extension/schedule
```

> [!NOTICE]
> Not published yet. Until the first release, use a clone of the repository, as shown in [First steps](/docs/overview/first-steps/).

## Declarative cron jobs

A schedule is a route. Instead of a path, it has a time:

```go {filename="internal/report/controller.go"}
func (c *ReportController) Daily() gest.Route {
	return schedule.Cron("0 2 * * *", c.reports.Build)
}

func (c *ReportController) Refresh() gest.Route {
	return schedule.Every(30*time.Second, func(ctx context.Context) error {
		return c.reports.Refresh(ctx)
	})
}
```

The first route runs every night at two, the second one every thirty seconds.

`Cron` takes five fields, or a descriptor such as `@hourly`. Runs of one handler never overlap: a time that passes while it is still busy is skipped. Import the module once:

```go {filename="internal/app/module.go"}
var ScheduleModule = schedule.Module(schedule.Config{Location: time.UTC})
```

## Running several instances

Without a lock, every instance runs every schedule. Pass a `Locker` to run each tick once. With Redis:

```go {filename="internal/lock/redis.go"}
type RedisLocker struct{ client *redis.Client }

func (l RedisLocker) TryLock(ctx context.Context, key string, ttl time.Duration) (bool, error) {
	return l.client.SetNX(ctx, "lock:"+key, 1, ttl).Result()
}
```

`LockTTL`, one minute by default, must exceed the difference between the clocks of the instances.
