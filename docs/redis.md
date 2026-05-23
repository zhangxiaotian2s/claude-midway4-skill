# Redis

Midway 中使用 Redis 的核心 API 参考。

> 包名：`@midwayjs/redis`

## 安装

```bash
npm i @midwayjs/redis@3 --save
```

## 引入组件

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as redis from '@midwayjs/redis';
import { join } from 'path';

@Configuration({
  imports: [
    redis,
  ],
  importConfigs: [
    join(__dirname, 'config'),
  ],
})
export class MainConfiguration {}
```

## 配置

### 单客户端

```typescript
// src/config/config.default.ts
export default {
  redis: {
    client: {
      port: 6379,
      host: '127.0.0.1',
      password: 'auth',
      db: 0,
    },
  },
};
```

### Sentinel 模式

```typescript
export default {
  redis: {
    client: {
      sentinels: [{
        port: 26379,
        host: '127.0.0.1',
      }],
      name: 'mymaster',
      password: 'auth',
      db: 0,
    },
  },
};
```

### Cluster 模式

```typescript
export default {
  redis: {
    client: {
      cluster: true,
      nodes: [
        { host: 'host1', port: 6379 },
        { host: 'host2', port: 6379 },
      ],
      redisOptions: {
        family: '',
        password: 'xxxx',
        db: 'xxx',
      },
    },
  },
};
```

### 多客户端

```typescript
export default {
  redis: {
    clients: {
      instance1: {
        host: '127.0.0.1',
        port: 6379,
        password: 'password',
        db: 0,
      },
      instance2: {
        host: '127.0.0.1',
        port: 6380,
        password: 'password',
        db: 0,
      },
    },
  },
};
```

## 使用 RedisService

```typescript
import { Provide, Inject } from '@midwayjs/core';
import { RedisService } from '@midwayjs/redis';

@Provide()
export class UserService {

  @Inject()
  redisService: RedisService;

  async invoke() {
    // 设置
    await this.redisService.set('foo', 'bar');

    // 设置过期时间（秒）
    await this.redisService.set('foo', 'bar', 'EX', 10);

    // 获取
    const result = await this.redisService.get('foo');
    // result => 'bar'
  }
}
```

## 多实例获取

### 方式一：RedisServiceFactory

```typescript
import { Provide, Inject } from '@midwayjs/core';
import { RedisServiceFactory } from '@midwayjs/redis';

@Provide()
export class UserService {

  @Inject()
  redisServiceFactory: RedisServiceFactory;

  async save() {
    const redis1 = this.redisServiceFactory.get('instance1');
    const redis2 = this.redisServiceFactory.get('instance2');
  }
}
```

### 方式二：@InjectClient 装饰器

```typescript
import { Provide, InjectClient } from '@midwayjs/core';
import { RedisServiceFactory, RedisService } from '@midwayjs/redis';

@Provide()
export class UserService {

  @InjectClient(RedisServiceFactory, 'instance1')
  redis1: RedisService;

  @InjectClient(RedisServiceFactory, 'instance2')
  redis2: RedisService;

  async save() {
    // ...
  }
}
```
