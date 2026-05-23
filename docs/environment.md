# 运行环境

> 来源：https://www.midwayjs.org/docs/environment

## 指定运行环境

Midway 优先使用 `MIDWAY_SERVER_ENV`，`NODE_ENV` 为第二优先级：

```bash
# 第一优先级
MIDWAY_SERVER_ENV=prod npm start

# 第二优先级
NODE_ENV=local npm start
```

Windows 环境使用 cross-env：

```bash
cross-env MIDWAY_SERVER_ENV=prod npm start
cross-env NODE_ENV=local npm start
```

## 代码中获取环境

通过 `app.getEnv()` 获取：

```typescript
import { Application } from '@midwayjs/koa';

// MIDWAY_SERVER_ENV=prod

@Provide()
export class UserService {
  @App()
  app: Application;

  async invoke() {
    console.log(this.app.getEnv()); // prod
  }
}
```

> 如果 `NODE_ENV` 和 `MIDWAY_SERVER_ENV` 都未赋值，`getEnv()` 默认返回 `prod`。

**注意**：不要直接通过 `process.env.NODE_ENV` 或 `process.env.MIDWAY_SERVER_ENV` 获取环境，这两个值可能为空，且 Midway 不会反向设置。请始终使用 `app.getEnv()`。

## 常见的环境变量值

| 值 | 说明 |
| --- | --- |
| `local` | 本地开发环境 |
| `dev` / `daily` / `development` | 日常开发环境 |
| `pre` / `prepub` | 预生产环境 |
| `prod` / `production` | 生产环境 |
| `test` / `unittest` | 单元测试环境 |
| `benchmark` | 性能测试环境 |

## 依赖注入容器中获取环境

Midway 默认初始化了 `EnvironmentService` 服务，在整个生命周期中持续可用。可在容器中通过依赖注入获取。
