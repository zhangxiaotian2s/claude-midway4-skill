# 创建第一个应用

## 技术选型

| 技术选型 | 描述 |
| --- | --- |
| 纯 Node.js 项目 | Midway 传统项目，以 `@midwayjs/koa` 为代表，采用**依赖注入 + Class** 技术栈 |
| Serverless 项目 | 以 `@midwayjs/faas` 为代表，轻量接入不同 Serverless 平台 |
| 一体化项目 | 以 `@midwayjs/hooks` 为代表，使用**函数式**编码范式 |

## 快速初始化

```bash
$ npm init midway@latest -y
```

选择 `koa-v3` 脚手架。

### 目录结构

```
.
├── src                            # 项目源码
│   └── controller                 # Web Controller 目录
│       └── home.controller.ts
├── test                           # 测试目录
├── package.json
└── tsconfig.json
```

## 开发习惯（src 下常用目录）

| 目录 | 用途 |
| --- | --- |
| `controller` | Web Controller |
| `middleware` | 中间件 |
| `filter` | 过滤器 |
| `aspect` | 拦截器 |
| `service` | 服务逻辑 |
| `entity` / `model` | 数据库实体 |
| `config` | 业务配置 |
| `decorator` | 自定义装饰器 |
| `interface.ts` | TS 定义文件 |

## Web 框架选择

| 名称 | 描述 |
| --- | --- |
| `@midwayjs/koa` | **默认**，Koa 框架，支持异步中间件 |
| `@midwayjs/web` | Egg.js，包含默认插件 |
| `@midwayjs/express` | Express 框架 |

## 启动项目

```bash
$ npm run dev
$ open http://localhost:7001
```

修改端口（使用 mwtsc）：

```json
"scripts": {
  "dev": "cross-env NODE_ENV=local mwtsc --watch --run @midwayjs/mock/app.js --port 6001"
}
```
