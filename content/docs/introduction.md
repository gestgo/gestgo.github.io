---
weight: 100
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Introduction"
toc: true
description: "A framework for building efficient, well-structured server applications in Go"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/quickstart/"]
---

Gest is a framework for building server-side applications in Go. It brings the architecture of [NestJS](https://nestjs.com/) to Go: modules, dependency injection, controllers, and one request pipeline of guards, interceptors, pipes and filters.

Under the hood, Gest serves HTTP with [Echo](https://echo.labstack.com/) and builds the dependency graph with [Uber Fx](https://github.com/uber-go/fx). It adds a level of structure above them, and still lets you reach them directly when you need to.

## Philosophy

Go has excellent libraries for every single task: routers, database drivers, message clients. What it leaves to you is **architecture**. Each team decides again where validation goes, how services find each other, and how the same rule applies to HTTP, gRPC and messages.

Gest gives one answer to these questions. The answer is the one that NestJS made popular, expressed in ordinary Go: controllers are structs, routes are values, and the compiler checks both.

Three rules guide the design:

- **One pipeline for every transport.** A guard written for HTTP also protects gRPC methods, message handlers and AI tools.
- **Mistakes stop the application at start-up.** A missing provider or a duplicate route is an error with a clear message, never a surprise at run time.
- **The layer below stays reachable.** You can always get at `*echo.Echo` or `*grpc.Server`.

## Installation

To get started, create a project with the [Gest CLI](/docs/cli/). It writes a small application with a sensible structure and a passing test:

```bash
git clone https://github.com/gestgo/gest
(cd gest/cmd/gest && go install .)
gest new github.com/me/shop --local ./gest
```

> [!WARNING]
> Gest is pre-release, and its modules are not published yet. That is why the commands above install from a clone, and why `go get` does not work for the packages in this documentation. The API may still change.

## Next steps

If you are new to this architecture, read the [Overview](/docs/overview/first-steps/) in order. It builds one application, step by step. If you know NestJS, [Coming from NestJS](/docs/from-nestjs/) shows each concept side by side.
