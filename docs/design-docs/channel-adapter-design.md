# Channel Adapter Design（淘宝 / 抖店 / 微信小店渠道适配设计）

> 状态：Active（已确认：定义三平台开放平台对接的统一 SPI、差异消化策略、达人/团长归因映射、隐私合规与 Mock 联调机制）

## 1. 模块边界与统一 SPI

`channel-adapter` 是全仓库**唯一允许依赖外部电商平台 SDK、签名算法与原始协议字段**的模块。所有外部报文必须在适配器内转换为内部标准 DTO 后，再交由 `order` / `after-sale` / `product` 领域处理。

核心 SPI 接口（通过系统级平台主档 `sys_platform` 将业务 `platform_code` 如 `TAOBAO` / `TMALL` / `DOUDIAN` / `WECHAT_SHOP` / `OFFLINE` 映射到底层 `adapter_code` 路由，如淘宝与天猫共用 `TAOBAO_TOP` 适配器）：

| SPI 接口 | 核心职责 |
| :--- | :--- |
| `ChannelAuthAdapter` | OAuth 授权回调换 Token、Token 自动续期、授权状态检查 |
| `OrderSyncAdapter` | Webhook 验签解密与解析、按游标增量拉单、单笔详情补齐 → 输出 `StandardOrderDTO` |
| `FulfillmentSyncAdapter` | 快递公司编码映射、整单/拆包发货回传平台、运单号修改 |
| `AfterSaleSyncAdapter` | 退款/退货单推送解析与增量拉取、退货物流单号同步 |
| `PiiDecryptAdapter` | 受控按需解密收件人 PII（带配额保护与审计埋点） |
| `WaybillProvider` | **Phase 2 预留**：电子面单取号与云打印；MVP 仅提供 `ManualWaybillProvider` |
| `BillSyncAdapter` | **Phase 2 预留**：拉取平台资金/结算账单及外部广告投放平台消耗账单（巨量千川/万相台/腾讯广告等，支持 API 增量或大文件异步下载），统一转为标准账单 DTO 交由 `finance` 域落库与对账 |

---

## 2. 三平台关键差异与适配策略

| 维度 | 淘宝（TOP / 奇门 / 聚石塔） | 抖店（抖音电商开放平台） | 微信小店（视频号小店） |
| :--- | :--- | :--- | :--- |
| **SaaS 授权与续期** | ISV OAuth 2.0（`access_token`/`refresh_token`），线上正式订单需预留聚石塔/奇门合规部署边界 | ISV 工具型应用 OAuth 2.0（Token 约 7 天、Refresh 14 天），**过期前主动刷新 + Redisson 锁防并发刷新失效** | 第三方服务商模式（`component_access_token` + 商家 `authorizer_access_token` 2 小时有效），Redis 缓存并在剩余 20 分钟前主动刷新 |
| **实时推送 + 兜底** | TMC/奇门消息推送 + 定时增量拉单（窗口重叠 2 分钟防边界漏单） | HTTP Webhook（校验 `event-sign` 并快速返回 `code=0` 入 RocketMQ 异步处理）+ 定时增量拉单 | 加密事件回调（验 `msg_signature` + AES 解密后入 MQ）+ 定时列表/详情增量补齐 |
| **达人 / 团长 / MCN 归因** | 淘宝直播/淘客归因字段可能延迟回流：拉单先落基础订单，支持异步补齐事件回填 `platform_order_item` 达人与佣金 | 订单/精选联盟直接返回达人 ID/昵称、直播间 ID、招商团长 ID、预估达人佣金与团长服务费，拉单即落双轨归因与佣金快照 | 视频号达人/推客/分销团长字段与预估佣金同步映射到 `platform_order_item` 统一归因模型 |
| **收件人 PII 合规** | 返回 `oaid` / 密文；按平台风控配额按需解密，严禁批量全量解密 | 返回加密字段（如 `encrypt_post_*`），严格受平台解密日配额与频次管控 | 脱敏/隐私号机制，按平台接口受控获取 |
| **发货与快递编码** | 按系统标准快递编码映射淘宝快递代码；支持拆包回传 | 映射抖店快递代码；支持整单/子单拆包发货回传 | 映射微信小店快递公司 ID；支持电子/手工运单回传 |

---

## 3. 关键工程防线

### 3.1 Token 续期与凭证安全
- 所有 `access_token` / `refresh_token` 在 `platform_shop` 表中 AES 加密落库；Redis 仅缓存短期有效态（带 `tenant_id` 前缀）。
- 定时巡检任务按 `token_expire_at` 提前触发续期，按 `shop_id` 加 Redisson 分布式锁，避免多实例并发刷新导致前一次刷新拿到的 Token 被平台作废。
- 续期失败立刻标记 `auth_status = EXPIRED` 并推送租户管理员重新授权提醒。

### 3.2 限流、防重与双保险拉单
- **Webhook 极速响应**：回调接口只做「验签 + 解密 + 投递 RocketMQ」即返回 200，耗时 `< 100ms`，防止平台超时重推风暴。
- **增量补偿游标**：`channel_sync_cursor` 每 5~10 分钟按店铺拉取增量订单（回拨 2 分钟重叠窗口），靠 `platform_order` 唯一索引与 `mq_consume_log` 保证幂等不重单。
- **独立限流器**：按 `(platform_type, shop_id)` 配置 Redisson 令牌桶限流，配合 RocketMQ 延迟消息退避重试，避免单租户大促触发整个 ISV 应用级限流。

### 3.3 PII 按需解密与 Phase 2 无明文演进
- 拉单入库时保留平台原始密文/凭证（如淘宝 `oaid`、抖店密文）到 `raw_payload_cipher` 及三列 PII 字段，**拉单阶段不触发平台明文解密接口**，保护解密配额。
- MVP 阶段仅在授权人员点击「查看明文」或导出配货打单清单时，按需调用 `PiiDecryptAdapter` 并强制写入 `VIEW_PII` 审计日志。
- Phase 2 接入电子面单后，优先直接传递平台密文/`oaid` 取号，实现发货全程不接触明文。

### 3.4 快递公司编码统一映射
- 通过系统级表 `sys_platform_carrier_mapping` 维护内部标准快递编码（`SF`/`ZTO`/`YTO`/`YD`/`STO`/`JD`/`EMS` 等）与各平台快递代码的映射，仓管录入/导入运单号只认内部标准快递码，由 `FulfillmentSyncAdapter` 自动翻译为目标平台编码。

### 3.5 开发与联调期 `MOCK` 渠道适配器
- 在 `channel-adapter` 内置一套与真实适配器同构的 `MOCK` 驱动（开发/测试环境启用），支持一键生成含**组合装 + 效期 SKU + 带货达人 + 招商团长 + 退款拦截**的模拟三平台订单，确保在未拿到正式 ISV 线上资质/聚石塔环境前即可跑通全链路集成测试。

### 3.6 资金账单双轨接入与防重策略（API 拉取 + Excel/CSV 导入）
因淘宝/支付宝等平台常受资金 API 权限与历史天数限制，且快递月结单多为网点 Excel，账单接入采用 **API 自动拉取 + 文件导入双轨并行**，通过**三道防线**根治重复入账：
1. **第一道防线（行级幂等唯一键）**：`platform_fund_bill` / `carrier_freight_bill` / `ad_spend_bill` 建立 `UNIQUE(tenant_id, 主体ID, bill_dedup_key, voided_batch_id)`；`bill_dedup_key` 优先取平台原生唯一账单流水号（API 与后台导出 CSV 一致），无原生流水号时按标准化业务指纹 `SHA-256` 计算，重复行自动 `SKIP` 并计入 `bill_import_batch.skipped_rows`。
2. **第二道防线（店铺级账期水位线隔离）**：`platform_shop` 维护 `bill_sync_mode`（`API_ONLY`/`FILE_ONLY`/`HYBRID_CUTOFF`）与 `bill_api_start_date`；同一店铺同一账期原则上不混用 API 与文件导入（常见为水位线之前用 CSV 补录历史账，之后全走 API）。若导入文件的账期与已存在的 API 账期重叠，导入预校验阶段直接阻断告警，仅允许财务显式勾选「仅按幂等键补录缺失流水」后放行。
3. **第三道防线（文件指纹与批次作废机制）**：`bill_import_batch.file_sha256` 拦截同文件重复上传；若外部网点发来更正版账单，严禁覆写历史明细，而是在未超过 `accounting_lock_date` 前整批作废旧批次（将旧批次明细 `voided_batch_id` 置为原 `batch_id` 以释放唯一索引）再导入新批次。
