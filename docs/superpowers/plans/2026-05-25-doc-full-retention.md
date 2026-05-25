# 文档全量保留重抓 实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 将 29 个本地精简文档替换为官方文档的全量内容（清理布局后保留全部正文）。

**架构：** 创建 midway4.0.md 维护 URL 映射，用 webReader 逐个抓取官方文档，清理非正文元素后覆盖 docs/ 下的文件。

**技术栈：** webReader MCP 工具 + Markdown 文本处理，无代码/无测试。

---

## 文件结构

| 文件 | 操作 | 职责 |
|------|------|------|
| `midway4.0.md` | 创建 | 29 个本地文档 → 官方 URL 映射索引 |
| `docs/quickstart.md` | 覆盖 | 全量保留的官方文档 |
| `docs/container.md` | 覆盖 | 全量保留的官方文档 |
| `docs/controller.md` | 覆盖 | 全量保留的官方文档 |
| `docs/service.md` | 覆盖 | 全量保留的官方文档 |
| `docs/middleware.md` | 覆盖 | 全量保留的官方文档 |
| `docs/decorator_index.md` | 覆盖 | 全量保留的官方文档 |
| `docs/lifecycle.md` | 覆盖 | 全量保留的官方文档 |
| `docs/env_config.md` | 覆盖 | 全量保留的官方文档 |
| `docs/error_filter.md` | 覆盖 | 全量保留的官方文档 |
| `docs/environment.md` | 覆盖 | 全量保留的官方文档 |
| `docs/pipe.md` | 覆盖 | 全量保留的官方文档 |
| `docs/guard.md` | 覆盖 | 全量保留的官方文档 |
| `docs/req_res_app.md` | 覆盖 | 全量保留的官方文档 |
| `docs/versioning.md` | 覆盖 | 全量保留的官方文档 |
| `docs/koa.md` | 覆盖 | 全量保留的官方文档 |
| `docs/cross_domain.md` | 覆盖 | 全量保留的官方文档 |
| `docs/aspect.md` | 覆盖 | 全量保留的官方文档 |
| `docs/service_factory.md` | 覆盖 | 全量保留的官方文档 |
| `docs/custom_error.md` | 覆盖 | 全量保留的官方文档 |
| `docs/retry.md` | 覆盖 | 全量保留的官方文档 |
| `docs/orm.md` | 覆盖 | 全量保留的官方文档 |
| `docs/redis.md` | 覆盖 | 全量保留的官方文档 |
| `docs/caching.md` | 覆盖 | 全量保留的官方文档 |
| `docs/ws.md` | 覆盖 | 全量保留的官方文档 |
| `docs/axios.md` | 覆盖 | 全量保留的官方文档 |
| `docs/validation.md` | 覆盖 | 全量保留的官方文档 |
| `docs/swagger.md` | 覆盖 | 全量保留的官方文档 |
| `docs/jwt.md` | 覆盖 | 全量保留的官方文档 |
| `docs/logger_v3.md` | 覆盖 | 全量保留的官方文档 |

## 通用清理规则

以下规则适用于每个文档的抓取后处理。实现者必须对 webReader 返回的 markdown 执行这些清理：

**删除（非正文元素）：**
1. 页面顶部面包屑导航行，如 `Midway > 核心能力 > xxx` 或类似的导航路径
2. 侧边栏目录块，通常以 `目录` 或 `Table of Contents` 开头，后面跟着一列锚点链接（`- [xxx](#anchor)` 格式的列表）
3. 页面底部 "上一页 / 下一页" 导航行，格式通常为 `上一页: xxx 下一页: xxx`
4. 页面最底部的版权声明、备案号等页脚信息

**保留（正文元素）：**
- H1-H4 标题及其下的所有正文段落
- 代码块（` ```language ` 格式）
- 提示框（Tip / Warning / Info / Note，通常渲染为 `:::tip` 或 blockquote 格式）
- 表格
- 有序/无序列表
- 图片链接
- 行内代码

**验证：** 清理后的文件大小应明显大于原文件（通常 3-5 倍）。如果新文件小于原文件，说明抓取可能不完整，保留原文件不覆盖。

---

### 任务 1：创建 midway4.0.md URL 映射文件

**文件：**
- 创建：`midway4.0.md`

- [ ] **步骤 1：创建映射文件**

在项目根目录创建 `midway4.0.md`，内容如下：

```markdown
# Midway 4.0 文档源映射

此文件维护本地文档与官方 URL 的对应关系。更新文档时，根据此映射重新抓取即可。

## 核心基础

| 本地文档 | 官方 URL |
|----------|---------|
| docs/quickstart.md | https://www.midwayjs.org/docs/quickstart |
| docs/container.md | https://www.midwayjs.org/docs/container |
| docs/controller.md | https://www.midwayjs.org/docs/controller |
| docs/service.md | https://www.midwayjs.org/docs/service |
| docs/middleware.md | https://www.midwayjs.org/docs/middleware |
| docs/decorator_index.md | https://www.midwayjs.org/docs/decorator_index |
| docs/lifecycle.md | https://www.midwayjs.org/docs/lifecycle |
| docs/env_config.md | https://www.midwayjs.org/docs/env_config |
| docs/error_filter.md | https://www.midwayjs.org/docs/error_filter |
| docs/environment.md | https://www.midwayjs.org/docs/environment |

## Web 增强

| 本地文档 | 官方 URL |
|----------|---------|
| docs/pipe.md | https://www.midwayjs.org/docs/pipe |
| docs/guard.md | https://www.midwayjs.org/docs/guard |
| docs/req_res_app.md | https://www.midwayjs.org/docs/req_res_app |
| docs/versioning.md | https://www.midwayjs.org/docs/versioning |
| docs/koa.md | https://www.midwayjs.org/docs/koa |
| docs/cross_domain.md | https://www.midwayjs.org/docs/extensions/cross_domain |

## 高级特性

| 本地文档 | 官方 URL |
|----------|---------|
| docs/aspect.md | https://www.midwayjs.org/docs/aspect |
| docs/service_factory.md | https://www.midwayjs.org/docs/service_factory |
| docs/custom_error.md | https://www.midwayjs.org/docs/custom_error |
| docs/retry.md | https://www.midwayjs.org/docs/retry |

## 数据层

| 本地文档 | 官方 URL |
|----------|---------|
| docs/orm.md | https://www.midwayjs.org/docs/extensions/orm |
| docs/redis.md | https://www.midwayjs.org/docs/extensions/redis |
| docs/caching.md | https://www.midwayjs.org/docs/extensions/caching |

## 消息/实时

| 本地文档 | 官方 URL |
|----------|---------|
| docs/ws.md | https://www.midwayjs.org/docs/extensions/ws |

## 工具扩展

| 本地文档 | 官方 URL |
|----------|---------|
| docs/axios.md | https://www.midwayjs.org/docs/extensions/axios |
| docs/validation.md | https://www.midwayjs.org/docs/extensions/validation |
| docs/swagger.md | https://www.midwayjs.org/docs/extensions/swagger |
| docs/jwt.md | https://www.midwayjs.org/docs/extensions/jwt |
| docs/logger_v3.md | https://www.midwayjs.org/docs/logger |
```

- [ ] **步骤 2：Commit 映射文件**

```bash
git add midway4.0.md
git commit -m "docs: add midway4.0.md URL mapping for 29 local docs"
```

---

### 任务 2：抓取核心基础文档（10 个）

**文件：**
- 覆盖：`docs/quickstart.md`、`docs/container.md`、`docs/controller.md`、`docs/service.md`、`docs/middleware.md`、`docs/decorator_index.md`、`docs/lifecycle.md`、`docs/env_config.md`、`docs/error_filter.md`、`docs/environment.md`

- [ ] **步骤 1：抓取 quickstart**

使用 webReader 获取 `https://www.midwayjs.org/docs/quickstart`，按通用清理规则处理返回的 markdown，写入 `docs/quickstart.md`。

- [ ] **步骤 2：抓取 container**

使用 webReader 获取 `https://www.midwayjs.org/docs/container`，按通用清理规则处理，写入 `docs/container.md`。

- [ ] **步骤 3：抓取 controller**

使用 webReader 获取 `https://www.midwayjs.org/docs/controller`，按通用清理规则处理，写入 `docs/controller.md`。

- [ ] **步骤 4：抓取 service**

使用 webReader 获取 `https://www.midwayjs.org/docs/service`，按通用清理规则处理，写入 `docs/service.md`。

- [ ] **步骤 5：抓取 middleware**

使用 webReader 获取 `https://www.midwayjs.org/docs/middleware`，按通用清理规则处理，写入 `docs/middleware.md`。

- [ ] **步骤 6：抓取 decorator_index**

使用 webReader 获取 `https://www.midwayjs.org/docs/decorator_index`，按通用清理规则处理，写入 `docs/decorator_index.md`。

- [ ] **步骤 7：抓取 lifecycle**

使用 webReader 获取 `https://www.midwayjs.org/docs/lifecycle`，按通用清理规则处理，写入 `docs/lifecycle.md`。

- [ ] **步骤 8：抓取 env_config**

使用 webReader 获取 `https://www.midwayjs.org/docs/env_config`，按通用清理规则处理，写入 `docs/env_config.md`。

- [ ] **步骤 9：抓取 error_filter**

使用 webReader 获取 `https://www.midwayjs.org/docs/error_filter`，按通用清理规则处理，写入 `docs/error_filter.md`。

- [ ] **步骤 10：抓取 environment**

使用 webReader 获取 `https://www.midwayjs.org/docs/environment`，按通用清理规则处理，写入 `docs/environment.md`。

- [ ] **步骤 11：验证文件大小增长**

```bash
for f in docs/quickstart.md docs/container.md docs/controller.md docs/service.md docs/middleware.md docs/decorator_index.md docs/lifecycle.md docs/env_config.md docs/error_filter.md docs/environment.md; do echo "$f: $(wc -c < $f) bytes"; done
```

预期：每个文件应明显大于原精简版（通常 3-5 倍）。如果有文件反而变小，说明抓取不完整，需重新抓取。

- [ ] **步骤 12：Commit 核心基础文档**

```bash
git add docs/quickstart.md docs/container.md docs/controller.md docs/service.md docs/middleware.md docs/decorator_index.md docs/lifecycle.md docs/env_config.md docs/error_filter.md docs/environment.md
git commit -m "docs: refetch 10 core docs with full content retention"
```

---

### 任务 3：抓取 Web 增强 + 高级特性文档（10 个）

**文件：**
- 覆盖：`docs/pipe.md`、`docs/guard.md`、`docs/req_res_app.md`、`docs/versioning.md`、`docs/koa.md`、`docs/cross_domain.md`、`docs/aspect.md`、`docs/service_factory.md`、`docs/custom_error.md`、`docs/retry.md`

- [ ] **步骤 1：抓取 pipe**

使用 webReader 获取 `https://www.midwayjs.org/docs/pipe`，按通用清理规则处理，写入 `docs/pipe.md`。

- [ ] **步骤 2：抓取 guard**

使用 webReader 获取 `https://www.midwayjs.org/docs/guard`，按通用清理规则处理，写入 `docs/guard.md`。

- [ ] **步骤 3：抓取 req_res_app**

使用 webReader 获取 `https://www.midwayjs.org/docs/req_res_app`，按通用清理规则处理，写入 `docs/req_res_app.md`。

- [ ] **步骤 4：抓取 versioning**

使用 webReader 获取 `https://www.midwayjs.org/docs/versioning`，按通用清理规则处理，写入 `docs/versioning.md`。

- [ ] **步骤 5：抓取 koa**

使用 webReader 获取 `https://www.midwayjs.org/docs/koa`，按通用清理规则处理，写入 `docs/koa.md`。

**注意：** 如果此 URL 返回 404 或无内容，尝试 `https://www.midwayjs.org/docs/extensions/koa`。如果两个 URL 都失败，保留原 `docs/koa.md` 不覆盖，并记录失败原因。

- [ ] **步骤 6：抓取 cross_domain**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/cross_domain`，按通用清理规则处理，写入 `docs/cross_domain.md`。

- [ ] **步骤 7：抓取 aspect**

使用 webReader 获取 `https://www.midwayjs.org/docs/aspect`，按通用清理规则处理，写入 `docs/aspect.md`。

- [ ] **步骤 8：抓取 service_factory**

使用 webReader 获取 `https://www.midwayjs.org/docs/service_factory`，按通用清理规则处理，写入 `docs/service_factory.md`。

- [ ] **步骤 9：抓取 custom_error**

使用 webReader 获取 `https://www.midwayjs.org/docs/custom_error`，按通用清理规则处理，写入 `docs/custom_error.md`。

- [ ] **步骤 10：抓取 retry**

使用 webReader 获取 `https://www.midwayjs.org/docs/retry`，按通用清理规则处理，写入 `docs/retry.md`。

- [ ] **步骤 11：验证文件大小增长**

```bash
for f in docs/pipe.md docs/guard.md docs/req_res_app.md docs/versioning.md docs/koa.md docs/cross_domain.md docs/aspect.md docs/service_factory.md docs/custom_error.md docs/retry.md; do echo "$f: $(wc -c < $f) bytes"; done
```

预期：每个文件应明显大于原精简版。

- [ ] **步骤 12：Commit Web 增强 + 高级特性文档**

```bash
git add docs/pipe.md docs/guard.md docs/req_res_app.md docs/versioning.md docs/koa.md docs/cross_domain.md docs/aspect.md docs/service_factory.md docs/custom_error.md docs/retry.md
git commit -m "docs: refetch 10 web+advanced docs with full content retention"
```

---

### 任务 4：抓取数据层 + 消息/实时 + 工具扩展文档（9 个）

**文件：**
- 覆盖：`docs/orm.md`、`docs/redis.md`、`docs/caching.md`、`docs/ws.md`、`docs/axios.md`、`docs/validation.md`、`docs/swagger.md`、`docs/jwt.md`、`docs/logger_v3.md`

- [ ] **步骤 1：抓取 orm**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/orm`，按通用清理规则处理，写入 `docs/orm.md`。

- [ ] **步骤 2：抓取 redis**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/redis`，按通用清理规则处理，写入 `docs/redis.md`。

- [ ] **步骤 3：抓取 caching**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/caching`，按通用清理规则处理，写入 `docs/caching.md`。

- [ ] **步骤 4：抓取 ws**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/ws`，按通用清理规则处理，写入 `docs/ws.md`。

- [ ] **步骤 5：抓取 axios**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/axios`，按通用清理规则处理，写入 `docs/axios.md`。

- [ ] **步骤 6：抓取 validation**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/validation`，按通用清理规则处理，写入 `docs/validation.md`。

- [ ] **步骤 7：抓取 swagger**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/swagger`，按通用清理规则处理，写入 `docs/swagger.md`。

- [ ] **步骤 8：抓取 jwt**

使用 webReader 获取 `https://www.midwayjs.org/docs/extensions/jwt`，按通用清理规则处理，写入 `docs/jwt.md`。

- [ ] **步骤 9：抓取 logger_v3**

使用 webReader 获取 `https://www.midwayjs.org/docs/logger`，按通用清理规则处理，写入 `docs/logger_v3.md`。

**注意：** 此 URL 对应 Midway 的日志文档。如果返回的内容标题明确标注为 v2（而非 v3+），仍然保留——日志 API 在 v3/v4 中保持向后兼容。如果此 URL 返回 404，尝试 `https://www.midwayjs.org/docs/extensions/logger`。

- [ ] **步骤 10：验证文件大小增长**

```bash
for f in docs/orm.md docs/redis.md docs/caching.md docs/ws.md docs/axios.md docs/validation.md docs/swagger.md docs/jwt.md docs/logger_v3.md; do echo "$f: $(wc -c < $f) bytes"; done
```

预期：每个文件应明显大于原精简版。

- [ ] **步骤 11：Commit 数据层 + 工具扩展文档**

```bash
git add docs/orm.md docs/redis.md docs/caching.md docs/ws.md docs/axios.md docs/validation.md docs/swagger.md docs/jwt.md docs/logger_v3.md
git commit -m "docs: refetch 9 data+messaging+tools docs with full content retention"
```

---

### 任务 5：最终验证

- [ ] **步骤 1：验证所有 29 个文件非空**

```bash
for f in docs/*.md; do size=$(wc -c < "$f"); if [ "$size" -lt 100 ]; then echo "WARNING: $f is only $size bytes"; else echo "OK: $f ($size bytes)"; fi; done
```

预期：所有 29 个文件都输出 OK，无 WARNING。

- [ ] **步骤 2：抽查 validation.md 包含之前缺失的内容**

```bash
grep -c "@Validate" docs/validation.md
```

预期：包含 `@Validate` 装饰器的多次引用（至少 5 处），确认全量内容已保留。

- [ ] **步骤 3：抽查 controller.md 包含文件上传章节**

```bash
grep -c "@File\|@Files" docs/controller.md
```

预期：包含 `@File` 或 `@Files` 装饰器的引用，确认之前缺失的文件上传章节已被补全。

- [ ] **步骤 4：最终 Commit（如有清理修改）**

如果验证中发现需要微调的文件，修复后提交：

```bash
git add -u docs/
git commit -m "docs: fix formatting issues from full retention refetch"
```

如果没有需要修复的文件，跳过此步骤。
