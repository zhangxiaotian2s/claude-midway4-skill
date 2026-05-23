# claude-midway4-skill

Midway 4.0 框架的 Claude Code 智能文档路由 Skill。

## 背景

你是用的Claude Code 在开发时候 你所使用的模型 对 Midway 4.0 的 API 知识存在滞后，经常会写出过时的 3.x 写法或错误的 API 调用。本 Skill 通过"智能路由"机制解决这个问题：

- **按需加载**：只读取当前需要的文档，不浪费 token
- **本地优先**：29 个高频模块的精简文档本地存储，秒级响应
- **联网补充**：低频模块通过 URL 索引实时抓取官方最新文档
- **关键词全覆盖**：装饰器名、类名、方法名、中文口语化场景词均能触发

## 安装

### 1. 克隆到 Claude Code skills 目录

```bash
git clone https://github.com/zhangxiaotian2s/claude-midway4-skill.git ~/.claude/skills/midway4
```

### 2. 配置自动触发

在 `~/.claude/CLAUDE.md` 中添加以下内容：

```markdown
- **midway4**: 当检测到 Midway 项目时自动使用（package.json 中存在 @midwayjs 相关依赖，或用户提到 Midway 开发）。根据 SKILL.md 中的关键词映射，按需加载 docs/ 下的文档或联网抓取，确保 API 用法正确。
```

将上面的行添加到 `## 可用 Skills` 列表中即可。

### 3. 更新文档

```bash
cd ~/.claude/skills/midway4 && git pull
```

## 工作原理

```
用户提到 Midway 相关开发
        ↓
Claude 自动加载 SKILL.md（轻量路由，~500 字）
        ↓
根据关键词匹配，查找对应文档
        ↓
   ┌────────────┐
   │ 本地 docs/  │ → 有 → 直接 Read（秒级）
   │ 有文档？    │ → 无 → 联网抓取官方文档
   └────────────┘
```

## 本地文档覆盖范围（29 个模块）

### 核心基础
- quickstart（项目结构、启动命令）
- container（依赖注入、@Inject、@Provide、作用域）
- controller（路由、@Get/@Post/@Put/@Delete、参数装饰器）
- service（服务层、业务逻辑）
- middleware（中间件、IMiddleware）
- decorator_index（所有装饰器速查表）
- lifecycle（生命周期钩子、onReady/onStop）
- env_config（配置管理、多环境、@Config）
- error_filter（错误处理、@Catch、异常过滤器）
- environment（环境判断、NODE_ENV）

### Web 增强
- pipe（管道、PipeTransform、ParseIntPipe）
- guard（守卫、@Guard、权限验证）
- req_res_app（Application、Context、@App）
- versioning（API 版本控制）
- koa（Koa 框架配置、bodyParser）
- cross_domain（跨域、CORS、JSONP）

### 高级特性
- aspect（AOP 切面、@Aspect）
- service_factory（工厂模式、createClient）
- custom_error（自定义错误、MidwayError）
- retry（重试、retryWithAsync）

### 数据层
- orm（TypeORM、Entity、Repository、QueryBuilder）
- redis（RedisService、Sentinel、Cluster）
- caching（缓存、@Caching、多级缓存）

### 消息/实时
- ws（WebSocket、@WSController）

### 工具扩展
- axios（HTTP 客户端、makeHttpRequest）
- validation（参数校验、@Rule/@Valid、Joi/Zod）
- swagger（API 文档、@ApiProperty）
- jwt（JWT 认证、JwtService）
- logger_v3（日志、@Logger、Transport）

## 联网 URL 索引

以下模块通过实时抓取官方文档提供支持：cron（定时任务）、bullmq（队列）、events（事件）、rabbitmq（消息队列）、mcp、testing、deployment、i18n、security、busboy 等 20+ 个模块。

## 内置规则

1. **官方脚手架创建项目** — 使用 `npm init midway@latest -y`，不自行生成文件
2. **pnpm 安装依赖** — Midway 项目统一使用 pnpm
3. **不猜测 API** — 文档未覆盖时主动联网查询

## 许可证

MIT
