# HTTP 请求 (Axios)

## 内置 HTTP 客户端

Midway 内置了简单的 HTTP 请求客户端，无需引入三方包。仅满足大部分前端接口数据获取，如需复杂功能请使用 axios、got 等。

### 简单方法形式

```typescript
import { makeHttpRequest } from '@midwayjs/core';

// 默认 GET，返回 Buffer
const result = await makeHttpRequest('http://127.1:7001/');

// GET + Query + JSON 返回
const result = await makeHttpRequest('http://127.1:7001/', {
  data: { a: 1, b: 2 },
  dataType: 'json',
});

// 指定方法
const result = await makeHttpRequest('http://127.1:7001/', {
  method: 'GET',
  dataType: 'json',
});

// 返回 text
const result = await makeHttpRequest('http://127.1:7001/', {
  method: 'GET',
  dataType: 'text',
});

// POST + JSON
const result = await makeHttpRequest('http://127.1:7001/', {
  method: 'POST',
  data: { a: 1, b: 2 },
  dataType: 'json',
  contentType: 'json',
});

// 超时设置
try {
  const result = await makeHttpRequest('http://127.1:7001/', {
    method: 'GET',
    dataType: 'text',
    timeout: 500,
  });
} catch (e) {
  // 超时报错
}
```

### 实例形式

```typescript
import { HttpClient } from '@midwayjs/core';

const httpclient = new HttpClient();
const result = await httpclient.request('http://127.1:7001/');

// 带参数
const result = await httpclient.request('http://127.1:7001/', {
  method: 'POST',
  data: { a: 1, b: 2 },
  dataType: 'json',
  contentType: 'json',
});

// 复用实例 + 默认 headers
const httpclient = new HttpClient({
  headers: { 'x-timeout': '5' },
  method: 'POST',
  timeout: 2000,
});
const result = await httpclient.request('http://127.1:7001/');
```

---

## Axios 组件

### 安装

```bash
$ npm i @midwayjs/axios@3 --save
```

### 引入组件

```typescript
import { Configuration } from '@midwayjs/core';
import * as axios from '@midwayjs/axios';
import { join } from 'path';

@Configuration({
  imports: [axios],
  importConfigs: [join(__dirname, 'config')],
})
export class MainConfiguration {}
```

### 使用默认实例

```typescript
import { HttpService } from '@midwayjs/axios';
import { Provide, Inject } from '@midwayjs/core';

@Provide()
export class UserService {
  @Inject()
  httpService: HttpService;

  async invoke() {
    const result = await this.httpService.get('https://api.example.com/data');
  }
}
```

可用 API（与 axios 一致）：

```
axios.request(config)
axios.get(url[, config])
axios.delete(url[, config])
axios.head(url[, config])
axios.options(url[, config])
axios.post(url[, data[, config]])
axios.put(url[, data[, config]])
axios.patch(url[, data[, config]])
axios.postForm(url[, data[, config]])
axios.putForm(url[, data[, config]])
axios.patchForm(url[, data[, config]])
```

### 配置默认实例

```typescript
// src/config/config.default.ts
export default {
  axios: {
    default: {
      // 所有实例复用的配置
    },
    clients: {
      default: {
        baseURL: 'https://api.example.com',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        timeout: 1000,
        withCredentials: false,
      },
    },
  },
};
```

### 创建多实例

```typescript
// config
export default {
  axios: {
    clients: {
      default: { /* 默认实例 */ },
      customAxios: { /* 自定义实例 */ },
    },
  },
};

// 使用
import { HttpServiceFactory, HttpService } from '@midwayjs/axios';
import { InjectClient } from '@midwayjs/core';

@Provide()
export class UserService {
  @InjectClient(HttpServiceFactory, 'customAxios')
  customAxios: HttpService;

  async invoke() {
    const result = await this.customAxios.get('https://api.example.com/data');
  }
}
```

### 配置拦截器

```typescript
// 默认实例拦截器
async onReady(container: IMidwayContainer) {
  const httpService = await container.getAsync(axios.HttpService);
  httpService.interceptors.request.use(
    config => {
      return config;
    },
    error => {
      return Promise.reject(error);
    }
  );
}

// 指定实例拦截器
async onReady(container: IMidwayContainer) {
  const httpServiceFactory = await container.getAsync(axios.HttpServiceFactory);
  const customAxios = httpServiceFactory.get('customAxios');
  customAxios.interceptors.request.use(
    config => { /* ... */ },
    error => { /* ... */ }
  );
}
```

### 扩展 AxiosRequestConfig 类型

```typescript
// interface.ts
import '@midwayjs/axios';

declare module '@midwayjs/axios/dist/interface' {
  interface AxiosRequestConfig {
    retryDelay?: number;
    retry?: number;
  }
}
```

### 直接使用原始 Axios

```typescript
import { Axios } from '@midwayjs/axios';

// Axios 是原始 axios 实例，可在非应用环境直接使用
const res = Axios.get('/some-url');
```
