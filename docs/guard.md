# 守卫

从 v3.6.0 开始，Midway 提供守卫能力。守卫根据运行时条件（权限、角色、ACL 等）确定请求是否由路由处理程序处理。

守卫在中间件之后、路由方法之前执行，适合做基于路由的权限控制。

## 编写守卫

在 `src/guard` 目录中创建守卫文件，使用 `@Guard` 装饰器标识：

```typescript
import { Guard, IGuard } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Guard()
export class AuthGuard implements IGuard<Context> {
  async canActivate(context: Context, supplierClz, methodName: string): Promise<boolean> {
    // ...
  }
}
```

`canActivate` 方法：返回 `true` 执行后续方法，返回 `false` 抛出 403 错误。

## 使用守卫

### 路由守卫

使用 `@UseGuard` 装饰器，可应用到类和方法上：

```typescript
// 类级别
@UseGuard(AuthGuard)
@Controller('/')
export class HomeController {}

// 方法级别
@Controller('/')
export class HomeController {
  @UseGuard(AuthGuard)
  @Get('/', { middleware: [ReportMiddleware] })
  async home() {}
}
```

传入数组：

```typescript
@UseGuard([AuthGuard, Auth2Guard])
```

### 全局守卫

在 `configuration.ts` 中通过 `useGuard` 方法添加：

```typescript
// src/configuration.ts
import { App, Configuration } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import { AuthGuard } from './guard/auth.guard';

@Configuration({
  imports: [koa]
})
export class MainConfiguration {
  @App()
  app: koa.Application;

  async onReady() {
    this.app.useGuard(AuthGuard);
    // 或多个：this.app.useGuard([AuthGuard, Auth2Guard]);
  }
}
```

## 自定义错误

`canActivate` 返回 `false` 时默认抛出 403（`ForbiddenError`）。可自行抛出错误：

```typescript
import { Guard, IGuard, httpError } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';

@Guard()
export class AuthGuard implements IGuard<Context> {
  async canActivate(context: Context, supplierClz, methodName: string): Promise<boolean> {
    if (methodName === 'xxx') {
      throw new httpError.ForbiddenError();
    }
    return true;
  }
}
```

## 基于角色的鉴权示例

### 1. 定义 @Role 装饰器

```typescript
// src/decorator/role.decorator.ts
import { savePropertyMetadata } from '@midwayjs/core';

export const ROLE_META_KEY = 'role:name';

export function Role(roleName: string | string[]): MethodDecorator {
  return (target, propertyKey, descriptor) => {
    roleName = [].concat(roleName);
    savePropertyMetadata(ROLE_META_KEY, roleName, target, propertyKey);
  };
}
```

### 2. 编写守卫

```typescript
import { Guard, IGuard, getPropertyMetadata } from '@midwayjs/core';
import { Context } from '@midwayjs/koa';
import { ROLE_META_KEY } from '../decorator/role.decorator';

@Guard()
export class AuthGuard implements IGuard<Context> {
  async canActivate(context: Context, supplierClz, methodName: string): Promise<boolean> {
    const roleNameList = getPropertyMetadata<string[]>(ROLE_META_KEY, supplierClz, methodName);
    if (roleNameList && roleNameList.length && context.user.role) {
      return roleNameList.includes(context.user.role);
    }
    return false;
  }
}
```

### 3. 在路由上使用

```typescript
import { Controller, Get } from '@midwayjs/core';
import { AuthGuard } from '../guard/auth.guard';

@UseGuard(AuthGuard)
@Controller('/user')
export class HomeController {
  @Role(['admin'])
  @Get('/getUserRoles')
  async getUserRoles() {
    // ...
  }
}
```
