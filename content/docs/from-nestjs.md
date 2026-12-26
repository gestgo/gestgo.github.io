---
weight: 1100
date: "2026-12-26T00:00:00+00:00"
draft: false
author: "GestGo"
title: "Coming from NestJS"
toc: true
description: "NestJS concepts and their counterparts in Gest"
publishdate: "2026-12-26T00:00:00+00:00"
---

If you know NestJS, you know most of Gest. This page shows where each concept went, and what is different.

## At a glance

| NestJS | Gest |
|---|---|
| `@Module({imports, providers, controllers, exports})` | `gest.NewModule(name, gest.Imports, gest.Providers, gest.Controllers, gest.Exports)` |
| `@Global()` | `gest.Global()` |
| `@Injectable()` | nothing: any constructor function is a provider |
| `@Controller('/users')` | a struct that embeds `gest.Controller` with a `path` tag |
| `@Get()`, `@Post()` | `gest.Get`, `gest.Post` |
| `@Body()`, `@Param()`, `@Query()`, `@Headers()` | the struct tags `json`, `param`, `query`, `header` on one input |
| `ValidationPipe`, class-validator | built in, with `validate` tags |
| `@HttpCode(200)` | `.With(gest.Status(200))` |
| `@UseGuards()`, `@UseInterceptors()`, `@UsePipes()`, `@UseFilters()` | `.Guards()`, `.Interceptors()`, `.Pipes()`, `.Filters()` |
| `APP_GUARD` and similar tokens | `gest.WithGlobal(...)` or `gest.Enhancers(...)` |
| `@SetMetadata()`, `Reflector` | `gest.Meta(key, value)`, `Route.Value(key)` |
| `request.user` | `ExecutionContext.SetPrincipal`, `gest.PrincipalFrom[T](ctx)` |
| `NotFoundException` | `gest.NotFound("…")` |
| `BeforeApplicationShutdown` | `BeforeShutdown(ctx)` on a controller |
| `@GrpcMethod()`, `@GrpcStreamMethod()` | `grpc.Unary`, `grpc.ServerStream`, `grpc.ClientStream`, `grpc.BidiStream` |
| `@MessagePattern()`, `@EventPattern()` | `msg.Request`, `msg.Event` |
| `ClientProxy.send()`, `.emit()` | `msg.Send`, `Client.Emit` |
| `@OnEvent()` | `event.On` |
| `@Cron()`, `@Interval()` | `schedule.Cron`, `schedule.Every` |
| `@Processor()` of BullMQ | `queue.Process` |
| `@SubscribeMessage()` | `ws.On` |
| `@Query()`, `@Mutation()`, `@ResolveField()` | `graphql.Query`, `graphql.Mutation`, `graphql.Field` |
| `@CommandHandler()`, `@QueryHandler()` | `cqrs.OnCommand`, `cqrs.OnQuery` |
| `@nestjs/swagger` | `openapi.Module` |
| `@nestjs/terminus` | `health.Module` |
| `Test.createTestingModule()` | `gesttest.New` |
| `nest new`, `nest generate` | `gest new`, `gest generate` |

## A controller, side by side

```typescript {filename="user.controller.ts"}
@Controller('users')
export class UserController {
  constructor(private readonly users: UserService) {}

  @Post()
  @UseGuards(AuthGuard)
  create(@Body() dto: CreateUserDto) {
    return this.users.create(dto);
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.users.findOne(id);
  }
}
```

```go {filename="user_controller.go"}
type UserController struct {
	gest.Controller `path:"/users"`
	users           *UserService
}

func NewUserController(users *UserService) *UserController {
	return &UserController{users: users}
}

func (c *UserController) Create() gest.Route {
	return gest.Post("", c.users.Create).Guards(AuthGuard)
}

func (c *UserController) FindOne() gest.Route {
	return gest.Get("/{id}", c.users.FindOne)
}
```

## What is different

- **Methods return routes, they do not handle requests.** Gest calls each method once at start-up and registers what it returns. Go has no decorators, so the route and its guards are part of that value.
- **Handlers take one input.** Instead of a parameter per decorator, one struct names the source of each field with tags.
- **Providers are found by type.** There are no injection tokens. To inject an interface, wrap the constructor: `gest.As[Mailer](NewSMTPMailer)`.
- **Everything is a singleton.** There are no request-scoped providers; request data travels in `context.Context`.
- **Middleware belongs to the transport.** Pass Echo middleware in `echo.Config.Middleware`.
- **Results are not streams.** There is no RxJS. An interceptor calls `next()` and receives the result.
