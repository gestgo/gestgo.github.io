---
weight: 1000
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "CLI"
toc: true
description: "Create projects and generate code"
publishdate: "2026-12-26T00:00:00+00:00"
---

The Gest CLI creates projects, and adds modules, controllers and other parts to them. It follows the same structure as the examples in this documentation.

## Installation

```bash
git clone https://github.com/gestgo/gest
(cd gest/cmd/gest && go install .)
```

Run `gest help` to see all commands.

## gest new

Creates a project:

```bash
gest new <module-path> [--dir DIR] [--local DIR] [--skip-tidy]
```

| Option | Meaning |
|---|---|
| `--dir DIR` | Where to create the project. The default is the last part of the module path |
| `--local DIR` | Use the Gest modules in this clone of the repository instead of published ones |
| `--skip-tidy` | Do not run `go mod tidy` |

The directory must be empty or not exist yet.

## gest generate

Adds code to a project:

```bash
gest generate <kind> <name> [--path URL]
gest g resource order-item          # the short form
```

| Kind | Creates |
|---|---|
| `resource` | A module with controller, service, DTOs and tests for a CRUD API |
| `module` | An empty module |
| `controller`, `service` | One file, which you add to the module |
| `guard`, `interceptor`, `pipe`, `filter` | One file, which you use on routes |

Run it in the root of the project. Files go to `internal/<name>/`, and existing files are never overwritten. New modules and resources are added to `gest.Imports` in `internal/app/module.go`.

The URL of a resource is the plural of its name, so `category` is served at `/categories`. Use `--path` to choose another one.
