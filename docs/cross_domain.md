# 跨域

适用于 `@midwayjs/faas`、`@midwayjs/web`、`@midwayjs/koa` 和 `@midwayjs/express` 的通用跨域组件，支持 `cors`、`jsonp` 模式。

| 框架 | 支持 |
| --- | --- |
| @midwayjs/koa | 支持 |
| @midwayjs/faas | 支持 |
| @midwayjs/web | 支持 |
| @midwayjs/express | 支持 |

## 安装

```bash
npm i @midwayjs/cross-domain --save
```

## 引入组件

```typescript
import * as crossDomain from '@midwayjs/cross-domain';

@Configuration({
  imports: [
    crossDomain
  ],
})
export class MainConfiguration {}
```

## CORS 配置

### 未使用 credentials

```typescript
// src/config/config.default.ts
export default {
  cors: {
    origin: '*',
  },
}
```

### 使用 credentials

客户端需设置 `credentials: "include"`，服务端配置：

```typescript
export default {
  cors: {
    credentials: true,
  },
}
```

### 限制 origin 来源

启用 `credentials` 时 `origin` 不能为 `*`：

```typescript
export default {
  cors: {
    origin: 'http://127.0.0.1:7001',
    credentials: true,
  },
}
```

## 完整 CORS 配置

```typescript
export const cors = {
  allowMethods: string | string[];         // 允许的方法，默认 GET,HEAD,PUT,POST,DELETE,PATCH
  origin: string | Function;                // Access-Control-Allow-Origin，默认取请求头 origin
  allowHeaders: string | string[];          // Access-Control-Allow-Headers，默认取请求头 Access-Control-Request-Headers
  exposeHeaders: string | string[];         // Access-Control-Expose-Headers
  credentials: boolean | Function;          // Access-Control-Allow-Credentials，默认 false
  keepHeadersOnError: boolean;              // 报错时是否保留跨域 header，默认 false
  maxAge: number;                           // Access-Control-Max-Age
}
```

## JSONP 配置

```typescript
// src/config/config.default.ts
export default {
  jsonp: {
    callback: 'jsonp',   // 回调参数名
    limit: 512,           // 长度限制
  },
}
```
