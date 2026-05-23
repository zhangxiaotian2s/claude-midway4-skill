# 参数校验 (Validation)

从 `v4.0.0` 起，`@midwayjs/validation` 作为 `@midwayjs/validate` 的升级替代方案推出，支持 joi/zod/class-validator 多种验证器。

## 安装

```bash
$ npm i @midwayjs/validation@4 --save
$ npm i @midwayjs/validation-joi@4 --save
$ npm i joi --save
```

## 引入组件

```typescript
import { Configuration } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import * as validation from '@midwayjs/validation';

@Configuration({
  imports: [koa, validation],
})
export class MainConfiguration {}
```

## 配置验证器

```typescript
// src/config/config.default.ts
import joi from '@midwayjs/validation-joi';

export default {
  validation: {
    validators: { joi },
    defaultValidator: 'joi',
  },
};
```

## 使用 @Rule 装饰器定义 DTO

```typescript
import { Rule } from '@midwayjs/validation';
import * as Joi from 'joi';

export class UserDTO {
  @Rule(Joi.number().required())
  id: number;

  @Rule(Joi.string().required())
  firstName: string;

  @Rule(Joi.string().max(10))
  lastName: string;

  @Rule(Joi.number().max(60))
  age: number;
}
```

## 在 Controller 中使用

```typescript
import { Controller, Post, Body } from '@midwayjs/core';
import { UserDTO } from './dto/user';

@Controller('/api/user')
export class HomeController {
  @Post('/')
  async updateUser(@Body() user: UserDTO) {
    // 自动校验 + 类型转换
    // typeof user.id === 'number'
  }
}
```

## @Validate 装饰器配置

```typescript
import { Validate } from '@midwayjs/validation';

@Controller('/api/user')
export class HomeController {
  @Post('/')
  @Validate({ errorStatus: 422 })
  async updateUser(@Body() user: UserDTO) {
    // ...
  }
}
```

**@Validate 配置项：**

| 配置项 | 类型 | 描述 |
| --- | --- | --- |
| errorStatus | number | 校验出错时的 HTTP 状态码，默认 422 |
| locale | string | 校验错误文本语言，默认 `en_US` |
| throwValidateError | boolean | 是否抛出校验错误，默认 `true` |
| defaultValidator | string | 设置默认验证器 |

## 校验结果结构

```typescript
interface ValidateResult {
  status: boolean;
  error?: any;
  errors?: any[];
  message?: string;
  messages?: string[];
  extra?: any;
}
```

## @Valid 装饰器（非 DTO 参数）

```typescript
// Joi
import { Valid } from '@midwayjs/validation';
import * as Joi from 'joi';

@Controller('/api/user')
export class HomeController {
  @Get('/')
  async getUser(@Valid(Joi.number().required()) @Query('id') id: number) {
    // ...
  }
}

// Zod
import { z } from 'zod';

@Controller('/api/user')
export class HomeController {
  @Get('/')
  async getUser(@Valid(z.number().min(1)) @Query('id') id: number) {
    // ...
  }
}

// 非 Web 场景
@Provide()
export class UserService {
  async updateUser(@Valid() user: UserDTO) {
    // ...
  }
}
```

## 管道 (Pipe)

```typescript
import { ParseIntPipe, ParseFloatPipe, ParseBoolPipe, DefaultValuePipe } from '@midwayjs/validation';

@Controller('/api/user')
export class HomeController {
  @Post('/update_age')
  async updateAge(@Body('age', [ParseIntPipe]) age: number) {
    // 字符串 -> 数字
  }
}

// DefaultValuePipe 用法
async update(@Body('nickName', [new DefaultValuePipe('anonymous')]) nickName: string) {
  // undefined => 'anonymous'
}
```

**内置管道：**
- `ParseIntPipe` — 转为整数
- `ParseFloatPipe` — 转为浮点数
- `ParseBoolPipe` — 转为布尔值
- `DefaultValuePipe` — 设置默认值

## 自定义管道

```typescript
import { Pipe } from '@midwayjs/core';
import { ParsePipe } from '@midwayjs/validation';
import * as Joi from 'joi';

@Pipe()
export class ParseIntPipe extends ParsePipe {
  getSchema() {
    return Joi.number().integer().required();
  }
}
```

## 常见 Joi 校验写法

```typescript
Joi.number().required();
Joi.string().empty('');
Joi.number().max(10).min(1);
Joi.number().greater(10).less(50);
Joi.string().max(10).min(5);
Joi.string().length(20);
Joi.string().pattern(/^[abc]+$/);
Joi.object().length(5);
Joi.array().items(Joi.string());
Joi.array().max(10).min(10).length(10);
Joi.string().allow('');
Joi.string().valid(...Object.values(SomeEnum));
```

## 级联校验（嵌套对象）

```typescript
import { Rule, getSchema } from '@midwayjs/validation';
import * as Joi from 'joi';

export class SchoolDTO {
  @Rule(Joi.string().required())
  name: string;

  @Rule(Joi.string())
  address: string;
}

export class UserDTO {
  @Rule(Joi.number().required())
  id: number;

  // 复杂对象 — 使用箭头函数延迟引用
  @Rule(() => getSchema(SchoolDTO).required())
  school: SchoolDTO;

  // 对象数组
  @Rule(() => Joi.array().items(getSchema(SchoolDTO)).required())
  schoolList: SchoolDTO[];
}
```
