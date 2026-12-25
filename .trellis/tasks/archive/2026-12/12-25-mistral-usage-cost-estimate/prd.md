# 为 Mistral 插件 Usage 显示补充原生价格估计

## Goal

在 Mistral 插件的账号 Usage 单元格展示中，补充与原生 Sub2API API Key 账号一致的今日用量与价格估计徽章行（请求数 `req`、Token 数、账号计费 `A $...`、用户扣费 `U $...`），使运营人员在账号列表默认视图中可直接看到 Mistral 账号的当日用量和费用估计。

## Confirmed Facts

- 上游基线版本：`v0.2.32`（commit `998890b2d8841464191cea06a297b27d39adb2f6`），已分别在独立构建（仅 Mistral 6 份补丁）与合并构建（全部 5 个插件 16 份补丁）的隔离副本中核实。
- 后端计费与统计链路已就绪：
  - Mistral HTTP 与 ACP 双链路请求均已按定价规则写入 `usage_logs`（`billing_service.go:1343-1347`、`openai_gateway_usage.go:552-562,616-623`、`mistral_acp.go:1278-1305`）。
  - `/api/v1/admin/accounts/today-stats/batch`（`account_handler.go:2716-2762`、`usage_log_repo_stats.go:276-306`）和前端 `AccountsView.vue:328-340,954-1005` 已无条件为所有可见账号拉取并传入 `todayStats` 与 `todayStatsLoading`。
  - `A $` 对应 `todayStats.cost`（`SUM(COALESCE(account_stats_cost, total_cost) * COALESCE(account_rate_multiplier, 1))`，提示文案 `usage.accountBilled`）；`U $` 对应 `todayStats.user_cost`（`SUM(actual_cost)`，提示文案 `usage.userBilled`）。
- 缺失根因：Mistral 注册为 `multi_protocol` 平台（`provider_profile.go:94-104`、`platformCatalog.builtin.json:311-326`），使 `AccountUsageCell.vue` 中 `showUsageWindows` 返回 `true` 并落入多协议分支（`A:AccountUsageCell.vue:553`），仅渲染 `MistralQuotaCell`，跳过了原生 API Key 通用区的今日统计徽章行（`A:AccountUsageCell.vue:724-756`）。
- Mistral 上游快照数据边界：`mistral_usage_snapshot` 仅包含 `used_percent`、`initial_budget`、`reset_at`、`payg_enabled`（`mistral_usage.go:42,234-239`），不含周期起点、周期天数或花费金额；`payg` 账号在 `initial_budget == 0` 时不生成进度条。
- 附加检查项分类：
  - `Add-on A`（UI 交付检查）：**已绑定**。Stage 1 已使用真实 Vite、Tailwind CSS、i18n 与 Chromium 151 渲染并核查明暗双主题 7 种状态的浏览器预览图（`research/07-stage1-probe-and-preview.md`）。
  - `Add-on B`（跨平台/编译与外部运行时检查）：**不适用**。本任务仅改动前端 Vue 补丁（`0006-admin-ui.patch`）与前端 Vitest 测试（`test_mistral_account_ui.test.ts`），不涉及 Go 源码、操作系统分支、C ABI 或持久化存储结构变更；前端产物与补丁完整性仍按项目交付规范通过 `python3 scripts/build.py` 完整校验。

## Requirements

- **R1 · 路由对齐原生 `ollama_cloud` 模式**：在 `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` 中，使 `AccountUsageCell.vue` 的 `showUsageWindows` 对 `account.platform === 'mistral' && account.type === 'apikey'` 返回 `false`，与上游 `ollama_cloud` API Key 账号保持一致（`S:AccountUsageCell.vue:889` / `A:AccountUsageCell.vue:928`）。
- **R2 · 复用原生今日统计行并置于配额条上方**：从多协议分支移除已不可达的 `<MistralQuotaCell>` 挂载，在原生 API Key 通用区中 `todayStatsLoading` 骨架之后、`<!-- API Key accounts with quota limits: show progress bars -->` 之前，使用独立 `v-if="account.platform === 'mistral' && cnQuotaCellVisible"` 挂载 `<MistralQuotaCell :account="account" />`。
- **R3 · 覆盖全部 Mistral 账号形态且保持原生展示规则**：
  - 官方主机 `vibe_http` / `vibe_acp` 账号：在 Vibe / API 额度条上方展示一行原生 4 枚徽章（`req`、Token、`A $`、`U $`），加载中展示原生骨架占位，零用量按原生规则显示 `0 req`、`0`、`A $0.00`、`U $0.00`，`user_cost != null` 时始终展示 `U $`。
  - 官方主机 `payg` 账号（`initial_budget == 0`，无进度条）：在探测按钮上方正常展示原生 4 枚徽章。
  - 自定义中继 `base_url` 的 Mistral 账号（`cnQuotaCellVisible === false`）：正常展示原生 4 枚徽章，不挂载 `MistralQuotaCell`；当 `todayStats` 为空且非加载态时保留原生 `-` 占位。
- **R4 · 独立构建与合并构建零冲突、零重复渲染、零额外请求**：
  - 合并构建中同时配置 `extra.quota_script` 的 Mistral 账号，今日统计徽章行仅渲染一次，不重复出现。
  - 不触发额外的 `/api/v1/admin/accounts/:id/usage` 请求（`shouldFetchUsage` 与 `accountSupportsBatchUsage` 对普通 Mistral 账号仍返回 `false`）。
  - 独立构建与合并构建（含顺序反转验证）下 `git apply --binary` 均无冲突。
- **R5 · 不影响非 Mistral 平台与现有测试边界**：
  - `kimi` 等非 Mistral 多协议平台继续走多协议分支渲染 `CNProviderQuotaCell` / `CNProviderBalanceCell`，不出现 Mistral 组件或异常改动。
  - 在 `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts` 补充覆盖官方账号今日统计徽章、提示文案、零流量、PAYG 无额度条、中继账号、加载骨架以及 `quota_script` 不重复渲染的自动化用例，并遵守 `withWrapper` 自动 `unmount()` 规范。

## Acceptance Criteria

- [ ] **AC1（核心展示与排序）**：官方 Mistral 账号传入 `todayStats = { requests: 949, tokens: 122200000, cost: 45.07, standard_cost: 45.07, user_cost: 45.07 }` 时，`AccountUsageCell` 在 `MistralQuotaCell` 的 Vibe / API 进度条上方渲染恰好一行原生徽章：`949 req`、`122.2M`、`A $45.07`、`U $45.07`，且 `A $` 与 `U $` 的 `title` 分别绑定 `usage.accountBilled` 与 `usage.userBilled`。
- [ ] **AC2（零流量、PAYG 与加载态）**：官方 Mistral 账号在零流量 `todayStats` 下显示 `0 req`、`0`、`A $0.00`、`U $0.00`；在 `initial_budget = 0`（无进度条）的 PAYG 账号下仍显示今日统计徽章与探测按钮；在 `todayStats = null` 且 `todayStatsLoading = true` 时渲染原生脉冲骨架。
- [ ] **AC3（中继账号与隔离性）**：自定义中继 `base_url` 的 Mistral 账号在有 `todayStats` 时渲染今日统计徽章且不挂载 `MistralQuotaCell`，无 `todayStats` 且非加载态时渲染 `-`；`kimi` 账号仍走 `CNProviderQuotaCell` 且不挂载 `MistralQuotaCell`。
- [ ] **AC4（合并构建防重复）**：在合并构建（含 `sub2api-quota-extension`）中，同时配置 `extra.quota_script` 与 `todayStats` 的官方 Mistral 账号仅渲染一份今日统计徽章行（`A $` 与 `U $` 计数各为 1）。
- [ ] **AC5（补丁卫生与全量构建验证）**：`plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` 为 `-U3` LF 统一补丁，`git apply --binary` 在独立构建与合并构建下均干净通过，`python3 scripts/build.py`（包含 `check:i18n`、`vue-tsc -b`、`vite build`、插件前端与 Go 测试）全部退出码 0，且无修改其他插件或后端文件。

## Out of Scope and Accepted Limits

- 不修改任何非 Mistral 多协议平台（`kimi`、`zhipu`、`deepseek`、`minimax`、`opencode_go`、`command_code`、`cline`、`ollama_cloud`）的显示逻辑。
- 不修改后端 Go 代码、`usage_logs` 表结构、`today-stats` 接口语义与 30 秒缓存策略，也不新增 `Est. total` 推算或预算周期窗口统计。
- 不修改 `plugins/sub2api-quota-extension/` 补丁或测试文件。
- **已接受边界（瞬态无统计态 Trailing `-`）**：仅当官方 Mistral 账号同时处于 `todayStats === null`、`todayStatsLoading === false` 且 `!hasApiKeyQuota`（例如 `today-stats/batch` 接口失败或隔离单测未传 `todayStats`）时，`AccountUsageCell.vue` 外层无数据守卫（`S:781` / `A:804`）会在 `MistralQuotaCell` 下方渲染一个灰色 `-`。由于 `S:781` 被 `quota-extension.patch` hunk 2383 逐行删除，Mistral 补丁不得修改该行；正常页面运行中 `AccountsView.vue:954-1005` 加载期保持 `todayStatsLoading = true`、加载后以 `buildDefaultTodayStats()` 补齐所有账号，不触发该瞬态。
- **已接受边界（ACP 无上报轮次）**：Mistral ACP 无上游用量回报的轮次按上游设计记录 0 Token 与 0 费用（`mistral_acp.go:1296`），前端忠实展示后端统计结果，不做展示层猜测。
- 详细一手源码与实测证据见本任务 `research/01` 至 `research/07`。
