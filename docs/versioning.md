# 路由版本化

Midway 提供灵活的路由版本化方案，支持多种版本化策略。

## 支持的框架

| 框架 | 支持状态 |
| --- | --- |
| @midwayjs/web-koa | 支持 |
| @midwayjs/web | 支持 |
| @midwayjs/web-express | 支持 |
| Serverless | 不支持 |

## 启用版本化

```typescript
// src/config/config.default.ts
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'URI',   // 版本化类型
      prefix: 'v',   // 版本前缀
    }
  },
  express: {
    versioning: {
      enabled: true,
      type: 'URI',
      prefix: 'v',
    }
  },
  egg: {
    versioning: {
      enabled: true,
      type: 'URI',
      prefix: 'v',
    }
  }
};
```

## 在控制器中使用

```typescript
import { Controller, Get, Post } from '@midwayjs/core';

@Controller('/users', {
  version: '1',
})
export class UsersV1Controller {
  @Get('/')
  async getUsers() {
    return { version: 'v1', users: [{ id: 1, name: 'John' }] };
  }
}

@Controller('/users', {
  version: '2',
})
export class UsersV2Controller {
  @Get('/')
  async getUsers() {
    return { version: 'v2', data: { users: [{ id: 1, name: 'John' }] } };
  }
}
```

访问示例：

```bash
curl http://localhost:7001/v1/users
curl http://localhost:7001/v2/users
```

## 版本化策略

### URI 版本化（推荐）

版本信息包含在 URL 路径中：

```typescript
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'URI',
      prefix: 'v',
    }
  }
};
```

```bash
GET /v1/users
GET /v2/users
```

### Header 版本化

通过 HTTP Header 指定版本：

```typescript
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'HEADER',
      header: 'x-api-version',
    }
  }
};
```

```bash
curl -H "x-api-version: 1" http://localhost:7001/users
```

### Media Type 版本化

通过 `Accept` header 参数指定版本：

```typescript
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'MEDIA_TYPE',
      mediaTypeParam: 'version',
    }
  }
};
```

```bash
curl -H "Accept: application/json;version=1" http://localhost:7001/users
```

### 自定义版本化

提供自定义版本提取函数：

```typescript
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'CUSTOM',
      extractVersionFn: (ctx) => {
        return ctx.query.version;
      }
    }
  }
};
```

## 高级用法

### 多版本支持

```typescript
@Controller('/api', {
  version: ['1', '2'],
})
export class ApiController {
  @Get('/info')
  async getInfo(ctx) {
    return { version: ctx.apiVersion };
  }
}
```

### 默认版本

```typescript
export default {
  koa: {
    versioning: {
      enabled: true,
      type: 'URI',
      prefix: 'v',
      defaultVersion: '1',
    }
  }
};
```

### 获取版本信息

```typescript
@Controller('/api')
export class ApiController {
  @Get('/version')
  async getVersion(ctx) {
    return {
      currentVersion: ctx.apiVersion,
      originalPath: ctx.originalPath,
    };
  }
}
```

## 完整配置选项

```typescript
interface VersioningConfig {
  enabled: boolean;                                    // 是否启用版本化
  type?: 'URI' | 'HEADER' | 'MEDIA_TYPE' | 'CUSTOM';  // 版本化类型
  defaultVersion?: string;                              // 默认版本
  prefix?: string;                                      // URI 前缀（默认 'v'）
  header?: string;                                      // Header 名称（默认 'x-api-version'）
  mediaTypeParam?: string;                              // Media Type 参数名（默认 'version'）
  extractVersionFn?: (ctx) => string | undefined;       // 自定义提取函数
}
```

## 注意事项

1. URI 版本化会在路由前添加版本前缀
2. 版本化中间件会修改请求路径，可能影响依赖路径的中间件
3. 建议使用简单数字版本号：`'1'`、`'2'`、`'3'`
