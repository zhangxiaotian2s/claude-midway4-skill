# 服务工厂（ServiceFactory）

适用于某个服务有多实例的场景，如 OSS 组件需创建多个 oss 对象。

## 基本用法

`ServiceFactory` 是抽象类，需要继承并实现两个方法。

```typescript
import { ServiceFactory, Provide, Scope, ScopeEnum } from '@midwayjs/core';

@Provide()
@Scope(ScopeEnum.Singleton)
export class HTTPClientServiceFactory extends ServiceFactory<HTTPClient> {

  // 创建单个实例
  protected createClient(config: any): any {
    return new HTTPClient(config);
  }

  // 返回工厂名称，用于框架识别和日志输出
  getName() {
    return 'httpClient';
  }
}
```

### 需实现的方法

| 方法 | 说明 |
| --- | --- |
| `createClient(config)` | 传入配置，返回具体实例 |
| `getName()` | 返回工厂名称字符串 |

## 注入配置与初始化

```typescript
import { ServiceFactory, Provide, Scope, ScopeEnum, Config, Init } from '@midwayjs/core';

@Provide()
@Scope(ScopeEnum.Singleton)
export class HTTPClientServiceFactory extends ServiceFactory<HTTPClient> {

  @Config('httpClient')
  httpClientConfig;

  @Init()
  async init() {
    await this.initClients(this.httpClientConfig);
  }

  protected createClient(config: any): any {
    return new HTTPClient(config);
  }

  getName() {
    return 'httpClient';
  }
}
```

`initClients` 是基类提供的方法，循环调用 `createClient` 创建对象并保存到内存。

## 在生命周期中实例化

```typescript
import { Configuration } from '@midwayjs/core';

@Configuration({
  imports: [],
})
export class ContainerConfiguration {
  async onReady(container) {
    await container.getAsync(HTTPClientServiceFactory);
  }
}
```

## 配置结构

配置分三部分：默认配置、单个实例、多个实例。

### 默认配置

所有实例复用的配置，约定为 `default` 属性。

```typescript
// config.default.ts
export const httpClient = {
  default: {
    timeout: 3000,
  },
};
```

### 单个实例

```typescript
// config.default.ts
export const httpClient = {
  default: {
    timeout: 3000,
  },
  client: {
    baseUrl: '',
  },
};
```

获取默认实例：

```typescript
import { HTTPClientServiceFactory } from './service/httpClientServiceFactory';

@Provide()
export class UserService {

  @Inject()
  serviceFactory: HTTPClientServiceFactory;

  async invoke() {
    const httpClient = this.serviceFactory.get();  // 无参数获取默认实例
  }
}
```

### 多个实例

```typescript
// config.default.ts
export const httpClient = {
  default: {
    timeout: 3000,
  },
  clients: {
    aaa: {
      baseUrl: '',
    },
    bbb: {
      baseUrl: '',
    },
  },
};
```

通过 key 获取指定实例：

```typescript
@Provide()
export class UserService {

  @Inject()
  serviceFactory: HTTPClientServiceFactory;

  async invoke() {
    const aaaInstance = this.serviceFactory.get('aaa');
    const bbbInstance = this.serviceFactory.get('bbb');
  }
}
```
