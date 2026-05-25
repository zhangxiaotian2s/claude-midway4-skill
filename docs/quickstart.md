# 创建第一个应用

> 来源：https://www.midwayjs.org/docs/quickstart

## 技术选型

Midway 有多套技术方案可以选择，我们以部署的方式来做区分：

| 技术选型 | 描述 |
| --- | --- |
| 纯 Node.js 项目 | Midway 传统项目，纯 Node.js 研发，以 `@midwayjs/koa` 为代表的模块，最完整的支持后端项目，采用**依赖注入 + Class** 为技术栈。 |
| Serverless 项目 | Midway 为 Serverless 场景单独开发的技术栈，以 `@midwayjs/faas` 为代表的模块，使用轻量的方式接入不同的 Serverless 平台。 |
| 一体化项目 | Midway 创新技术方案，采用前后端一体化开发方式，节省前后端联调时间，以 `@midwayjs/hooks` 为代表的模块，使用**函数式**为主要编码范式。 |

本章节及后续的文档将以**纯 Node.js 项目**作为基础示例。

## 快速初始化

使用 `npm init midway` 查看完整的脚手架列表，选中某个项目后，Midway 会自动创建示例目录，代码，以及安装依赖。

```bash
$ npm init midway@latest -y
```

针对 v3 项目，请选择 `koa-v3`。

示例将创建一个类似下面的目录结构：

```
➜  my_midway_app tree
.
├── src                            ## midway 项目源码
│   └── controller                 ## Web Controller 目录
│       └── home.controller.ts
├── test
├── package.json
└── tsconfig.json
```

整个项目包括了一些最基本的文件和目录：

- `src` 整个 Midway 项目的源码目录，你之后所有的开发源码都将存放于此
- `test` 项目的测试目录，之后所有的代码测试文件都在这里
- `package.json` Node.js 项目基础的包管理配置文件
- `tsconfig.json` TypeScript 编译配置文件

## 开发习惯

Midway 对目录没有特别的限制，但是我们会遵守一些简单的开发习惯，将一部分常用的文件进行归类，放到一些默认的文件夹中。

以下 ts 源码文件夹均在 `src` 目录下：

| 目录 | 用途 |
| --- | --- |
| `controller` | Web Controller 目录 |
| `middleware` | 中间件目录 |
| `filter` | 过滤器目录 |
| `aspect` | 拦截器 |
| `service` | 服务逻辑目录 |
| `entity` / `model` | 数据库实体目录 |
| `config` | 业务的配置目录 |
| `decorator` | 自定义装饰器目录 |
| `interface.ts` | 业务的 ts 定义文件 |

## Web 框架选择

Midway 设计之初就可以兼容多种上层框架，比如常见的 `Express`、`Koa` 和 `EggJS`。从 v3 开始，使用 Koa 来做基础示例的演示。

| 名称 | 描述 |
| --- | --- |
| `@midwayjs/koa` | **默认**，Koa 是一个 Express 的替代框架，它默认支持了异步中间件等能力，是第二大通用的 Node.js Web 框架。 |
| `@midwayjs/web` | Egg.js 是国内相对常用的 Web 框架，包含一些默认插件。 |
| `@midwayjs/express` | Express 是一个众所周知的 node.js 简约 Web 框架，拥有大量社区资源。 |

## 启动项目

```bash
$ npm run dev
$ open http://localhost:7001
```

Midway 会启动 HTTP 服务器，打开浏览器，访问 `http://127.0.0.1:7001`，浏览器会打印出 `Hello midwayjs!` 的信息。

如果需要修改开发的启动端口，可以在 `package.json` 的 scripts 段落里修改，如修改为 6001：

使用 mwtsc：

```json
"scripts": {
  "dev": "cross-env NODE_ENV=local mwtsc --watch --run @midwayjs/mock/app.js --port 6001",
}
```

使用 @midwayjs/cli：

```json
"scripts": {
  "dev": "cross-env NODE_ENV=local midway-bin dev --ts --port=6001",
}
```

## 常见问题

### Windows eslint 报错

Windows 可能会碰到 eslint 报错的问题，请关注 windows 下换行问题。
