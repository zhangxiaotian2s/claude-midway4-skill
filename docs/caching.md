# 缓存（Caching）

Midway 缓存组件的核心 API 参考。支持内存缓存、Redis 缓存及多级缓存。

> 包名：`@midwayjs/cache-manager`

## 安装

```bash
npm i @midwayjs/cache-manager@3 --save
```

## 引入组件

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as cacheManager from '@midwayjs/cache-manager';
import { join } from 'path';

@Configuration({
  imports: [
    cacheManager,
  ],
  importConfigs: [
    join(__dirname, 'config'),
  ],
})
export class MainConfiguration {}
```

## 配置缓存

### 内存缓存

```typescript
// src/config/config.default.ts
export default {
  cacheManager: {
    clients: {
      default: {
        store: 'memory',
        options: {
          max: 100,    // 最大缓存 key 个数
          ttl: 10,     // 过期时间，单位毫秒
        },
      },
    },
  },
};
```

> 内存缓存使用 LRU 淘汰算法。`ttl` 单位为毫秒。

### Redis 缓存

需要先配置 `@midwayjs/redis` 组件，再通过内置的 `createRedisStore` 创建 Store。

```typescript
// src/config/config.default.ts
import { createRedisStore } from '@midwayjs/cache-manager';

export default {
  cacheManager: {
    clients: {
      default: {
        store: createRedisStore('default'),  // 传入已配置的 redis 实例名
        options: {
          ttl: 10,
        },
      },
    },
  },
  redis: {
    clients: {
      default: {
        port: 6379,
        host: '127.0.0.1',
      },
    },
  },
};
```

### 三方 Store

```typescript
import { redisStore } from 'cache-manager-ioredis-yet';

export default {
  cacheManager: {
    clients: {
      default: {
        store: redisStore,
        options: {
          port: 6379,
          host: 'localhost',
          ttl: 10,
        },
      },
    },
  },
};
```

### 多级缓存

将多个 Store 聚合，查找时按优先级从上到下。

```typescript
import { createRedisStore } from '@midwayjs/cache-manager';

export default {
  cacheManager: {
    clients: {
      memoryCaching: {
        store: 'memory',
      },
      redisCaching: {
        store: createRedisStore('default'),
        options: { ttl: 10 },
      },
      multiCaching: {
        store: ['memoryCaching', 'redisCaching'],  // 按优先级排列
        options: { ttl: 100 },
      },
    },
  },
  redis: {
    clients: {
      default: { port: 6379, host: '127.0.0.1' },
    },
  },
};
```

## 使用缓存

### 基本操作（set / get / del / reset）

```typescript
import { InjectClient, Provide } from '@midwayjs/core';
import { CachingFactory, MidwayCache } from '@midwayjs/cache-manager';

@Provide()
export class UserService {

  @InjectClient(CachingFactory, 'default')
  cache: MidwayCache;

  async invoke(name: string, value: string) {
    // 设置缓存
    await this.cache.set(name, value);

    // 设置 ttl（毫秒）
    await this.cache.set('key', 'value', 1000);

    // 禁用过过期
    await this.cache.set('key', 'value', 0);

    // 获取缓存
    const data = await this.cache.get(name);

    // 删除单个
    await this.cache.del('key');

    // 清理整个缓存（危险！Redis Store 会清空整个 Redis）
    // await this.cache.reset();
  }
}
```

### 通过 Factory 获取实例

```typescript
import { Inject, Provide } from '@midwayjs/core';
import { CachingFactory, MidwayCache } from '@midwayjs/cache-manager';

@Provide()
export class UserService {

  @Inject()
  cachingFactory: CachingFactory;

  async invoke() {
    const caching = await this.cachingFactory.get('default');
  }
}
```

### 注入多个缓存实例

```typescript
@Provide()
export class UserService {

  @InjectClient(CachingFactory, 'default')
  cache: MidwayCache;

  @InjectClient(CachingFactory, 'otherCaching')
  customCaching: MidwayCache;
}
```

## 多级缓存操作（MidwayMultiCache）

```typescript
import { InjectClient, Provide } from '@midwayjs/core';
import { CachingFactory, MidwayMultiCache } from '@midwayjs/cache-manager';

@Provide()
export class UserService {

  @InjectClient(CachingFactory, 'multiCaching')
  multiCache: MidwayMultiCache;

  async invoke() {
    // 设置到所有级别
    await this.multiCache.set('foo', 'bar', 5000);

    // 从最高优先级获取
    const val = await this.multiCache.get('foo');

    // 从所有级别删除
    await this.multiCache.del('foo');

    // 批量设置
    await this.multiCache.mset([
      ['foo', 'bar'],
      ['foo2', 'bar2'],
    ], 5000);

    // 批量获取（从最高优先级开始，未找到的 key 向下级查找）
    const values = await this.multiCache.mget('foo', 'foo2');

    // 批量删除
    await this.multiCache.mdel('foo', 'foo2');
  }
}
```

## 自动刷新

配置 `refreshThreshold`（毫秒），当剩余 ttl 低于此阈值时异步刷新缓存。

```typescript
export default {
  cacheManager: {
    clients: {
      default: {
        store: 'memory',
        options: {
          refreshThreshold: 3 * 1000,
        },
      },
    },
  },
};
```

- 多级缓存时按优先级找到第一个包含 key 的 Store
- 如果阈值较低且函数较慢，可能遇到并发更新
- 后台刷新仅支持单个 key
- 未设置 ttl 的 key 不会触发刷新

## @Caching 装饰器

缓存方法返回值，避免重复执行。

### 基本用法

```typescript
import { Provide } from '@midwayjs/core';
import { Caching } from '@midwayjs/cache-manager';

@Provide()
export class UserService {

  @Caching('default')
  async getUser(name: string) {
    return name;
  }
}
```

### 指定 ttl

```typescript
@Caching('default', 100)  // ttl = 100ms
async getUser(name: string) {
  return name;
}
```

### 手动指定缓存 key

```typescript
@Caching('default', 'customKey', 100)
async getUser(name: string) {
  return name;
}
```

### 自定义缓存逻辑

传递函数，根据入参动态决定是否缓存。返回字符串作为缓存 key，返回 `undefined`/`null` 跳过缓存。

```typescript
import { Provide } from '@midwayjs/core';
import { Caching } from '@midwayjs/cache-manager';

function cacheBy({ methodArgs, ctx, target }) {
  if (methodArgs[0] === 'harry' || methodArgs[0] === 'mike') {
    return 'cache1';
  }
  // 返回 undefined 则跳过缓存
}

@Provide()
export class UserService {

  @Caching('default', cacheBy, 100)
  async getUser(name: string) {
    return 'hello ' + name;
  }
}
```

工具函数参数：

| 参数 | 说明 |
| --- | --- |
| `methodArgs` | 当前方法调用的实际参数 |
| `ctx` | 请求作用域下为上下文对象，单例下为空对象 |
| `target` | 当前调用的实例 |

返回值：字符串 = 以该 key 缓存结果；`undefined`/`null` = 跳过缓存。

## 注意事项

- 多进程下内存缓存的 `set`/`get` 无法跨进程共享，需使用 Redis 等分布式缓存
- `reset()` 方法在 Redis Store 下会清空整个 Redis 数据，请谨慎使用
