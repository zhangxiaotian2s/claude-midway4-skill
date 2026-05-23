# 日志 (Logger v3)

Midway 提供统一的日志接入方式，通过 `@midwayjs/logger` 包导出。

功能：日志分级、按大小/时间自动切割、自定义输出格式、统一错误日志。

## 日志文件

| 文件 | 对应 Logger | 说明 |
| --- | --- | --- |
| `midway-core.log` | coreLogger | 框架、组件日志 |
| `midway-app.log` | appLogger | 业务日志（web 框架下为 `midway-web.log`） |
| `common-error.log` | 所有 Logger | 所有错误日志汇总 |

## 默认日志对象

| 日志 | 描述 | 常见使用 |
| --- | --- | --- |
| coreLogger | 框架/组件层面，输出到控制台 + `midway-core.log` + `common-error.log` | 框架和组件错误 |
| appLogger | 业务层面，输出到控制台 + `midway-app.log` + `common-error.log` | 业务日志 |
| 上下文日志 | 复用 appLogger 配置，增加上下文信息（如路由、请求方法） | 请求链路日志 |

## 使用日志

### 上下文日志

```typescript
ctx.logger.info('hello world');
ctx.logger.debug('debug info');
ctx.logger.warn('WARNNING!!!!');
ctx.logger.error(new Error('custom error'));
```

通过注入使用（等价于 `ctx.logger`）：

```typescript
import { Controller, Get, Inject } from '@midwayjs/core';
import { ILogger } from '@midwayjs/logger';

@Controller()
export class HelloController {
  @Inject() logger: ILogger;
  @Inject() ctx;

  @Get('/')
  async hello() {
    // this.logger === ctx.logger
  }
}
```

### 应用日志 (App Logger)

```typescript
import { Configuration, Logger } from '@midwayjs/core';
import { ILogger } from '@midwayjs/logger';

@Configuration()
export class MainConfiguration {
  @Logger() logger: ILogger;

  async onReady(container: IMidwayContainer) {
    this.logger.info('启动耗时 %d ms', Date.now() - start);
    this.logger.error(someErrorObj);
  }
}
```

### CoreLogger

```typescript
@Configuration()
export class MainConfiguration {
  @Logger('coreLogger') logger: ILogger;
}
```

## 输出方法

```typescript
logger.debug('debug info');
logger.info('启动耗时 %d ms', Date.now() - start);
logger.warn('warning!');
logger.error(new Error('my error'));
logger.write('abcdef');  // 原始格式输出
```

格式化占位符（基于 `util.format`）：
- `%s` 字符串
- `%d` 数字
- `%j` JSON

## 日志类型定义

```typescript
// 简单定义（@midwayjs/core）
import { ILogger } from '@midwayjs/core';

// 完整定义（@midwayjs/logger）
import { ILogger } from '@midwayjs/logger';
```

## 日志配置

### 基本配置结构

```typescript
// src/config/config.default.ts
export default {
  midwayLogger: {
    default: {
      // 全局配置
    },
    clients: {
      coreLogger: { /* ... */ },
      appLogger: { /* ... */ },
    },
  },
} as MidwayConfig;
```

### 默认 Transport

内置 `console`、`file`、`error`、`json` 四种 Transport，默认启用 `console`、`file`、`error`。

```typescript
export default {
  midwayLogger: {
    default: {
      transports: {
        console: { /* ... */ },
        file: { /* ... */ },
        error: { /* ... */ },
        // 关闭某个 transport
        // console: false,
      },
    },
  },
} as MidwayConfig;
```

### 配置日志等级

等级：`debug` < `info` < `warn` < `error`

- 开发环境（local/test/unittest）：`info`
- 服务器环境：coreLogger 为 `warn`，其他为 `info`

```typescript
export default {
  midwayLogger: {
    default: { level: 'info' },
    clients: {
      coreLogger: { level: 'warn' },
      appLogger: { level: 'warn' },
    },
  },
} as MidwayConfig;

// Transport 级别优先级更高
export default {
  midwayLogger: {
    default: {
      level: 'info',
      transports: {
        file: { level: 'warn' },
        console: { level: 'warn' },
      },
    },
  },
} as MidwayConfig;
```

### 配置日志根目录

- 本地：`${app.appDir}/logs/项目名`
- 服务器：`${HOME}/logs/项目名`（Linux/Mac）

```typescript
export default {
  midwayLogger: {
    default: {
      transports: {
        file: { dir: '/home/admin/logs' },
        error: { dir: '/home/admin/logs' },
      },
    },
  },
} as MidwayConfig;
```

### 配置日志切割

默认按天切割 + 超过 200M 自动切割。

```typescript
export default {
  midwayLogger: {
    default: {
      transports: {
        file: { maxSize: '100m' },
        error: { maxSize: '100m' },
      },
    },
  },
} as MidwayConfig;
```

### 配置日志清理

默认保留 7 天。

```typescript
export default {
  midwayLogger: {
    default: {
      transports: {
        file: { maxFiles: '3d' },  // 3 天
        error: { maxFiles: '3' },  // 最多 3 个文件
      },
    },
  },
} as MidwayConfig;
```

### 配置自定义日志

```typescript
export default {
  midwayLogger: {
    clients: {
      abcLogger: { fileLogName: 'abc.log' },
    },
  },
} as MidwayConfig;

// 获取
@Logger('abcLogger') logger: ILogger;
```

### 配置输出格式

```typescript
import { LoggerInfo } from '@midwayjs/logger';

export default {
  midwayLogger: {
    clients: {
      appLogger: {
        format: (info: LoggerInfo) => {
          return `${info.timestamp} ${info.LEVEL} ${info.pid} ${info.message}`;
        },
      },
    },
  },
} as MidwayConfig;
```

**info 对象属性：**

| 属性 | 描述 |
| --- | --- |
| timestamp | 时间戳 `YYYY-MM-DD HH:mm:ss,SSS` |
| level / LEVEL | 小写/大写日志等级 |
| pid | 进程 ID |
| message | 格式化后的消息 |
| args | 原始入参 |
| ctx | 上下文对象（ContextLogger） |

### 获取自定义上下文日志

```typescript
@Provide()
export class UserService {
  @Inject() ctx: Context;

  async getUser() {
    const customLogger = this.ctx.getLogger('customLogger');
    customLogger.info('hello world');
  }
}
```

### 配置上下文日志格式

```typescript
export default {
  midwayLogger: {
    clients: {
      customLogger: {
        contextFormat: info => {
          const ctx = info.ctx;
          return `${info.timestamp} ${info.LEVEL} ${info.pid} [${Date.now() - ctx.startTime}ms ${ctx.method}] ${info.message}`;
        },
      },
    },
  },
} as MidwayConfig;
```

### 配置延迟初始化

```typescript
export default {
  midwayLogger: {
    clients: {
      customLoggerB: { lazyLoad: true },
    },
  },
} as MidwayConfig;
```

### 配置关联日志

```typescript
export default {
  midwayLogger: {
    clients: {
      customLoggerA: { aliasName: 'customLoggerB' },
    },
  },
} as MidwayConfig;

// app.getLogger('customLoggerA') === app.getLogger('customLoggerB')
```

### 配置 JSON 输出

```typescript
export default {
  midwayLogger: {
    default: {
      transports: {
        file: false,
        json: { fileLogName: 'midway-app.json.log' },
      },
    },
  },
} as MidwayConfig;
```

## 自定义 Transport

### 继承 FileTransport

```typescript
import { FileTransport, isEnableLevel, LoggerLevel, LogMeta } from '@midwayjs/logger';

class CustomTransport extends FileTransport {
  log(level: LoggerLevel | false, meta: LogMeta, ...args) {
    if (!isEnableLevel(level, this.options.level)) return;
    let buf = this.format(level, meta, args) as string;
    buf += this.options.eol;
    // 自定义写入逻辑...
  }
}

// 注册
import { TransportManager } from '@midwayjs/logger';
TransportManager.set('custom', CustomTransport);
```

### 完全自定义 Transport

```typescript
import { Transport, ITransport, LoggerLevel, LogMeta } from '@midwayjs/logger';

class CustomTransport extends Transport<CustomOptions> implements ITransport {
  log(level: LoggerLevel | false, meta: LogMeta, ...args) {
    let msg = this.format(level, meta, args) as string;
    remoteSdk.send(msg).catch(err => console.error(err));
  }
}
```

## 动态 API

```typescript
// 获取日志对象
const coreLogger = app.getLogger('coreLogger');
const contextLogger = ctx.getLogger();
const customAContextLogger = ctx.getLogger('customA');

// 通过 MidwayLoggerService
import { MidwayLoggerService } from '@midwayjs/core';

@Provide()
export class MainConfiguration {
  @Inject() loggerService: MidwayLoggerService;
  @Inject() ctx: Context;

  async getUser() {
    const customLogger = this.loggerService.getLogger('customLogger');
    const customContextLogger = this.loggerService.createContextLogger(this.ctx, customLogger);
  }
}
```
