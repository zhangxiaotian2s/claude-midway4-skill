# 多环境配置

> 来源：https://www.midwayjs.org/docs/env_config

## 配置文件目录

```
src/config/
  ├── config.default.ts    # 默认配置，所有环境加载
  ├── config.prod.ts       # 生产环境
  ├── config.unittest.ts   # 单元测试环境
  └── config.local.ts      # 本地开发环境
```

文件名约定：`config.{环境}.ts`，`config.default.ts` 为默认配置，所有环境都会加载。

## 对象形式导出（推荐）

```typescript
// src/config/config.default.ts
import { MidwayConfig } from '@midwayjs/core';

export default {
  keys: '1639994056460_8009',
  koa: {
    port: 7001,
  },
} as MidwayConfig;
```

## 函数形式导出

```typescript
// src/config/config.default.ts
import { MidwayAppInfo, MidwayConfig } from '@midwayjs/core';

export default (appInfo: MidwayAppInfo): MidwayConfig => {
  return {
    keys: '1639994056460_8009',
    koa: {
      port: 7001,
    },
    view: {
      root: path.join(appInfo.appDir, 'view'),
    },
  };
}
```

**MidwayAppInfo 属性：**

| 属性 | 说明 |
| --- | --- |
| `pkg` | package.json 内容 |
| `name` | 应用名，同 pkg.name |
| `baseDir` | 应用代码的 src（开发）或 dist（上线）目录 |
| `appDir` | 应用代码的目录 |
| `HOME` | 用户目录 |
| `root` | 应用根目录，local/unittest 为 baseDir，其他为 HOME |

## 在 configuration.ts 中加载配置

### 对象形式加载（主推方式，ESM 兼容）

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as DefaultConfig from './config/config.default';
import * as LocalConfig from './config/config.local';

@Configuration({
  importConfigs: [
    {
      default: DefaultConfig,
      local: LocalConfig,
    }
  ]
})
export class MainConfiguration {}
```

每个环境的配置文件必须显式指定，框架根据运行环境自动合并。

### 指定目录加载

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import { join } from 'path';

@Configuration({
  importConfigs: [
    join(__dirname, './config/'),
  ]
})
export class MainConfiguration {}
```

### 指定特定文件

```typescript
import { Configuration } from '@midwayjs/core';
import { join } from 'path';

@Configuration({
  importConfigs: [
    join(__dirname, './config/config.default'),
    join(__dirname, './config/config.local'),
    join(__dirname, './config/custom.local'),  // 自定义命名，中间部分带环境即可
  ]
})
export class MainConfiguration {}
```

## 配置加载顺序

以 prod 环境为例，后加载的覆盖同名配置：

```
-> 组件 config.default.ts
-> 应用 config.default.ts
-> 组件 config.prod.ts
-> 应用 config.prod.ts
```

## 配置合并规则

| 环境的值 | 读取的配置文件 |
| --- | --- |
| `prod` | `*.default.ts` + `*.prod.ts` |
| `production` | `*.default.ts` + `*.production.ts` + `*.prod.ts` |
| `unittest` | `*.default.ts` + `*.unittest.ts` |
| `test` | `*.default.ts` + `*.test.ts` + `*.unittest.ts` |

其他环境均为 `*.default.ts` + `*.{当前环境}.ts`。

合并使用 extend2 深度拷贝，**数组直接覆盖而非合并**：

```typescript
const a = { arr: [1, 2] };
const b = { arr: [3] };
extend(true, a, b);
// => { arr: [3] }
```

## 获取配置 — @Config 装饰器

### 单个配置值

```typescript
import { Config } from '@midwayjs/core';

export class IndexHandler {
  @Config('userService')
  userConfig;

  async handler() {
    console.log(this.userConfig); // { appname: 'test' }
  }
}
```

### 深层级别配置值

```typescript
import { Config } from '@midwayjs/core';

export class IndexHandler {
  @Config('userService.appname.test.data')
  data;

  async handler() {
    console.log(this.data); // xxx
  }
}
```

### 整个配置对象

```typescript
import { Config, ALL } from '@midwayjs/core';

export class IndexHandler {
  @Config(ALL)
  allConfig;

  async handler() {
    console.log(this.allConfig);
  }
}
```

## 修改配置

### 生命周期中修改 — onConfigLoad

```typescript
// src/configuration.ts
import { Configuration, IMidwayContainer } from '@midwayjs/core';
import { join } from 'path';

@Configuration({
  importConfigs: [
    join(__dirname, './config/'),
  ]
})
export class MainConfiguration {
  async onConfigLoad(container: IMidwayContainer) {
    // 异步获取远端配置，返回值会和全局 config 合并
    const remoteConfigService = await container.getAsync(RemoteConfigService);
    const remoteConfig = await remoteConfigService.getData();
    return remoteConfig;
  }
}
```

### 启动时修改 — Bootstrap.configure

```typescript
// bootstrap.js
const { Bootstrap } = require('@midwayjs/bootstrap');

// 按环境区分（数组形式）
Bootstrap
  .configure({
    globalConfig: [
      {
        default: { abc: '123' },
        unittest: { abc: '321' },
      }
    ]
  })
  .run();

// 直接覆盖（对象形式）
Bootstrap
  .configure({
    globalConfig: { abc: 'text' }
  })
  .run();
```

## 环境变量与配置

```bash
npm i dotenv --save
```

```
# .env
OSS_SECRET=12345
OSS_ACCESSKEY=54321
```

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as dotenv from 'dotenv';

dotenv.config();

@Configuration({ /* ... */ })
export class MainConfiguration {}
```

```typescript
// src/config/config.default.ts
export const oss = {
  accessKey: process.env.OSS_ACCESSKEY,  // 54321
  secret: process.env.OSS_SECRET,         // 12345
};
```

## 常见错误

### 1. 在 constructor 中获取 @Config 注入值

constructor 中获取为 `undefined`，应使用 `@Init` 装饰器：

```typescript
@Provide()
export class UserService {
  @Config('redisConfig')
  redisConfig;

  constructor() {
    console.log(this.redisConfig); // undefined
  }

  @Init()
  async initMethod() {
    console.log(this.redisConfig); // has value
  }
}
```

### 2. 回调和导出写法混用 — 错误

```typescript
// 错误：export const 定义的值会被忽略
export default (appInfo) => {
  const config = {};
  return config;
};
export const keys = '12345';
```

### 3. export default 和 export const 混用 — 错误

```typescript
// 错误：位于后面的配置会被忽略
export default { keys: '12345' };
export const anotherKey = '54321';
```

### 4. export= 和其他混用 — 错误

```typescript
// 错误：export= 的值会被忽略
export = { a: 1 };
export const b = 2;
```
