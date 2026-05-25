# 依赖注入（IoC 容器）

> 来源：https://www.midwayjs.org/docs/container

## 核心装饰器

```typescript
import { Provide, Inject, Scope, ScopeEnum, Singleton, Init, Destroy } from '@midwayjs/core';
```

- `@Provide()` — 将 Class 注册到依赖注入容器，可被自动实例化和注入。有其他装饰器（如 `@Controller`）时可省略。
- `@Inject()` — 在属性上注入容器中的实例。
- `@Scope(ScopeEnum.XXX)` — 声明作用域。
- `@Singleton()` — 等价于 `@Provide() + @Scope(ScopeEnum.Singleton)`（v3.10+）。
- `@Init()` — 标记异步初始化方法（在实例创建后调用）。
- `@Destroy()` — 标记销毁前执行的方法。

### 基本用法

```typescript
// service
@Provide()
export class UserService {
  async getUser() {
    return 'world';
  }
}

// controller
@Provide()  // 有 @Controller 时可省略
@Controller()
export class UserController {
  @Inject()
  userService: UserService;

  @Get('/')
  async get() {
    const user = await this.userService.getUser();
  }
}
```

## 三种作用域

| 作用域 | 描述 |
| --- | --- |
| `ScopeEnum.Singleton` | 单例，全局唯一（进程级别） |
| `ScopeEnum.Request` | **默认**，请求作用域，生命周期绑定请求链路 |
| `ScopeEnum.Prototype` | 原型作用域，每次调用创建新对象 |

### 配置作用域

```typescript
@Provide()
@Scope(ScopeEnum.Singleton)
export class UserService {
  // ...
}

// v3.10+ 简写
@Singleton()
class UserService {
  // ...
}
```

> 注意：Controller 始终为请求作用域，不可修改。

### 请求作用域中注入 ctx

```typescript
@Controller('/user')
export class UserController {
  @Inject()
  ctx: Context;
}
```

> 单例作用域中注入 ctx 会是 undefined。

### 作用域固化

不同的作用域对象注入在一起时，存在一种所谓的"降级"情况。比如，单例作用域中注入请求作用域对象时，由于请求作用域在单例创建时还不存在（无 ctx），会自动降级。

框架默认会抛出 `MidwaySingletonInjectRequestError` 异常来避免歧义。

如果明确知道注入后的行为，可以在请求作用域的对象上设置 `allowDowngrade: true`，使其在注入单例时自动降级为 Prototype 作用域。

```typescript
@Provide()
@Scope(ScopeEnum.Request, { allowDowngrade: true })
export class UserService {
  @Inject()
  ctx: Context;
}
```

### 获取对象作用域（v3.12+）

可以获取某个注入对象的作用域。

```typescript
@ApplicationContext()
applicationContext: IMidwayContainer;

console.log(this.applicationContext.getInstanceScope(this));        // => Request
console.log(this.applicationContext.getInstanceScope(this.userService)); // => Singleton
```

## 注入方式

### 1. 基于 Class 的注入

```typescript
@Provide()
export class B { }

@Provide()
export class A {
  @Inject()
  b: B;
}
```

### 2. 基于固定名字的注入

```typescript
@Provide('bbbb')
export class B { }

@Provide()
export class A {
  @Inject('bbbb')
  b: B;
}
```

### 3. 基于接口（属性名）的注入

```typescript
export interface IPay {
  payMoney();
}

@Provide('APay')
export class A implements IPay {
  async payMoney() { }
}

@Provide()
export class PaymentService {
  @Inject('APay')
  payService: IPay;
}
```

### 4. 注入已有对象

```typescript
// src/configuration.ts
@Configuration()
export class MainConfiguration {
  async onReady(applicationContext: IMidwayContainer) {
    applicationContext.registerObject('lodash', lodash);
  }
}

// 使用
@Provide()
export class BaseService {
  @Inject('lodash')
  lodashTool;
}
```

### 默认注入标识符

| 标识符 | 值类型 | 作用域 | 描述 |
| --- | --- | --- | --- |
| `baseDir` | string | 全局 | src 或 dist 目录 |
| `appDir` | string | 全局 | 应用根路径 |
| `ctx` | object | 请求链路 | 框架上下文 |
| `logger` | object | 请求链路 | 等价于 ctx.logger |

## 获取依赖注入容器

### @ApplicationContext 装饰器

```typescript
@Provide()
export class BootApp {
  @ApplicationContext()
  applicationContext: IMidwayContainer;
}
```

### 从 App 获取

```typescript
@Provide()
export class BootApp {
  @App()
  app: IMidwayApplication;

  async invoke() {
    const applicationContext = this.app.getApplicationContext();
  }
}
```

### 请求链路容器

```typescript
// Koa/Egg 中间件
@Middleware()
export class ReportMiddleware {
  resolve() {
    return async (ctx, next) => {
      // ctx.requestContext 即请求链路的依赖注入容器
      await next();
    };
  }
}

// Express 中间件
// req.requestContext
```

### 在 Configuration 中获取

```typescript
@Configuration()
export class MainConfiguration {
  async onReady(applicationContext: IMidwayContainer) { }
}
```

## 动态获取实例

```typescript
// 全局容器，获取单例
const userService = await applicationContext.getAsync(UserService);

// 请求作用域容器
const userService = await ctx.requestContext.getAsync(UserService);

// 传递构造器参数
const userService = await applicationContext.getAsync(UserService, ['student']);
```

### 全局 API（启动后可用）

```typescript
import { getCurrentApplicationContext, getCurrentMainFramework, getCurrentMainApp } from '@midwayjs/core';

getCurrentApplicationContext().getAsync(serviceName);
getCurrentMainFramework();
getCurrentMainApp().getConfig();
```

## 动态函数注入（工厂方法）

```typescript
import { providerWrapper, IMidwayContainer, ScopeEnum } from '@midwayjs/core';

export async function dynamicCacheServiceHandler(container: IMidwayContainer) {
  const config = container.get(MidwayConfigService).getConfiguration();
  if (config['redis']['mode'] === 'local') {
    return await container.getAsync('localCacheService');
  } else {
    return await container.getAsync('remoteCacheService');
  }
}

providerWrapper([
  {
    id: 'dynamicCacheService',
    provider: dynamicCacheServiceHandler,
    scope: ScopeEnum.Request,
  }
]);

// 使用
@Controller('/')
export class HomeController {
  @Inject('dynamicCacheServiceHandler')
  cacheService: ICacheService;
}
```

## 生命周期装饰器

### 异步初始化

```typescript
@Provide()
export class BaseService {
  @Config('hello')
  config;

  @Init()
  async init() {
    // 异步初始化逻辑
  }
}
```

### 异步销毁

```typescript
@Provide()
export class BaseService {
  @Destroy()
  async stop() {
    // 销毁前逻辑
  }
}
```

## 扫描配置

### 忽略扫描目录

```typescript
@Configuration({
  detectorOptions: {
    ignore: ['**/web/**']
  }
})
export class MainConfiguration { }
```

## 注意事项

- **不要在构造器中获取注入属性**，此时值为 undefined，请使用 `@Init`。
- **不要在基类上使用 `@Provide` 装饰器**，会导致属性错乱。
- Midway 支持属性装饰器的继承，不支持类和方法装饰器的继承。
- 请求作用域对象可通过 `this[REQUEST_OBJ_CTX_KEY]` 获取上下文。
