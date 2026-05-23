# 异常处理

> 来源：https://www.midwayjs.org/docs/error_filter

## Http 异常

### MidwayHttpError

```typescript
import { MidwayHttpError } from '@midwayjs/core';

async findAll() {
  throw new MidwayHttpError('my custom error', HttpStatus.BAD_REQUEST);
}
// 响应状态码：400
```

### 自定义异常类型

```typescript
// src/error/custom.error.ts
import { HttpStatus } from '@midwayjs/core';

export class CustomHttpError extends MidwayHttpError {
  constructor() {
    super('my custom error', HttpStatus.BAD_REQUEST);
  }
}
```

```typescript
import { CustomHttpError } from './error/custom.error';

async findAll() {
  throw new CustomHttpError();
}
```

## 异常处理器 — @Catch

### 捕获特定异常

```typescript
// src/filter/internal.filter.ts
import { Catch, httpError, MidwayHttpError } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Catch(httpError.InternalServerErrorError)
export class InternalServerErrorFilter {
  async catch(err: MidwayHttpError, ctx: Context) {
    return 'got 500 error, ' + err.message;
  }
}
```

### 捕获所有异常

不传装饰器参数即可捕获所有错误：

```typescript
// src/filter/all.filter.ts
import { Catch } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Catch()
export class AllErrorFilter {
  async catch(err: Error, ctx: Context) {
    // 处理所有错误
  }
}
```

### 注册异常处理器

在 `src/configuration.ts` 中通过 `app.useFilter()` 注册：

```typescript
// src/configuration.ts
import { Configuration, App, Catch } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import { InternalServerErrorFilter } from './filter/internal.filter';

@Configuration({
  imports: [koa],
})
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady() {
    this.app.useFilter([InternalServerErrorFilter]);
  }
}
```

## 404 处理

框架未匹配到路由时抛出 `NotFoundError`：

```typescript
// src/filter/notfound.filter.ts
import { Catch, httpError, MidwayHttpError } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Catch(httpError.NotFoundError)
export class NotFoundFilter {
  async catch(err: MidwayHttpError, ctx: Context) {
    // 跳转到 404 页面
    ctx.redirect('/404.html');
    // 或者返回 JSON
    return { message: '404, ' + ctx.path };
  }
}
```

## 500 处理（全局兜底）

```typescript
// src/filter/default.filter.ts
import { Catch } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Catch()
export class DefaultErrorFilter {
  async catch(err: Error, ctx: Context) {
    return {
      status: err.status ?? 500,
      message: err.message,
    };
  }
}
```

注册多个处理器（无需考虑顺序，通用处理器一定最后匹配）：

```typescript
import { Configuration, App } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import { DefaultErrorFilter } from './filter/default.filter';
import { NotFoundFilter } from './filter/notfound.filter';

@Configuration({
  imports: [koa],
})
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady() {
    this.app.useFilter([NotFoundFilter, DefaultErrorFilter]);
  }
}
```

> 一个 app 上有且只能有一个通用的错误处理器（`@Catch()` 无参数）。

## 派生异常处理

默认异常只做绝对匹配。要捕获所有派生类，需设置 `matchPrototype`：

```typescript
import { Catch, MidwayError } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

class CustomError extends MidwayError {}
class CustomError2 extends MidwayError {}

// 匹配所有 MidwayError 的子类
@Catch([MidwayError], {
  matchPrototype: true,
})
class TestFilter {
  catch(err, ctx) {
    // ...
  }
}
```

## 异常日志

- 没有匹配到异常处理器时，错误被兜底中间件拦截并记录日志
- 自定义异常处理器后，错误作为正常业务逻辑处理，**不会**被日志记录
- 需要手动在处理器中记录日志：

```typescript
import { Catch } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Catch()
export class DefaultErrorFilter {
  async catch(err: Error, ctx: Context) {
    ctx.logger.error(err);
    return 'got 500 error, ' + err.message;
  }
}
```

## 内置 Http 异常

从 `@midwayjs/core` 的 `httpError` 对象中获取，每个异常包含默认错误消息和状态码：

| 异常类 | 状态码 |
| --- | --- |
| `BadRequestError` | 400 |
| `UnauthorizedError` | 401 |
| `NotFoundError` | 404 |
| `ForbiddenError` | 403 |
| `NotAcceptableError` | 406 |
| `RequestTimeoutError` | 408 |
| `ConflictError` | 409 |
| `GoneError` | 410 |
| `PayloadTooLargeError` | 413 |
| `UnsupportedMediaTypeError` | 415 |
| `UnprocessableEntityError` | 422 |
| `TooManyRequestsError` | 429 |
| `InternalServerErrorError` | 500 |
| `NotImplementedError` | 501 |
| `BadGatewayError` | 502 |
| `ServiceUnavailableError` | 503 |
| `GatewayTimeoutError` | 504 |

使用示例：

```typescript
import { httpError } from '@midwayjs/core';

async findAll() {
  throw new httpError.InternalServerErrorError();
}
// 响应状态码：500
```
