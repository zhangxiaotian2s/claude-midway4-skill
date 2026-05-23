# Web 中间件

Web 中间件在控制器调用 **之前** 和 **之后（部分）** 执行，基于洋葱圈模型（Koa/EggJS）。Express 仅支持控制器之前调用。

## 编写中间件

中间件放在 `src/middleware/` 目录下，使用 `@Middleware` 装饰器标识。

```typescript
import { Middleware, IMiddleware } from '@midwayjs/core';
import { NextFunction, Context } from '@midwayjs/koa';

@Middleware()
export class ReportMiddleware implements IMiddleware<Context, NextFunction> {

  resolve() {
    return async (ctx: Context, next: NextFunction) => {
      const startTime = Date.now();
      const result = await next();
      console.log(Date.now() - startTime);
      return result;
    };
  }

  static getName(): string {
    return 'report';
  }
}
```

- `await next()` 代表执行下一个中间件/控制器，可获取其返回值
- `static getName()` 指定中间件名称，用于排查问题

## 使用中间件

### 路由中间件

```typescript
// 控制器级别
@Controller('/', { middleware: [ ReportMiddleware ] })
export class HomeController {}

// 路由级别
@Controller('/')
export class HomeController {
  @Get('/', { middleware: [ ReportMiddleware ] })
  async home() {}
}
```

### 全局中间件

在 `configuration.ts` 中通过 `useMiddleware` 注册：

```typescript
// src/configuration.ts
import { App, Configuration } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import { ReportMiddleware } from './middleware/report.middleware';

@Configuration({ imports: [koa] })
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady() {
    this.app.useMiddleware(ReportMiddleware);
    // 多个中间件
    this.app.useMiddleware([ReportMiddleware1, ReportMiddleware2]);
  }
}
```

## 忽略和匹配路由

`ignore` 和 `match` 同时只有一个生效。

```typescript
@Middleware()
export class ReportMiddleware implements IMiddleware<Context, NextFunction> {

  resolve() {
    return async (ctx: Context, next: NextFunction) => { /* ... */ };
  }

  // 忽略指定路由
  ignore(ctx: Context): boolean {
    return ctx.path === '/' || ctx.path === '/api/auth';
  }

  // 匹配指定路由（二选一）
  match(ctx: Context): boolean {
    return ctx.path === '/api/index';
  }

  static getName(): string { return 'report'; }
}
```

`match` / `ignore` 还支持字符串、正则、数组形式：

```typescript
match = '/api/index';
match = /^\/api/;
match = ['/api/index', '/api/user', /^\/openapi/, ctx => ctx.path === '/api/index'];
```

可在 `@Init` 中动态合并规则：

```typescript
@Middleware()
export class ReportMiddleware implements IMiddleware<Context, NextFunction> {
  @Config('report')
  reportConfig;

  @Init()
  async init() {
    if (this.reportConfig.match) {
      this.match = ['/api/index', '/api/user'].concat(this.reportConfig.match);
    } else if (this.reportConfig.ignore) {
      this.match = [].concat(this.reportConfig.ignore);
    }
  }
}
```

## 复用中间件

使用 `createMiddleware` 创建不同配置的中间件实例：

```typescript
import { createMiddleare } from '@midwayjs/core';

// 全局注册
this.app.useMiddleware(createMiddleare(ReportMiddleware, { text: 'abc' }, 'anotherReportMiddleare'));

// 路由级别
const anotherMiddleware = createMiddleware(ReportMiddleware, { text: 'abc' });

@Controller('/')
export class HomeController {
  @Get('/', { middleware: [anotherMiddleware] })
  async home() {}
}
```

`createMiddleware` 签名：

```typescript
function createMiddleware(middlewareClass: new (...args) => IMiddleware, options, name?: string);
```

| 参数 | 描述 |
| --- | --- |
| middlewareClass | 中间件类 |
| options | 传递的自定义参数 |
| name | 可选，中间件名称 |

中间件内获取参数：

```typescript
@Middleware()
export class ReportMiddleware implements IMiddleware<Context, NextFunction> {
  initData = 'text1';

  resolve(_, options?: { text: string }) {
    return async (ctx: Context, next: NextFunction) => {
      this.ctx.setAttr('data', options?.text || this.initData);
      return await next();
    };
  }
}
```

## 函数中间件

```typescript
// src/middleware/another.middleware.ts
export async function fnMiddleware(ctx, next) {
  // ...
  await next();
}

// 注册
this.app.useMiddleware([ReportMiddleware, fnMiddleware]);
```

## 使用社区中间件

```typescript
// koa-static 示例
async onReady() {
  this.app.useMiddleware(require('koa-static')(root, opts));
}

// 路由级别使用
const staticMiddleware = require('koa-static')(root, opts);

class HomeController {
  @Get('/controller', { middleware: [staticMiddleware] })
  async getMethod() {}
}
```

## 获取中间件名

命名规则：
1. 有 `getName()` 静态方法时使用其返回值
2. 否则使用类名（类中间件）或函数名（函数中间件）

匿名函数可通过 `_name` 属性指定名称：

```typescript
const fn = async (ctx, next) => { await next(); };
fn._name = 'fnMiddleware';
```

获取所有中间件名：

```typescript
console.log(this.app.getMiddleware().getNames());
```

## 中间件顺序

```typescript
async onReady() {
  // 添加到最前面
  this.app.getMiddleware().insertFirst(ReportMiddleware);
  // 添加到最后面（等价于 useMiddleware）
  this.app.getMiddleware().insertLast(ReportMiddleware);
  // 添加到 session 中间件之后
  this.app.getMiddleware().insertAfter(ReportMiddleware, 'session');
  // 添加到 session 中间件之前
  this.app.getMiddleware().insertBefore(ReportMiddleware, 'session');
}
```

## 常见示例

### 获取请求作用域实例

中间件为单例，无法直接通过 `@Inject` 获取请求作用域实例，需通过 `ctx.requestContext`：

```typescript
@Middleware()
export class ReportMiddleware implements IMiddleware<Context, NextFunction> {
  resolve() {
    return async (ctx: Context, next: NextFunction) => {
      const userService = await ctx.requestContext.getAsync<UserService>(UserService);
      await next();
    };
  }
}
```

### 统一返回数据结构

```typescript
@Middleware()
export class FormatMiddleware implements IMiddleware<Context, NextFunction> {
  resolve() {
    return async (ctx: Context, next: NextFunction) => {
      const result = await next();
      return { code: 0, msg: 'OK', data: result };
    };
  }
  match(ctx) {
    return ctx.path.indexOf('/api') !== -1;
  }
}
```

### 处理返回 null

Koa/EggJS 下返回 null 会变成 204 状态码，需显式设置：

```typescript
const result = await next();
if (result === null) {
  ctx.status = 200;
}
```
