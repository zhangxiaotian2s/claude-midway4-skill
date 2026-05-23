# 管道

管道是参数装饰器的内部机制，在参数装饰器逻辑之后执行自定义代码，主要用于：
- 数据校验
- 参数转换

## 组件提供的管道

`@midwayjs/validate` 默认提供验证管道，启用组件即可使用。

```typescript
@Controller('/api/user')
export class HomeController {
  @Post('/')
  async updateUser(@Body() user: UserDTO) {
    // ...
  }
}
```

`@Body` 装饰器已自动注册 `ValidatePipe`，如果 `UserDTO` 经过 `@Rule` 装饰器修饰，会自动校验并转换。

基础类型可通过数据转换管道校验和转换：

```typescript
import { ParseIntPipe } from '@midwayjs/validate';

@Controller('/api/user')
export class HomeController {
  @Post('/update_age')
  async updateAge(@Body('age', [ParseIntPipe]) age: number) {
    // ...
  }
}
```

还提供 `ParseBoolPipe`、`ParseFloatPipe` 等管道。

## 自定义管道

管道是实现 `PipeTransform` 接口的类，放在 `src/pipe` 目录。

```typescript
// src/pipe/validate.pipe.ts
import { Pipe, PipeTransform, TransformOptions } from '@midwayjs/core';

@Pipe()
export class ValidatePipe implements PipeTransform<T, R> {
  transform(value: T, options: TransformOptions): R {
    return value;
  }
}
```

### PipeTransform 接口

`PipeTransform<T, R>` 泛型接口，`T` 为输入类型，`R` 为返回类型。必须实现 `transform()` 方法：

**参数说明：**

- `value` - 当前处理的参数值
- `options` - 当前处理的选项

```typescript
export TransformOptions<OriginType = unknown> {
  metaType: TSDesignType<OriginType>;   // TS 元数据类型解析对象（name, originDesign, isBaseType）
  metadata: Record<string, any>;        // 参数装饰器的元数据对象
  target: any;                          // 当前装饰的实例本身
  methodName: string;                   // 当前参数装饰器装饰的方法名
}
```

## 绑定管道

管道必须依附在参数装饰器上使用。通过 `createCustomParamDecorator` 的第三个参数传入 `pipes` 属性：

```typescript
import { PipeUnionTransform, createCustomParamDecorator } from '@midwayjs/core';

function RegValid(reg: RegExp, pipe: PipeUnionTransform) {
  return createCustomParamDecorator('reg-valid', {
    reg,
  }, {
    pipes: [pipe]
  });
}
```

使用示例：

```typescript
@Pipe()
export class CutPipe implements PipeTransform {
  transform(value: number, options: TransformOptions): string {
    return String(value).slice(5);
  }
}

class UserService {
  async invoke(@RegValid(/\d{11}/, CutPipe) phoneNumber: string) {
    return phoneNumber;
  }
}

// invoke(13712345678) => '345678'
```

## 默认绑定的管道

通过 `decoratorService.registerParameterPipes` 向某种参数装饰器隐式注册管道：

```typescript
@Configuration({
  // ...
})
export class MainConfiguration {
  @Inject()
  decoratorService: MidwayDecoratorService;

  async onReady(container: IMidwayContainer) {
    this.decoratorService.registerParameterPipes('reg-valid', [
      CutPipe,
    ]);
  }
}
```

隐式注册的管道会在显式传入的管道之前默认执行。注册后即使不传递管道参数，也会自动执行。
