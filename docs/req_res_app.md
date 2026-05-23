# Application 和 Context

每个 Web 框架提供自己独特的能力，体现在 **Context**（上下文）和 **Application**（应用）之上。

## 定义约定

所有组件统一导出 `Context` 和 `Application`：

```typescript
import { Application, Context } from '@midwayjs/koa';
import { Application, Context } from '@midwayjs/faas';
import { Application, Context } from '@midwayjs/web';
import { Application, Context } from '@midwayjs/express';
import { Application, Context } from '@midwayjs/socketio';
import { Application, Context } from '@midwayjs/grpc';
import { Application, Context } from '@midwayjs/rabbitmq';
```

## Application

Application 是组件中的应用对象，统一实现 `IMidwayApplication` 接口。

### 获取方式

使用 `@App()` 装饰器获取当前最主要的 Application：

```typescript
import { App, Controller, Get } from '@midwayjs/core';
import { Application } from '@midwayjs/koa';

@Controller('/')
export class HomeController {
  @App()
  app: Application;

  @Get('/')
  async home() {
    // this.app.getConfig()
    // this.app.getEnv()
  }
}
```

### Main Application

`src/configuration.ts` 中第一个引入的组件 Application 即为 Main Application：

```typescript
@Configuration({
  imports: [koa, ws]  // koa 为 Main Application
})
export class MainConfiguration {
  @App()
  koaApp: koa.Application;       // Main App，无需参数

  @App('webSocket')
  wsApp: ws.Application;         // 非 Main App，需传 namespace
}
```

**常见 namespace：**

| Package | Namespace |
| --- | --- |
| @midwayjs/web | egg |
| @midwayjs/koa | koa |
| @midwayjs/express | express |
| @midwayjs/grpc | gRPC |
| @midwayjs/ws | webSocket |
| @midwayjs/socketio | socketIO |
| @midwayjs/faas | faas |
| @midwayjs/kafka | kafka |
| @midwayjs/rabbitmq | rabbitMQ |
| @midwayjs/bull | bull |

### Application API

```typescript
// 获取项目根目录
this.app.getAppDir();           // => /my_project

// 获取 TypeScript 基础路径
this.app.getBaseDir();          // => /my_project/src

// 获取环境
this.app.getEnv();              // => production

// 获取依赖注入容器
this.app.getApplicationContext();

// 获取配置
this.app.getConfig();           // 所有配置
this.app.getConfig('koa');      // 特定 key
this.app.getConfig('midwayLoggers.default.dir');  // 多级配置

// 获取 Logger
this.app.getLogger();           // 默认 appLogger
this.app.getLogger('custom');   // 自定义 logger

// 获取 Core Logger
this.app.getCoreLogger();

// 获取项目名
this.app.getProjectName();

// 全局数据存取
this.app.setAttr('key', { a: 1, b: 2 });
const value = this.app.getAttr('key');

// 获取当前框架 namespace
this.app.getNamespace();        // => 'koa'
```

## Context

Context 是**请求级别对象**，每次收到请求时实例化。

### 获取方式

在控制器或服务中通过 `@Inject` 注入：

```typescript
import { Inject, Controller, Get } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Controller('/')
export class HomeController {
  @Inject()
  ctx: Context;

  @Get('/')
  async home() {}
}
```

自定义属性名：

```typescript
@Inject('ctx')
customContextName: Context;
```

多框架类型组合：

```typescript
import { Context } from '@midwayjs/koa';
import { Context as BullContext } from '@midwayjs/bull';

@Provide()
export class UserService {
  @Inject()
  ctx: Context & BullContext;
}
```

通过 `REQUEST_OBJ_CTX_KEY` 获取（适用于拦截器/装饰器）：

```typescript
import { REQUEST_OBJ_CTX_KEY } from '@midwayjs/core';

this[REQUEST_OBJ_CTX_KEY]  // 等同于 this.ctx
```

### Context API

```typescript
// 请求作用域容器
const userService = await this.ctx.requestContext.getAsync(UserService);

// 请求级日志
this.ctx.logger.info('xxxx');

// 上下文开始时间
this.ctx.startTime;             // 1642820640502

// 请求级临时数据存取
this.ctx.setAttr('key', { a: 1 });
const value = this.ctx.getAttr('key');

// 获取自定义 Logger 的上下文日志
this.ctx.getLogger('custom');

// 从 ctx 获取当前 app
const app = this.ctx.getApp();
```
