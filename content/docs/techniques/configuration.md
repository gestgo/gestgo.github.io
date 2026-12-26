---
weight: 410
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Configuration"
toc: true
description: "Load settings from files, the environment and flags"
publishdate: "2026-12-26T00:00:00+00:00"
aliases: ["/docs/common/configuration/"]
---

Applications run in different **environments**, and each one needs its own settings: another database, another port, other credentials. The `config` package loads them into a struct of yours, from files, environment variables and flags, and checks them before the application starts.

## Overview

The `config` package provides a type-safe, generic configuration system that can load and merge settings from multiple sources: files, environment variables, and command-line flags.

**Key features:**

- **Generic & type-safe** — define your config as a plain Go struct
- **Multi-source** — combine file, env, and flag loaders in any order
- **Priority-based merging** — loaders listed last have the highest priority
- **Custom merge strategies** — deep merge (default) or shallow merge
- **Validation** — validate config after loading

## Installation

```bash
go get github.com/gestgo/gest/package/common/config@v0.1.0-rc.1
go get github.com/gestgo/gest/package/common/config/loader@v0.1.0-rc.1
```

## Quick Start

```go
package main

import (
    "fmt"
    "log"

    "github.com/gestgo/gest/package/common/config"
    "github.com/gestgo/gest/package/common/config/loader"
)

type AppConfig struct {
    Server struct {
        Host string `mapstructure:"host"`
        Port int    `mapstructure:"port"`
    } `mapstructure:"server"`
    Database struct {
        DSN string `mapstructure:"dsn"`
    } `mapstructure:"database"`
}

func main() {
    cfg := config.New[AppConfig](
        loader.NewFileLoader("config.yaml", "yaml"), // lowest priority
        loader.NewEnvLoader("APP"), // highest priority
    )

    if err := cfg.Load(); err != nil {
        log.Fatal(err)
    }

    appCfg := cfg.Get()
    fmt.Printf("Server: %s:%d\n", appCfg.Server.Host, appCfg.Server.Port)
}
```

## Defining Your Config Struct

Use `mapstructure` tags to map config keys to struct fields:

```go
type AppConfig struct {
    Server struct {
        Host string `mapstructure:"host"`
        Port int    `mapstructure:"port"`
    } `mapstructure:"server"`

    Database struct {
        Host     string `mapstructure:"host"`
        Port     int    `mapstructure:"port"`
        Name     string `mapstructure:"name"`
        Password string `mapstructure:"password"`
    } `mapstructure:"database"`

    Features map[string]bool `mapstructure:"features"`
}
```

> If a field has no `mapstructure` tag, the lowercased field name is used automatically.

## Loaders

Loaders are the sources from which configuration is read. You can combine multiple loaders — they are merged in the order provided, with **the last loader having the highest priority**.

### File Loader

Loads configuration from a file. Supported formats: **JSON, YAML, TOML, Properties, HCL**.

```go
import "github.com/gestgo/gest/package/common/config/loader"

// YAML
fileLoader := loader.NewFileLoader("config.yaml", "yaml")

// JSON
fileLoader := loader.NewFileLoader("config.json", "json")

// TOML
fileLoader := loader.NewFileLoader("config.toml", "toml")
```

**Example `config.yaml`:**

```yaml
server:
  host: localhost
  port: 8080
database:
  host: localhost
  port: 5432
  name: mydb
```

### Environment Variable Loader

Loads configuration from environment variables. Variables are matched by a prefix and converted automatically:

- `APP_SERVER_HOST` → `server.host`
- `APP_DATABASE_PORT` → `database.port`

```go
// With prefix "APP", reads APP_* env vars
envLoader := loader.NewEnvLoader("APP")

// No prefix — server.host is read from SERVER_HOST
envLoader := loader.NewEnvLoader("")
```

**Bind specific keys manually:**

```go
envLoader := loader.NewEnvLoader("APP").
    WithKeys("server.host", "server.port", "database.password")
```

By default, every field of your config struct is read from the environment. `WithKeys` limits that to the keys you name.

**Auto-extract keys from an example value:**

```go
envLoader := loader.NewEnvLoader("APP").
    WithAutoKeys(AppConfig{})
```

This is what happens by default, so you only need it when the struct you load is not the one that names the keys.

**Setting env vars:**

```bash
export APP_SERVER_HOST=0.0.0.0
export APP_SERVER_PORT=9090
export APP_DATABASE_PASSWORD=secret
```

### Flag Loader

Loads configuration from command-line flags using `pflag` (POSIX-compliant).

**Using the global flag set:**

```go
import (
    "github.com/spf13/pflag"
    "github.com/gestgo/gest/package/common/config/loader"
)

pflag.String("server.host", "localhost", "Server host")
pflag.Int("server.port", 8080, "Server port")
pflag.Parse()

flagLoader := loader.NewFlagLoader(nil) // nil = use pflag.CommandLine
```

**Using a custom flag set:**

```go
flags := pflag.NewFlagSet("app", pflag.ExitOnError)
flags.String("server.host", "localhost", "Server host")
flags.Int("server.port", 8080, "Server port")
flags.Parse(os.Args[1:])

flagLoader := loader.NewFlagLoader(flags)
```

**Running the app:**

```bash
./myapp --server.host=0.0.0.0 --server.port=9090
```

> Only flags given on the command line are loaded. The default value of a flag does not override a file or the environment, so put defaults in the file or use the flag for its help text only.

> Flags with dots (`.`) automatically create nested structures:
> `--server.port=9090` → `Server.Port = 9090`

## Combining Multiple Loaders

You can stack loaders from multiple sources. **Loaders listed last override those listed first.**

```go
cfg := config.New[AppConfig](
    loader.NewFileLoader("config.yaml", "yaml"),          // 1. lowest priority
    loader.NewEnvLoader("APP"), // 2. overrides file
    loader.NewFlagLoader(nil),                            // 3. highest priority
)

if err := cfg.Load(); err != nil {
    log.Fatal(err)
}
```

**Priority order (highest → lowest):**

| Source | Priority |
|--------|----------|
| CLI Flags | Highest |
| Environment Variables | Medium |
| Config File | Lowest |

## Merge Strategies

### DefaultMerge (default)

Deep merge using reflection. Only **non-zero** values from the source override the destination.

```go
// dst = {Server: {Host: "localhost", Port: 8080}}
// src = {Server: {Port: 9090}}
// result = {Server: {Host: "localhost", Port: 9090}}  ← Host preserved, Port overridden
```

This is the default and works correctly with the multi-loader pattern.

### ShallowMerge

Replaces the entire struct if the source is non-zero. Useful when you want each loader to fully replace the previous config.

```go
cfg := config.New[AppConfig](loaders...).
    WithMerge(config.ShallowMerge[AppConfig])
```

### Custom Merge

Implement your own merge logic:

```go
customMerge := func(dst, src *AppConfig) error {
    if src.Server.Port != 0 {
        dst.Server.Port = src.Server.Port
    }
    // ... custom rules
    return nil
}

cfg := config.New[AppConfig](loaders...).
    WithMerge(customMerge)
```

## Validation

### Using ValidatorFunc

The simplest way to add validation — pass a function directly:

```go
import "github.com/gestgo/gest/package/common/config/core"

cfg := config.New[AppConfig](loaders...).
    WithValidator(core.ValidatorFunc[AppConfig](func(c *AppConfig) error {
        if c.Server.Port < 1024 {
            return fmt.Errorf("server.port must be >= 1024, got %d", c.Server.Port)
        }
        if c.Database.Host == "" {
            return fmt.Errorf("database.host is required")
        }
        return nil
    }))
```

### Using the Validator Interface

For reusable validators, implement the `Validator[T]` interface:

```go
type AppConfigValidator struct{}

func (v *AppConfigValidator) Validate(cfg *AppConfig) error {
    if cfg.Server.Port < 1024 {
        return fmt.Errorf("server.port must be >= 1024")
    }
    return nil
}
```

```go
cfg := config.New[AppConfig](loaders...).
    WithValidator(&AppConfigValidator{})
```

### CompositeValidator

Combine multiple validators — all must pass:

```go
portValidator := core.ValidatorFunc[AppConfig](func(c *AppConfig) error {
    if c.Server.Port < 1024 {
        return fmt.Errorf("server.port must be >= 1024")
    }
    return nil
})

dbValidator := core.ValidatorFunc[AppConfig](func(c *AppConfig) error {
    if c.Database.Host == "" {
        return fmt.Errorf("database.host is required")
    }
    return nil
})

validator := config.NewCompositeValidator(portValidator, dbValidator)

cfg := config.New[AppConfig](loaders...).
    WithValidator(validator)
```

## Accessing Config Data

After calling `Load()`, retrieve your config with `Get()` or `GetPtr()`:

```go
if err := cfg.Load(); err != nil {
    log.Fatal(err)
}

// Value copy
appCfg := cfg.Get()
fmt.Println(appCfg.Server.Port)

// Pointer (for passing by reference)
appCfgPtr := cfg.GetPtr()
fmt.Println(appCfgPtr.Server.Host)
```

> Always call `Load()` before `Get()`. Calling `Get()` without `Load()` returns the zero value of `T`.

## Complete Example

```go
package main

import (
    "fmt"
    "log"

    "github.com/spf13/pflag"
    "github.com/gestgo/gest/package/common/config"
    "github.com/gestgo/gest/package/common/config/core"
    "github.com/gestgo/gest/package/common/config/loader"
)

type AppConfig struct {
    Server struct {
        Host string `mapstructure:"host"`
        Port int    `mapstructure:"port"`
    } `mapstructure:"server"`
    Database struct {
        DSN string `mapstructure:"dsn"`
    } `mapstructure:"database"`
}

func main() {
    // Define flags
    pflag.String("server.host", "localhost", "Server host")
    pflag.Int("server.port", 8080, "Server port")
    pflag.Parse()

    cfg := config.New[AppConfig](
        loader.NewFileLoader("config.yaml", "yaml"),
        loader.NewEnvLoader("APP"),
        loader.NewFlagLoader(nil),
    ).WithValidator(core.ValidatorFunc[AppConfig](func(c *AppConfig) error {
        if c.Server.Port <= 0 {
            return fmt.Errorf("server.port must be > 0")
        }
        return nil
    }))

    if err := cfg.Load(); err != nil {
        log.Fatalf("failed to load config: %v", err)
    }

    appCfg := cfg.Get()
    fmt.Printf("Starting server on %s:%d\n", appCfg.Server.Host, appCfg.Server.Port)
}
```

## In a Gest application

Load the configuration before the application starts, and provide it as a value:

```go
func main() {
	cfg := config.New[AppConfig](loader.NewEnvLoader("APP"))
	if err := cfg.Load(); err != nil {
		log.Fatal(err)
	}
	settings := cfg.Get()
	gest.New(gest.NewModule("app",
		gest.Imports(echo.Module(echo.Config{Port: settings.Server.Port})),
		gest.Providers(gest.Value(settings)),
	)).MustRun()
}
```

## Custom Loaders

You can create your own loader by implementing the `config.Loader` interface — a single method:

```go
type Loader interface {
    Load(dst any) error // dst is a pointer to your config struct
}
```

Any type with this method is a valid loader and can be passed to `config.New[T]()`.

### Example: Remote Config (HTTP)

Fetch configuration from a remote HTTP endpoint:

```go
package remote

import (
    "encoding/json"
    "fmt"
    "net/http"
)

type RemoteLoader struct {
    url string
}

func NewRemoteLoader(url string) *RemoteLoader {
    return &RemoteLoader{url: url}
}

func (r *RemoteLoader) Load(dst any) error {
    resp, err := http.Get(r.url)
    if err != nil {
        return fmt.Errorf("remote config fetch failed: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        return fmt.Errorf("remote config returned status %d", resp.StatusCode)
    }

    if err := json.NewDecoder(resp.Body).Decode(dst); err != nil {
        return fmt.Errorf("remote config decode failed: %w", err)
    }

    return nil
}
```

**Usage:**

```go
cfg := config.New[AppConfig](
    loader.NewFileLoader("config.yaml", "yaml"),    // defaults from file
    NewRemoteLoader("https://config.example.com/app"), // remote overrides
    loader.NewEnvLoader("APP"),     // env has final say
)
```

### Loader Checklist

| Requirement | Notes |
|-------------|-------|
| Implement `Load(dst any) error` | The only required method |
| Fill `dst` fields, leave zero values untouched | Lets `DefaultMerge` preserve lower-priority values |
| Return a descriptive error | Wrap with `fmt.Errorf("...: %w", err)` for context |
| Be safe to call multiple times | `Config.Load()` may call each loader once per `Load()` invocation |

## API Reference

### `config.New[T]`

```go
func New[T any](loaders ...Loader) *Config[T]
```

Creates a new `Config` with the given loaders. Uses `DefaultMerge` by default.

### `Config[T]` Methods

| Method | Description |
|--------|-------------|
| `WithMerge(fn MergeFunc[T]) *Config[T]` | Set a custom merge strategy |
| `WithValidator(v Validator[T]) *Config[T]` | Set a validator |
| `Load() error` | Load and merge all sources, then validate |
| `Get() T` | Return the loaded config as a value |
| `GetPtr() *T` | Return a pointer to the loaded config |

### Loaders

| Constructor | Description |
|-------------|-------------|
| `loader.NewFileLoader(path, fileType string)` | Load from file (json, yaml, toml, hcl, properties) |
| `loader.NewEnvLoader(prefix string)` | Load from environment variables |
| `loader.NewFlagLoader(flagSet *pflag.FlagSet)` | Load from CLI flags |

### Merge Functions

| Function | Description |
|----------|-------------|
| `config.DefaultMerge[T]` | Deep merge — non-zero values override (default) |
| `config.ShallowMerge[T]` | Shallow merge — replaces entire struct if non-zero |

### Validators

| Type | Description |
|------|-------------|
| `core.ValidatorFunc[T]` | Function adapter implementing `Validator[T]` |
| `config.NewCompositeValidator[T]` | Combines multiple validators |
