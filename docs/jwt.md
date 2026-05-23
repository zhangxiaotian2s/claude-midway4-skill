# JWT

Midway 提供了 jwt 组件，基于 node-jsonwebtoken 封装，提供同步和异步两种 API 形式。

## 安装

```bash
$ npm i @midwayjs/jwt@3 --save
```

## 引入组件

```typescript
import { Configuration } from '@midwayjs/core';
import * as jwt from '@midwayjs/jwt';

@Configuration({
  imports: [jwt],
})
export class MainConfiguration {}
```

## 配置

```typescript
// src/config/config.default.ts
export default {
  jwt: {
    secret: 'xxxxxxxxxxxxxx', // 或 fs.readFileSync('xxxxx.key')
    sign: {
      expiresIn: '2d', // https://github.com/vercel/ms
    },
    verify: {
      // verifyOptions
    },
    decode: {
      // decodeOptions
    },
  },
};
```

## JwtService API

```typescript
import { Provide, Inject } from '@midwayjs/core';
import { JwtService } from '@midwayjs/jwt';

@Provide()
export class UserService {
  @Inject()
  jwtService: JwtService;

  async invoke() {
    // 同步 API
    this.jwtService.signSync(payload, secretOrPrivateKey, options);
    this.jwtService.verifySync(token, secretOrPublicKey, options);
    this.jwtService.decodeSync(token, options);

    // 异步 API
    await this.jwtService.sign(payload, secretOrPrivateKey, options);
    await this.jwtService.verify(token, secretOrPublicKey, options);
    await this.jwtService.decode(token, options);
  }
}
```

## JWT 鉴权中间件示例

```typescript
// src/middleware/jwt.middleware
import { Inject, Middleware, httpError } from '@midwayjs/core';
import { Context, NextFunction } from '@midwayjs/koa';
import { JwtService } from '@midwayjs/jwt';

@Middleware()
export class JwtMiddleware {
  @Inject()
  jwtService: JwtService;

  public static getName(): string {
    return 'jwt';
  }

  resolve() {
    return async (ctx: Context, next: NextFunction) => {
      if (!ctx.headers['authorization']) {
        throw new httpError.UnauthorizedError();
      }

      const parts = ctx.get('authorization').trim().split(' ');
      if (parts.length !== 2) {
        throw new httpError.UnauthorizedError();
      }

      const [scheme, token] = parts;

      if (/^Bearer$/i.test(scheme)) {
        try {
          await this.jwtService.verify(token, { complete: true });
        } catch (error) {
          // token 过期，可在此生成新 token
          const newToken = getToken(user);
          ctx.set('Authorization', newToken);
        }
        await next();
      }
    };
  }

  // 配置忽略鉴权的路由
  public match(ctx: Context): boolean {
    const ignore = ctx.path.indexOf('/api/admin/login') !== -1;
    return !ignore;
  }
}
```

## 启用中间件

```typescript
// src/configuration.ts
import { Configuration, App } from '@midwayjs/core';
import * as jwt from '@midwayjs/jwt';

@Configuration({
  imports: [jwt],
})
export class MainConfiguration {
  @App()
  app: IMidwayApplication;

  async onReady() {
    this.app.useMiddleware([JwtMiddleware]);
  }
}
```

## 引用原始 Jwt 对象

```typescript
import { Jwt } from '@midwayjs/jwt';

// Jwt.TokenExpiredError
// 其他原始 jsonwebtoken 导出的对象和方法
```
