# 自定义错误

## MidwayError

Midway 内置错误基类，扩展了标准 Error。

```typescript
import { MidwayError } from '@midwayjs/core';

export class MidwayError extends Error {
  // ...
}
```

### 属性

| 属性 | 说明 |
| --- | --- |
| name | 错误名（如 Error、TypeError），自定义错误中为类名 |
| message | 错误消息 |
| stack | 错误堆栈 |
| code | 自定义错误码 |
| cause | 错误来源 |

### 基本使用

```typescript
import { MidwayError } from '@midwayjs/core';

async findAll() {
  throw new MidwayError('my custom error');
}
```

## 自定义错误类

建议将异常统一定义到 `src/error` 目录。

```typescript
// src/error/custom.error.ts
import { MidwayError } from '@midwayjs/core';

export class CustomError extends MidwayError {
  constructor() {
    super('my custom error', 'CUSTOM_ERROR_CODE_10000');
  }
}
```

使用：

```typescript
import { CustomError } from './error/custom.error';

async findAll() {
  throw new CustomError();
}
```

## registerErrorCode - 注册错误码

框架提供的错误码注册机制，确保错误码不冲突。

```typescript
import { registerErrorCode } from '@midwayjs/core';

export const FrameworkErrorEnum = registerErrorCode('midway', {
  UNKNOWN: 10000,
  COMMON: 10001,
  PARAM_TYPE: 10002,
} as const);
```

### 参数

| 参数 | 说明 |
| --- | --- |
| 第一个参数 | 错误分组名（如 `'midway'`），同一应用内不应重复 |
| 第二个参数 | 错误枚举对象，错误名为 key，错误码为 value |

### 返回值

返回格式化后的枚举，格式为 `分组名_错误码`：

```typescript
FrameworkErrorEnum.UNKNOWN   // => 'MIDWAY_10000'
FrameworkErrorEnum.COMMON    // => 'MIDWAY_10001'
FrameworkErrorEnum.PARAM_TYPE // => 'MIDWAY_10002'
```

## 结合错误码使用

```typescript
export class MidwayParameterError extends MidwayError {
  constructor(message?: string) {
    super(message ?? 'Parameter type not match', FrameworkErrorEnum.PARAM_TYPE);
  }
}

// 业务中使用
async findAll(data) {
  if (!data.user) {
    throw new MidwayParameterError();
  }
}
```

输出效果：

```
MidwayParameterError: Parameter type not match
  at APIController.findAll (...)
  {
    code: 'MIDWAY_10002',
    cause: undefined,
  }
```
