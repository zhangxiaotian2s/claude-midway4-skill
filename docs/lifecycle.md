# 生命周期

在应用启动时做一些初始化或预处理的事情，比如创建数据库连接、预生成配置，而不是在请求响应时去处理。

## 项目生命周期

框架提供的生命周期函数：

1. **配置文件加载** — `onConfigLoad`
2. **依赖注入容器准备完毕** — `onReady`
3. **服务启动完成** — `onServerReady`
4. **应用即将关闭** — `onStop`

在 `src/configuration.ts` 中实现 `ILifeCycle` 接口即可自动加载。

### ILifeCycle 接口定义

```typescript
interface ILifeCycle {
  /**
   * 在应用配置加载后执行
   */
  onConfigLoad?(container: IMidwayContainer, app: IMidwayApplication): Promise<void>;

  /**
   * 在依赖注入容器 ready 的时候执行
   */
  onReady(container: IMidwayContainer, app: IMidwayApplication): Promise<void>;

  /**
   * 在应用服务启动后执行
   */
  onServerReady?(container: IMidwayContainer, app: IMidwayApplication): Promise<void>;

  /**
   * 在应用停止的时候执行
   */
  onStop?(container: IMidwayContainer, app: IMidwayApplication): Promise<void>;

  /**
   * 在健康检查时执行
   */
  onHealthCheck?(container: IMidwayContainer): Promise<HealthResult>;
}
```

### onConfigLoad

用于修改项目的配置文件，返回数据会自动合并到配置中。

```typescript
// src/configuration.ts
import { Configuration, ILifeCycle, IMidwayContainer } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onConfigLoad(): Promise<void> {
    // 直接返回数据，会自动合并到配置中
    return {
      test: 1
    }
  }
}
```

`@Config` 拿到的配置就包含了返回的数据。

### onReady

最常用的生命周期。指依赖注入容器 ready，可以用于添加中间件、连接数据库等。

```typescript
// src/configuration.ts
import { Configuration, ILifeCycle, IMidwayContainer } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {
  @Inject()
  db: any;

  async onReady(container: IMidwayContainer): Promise<void> {
    // 建立数据库连接
    await this.db.connect();
  }

  async onStop(): Promise<void> {
    // 关闭数据库连接
    await this.db.close();
  }
}
```

**注册全局对象供注入使用：**

```typescript
import { Configuration, ILifeCycle, IMidwayContainer } from '@midwayjs/core';
import * as sequelize from 'sequelize';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onReady(container: IMidwayContainer): Promise<void> {
    // 三方包对象
    container.registerObject('sequelize', sequelize);
  }
}
```

其他类中可直接注入：

```typescript
export class IndexHandler {
  @Inject()
  sequelize;

  async handler() {
    console.log(this.sequelize);
  }
}
```

### onServerReady

获取框架的服务对象、端口等信息时使用。

```typescript
// src/configuration.ts
import { Configuration, ILifeCycle, IMidwayContainer } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';

@Configuration({
  imports: [koa]
})
export class MainConfiguration implements ILifeCycle {

  async onServerReady(container: IMidwayContainer): Promise<void> {
    // 获取 koa Framework
    const framework = await container.getAsync(koa.Framework);
    const server = framework.getServer();
    // ...
  }
}
```

### onStop

清理资源，如关闭连接。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';

@Configuration({
  imports: [koa]
})
export class MainConfiguration implements ILifeCycle {
  @Inject()
  db: any;

  async onReady(container: IMidwayContainer): Promise<void> {
    await this.db.connect();
  }

  async onStop(): Promise<void> {
    await this.db.close();
  }
}
```

### onHealthCheck

健康检查服务调用状态获取 API 时，所有组件的该方法都会自动执行。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer, HealthResult } from '@midwayjs/core';

@Configuration({
  namespace: 'db'
})
export class MainConfiguration implements ILifeCycle {
  @Inject()
  db: any;

  async onReady(container: IMidwayContainer): Promise<void> {
    await this.db.connect();
  }

  async onHealthCheck(): Promise<HealthResult> {
    try {
      const result = await this.db.isConnect();
      if (result) {
        return { status: true };
      } else {
        return { status: false, reason: 'db is disconnect' };
      }
    } catch (err) {
      return { status: false, reason: err.message };
    }
  }
}
```

注意：`onHealthCheck` 可能被频繁调用，请保持逻辑可靠高效。

## 全局对象生命周期

每个对象在依赖注入容器中创建、销毁的事件，用于在对象创建后、销毁时做一些操作。

```typescript
export interface IObjectLifeCycle {
  onBeforeObjectCreated(/* ... */);
  onObjectCreated(/* ... */);
  onObjectInit(/* ... */);
  onBeforeObjectDestroy(/* ... */);
}
```

`ILifeCycle` 定义中已包含这些阶段。**注意：对象生命周期 API 会影响整个依赖注入容器，请谨慎操作。**

### onBeforeObjectCreated

在业务对象实例创建前执行（框架内部某些对象已初始化，无法被拦截）。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer, ObjectBeforeCreatedOptions } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onBeforeObjectCreated(Clzz: new (...args), options: ObjectBeforeCreatedOptions): Promise<void> {
    // ...
  }
}
```

| options 属性 | 类型 | 描述 |
| --- | --- | --- |
| options.context | IMidwayContainer | 依赖注入容器本身 |
| options.definition | IObjectDefinition | 对象定义 |
| options.constructorArgs | any[] | 构造器入参 |

### onObjectCreated

在对象实例创建后执行，可以替换创建的对象。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer, ObjectCreatedOptions } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onObjectCreated(ins: any, options: ObjectCreatedOptions): Promise<void> {
    // ...
  }
}
```

| options 属性 | 类型 | 描述 |
| --- | --- | --- |
| options.context | IMidwayContainer | 依赖注入容器本身 |
| options.definition | IObjectDefinition | 对象定义 |
| options.replaceCallback | (ins: any) => void | 对象替换的回调方法 |

**动态添加属性：**

```typescript
async onObjectCreated(ins: any, options: ObjectInitOptions): Promise<void> {
  ins._name = 'xxxx';
}
```

**替换对象：**

```typescript
async onObjectCreated(ins: any, options: ObjectInitOptions): Promise<void> {
  options.replaceCallback({ bbb: 'aaa' });
}
```

### onObjectInit

在对象实例创建后、异步初始化方法执行后执行。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer, ObjectInitOptions } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onObjectInit(ins: any, options: ObjectInitOptions): Promise<void> {
    // ...
  }
}
```

| options 属性 | 类型 | 描述 |
| --- | --- | --- |
| options.context | IMidwayContainer | 依赖注入容器本身 |
| options.definition | IObjectDefinition | 对象定义 |

与 `onObjectCreated` 的区别：此阶段在初始化方法执行之后。

### onBeforeObjectDestroy

在对象实例销毁前执行。

```typescript
import { Configuration, ILifeCycle, IMidwayContainer, ObjectBeforeDestroyOptions } from '@midwayjs/core';

@Configuration()
export class MainConfiguration implements ILifeCycle {

  async onBeforeObjectDestroy(ins: any, options: ObjectBeforeDestroyOptions): Promise<void> {
    // ...
  }
}
```

| options 属性 | 类型 | 描述 |
| --- | --- | --- |
| options.context | IMidwayContainer | 依赖注入容器本身 |
| options.definition | IObjectDefinition | 对象定义 |
