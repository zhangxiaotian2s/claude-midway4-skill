# 路由和控制器

> 来源：https://www.midwayjs.org/docs/controller

## 基本用法

```typescript
import { Controller, Get, Post, Put, Del, Patch, Options, Head, All } from '@midwayjs/core';

@Controller('/')
export class HomeController {
  @Get('/')
  async home() {
    return 'Hello Midwayjs!';
  }
}
```

- `@Controller(prefix?)` — 声明控制器类，可选路由前缀。
- 路由方法装饰器：`@Get`、`@Post`、`@Put`、`@Del`、`@Patch`、`@Options`、`@Head`、`@All`。
- 路由方法均为 async 方法。

### 多路由绑定同一方法

```typescript
@Get('/')
@Get('/main')
async home() {
  return 'Hello Midwayjs!';
}
```

## 请求参数装饰器

```typescript
import { Query, Body, Param, Headers, Session, Queries, RequestPath, RequestIP } from '@midwayjs/core';
```

| 装饰器 | Express 对应 | Koa/EggJS 对应 |
| --- | --- | --- |
| `@Session(key?)` | req.session | ctx.session |
| `@Param(key?)` | req.params | ctx.params |
| `@Body(key?)` | req.body | ctx.request.body |
| `@Query(key?)` | req.query | ctx.query |
| `@Queries(key?)` | — | ctx.queries（数组聚合） |
| `@Headers(name?)` | req.headers | ctx.headers |
| `@RequestPath()` | req.baseUrl | ctx.path |
| `@RequestIP()` | req.ip | ctx.ip |

### Query

```typescript
// URL = /?id=1
@Get('/')
async getUser(@Query('id') id: string) { }    // id = '1'

@Get('/')
async getUser(@Query() queryData) { }         // { id: '1' }
```

### Body

```typescript
@Post('/')
async updateUser(@Body('uid') uid: string) { }     // 单个字段

@Post('/')
async updateUser(@Body() user: User) { }            // 整个 body 对象
```

### Router Params

```typescript
@Get('/:uid')
async getUser(@Param('uid') uid: string) { }
```

### Headers

```typescript
@Get('/:uid')
async getUser(@Headers('cache-control') cacheSetting: string) { }
```

### 组合使用

```typescript
@Post('/')
async updateUser(
  @Body() user: User,
  @Query('pageIdx') pageIdx: number,
) { }
```

### 自定义请求参数装饰器

```typescript
import { createRequestParamDecorator } from '@midwayjs/core';

export const Token = () => {
  return createRequestParamDecorator(ctx => {
    return ctx.headers.token;
  });
};

// 使用
export class UserController {
  async invoke(@Token() token: string) { }
}
```

## 请求参数类型转换

简单类型自动转换：

```typescript
@Get('/')
async getUser(@Query('id') id: number) { }     // 自动转为 number

@Get('/')
async getUser(@Query('id') id: boolean) { }    // 自动转为 boolean
```

复杂类型（Class）会自动转为实例：

```typescript
class UserDTO {
  name: string;
  getName() { return this.name; }
}

@Get('/')
async getUser(@Query() query: UserDTO) {
  query.getName();  // 可调用实例方法
}
```

不希望被转换时使用 interface。

## Cookie 和 Session

### Cookie

```typescript
@Controller('/')
export class HomeController {
  @Inject()
  ctx: Context;

  @Get('/')
  async home() {
    this.ctx.cookies.set('foo', 'bar', { encrypt: true });
    this.ctx.cookies.get('foo', { encrypt: true });
  }
}
```

### Session

```typescript
@Get('/')
async home() {
  const userId = this.ctx.session.userId;
  this.ctx.session.visited = (this.ctx.session.visited || 0) + 1;
  // 删除 session
  this.ctx.session = null;
}
```

## 文件上传

```typescript
import { File, Files, Fields } from '@midwayjs/core';

@Post('/upload')
async upload(@File() file, @Fields() fields) {
  // file: { filename, data, mimeType, fieldName }
  return file;
}

@Post('/upload2')
async upload2(@Files() files, @Fields() fields) {
  // files: [{ filename, data, mimeType, fieldName }, ...]
  return files;
}
```

`@File` 获取单个文件，`@Files` 获取多个文件，`@Fields` 获取非文件的表单字段。

## 设置 HTTP 响应

### 返回值

```typescript
@Get('/')
async home() {
  return 'Hello Midwayjs!';             // 字符串
  return { a: 1, b: 2 };               // JSON
  return '<html><h1>Hello</h1></html>'; // HTML
  return fs.createReadStream('./good.png'); // Stream
}
```

或使用 ctx API：

```typescript
this.ctx.body = 'Hello Midwayjs!';
```

### 状态码

```typescript
// 装饰器
@Get('/')
@HttpCode(201)
async home() { }

// API
this.ctx.status = 201;
```

### 响应头

```typescript
// 装饰器
@SetHeader('x-bbb', '123')
async home() { }

// 多个响应头
@SetHeader({ 'x-bbb': '123', 'x-ccc': '234' })
async home() { }

// API
this.ctx.set('x-bbb', '123');
```

### 重定向

```typescript
// 装饰器
@Redirect('/login_check')        // 默认 302
@Redirect('/login_check', 302)   // 指定状态码
async login() { }

// API
this.ctx.redirect('/login_check');
```

### 响应类型

```typescript
// 装饰器
@ContentType('html')
async login() { return '<body>hello</body>'; }

// API
this.ctx.type = 'html';
```

### 流式响应

```typescript
@Get('/')
async home() {
  this.ctx.status = 200;
  this.ctx.set('Transfer-Encoding', 'chunked');
  for (let i = 0; i < 100; i++) {
    await sleep(100);
    this.ctx.res.write('abc'.repeat(100));
  }
  this.ctx.res.end();
}
```

## 内部重定向（v3.12+）

仅支持 koa/egg，不修改浏览器 URL：

```typescript
@Get('/')
async home() {
  return this.ctx.forward('/api');
}

@Get('/api')
async api() {
  return 'abc';
}
```

规则：
- 保留原始路由所有参数（透传 ctx）
- 只能在相同 HTTP method 中重定向
- 不执行 Web Middleware 和守卫，但执行拦截器和参数装饰器

## 全局路由前缀

```typescript
// src/config/config.default.ts

// koa
export default {
  koa: { globalPrefix: '/v1' }
};

// egg
export default {
  egg: { globalPrefix: '/v1' }
};

// express
export default {
  express: { globalPrefix: '/v1' }
};
```

忽略全局前缀：

```typescript
// Controller 级别
@Controller('/api', { ignoreGlobalPrefix: true })
export class HomeController { }

// 路由级别
@Get('/bbc', { ignoreGlobalPrefix: true })
async homeSet2() { }
```

## 路由优先级

规则（优先级从高到低）：
1. 绝对路径 `/ab/cb/e` 最高
2. 星号只能出现在最后且在 `/` 后面，如 `/ab/cb/**`
3. 绝对路径优先于通配，如 `/abc/d` 优先于 `/abc/*`
4. 多个通配匹配时，最长规则优先
5. `/` 优先于 `/*`
6. 同权重时以编码加载顺序为准

> 简记："明确的路由优先级最高，长的路由优先级高，通配的优先级最低"。
