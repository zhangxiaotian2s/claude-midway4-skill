# 重试机制

从 Midway v3.5.0 开始，支持方法自定义重试逻辑。

## retryWithAsync

异步方法重试包装。

```typescript
import { retryWithAsync } from '@midwayjs/core';

async function invoke(id) {
  // ...
}

async function someServiceMethod() {
  // 默认重试 2 次（最多执行 3 次）
  const invokeNew = retryWithAsync(invoke, 2);

  try {
    return await invokeNew(1);
  } catch (err) {
    // err
  }
}
```

包裹后的方法参数和返回值与原方法完全一致。成功时返回结果，超过重试次数则抛出 `MidwayRetryExceededMaxTimesError` 异常。

### 方法签名

```typescript
retryWithAsync(fn, retryCount?, options?)
```

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| fn | Function | - | 需要重试的异步函数 |
| retryCount | number | 1 | 额外重试次数（默认重试 1 次） |
| options | object | - | 配置选项 |

### options 参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| receiver | any | - | 绑定 this 指向（v3.5.1+） |
| retryInterval | number | - | 重试间隔（毫秒） |
| throwOriginError | boolean | false | 是否直接抛出原始错误 |

## retryWith

同步方法重试包装，参数与 `retryWithAsync` 几乎相同。

```typescript
import { retryWith } from '@midwayjs/core';
```

## 类中使用（this 指向）

v3.5.1 起支持 `receiver` 参数绑定 this：

```typescript
import { retryWithAsync } from '@midwayjs/core';

export class UserService {

  async getUserData(userId: string) {
    const getUserDataOrigin = retryWithAsync(
      this.getUserDataFromRemote,
      2,
      {
        receiver: this,  // 绑定 this 指向
      }
    );

    return getUserDataOrigin(userId);
  }

  async getUserDataFromRemote(userId: string) {
    // get data from remote
  }
}
```

如果没有 `receiver` 参数，需要手动 bind：

```typescript
const getUserDataOrigin = retryWithAsync(
  this.getUserDataFromRemote.bind(this) as typeof this.getUserDataFromRemote,
  2,
  {
    receiver: this,
  }
);
```

## 设置重试间隔

避免频繁重试对服务端造成压力：

```typescript
const invokeNew = retryWithAsync(invoke, 2, {
  retryInterval: 2000,  // 失败后 2s 再重试
});
```

## 错误处理

超过重试次数抛出 `MidwayRetryExceededMaxTimesError`：

```typescript
import { retryWithAsync, MidwayRetryExceededMaxTimesError } from '@midwayjs/core';

async function someServiceMethod() {
  const invokeNew = retryWithAsync(invoke, 2);

  try {
    return await invokeNew(1);
  } catch (err) {
    // err.name === 'MidwayRetryExceededMaxTimesError'
    // err.cause instanceof CustomError => true（原始错误）
  }
}
```

## 直接抛出原始错误

```typescript
const invokeNew = retryWithAsync(invoke, 2, {
  throwOriginError: true,  // 超过重试次数后直接抛出原始 Error
});
```
