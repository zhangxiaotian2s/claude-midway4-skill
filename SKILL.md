# Midway 4.0 智能文档路由

当用户在 Midway 项目中开发时，根据关键词匹配，按需加载对应的文档内容。

## 工作规则

1. **使用官方脚手架创建项目** — 当用户要求创建 Midway 项目时，不要自行生成文件，执行 `npm init midway@latest -y`，让用户自行选择模板（用户常用 `koa-v4`）
2. **使用 pnpm 安装依赖** — Midway 项目中所有依赖安装/添加统一使用 pnpm（如 `pnpm add`、`pnpm install`），不使用 npm 或 yarn
3. **本地优先** — 匹配到关键词后，先检查 `docs/` 目录下是否有对应的 `.md` 文件，有则直接 Read
4. **联网补充** — 本地没有的模块，根据下方 URL 索引联网抓取官方文档
5. **不要猜测 API** — 如果文档没覆盖到，主动告诉用户"这个模块我没有本地文档，我去查一下官方文档"，然后联网获取
6. **多文档命中** — 当关键词命中多个文档时（如"请求拦截"同时匹配 middleware 和 guard），全部加载，不要只取第一个
7. **包名精确匹配** — 用户提到 `@midwayjs/xxx` 包名时（如 `@midwayjs/koa`、`@midwayjs/typeorm`），优先按包名精确匹配对应文档
8. **回退链路** — 关键词匹配 → 本地 docs/ → SKILL.md 底部联网 URL 索引 → midwayjs.org 搜索

## 关键词 → 文档映射

### 核心基础

| 关键词 | 文档 |
|--------|------|
| 项目结构、创建项目、初始化、起步、入门、quickstart、目录结构、启动命令、npm run dev、开发习惯、脚手架、koa-v4、koa-v3、mwtsc、tscompile、目录约定、一体化、faas、hooks、@midwayjs/koa、@midwayjs/web、@midwayjs/express | `docs/quickstart.md` |
| 依赖注入、IoC、容器、@Inject、@Provide、@Scope、@Init、@Destroy、作用域、Singleton、Request、Prototype、注入方式、@Config、registerObject、ApplicationContext、getAsync、动态注入、providerWrapper、allowDowngrade、降级、getInstanceScope、registerObject、getAsync、getCurrentApplicationContext、getCurrentMainFramework、getCurrentMainApp、IMidwayContainer、REQUEST_OBJ_CTX_KEY、动态函数注入、工厂方法、扫描配置、ignore | `docs/container.md` |
| 路由、Controller、控制器、@Controller、@Get、@Post、@Put、@Delete、@Patch、@Options、@Head、@All、@Query、@Body、@Param、@Headers、@Session、@Files、@Fields、参数装饰器、路由装饰器、URL 参数、请求体、查询参数、REST、状态码、重定向、响应头、ContentType、流式响应、@Del、@Queries、@RequestPath、@RequestIP、Cookie、ctx.cookies、Session、ctx.session、forward、内部重定向、globalPrefix、路由优先级、@HttpCode、@SetHeader、@ContentType、@Redirect、SSE、createRequestParamDecorator、请求参数类型转换、DTO 转换 | `docs/controller.md` |
| Service、服务层、业务逻辑、@Provide、服务注入 | `docs/service.md` |
| 中间件、Middleware、@Middleware、IMiddleware、useMiddleware、请求拦截、预处理、后处理、createMiddleware、insertFirst、insertLast、insertAfter、insertBefore、洋葱圈、函数中间件、社区中间件、useMiddleware、getMiddleware、getNames、match、ignore | `docs/middleware.md` |
| 装饰器、Decorator、装饰器列表、所有装饰器、装饰器索引、装饰器用法、@Autoload、@File、@Fields、@Schedule、@Plugin、@Provider、@Consumer、@GrpcMethod、@Task、@TaskLocal、@Queue、@ServerlessTrigger、@Handler、@Func | `docs/decorator_index.md` |
| 生命周期、onReady、onStop、onConfigLoad、onServerReady、初始化、销毁、ILifeCycle、@Configuration、启动钩子、关闭钩子、健康检查、beforeCloseConfigStop、onHealthCheck、onBeforeObjectCreated、onObjectCreated、onObjectInit、onBeforeObjectDestroy、configuration.ts、ILifeCycle、registerObject、IObjectLifeCycle、replaceCallback、HealthResult | `docs/lifecycle.md` |
| 配置、Config、@Config、多环境、config.default、config.local、config.prod、config.unittest、importConfigs、配置合并、配置加载、dotenv、环境变量注入、配置优先级、importConfigs、config.default、config.local、config.prod、config.unittest、配置合并 | `docs/env_config.md` |
| 错误处理、异常过滤器、error filter、@Catch、MidwayHttpError、Filter、useFilter、异常捕获、全局错误、404、500、内置异常、ForbiddenError、UnauthorizedError、NotFoundError、InternalServerError、matchPrototype、useFilter、InternalServerErrorError、BadRequestError、ConflictError、NotAcceptableError、RequestTimeoutError、GoneError、PayloadTooLargeError、UnsupportedMediaTypeError、UnprocessableEntityError、TooManyRequestsError、NotImplementedError、BadGatewayError、ServiceUnavailableError、GatewayTimeoutError、httpError | `docs/error_filter.md` |
| 环境判断、isDevelopment、isProduction、NODE_ENV、MIDWAY_SERVER_ENV、getEnv、环境变量、开发环境、生产环境、MIDWAY_SERVER_ENV、isDevelopment、isProduction | `docs/environment.md` |

### Web 增强

| 关键词 | 文档 |
|--------|------|
| 管道、Pipe、@Pipe、PipeTransform、ParseIntPipe、ParseBoolPipe、ParseFloatPipe、数据转换、验证管道、自定义管道、createCustomParamDecorator、registerParameterPipes、DefaultValuePipe、createCustomParamDecorator | `docs/pipe.md` |
| 守卫、Guard、@Guard、IGuard、@UseGuard、canActivate、权限、鉴权、角色验证、路由守卫、全局守卫、app.useGuard | `docs/guard.md` |
| Request、Response、Application、Context、@App、ctx、REQUEST_OBJ_CTX_KEY、IMidwayApplication、IMidwayContext、getConfig、setAttr、getLogger、requestContext、上下文对象、Application API、Context API、setAttr、getAttr、getConfig、getLogger、IMidwayApplication、IMidwayContext | `docs/req_res_app.md` |
| 版本控制、API 版本、versioning、URI 版本、Header 版本、MediaType 版本、apiVersion、控制器版本、v1、v2 | `docs/versioning.md` |
| Koa、Web 框架配置、koa-static、bodyParser、端口配置、proxy、HTTPS、favicon、日志格式、Query 数组解析、bodyLimit、koa-static、proxy、HTTPS、favicon、日志格式、Query 数组 | `docs/koa.md` |
| 跨域、CORS、cross domain、JSONP、credentials、origin、跨域配置 | `docs/cross_domain.md` |

### 高级特性

| 关键词 | 文档 |
|--------|------|
| 切面、AOP、Aspect、@Aspect、IMethodAspect、before、after、afterReturn、afterThrow、around、JoinPoint、方法拦截、环绕通知、IMethodAspect | `docs/aspect.md` |
| 工厂模式、ServiceFactory、Service Factory、createClient、getName、initClients、多实例、@InjectClient、客户端工厂 | `docs/service_factory.md` |
| 自定义错误、Custom Error、MidwayError、错误码、registerErrorCode、自定义异常、错误类、MidwayError | `docs/custom_error.md` |
| 重试、Retry、retryWithAsync、retryWith、retryInterval、重试次数、重试策略、retryWith、retryInterval | `docs/retry.md` |

### 数据层

| 关键词 | 文档 |
|--------|------|
| 数据库、TypeORM、MySQL、PostgreSQL、SQLite、Entity、@Entity、@Column、@PrimaryColumn、Repository、DataSource、QueryBuilder、数据库连接、增删改查、CRUD、关联关系、OneToOne、ManyToOne、ManyToMany、事务、Transaction、EntitySubscriber、数据源配置、多数据库、@InjectEntityModel、@InjectDataSource、InjectDataSource、EventSubscriberModel、migration、软删除、softDelete、restore、@CreateDateColumn、@UpdateDateColumn、@DeleteDateColumn、@VersionColumn、Transformer、列值转换、@midwayjs/orm、mwtypeorm、TypeORMDataSourceManager、findAndCount | `docs/orm.md` |
| Redis、@midwayjs/redis、RedisService、RedisServiceFactory、set、get、Sentinel、Cluster、多客户端、@InjectClient | `docs/redis.md` |
| Caching、内存缓存、@Caching、Cache、set、get、del、reset、createRedisStore、多级缓存、MidwayMultiCache、mset、mget、mdel、refreshThreshold | `docs/caching.md` |

### 消息/实时

| 关键词 | 文档 |
|--------|------|
| WebSocket、WS、实时通信、@WSController、@OnWSConnection、@OnWSMessage、@OnWSDisConnection、@WSBroadCast、Socket、wsServer | `docs/ws.md` |
| RabbitMQ、消息队列、AMQP | https://www.midwayjs.org/docs/extensions/rabbitmq |
| MCP、Model Context Protocol | https://www.midwayjs.org/docs/extensions/mcp |

### 工具扩展

| 关键词 | 文档 |
|--------|------|
| HTTP 请求、Axios、fetch、makeHttpRequest、HttpClient、@midwayjs/axios、HTTP 客户端、请求接口、拦截器、多实例 | `docs/axios.md` |
| 参数校验、Validation、@Rule、@Valid、@Validate、dto、Joi、Zod、ParseIntPipe、级联校验、校验装饰器、@midwayjs/validate、DefaultValuePipe、级联校验、getSchema、ParsePipe、errorStatus、throwValidateError | `docs/validation.md` |
| Swagger、API 文档、OpenAPI、@Api、@ApiProperty、@ApiOperation、@ApiResponse、SwaggerUI、接口文档、DTO 定义 | `docs/swagger.md` |
| JWT、Token、认证、jsonwebtoken、JwtService、签发、验证、Bearer、鉴权中间件 | `docs/jwt.md` |
| 日志、Logger、日志配置、@Logger、getLogger、日志级别、日志切割、日志清理、Transport、自定义日志、consoleTransport | `docs/logger_v3.md` |

### 定时任务/队列

| 关键词 | 文档 |
|--------|------|
| 定时任务、Cron、定时器、@Job、Scheduled、cron 表达式 | https://www.midwayjs.org/docs/extensions/cron |
| 队列、BullMQ、任务队列、Job、Queue、Worker | https://www.midwayjs.org/docs/extensions/bullmq |
| 事件、EventBus、事件驱动、emit、on、EventEmitter | https://www.midwayjs.org/docs/extensions/events |

## 联网 URL 索引（本地无文档时使用）

以下模块本地未存储文档，需要联网抓取：

```
# 核心
- 测试：https://www.midwayjs.org/docs/testing
- 部署：https://www.midwayjs.org/docs/deployment
- Mock：https://www.midwayjs.org/docs/mock
- ESM：https://www.midwayjs.org/docs/esm
- 自动运行：https://www.midwayjs.org/docs/auto_run
- 服务发现：https://www.midwayjs.org/docs/service_discovery
- 数据监听：https://www.midwayjs.org/docs/data_listener
- 数据源：https://www.midwayjs.org/docs/data_source
- 数据响应：https://www.midwayjs.org/docs/data_response
- 上下文定义：https://www.midwayjs.org/docs/context_definition
- 组件开发：https://www.midwayjs.org/docs/component_development
- 自定义装饰器：https://www.midwayjs.org/docs/custom_decorator
- 内置服务：https://www.midwayjs.org/docs/built_in_service
- 链路追踪：https://www.midwayjs.org/docs/tracing
- 错误码：https://www.midwayjs.org/docs/error_code
- 组件：https://www.midwayjs.org/docs/midway_component
- 创建工具：https://www.midwayjs.org/docs/tool/create_midway

# 扩展
- 国际化：https://www.midwayjs.org/docs/extensions/i18n
- 安全：https://www.midwayjs.org/docs/extensions/security
- 上传：https://www.midwayjs.org/docs/extensions/busboy
- 多租户：https://www.midwayjs.org/docs/extensions/tenant
- 线程池：https://www.midwayjs.org/docs/extensions/piscina
- 命令行：https://www.midwayjs.org/docs/extensions/commander
- 一次性任务：https://www.midwayjs.org/docs/extensions/one-shot
- 信息面板：https://www.midwayjs.org/docs/extensions/info
```
