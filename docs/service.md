# 服务和注入

> 来源：https://www.midwayjs.org/docs/service

## 创建服务

服务文件一般放在 `src/service` 目录，使用 `@Provide` 装饰器注册。

```typescript
// src/service/user.ts
import { Provide } from '@midwayjs/core';

@Provide()
export class UserService {
  async getUser(id: number) {
    return {
      id,
      name: 'Harry',
      age: 18,
    };
  }
}
```

带类型定义：

```typescript
import { Provide } from '@midwayjs/core';
import { User } from '../interface';

@Provide()
export class UserService {
  async getUser(id: number): Promise<User> {
    return {
      id,
      name: 'Harry',
      age: 18,
    };
  }
}
```

## 使用服务（注入到 Controller）

```typescript
import { Inject, Controller, Get, Query } from '@midwayjs/core';
import { UserService } from '../service/user';

@Controller('/api/user')
export class APIController {
  @Inject()
  userService: UserService;

  @Get('/')
  async getUser(@Query('id') uid) {
    const user = await this.userService.getUser(uid);
    return { success: true, message: 'OK', data: user };
  }
}
```

## 注入行为规则

三步流程：
1. `@Provide` 装饰器暴露服务
2. `@Inject` 装饰器注入服务
3. 调用注入的服务方法

### `@Provide` 的作用
- 将 Class 交给依赖注入容器托管，自动实例化
- 可被容器中的其他 Class 注入

### `@Inject` 的作用
- 在依赖注入容器中查找对应的属性名，赋值为实例化对象

### 注意

- `@Inject` 的类中必须有对应的 `@Provide` 才会生效
- `@Provide` 和 `@Inject` 成对出现，通过冒号后的类名关联
- `@Controller` 已包含 `@Provide` 的能力，可省略

```typescript
// 完整写法
@Provide()
@Controller('/api/user')
export class APIController {
  @Inject()
  userService: UserService;
}
```
