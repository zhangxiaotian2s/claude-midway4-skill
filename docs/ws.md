# WebSocket (@midwayjs/ws)

## 安装

```bash
npm i @midwayjs/ws@3 --save
```

## 引入框架

### 作为独立主框架

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as ws from '@midwayjs/ws';

@Configuration({
  imports: [ws],
})
export class MainConfiguration {
  async onReady() {}
}
```

### 附加在其他主框架下

```typescript
// src/configuration.ts
import { Configuration } from '@midwayjs/core';
import * as koa from '@midwayjs/koa';
import * as ws from '@midwayjs/ws';

@Configuration({
  imports: [koa, ws],
})
export class MainConfiguration {
  async onReady() {}
}
```

## 目录结构

```
.
├── src
│   ├── configuration.ts
│   ├── interface.ts
│   └── socket
│       └── hello.controller.ts
├── test
├── bootstrap.js
└── tsconfig.json
```

## 装饰器

### @WSController — 定义 WebSocket 服务

```typescript
import { WSController } from '@midwayjs/core';

@WSController()
export class HelloSocketController {}
```

### @OnWSConnection — 客户端连接事件

```typescript
import { WSController, OnWSConnection, Inject } from '@midwayjs/core';
import { Context } from '@midwayjs/ws';
import * as http from 'http';

@WSController()
export class HelloSocketController {

  @Inject()
  ctx: Context;

  @OnWSConnection()
  async onConnectionMethod(socket: Context, request: http.IncomingMessage) {
    console.log(`namespace / got a connection ${this.ctx.readyState}`);
  }
}
```

> `ctx` 等价于 WebSocket 实例。

### @OnWSMessage — 监听客户端消息

```typescript
import { WSController, OnWSMessage, Inject } from '@midwayjs/core';
import { Context } from '@midwayjs/ws';

@WSController()
export class HelloSocketController {

  @Inject()
  ctx: Context;

  @OnWSMessage('message')
  async gotMessage(data) {
    return { name: 'harry', result: parseInt(data) + 5 };
  }
}
```

### @WSBroadCast — 广播消息

```typescript
import { WSController, OnWSMessage, WSBroadCast, OnWSDisConnection, Inject } from '@midwayjs/core';
import { Context } from '@midwayjs/ws';

@WSController()
export class HelloSocketController {

  @Inject()
  ctx: Context;

  @OnWSMessage('message')
  @WSBroadCast()
  async gotMyMessage(data) {
    return { name: 'harry', result: parseInt(data) + 5 };
  }

  @OnWSDisConnection()
  async disconnect(id: number) {
    console.log('disconnect ' + id);
  }
}
```

### @OnWSDisConnection — 客户端断连事件

见上方示例。

## 获取 WebSocket Server 实例

```typescript
import { Controller, App } from '@midwayjs/core';
import { Application } from '@midwayjs/ws';

@Controller()
export class HomeController {

  @App('webSocket')
  wsApp: Application;
}
```

### 在其他 Controller/Service 中广播消息

```typescript
import { Controller, App } from '@midwayjs/core';
import { Application } from '@midwayjs/ws';

@Controller()
export class HomeController {

  @App('webSocket')
  wsApp: Application;

  async invoke() {
    this.wsApp.clients.forEach(ws => {
      // ws.send('something');
    });
  }
}
```

## 配置

### 基础配置

```typescript
// src/config/config.default
export default {
  webSocket: {
    port: 7001,
  },
}
```

### 与 Koa 等复用端口

```typescript
// src/config/config.default
export default {
  koa: {
    port: 7001,
  },
  webSocket: {
    // 不配置 port 即可复用 koa 的端口
  },
}
```

### 心跳检查

```typescript
// src/config/config.default
export default {
  webSocket: {
    enableServerHeartbeatCheck: true,
    serverHeartbeatInterval: 30000, // 默认 30000ms
  },
}
```

### 测试环境配置

```typescript
// src/config/config.unittest
export default {
  koa: {
    port: null, // 测试环境不启动 http 服务
  },
  webSocket: {
    port: 3000,
  },
}
```

### 配置项

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| port | number | 可选，ws 内部创建 HTTP 服务的端口。与 midway web 框架配合使用时不传 |
| server | httpServer | 可选，传递 port 时可指定已有的 webServer |

## 测试

### 基本测试

```typescript
import { createApp, close } from '@midwayjs/mock';
import { Framework } from '@midwayjs/koa';

describe('/test/index.test.ts', () => {
  it('should create app and test webSocket', async () => {
    const app = await createApp<Framework>();
    // ...
    await close(app);
  });
});
```

### 使用测试客户端

```typescript
import { createApp, close, createWebSocketClient } from '@midwayjs/mock';
import { sleep } from '@midwayjs/core';
import { once } from 'events';
import { Framework } from '@midwayjs/koa';

it('should test create websocket app', async () => {
  const app = await createApp<Framework>(process.cwd());
  const client = await createWebSocketClient(`ws://localhost:3000`);

  client.send(1);

  let gotEvent = once(client, 'message');
  let [data] = await gotEvent;

  expect(JSON.parse(data)).toEqual({
    name: 'harry',
    result: 6,
  });

  await sleep(1000);
  await client.close();
  await close(app);
});
```

## 客户端心跳监听

```typescript
import WebSocket from 'ws';

function heartbeat() {
  clearTimeout(this.pingTimeout);
  this.pingTimeout = setTimeout(() => {
    // 重连或者中止
  }, 30000 + 1000);
}

const client = new WebSocket('wss://websocket-echo.com/');
client.on('ping', heartbeat);
```
