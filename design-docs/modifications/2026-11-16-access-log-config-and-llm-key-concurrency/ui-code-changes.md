# UI 代码变更：新增访问日志 Header 白名单配置页 + 集群单 Key 并发上限等 v0.2.0 接口对齐

> **日期**: 2026-11-16 ｜ **前置**: `2026-11-11-apikey-list-client-side-search`（无冲突，本轮为新迭代）｜ **上游依据**: api `v0.2.0-dev` 拉取 `90e62c2` → `d2d1e1e`，`design-docs/api-define/OpenAPI接口定义/` 已整体同步到内容仓
> **对照接口**: `access-log.md`（新增）、`clusters.md`、`providers.md`、`report.md`、`00-common.md` ｜ **对照原型**: `prototype-design/pages/access-log.html`（新增）、`assets/js/cluster-upsert.js`、`provider-upsert.js`、`mock-data.js`、`layout.js`、`prototype.js`
> **状态**: 原型 ✅ · UI 代码 ⬜ · 02 文档 ⬜ · 测试 ⬜ · 手册 ⬜ ｜ **菜单/路由变更**: 有（系统安全 → 访问日志，新模块）

本轮接入 v0.2.0 的 4 项接口变化：新增访问日志 Header 白名单配置（新模块），集群新增 `max_concurrency_per_key`，服务商描述长度口径由字符改为字节，报表明细 TTFT/TPOT 取消「0 = 未设置」。EPP `timeout.call` 与队列 TTL 的交叉校验**已在前序版本实现**（`validateEppCallTimeoutVsQueueTtl` + `tests/cluster/test_20_*.spec.js`），本轮不再改动。

---

## 1. 变更总览

| 页面 / 模块 | 变更要点（一句话） | 状态 |
| ----------- | -------- | ---- |
| 访问日志（新增，`系统安全 → 访问日志`） | 展示态展示请求头/响应头白名单，右上角「编辑」进入表单维护，保存回展示态 | 原型 ✅ / 代码 ⬜ |
| AI业务集群 → 大模型配置 | 新增「单 Key 最大并发会话数」（`llm_config.max_concurrency_per_key`，≥0，0=不限），审核页同步 | 原型 ✅ / 代码 ⬜ |
| 模型服务商 | 描述长度校验由 256 **字符** 改为 256 **UTF-8 字节** | 原型 ✅ / 代码 ⬜ |
| 数据报表 → 日志明细 | TTFT/TPOT 取消「0 = 未设置」，0 按实测值展示；`null` 仍展示 `-` | 原型 ✅ / 代码 ⬜ |

## 2. 接口变更（diff）

**访问日志（新增端点）**
- `GET /open-api/v1/access-log/config` → 单例资源，返回 `{ req_headers: [], res_headers: [] }`，从未配置时两段均为空数组。
- `PUT /open-api/v1/access-log/config` → 整组全量替换；鉴权 `FeatureAccessLog` + `ActionRead` / `ActionUpdate`，写操作记 `operation_log`。
- 字段规则：元素 trim 后非空、长度 ≤128 字节、RFC 7230 token 字符；服务端按 `http.CanonicalHeaderKey` 归一后判重（`x-id` 与 `X-ID` 重复 → 422）；`Authorization` / `Proxy-Authorization` 硬拒绝（422）；`Cookie` / `Set-Cookie` 允许但记 Warn 审计日志；缺省/`null` 按 `[]` 处理。

**clusters.md**
- `llm_config` 新增 `max_concurrency_per_key`（int，可省略）：缺省 `0` = 不限，`>0` 为每把上游 Key 的最大并发会话数；`0` 之外须为 `>=0` 整数；`>0` 时依赖数据面 `[AIKeyAffinity]` Redis，未配置/故障期间 fail-open；建议 `<=100000`（软上限，不硬校验）。
- EPP 缺省值口径修正：`queue_ttl` / `no_endpoint_queue_ttl` 缺省 `9` 秒、`timeout.call` 缺省 `11s`（原描述为「由 EPP 决定 60s / 3s」），且 `timeout.call` 须大于 `max(queue_ttl, no_endpoint_queue_ttl)`。UI 已按此实现，本轮无改动。

**providers.md**
- `description` 合法性条件：0-256 **字符** → 0-256 **字节**（按 UTF-8 计），控制字符仍禁止。

**report.md**
- 明细 `ai_ttft_us` / `ai_tpot_us`：删除「未设置（非流式）为 0」的历史口径，BFE 对非 file/batch 模式的响应（含非流式）均实测记录，故非流式行可为非 0；按流式口径统计须叠加 `ai_stream=1`。
- 聚合 `ttft_avg_ms` / `tpot_avg_ms` 与趋势 `ttft` / `tpot` 序列：分子仅取 `ai_stream=1` 聚合行，分母为流式请求数；桶内无流式请求返回 `0`。

**00-common.md**
- 路由规则 `targets` / `fallbacks` 判重口径明确：组内 `(cluster_name, model)` 不可重复（空串与未填写等价，422），组间允许重复。UI `RuleForm.vue` 已符合，本轮无改动。

## 3. 原型变更

| 文件 | 变更前 → 变更后 |
| ---- | -------------- |
| `pages/access-log.html`（新增） | 无 → 展示态（顶部为 Alert 提示块，说明与采集语义合并在同一块内；两张只读白名单卡片；右上角「编辑」）↔ 编辑态（带边框的 tag 容器 + 添加输入 + 「取消 / 保存」），保存成功后回到展示态并提示 |
| `assets/js/cluster-upsert.js` | 无「单 Key 最大并发会话数」→ 大模型配置新增该字段（含 ? 说明、`min=0`、0 = 不限占位提示），审核检查页新增对应行，提交前校验 ≥0 整数 |
| 同上 | 队列 TTL 帮助文案「缺省由 EPP 决定（默认 60s）」→「缺省 9 秒」；调用超时帮助文案「默认 3s」→「默认 11s；必须大于队列 TTL 与无端点队列 TTL 的最大值」 |
| `assets/js/provider-upsert.js` | 描述校验 `String.length > 256`（字符）→ `Prototype.utf8Bytes(...) > 256`（UTF-8 字节），输入框占位文案同步 |
| `assets/js/mock-data.js` | ① 新增 `accessLogConfig`；② EPP 集群 `timeout.call` 由 `2s` / 缺省改为 `35s` / `65s`，与「call > queue_ttl」新约束自洽；③ 非流式日志行 `ai_ttft_us` / `ai_tpot_us` 由 `null` 改为实测值 |
| `assets/js/layout.js`、`assets/js/prototype.js` | 无「访问日志」菜单 → `系统安全` 组下新增 `AccessLog.list`（中文「访问日志」/ 英文「Access Log」），补图标映射 |

## 4. UI 代码变更

| 文件 | 变更点 | 验收要点 |
| ---- | ------ | -------- |
| `src/modules/AccessLog/index.vue`（新增） | 单例配置页：展示态 / 编辑态切换、请求头与响应头两段白名单增删、保存调用 `PUT open-api/v1/access-log/config`；顶部说明为无卡片区块（与原型一致），编辑态 tag 列表为带边框的输入框样式容器 | 首屏为展示态且仅「编辑」可点；编辑态「取消」丢弃草稿；保存成功后回展示态并提示成功 |
| `src/router/router.js` | 新增 `access-log` 路由（name `AccessLog.list`） | 直达 URL 可打开，面包屑为「访问日志」 |
| `src/layout/sidebar/navItem.vue` | 菜单图标映射新增 `AccessLog.list` / `AccessLogManage` → `ivu-icon-ios-list-box`（与「密钥收敛」的锁图标区分） | 侧边栏「系统安全 → 访问日志」显示列表图标 |
| `src/i18n/zh.js`、`src/i18n/en.js` | 新增 `accessLog` 命名空间：模块说明、两段白名单标题、编辑/保存/取消、全部校验与提示文案 | zh/en key 集合一致，无硬编码中文 |
| `src/modules/Clusters/components/GatewayConfig.vue` | 大模型配置新增「单 Key 最大并发会话数」表单项 + 校验（≥0 整数）+ 回填与组装（`llm_config.max_concurrency_per_key`） | 新建不填时不下发该字段（等价 0 = 不限）；编辑回显已存值；负数报错并阻断提交 |
| `src/modules/Clusters/components/index.vue` | `handelData()` / 编辑回填透传新字段 | 新建与编辑两条链路 payload 字段正确 |
| `src/modules/Clusters/components/Review.vue` | 审核页新增「单 Key 最大并发会话数」行（0 显示「0（不限）」） | 与表单值一致 |
| `src/modules/Providers/components/ProviderUpsert.vue` | 描述校验改用 `utf8ByteLength`（`utils/const.js`），错误文案改为「不能超过 256 字节（UTF-8 计）」 | 256 个 ASCII 字符通过；86 个中文（258 字节）被拒；`maxlength` 仅作输入层字符保护不替代字节校验 |
| `src/modules/Report/components/Logs.vue` | `fmtUsDetail` 取消 `us === 0` 归并到 `-`，仅 `null` / `undefined` 展示 `-`；同步更新注释口径 | 明细 0 展示 `0.0 ms`，`null` 展示 `-`；列表 TTFT 列口径不变 |

**外部依赖**：后端 `conf/nav_tree.toml` 需补 `AccessLog.list` 菜单项（`systemSecurity.admin.list` 组下）与 `FeatureAccessLog` 权限映射，否则正式环境菜单不可见；当前原型为占位先行（与 BatchTask 先例一致）。

## 5. 既有用例影响

| 受影响用例 | 处置 | 依据 / 说明 |
| ---------- | ---- | ----------- |
| `tests/report/test_03_report_detail.spec.js` · RP-L-13「验证意图延迟 / TTFT / TPOT 的 μs → ms 换算与 0 值口径」 | 微调 | 该用例断言「0 与 null：详情侧统一展示 -（0 视为未设置）」，与新口径冲突：改为 0 → `0.0 ms`、null → `-`；列表 TTFT 列断言不变 |
| `tests/providers/test_06_provider_validation.spec.js` · PR-V-03「257 字符被 maxlength 截断为 256；256 字符提交通过」 | 微调 | 校验基准由字符改为字节：保留 256 ASCII 字符通过与 maxlength 截断断言，新增「86 个中文（258 字节）被拒」与「85 个中文（255 字节）通过」 |
| `tests/cluster/test_20_business_cluster_epp_call_timeout_vs_queue_ttl.spec.js` | 无影响 | EPP 交叉校验现有实现与用例均符合新文档（9s / 9s / 11s + call 须大于 max(TTL)） |
| `tests/cluster/**`（大模型配置相关） | 无影响 | `max_concurrency_per_key` 为新增字段，既有用例不提交该字段，缺省行为不变 |

## 6. 验收与环境偏差

实施后在运行环境（`ai-gateway-runtime` + 内容仓 dev server）逐项实测：

- 访问日志页：展示态（两张卡片 + 右上角「编辑」）→ 编辑态（取消/保存、tag 增删、添加输入）→ 保存后回到展示态并提示成功；实测保存 `x-request-id` / `x-trace-id` 后，库中存为规范化形式 `["X-Request-Id"]` / `["X-Trace-Id"]`；只读角色隐藏全部写入口。
- 集群：大模型配置新增「单 Key 最大并发会话数」默认 0；改为 3 提交后库中 `max_concurrency_per_key=3`；再次编辑回显 3；改回 0 提交后字段不下发（库中为 `null`，等价缺省「不限」）；审核检查页同步展示。
- 服务商：描述输入 86 个中文（258 字节）被拦截，提示「Description cannot exceed 256 bytes (UTF-8)」。
- 数据报表：本地环境无访问日志数据，TTFT/TPOT 的 0 值口径由阶段 4 的 RP-L-13（mock 注入）回归验证。

**阶段 4 测试回归发现并已修复的两处 UI 偏差**（2026-11-16）：

1. 保存后展示的是**用户输入原样**（小写 `x-request-id`），而原型/02 要求展示服务端归一形式 `X-Request-Id`：`onSave` 成功后改为回读一次 `GET access-log/config`（`fetchConfig()`），以服务端归一结果刷新展示态。ACL-07 由此转绿。
2. 敏感头拦截文案缺少原型约定的后缀：`sensitiveHeader` 由「{name} 为敏感凭证头，禁止采集」补为「…，禁止采集（服务端返回 422）」（zh/en 同步）。ACL-12 由此转绿。

环境偏差（需知晓）：

1. 运行目录实际使用 **MySQL `open_bfe`**（`conf/ai_gateway_api.toml` 第 73 行起），不是 SQLite；本次仅按 `db_ddl.sql` 新建缺失的 `access_log_conf` 表（非破坏性，未执行整库重建）。
2. 后端 `nav_tree.toml` 尚未登记 `AccessLog.list`，前端路由守卫会因「导航树无此菜单」回到登录页；验证期间已在**运行目录** `conf/nav_tree.toml` 临时补该菜单项（原文件备份为 `nav_tree.toml.bak.20261116`），api 仓库仍需正式补齐。

## 7. 下游影响（阶段 3/4/5 输入）

- **02 文档**：
  - 新增 `docs/access-log/01-测试场景概览.md` + `02-功能测试用例/`（建设置展示/编辑态切换、白名单增删、敏感头拒绝、字节与字符集校验、归一去重、只读角色）；
  - `docs/cluster/02-功能测试用例/` 补 `max_concurrency_per_key` 用例（默认不下发、0/正整数/负数、编辑回显、审核页展示）；
  - `docs/providers/02-功能测试用例/` PR-V-03 校验口径改为字节；
  - `docs/report/02-功能测试用例/` RP-L-13 的 0 值口径改写。
- **测试**：新增 `tests/access-log/`；微调 `tests/providers/test_06_provider_validation.spec.js`、`tests/report/test_03_report_detail.spec.js`；`tests/cluster/` 新增单 Key 并发用例。
- **用户手册**：菜单新增「系统安全 → 访问日志」，**章节需按菜单顺序重排并整体重编号**，并同步 `00-README` 阅读指引/模块全景、`02-overview` 导航树、`develop.md` 目录结构、`site/` 重建；另需补：AI业务集群章节（单 Key 最大并发会话数）、模型服务商章节（描述字节口径）、数据报表章节（TTFT/TPOT 流式口径说明）。