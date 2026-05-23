# Swagger (OpenAPI 3.0)

基于 OpenAPI 3.0.3 的 Swagger 组件。

## 安装

```bash
$ npm install @midwayjs/swagger@3 --save
$ npm install swagger-ui-dist --save-dev
```

## 引入组件

```typescript
import { Configuration } from '@midwayjs/core';
import * as swagger from '@midwayjs/swagger';

@Configuration({
  imports: [swagger],
})
export class MainConfiguration {}
```

限制环境启用：

```typescript
@Configuration({
  imports: [
    { component: swagger, enabledEnvironment: ['local'] },
  ],
})
export class MainConfiguration {}
```

## 访问地址

- UI: `http://127.0.0.1:7001/swagger-ui/index.html`
- JSON: `http://127.0.0.1:7001/swagger-ui/index.json`

路径可通过 `swaggerPath` 参数配置。

## 自动类型提取

组件会自动识别 `@Body()`、`@Query()`、`@Param()` 装饰器的类型。

```typescript
@Get('/')
async home(
  @Query('uid') uid: number,
  @Query('tid') tid: string,
  @Query('isBoolean') isBoolean: boolean,
) { }
```

## @ApiProperty 定义 Schema

```typescript
import { ApiProperty } from '@midwayjs/swagger';

export class CreateCatDto {
  @ApiProperty({ example: 'Kitty', description: 'The name of the Cat' })
  name: string;

  @ApiProperty({ example: 1, description: 'The age of the Cat' })
  age: number;

  @ApiProperty({ example: 'Maine Coon', description: 'The breed of the Cat' })
  breed: string;
}
```

### 基础类型

```typescript
// 字符串
@ApiProperty({ type: 'string' })
name: string;

// 布尔
@ApiProperty({ type: 'boolean', example: 'true' })
isPure: boolean;

// 数字
@ApiProperty({ type: 'number', example: '1' })
age: number;

// 整数 + format
@ApiProperty({ type: 'integer', format: 'int32' })
age: number;
```

### 数组类型

```typescript
@ApiProperty({
  type: 'array',
  items: { type: 'string' },
  example: ['1'],
})
breeds: string[];
```

### 枚举类型

```typescript
enum HelloWorld {
  One = 'One',
  Two = 'Two',
  Three = 'Three',
}

@ApiProperty({ enum: ['One', 'Two', 'Three'] })
hello: HelloWorld;
```

### 复杂对象类型

```typescript
export class CreateCatDto {
  @ApiProperty({ type: Cat })
  related: Cat;
}
```

### 复杂对象数组

```typescript
import { ApiProperty, getSchemaPath, ApiExtraModel } from '@midwayjs/swagger';

class Cat { /* ... */ }

@ApiExtraModel(Cat)
export class CreateCatDto {
  @ApiProperty({
    type: 'array',
    items: { $ref: getSchemaPath(Cat) },
  })
  relatedList: Cat[];
}
```

### 循环依赖

```typescript
class Photo {
  @ApiProperty({ type: () => Album })
  album: Album;
}
class Album {
  @ApiProperty({ type: () => Photo })
  photo: Photo;
}

// getSchemaPath 也可用
@ApiProperty({
  type: 'array',
  items: { $ref: () => getSchemaPath(Cat) },
})
relatedList: Cat[];
```

## 路由装饰器

### @ApiQuery

```typescript
// 自动识别 @Query
@Get('/get_user')
async getUser(@Query('name') name: string) { }

// 对象形式
export class UserDTO {
  @ApiProperty() name: string;
}

@Get('/get_user')
@ApiQuery({ name: 'query' })
async getUser(@Query() dto: UserDTO) { }
```

### @ApiBody

```typescript
@Post('/update_user')
async updateUser(@Body() dto: UserDTO) { }

// 覆盖 Body 类型
@ApiBody({ type: Cat })
async updateUser(@Body() dto: UserDTO) { }
```

### 文件上传

```typescript
import { ApiProperty, BodyContentType } from '@midwayjs/swagger';

export class CreateCatDto {
  @ApiProperty({
    type: 'array',
    items: { type: 'string', format: 'binary' },
  })
  files: any;
}

@Post('/test1')
@ApiBody({
  contentType: BodyContentType.Multipart,
  schema: { type: CreateCatDto },
})
async upload1(@Files() files, @Fields() fields) { }

// 单文件
@ApiProperty({ type: 'string', format: 'binary' })
file: any;
```

### @ApiHeader

```typescript
@ApiHeader({ name: 'x-test-one', description: 'this is test one' })
@Controller('/hello')
export class HelloController {}
```

### @ApiResponse

```typescript
@Get('/:id')
@ApiResponse({ status: 200, description: 'The found record', type: Cat })
findOne(@Param('id') id: string): Cat { }

// 快捷装饰器
@ApiOkResponse()
@ApiCreatedResponse()
@ApiBadRequestResponse()
@ApiUnauthorizedResponse()
@ApiNotFoundResponse()
@ApiForbiddenResponse()
// ... 等等
```

### @ApiExtension

```typescript
@ApiExtension('x-hello', { hello: 'world' })
```

### @ApiExtraModel

```typescript
@ApiExtraModel(TestExtraModel)
@Controller()
class HelloController {
  @ApiResponse({
    status: 200,
    content: {
      'application/json': {
        schema: { properties: { data: { '$ref': getSchemaPath(TestExtraModel) } } },
      },
    },
  })
  async create(@Body() dto: CreateCatDto) { }
}
```

## 泛型返回数据

```typescript
import { Type } from '@midwayjs/swagger';

type Res<T> = { code: number; message: string; data: T };

export function SuccessWrapper<T>(ResourceCls: Type<T>): Type<Res<T>> {
  class Successed {
    @ApiProperty({ description: '状态码' }) code: number;
    @ApiProperty({ description: '消息' }) message: string;
    @ApiProperty({ type: ResourceCls }) data: T;
  }
  return Successed;
}

// 使用
class ViewCat extends SuccessWrapper<Cat>(Cat) {}

@Get('/:id')
@ApiResponse({ status: 200, type: ViewCat })
async findOne(@Param('id') id: string): ViewCat { }
```

## 授权验证配置

```typescript
// src/config/config.default.ts
export default {
  swagger: {
    auth: { authType: 'basic' },
    // 或数组配置多个
    // auth: [
    //   { name: 'basicAuth1', authType: 'basic' },
    //   { name: 'bearerAuth2', authType: 'bearer' },
    // ],
  },
};
```

### basic

```typescript
// 配置
swagger: {
  auth: { name: 'BasicAuth', authType: 'basic', description: 'Basic Auth' },
}

// Controller
@ApiBasicAuth()  // 默认名称 'basic'
@Controller('/hello')
export class HelloController {}

// 如果 name 不是 'basic'，需显式指定
@ApiBasicAuth('BasicAuth')
```

### bearer

```typescript
// 配置
swagger: {
  auth: { name: 'BearerAuth', authType: 'bearer', description: 'Bearer Auth' },
}

// Controller
@ApiBearerAuth()  // 默认名称 'bearer'
@Controller('/hello')
export class HelloController {}

// 如果 name 不是 'bearer'，需显式指定
@ApiBearerAuth('BearerAuth')
```

### oauth2

```typescript
// 配置
swagger: {
  auth: {
    name: 'testOAuth2',
    authType: 'oauth2',
    flows: {
      implicit: {
        authorizationUrl: 'http://example.org/api/oauth/dialog',
        scopes: { 'write:pets': 'modify pets', 'read:pets': 'read pets' },
      },
      authorizationCode: {
        authorizationUrl: 'https://example.com/api/oauth/dialog',
        tokenUrl: 'https://example.com/api/oauth/token',
        scopes: { 'write:pets': 'modify pets', 'read:pets': 'read pets' },
      },
    },
  },
}

// Controller
@ApiOAuth2(['read:pets'])  // 默认名称 'oauth2'
@Controller('/hello')
export class HelloController {}

// 如果 name 不是 'oauth2'，需显式指定
@ApiOAuth2(['read:pets'], 'testOAuth2')
```

### cookie

```typescript
// 配置
swagger: {
  auth: { authType: 'cookie', securityName: 'testforcookie', cookieName: 'connect.sid' },
}

// Controller
@ApiCookieAuth()  // 默认名称 'cookie'
@Controller('/hello')
export class HelloController {}
```

### apikey

```typescript
// 配置
swagger: {
  auth: { name: 'x-api-key', authType: 'apikey', in: 'header', description: 'ApiKey Auth' },
}
```
