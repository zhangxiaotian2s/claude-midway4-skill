# Koa

`@midwayjs/koa` 包默认使用 `koa@2`，集成 `@koa/router` 作为路由基础能力，内置 `session` 和 `body-parser` 功能。

## 安装

```bash
npm i @midwayjs/koa@3 --save
```

脚手架创建：

```bash
npm init midway --type=koa-v3 my_project
```

## 基本使用

```typescript
import { Configuration, App } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import { join } from 'path';

@Configuration({
  imports: [koa],
  importConfigs: [join(__dirname, './config')],
})
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady() {
    // ...
  }
}
```

## BodyParser 配置

默认解析 Post 请求，自动识别 `json` 和 `form` 类型，默认大小限制 `1mb`。

```typescript
// src/config/config.default
export default {
  bodyParser: {
    enableTypes: ['json', 'form', 'text', 'xml'],
    formLimit: '1mb',
    jsonLimit: '1mb',
    textLimit: '1mb',
    xmlLimit: '1mb',
  },
}
```

关闭 bodyParser：

```typescript
export default {
  bodyParser: {
    enable: false,
  },
}
```

## 扩展 Context

### 临时数据存取

```typescript
ctx.setAttr(key, value);
ctx.getAttr(key);
```

### 扩展 Context 方法

```typescript
import { App, Configuration } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';

@Configuration({})
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady(container) {
    Object.defineProperties(app.context, {
      render: {
        value: async function (...args) {
          // ...
        },
      },
    });
  }
}
```

### 扩展 Context 类型定义

```typescript
// src/interface.ts
declare module '@midwayjs/koa/dist/interface' {
  interface Context {
    abc: string;
  }
  interface State {
    bbb: string;
    ccc: number;
  }
}
```

### 获取原始 Http Server

```typescript
@Configuration({})
export class MainConfiguration {
  @Inject()
  framework: koa.Framework;

  async onServerReady(container) {
    const server = this.framework.getServer();
  }
}
```

## 默认配置

```typescript
// src/config/config.default
export default {
  koa: {
    port: 7001,
  },
}
```

**完整配置属性：**

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| port | number | 启动端口 |
| globalPrefix | string | 全局 http 前缀 |
| keys | string[] | Cookies 签名 |
| hostname | string | 监听 hostname，默认 127.1 |
| key | string/Buffer/Array | Https 私钥 |
| cert | string/Buffer/Array | Https 证书 |
| ca | string/Buffer/Array | Https CA |
| http2 | boolean | http2 支持，默认 false |
| proxy | boolean | 是否开启代理，默认 false |
| subdomainOffset | number | 子域名偏移量，默认 2 |
| proxyIpHeader | string | 代理 IP 字段名，默认 X-Forwarded-For |
| maxIpsCount | number | ips 最大数量，默认 0（全部） |
| serverTimeout | number | 服务端超时，默认 2 分钟 |
| serverOptions | Record<string, any> | http Server 选项 |

## 修改端口

```typescript
export default {
  koa: { port: 6001 },
}
```

单测环境：

```typescript
// src/config/config.unittest
export default {
  koa: { port: null },
}
```

## 反向代理配置

```typescript
export default {
  koa: {
    proxy: true,
    proxyIpHeader: 'X-Forwarded-Host',
  },
}
```

## Https 配置

```typescript
import { readFileSync } from 'fs';
import { join } from 'path';

export default {
  koa: {
    key: join(__dirname, '../ssl/ssl.key'),
    cert: join(__dirname, '../ssl/ssl.pem'),
  },
}
```

## favicon 设置

```typescript
import { readFileSync } from 'fs';
import { join } from 'path';

export default {
  siteFile: {
    favicon: readFileSync(join(__dirname, '../static/fav.ico')),
  },
}
```

关闭 favicon 中间件：

```typescript
export default {
  siteFile: { enable: false },
}
```

## 上下文日志格式

```typescript
export default {
  koa: {
    contextLoggerFormat: info => {
      const ctx = info.ctx;
      return `${info.timestamp} ${info.LEVEL} ${info.pid} [${ctx.userId} - ${Date.now() - ctx.startTime}ms ${ctx.method}] ${info.message}`;
    }
  },
};
```

## Query 数组解析

```typescript
export default {
  koa: {
    queryParseMode: 'extended',  // 可选: 'extended' | 'strict' | 'first'
  },
}
```

当请求 `/query?a=1&b=2&a=3&c[0]=1&c[1]=2` 时：

- **默认（querystring）**：`{ "a": ["1","3"], "b": "2", "c[0]": "1", "c[1]": "2" }`
- **extended**：`{ "a": ["1","3"], "b": ["2"], "c": ["1","2"] }`
- **strict**：`{ "a": ["1","3"], "b": "2", "c": ["1","2"] }`
- **first**：`{ "a": "1", "b": "2", "c": "1" }`
