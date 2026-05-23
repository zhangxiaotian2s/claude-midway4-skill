# 拦截器（AOP）

Midway 提供通用的方法拦截器（切面），可对任意 Class 方法做拦截。拦截器固定为单例，一般放在 `src/aspect` 目录。

## @Aspect 装饰器

```typescript
import { Aspect, IMethodAspect, JoinPoint } from '@midwayjs/core';

// 拦截单个 Class
@Aspect(HomeController)
export class ReportInfo implements IMethodAspect {
  async before(point: JoinPoint) {
    console.log('before home router run');
  }
}

// 拦截多个 Class（所有方法都会被拦截）
@Aspect([HomeController, APIController])
export class ReportInfo implements IMethodAspect {
  async before(point: JoinPoint) {}
}

// 拦截特定方法（第二个参数为方法名）
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async before(point: JoinPoint) {}
}
```

## IMethodAspect 接口

```typescript
export interface IMethodAspect {
  after?(joinPoint: JoinPoint, result: any, error: Error);
  afterReturn?(joinPoint: JoinPoint, result: any): any;
  afterThrow?(joinPoint: JoinPoint, error: Error): void;
  before?(joinPoint: JoinPoint): void;
  around?(joinPoint: JoinPoint): any;
}
```

### 执行顺序

```typescript
try {
  // before
  // around or invokeMethod
  // afterReturn
} catch(err) {
  // afterThrow
} finally {
  // after
}
```

### 各方法能力对比

| 方法 | 修改入参 | 调用原方法 | 获取返回值 | 修改返回值 | 获取错误 | 拦截并抛出错误 |
| --- | --- | --- | --- | --- | --- | --- |
| before | √ | √ |  |  |  |  |
| around | √ | √ | √ | √ | √ | √ |
| afterReturn |  |  | √ | √ |  |  |
| afterThrow |  |  |  |  | √ | √ |
| after |  |  | √ |  | √ |  |

## JoinPoint 接口

```typescript
export interface JoinPoint {
  methodName: string;   // 拦截到的方法名
  target: any;          // 方法调用时的实例
  args: any[];          // 原方法调用的参数
  proceed(...args: any[]): any;  // 原方法本身，只在 before 和 around 中存在
}
```

## 使用示例

### before - 修改入参

```typescript
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async before(point: JoinPoint) {
    console.log(point.args);  // 原始参数
    point.args = [1, 2];      // 修改入参
  }
}
```

### around - 包裹整个方法

```typescript
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async around(point: JoinPoint) {
    const result = await point.proceed(...point.args);  // 执行原方法
    return result + ' world';  // 修改返回值
  }
}
```

### afterReturn - 修改返回结果

```typescript
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async afterReturn(point: JoinPoint, result) {
    return result + ' world';
  }
}
```

### afterThrow - 拦截错误

```typescript
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async afterThrow(point: JoinPoint, error) {
    if (/not found/.test(error.message)) {
      throw new Error('another error');
    } else {
      console.error('got custom error');
    }
  }
}
```

### after - 最终处理

```typescript
@Aspect(HomeController, 'home')
export class ReportInfo implements IMethodAspect {
  async after(point: JoinPoint, result, error) {
    if (error) {
      console.error(error);
    } else {
      console.log(result);
    }
  }
}
```

## 异步/同步匹配

被拦截方法是异步的，拦截方法也应为异步；反之亦然。

```typescript
// 异步方法 → 异步拦截
async home() {}       → async before(point: JoinPoint) {}

// 同步方法 → 同步拦截
home() {}             → before(point: JoinPoint) {}
```
