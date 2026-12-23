# Audit Log & Daily OSS Archive Design（严格用户操作审计日志与每日 OSS 归档设计）

> 状态：Active（已确认：MySQL 热存 90 天、每日 02:00 归档、OSS WORM 保留 3 年）

## 1. 目标与边界

本设计覆盖**用户操作审计日志（Audit Log）**，用于多租户 SaaS 电商 ERP 的事后查证、追责与合规审计，与研发排障用的系统运行日志（Logback Application Log）分离管理。

核心目标：
- **全覆盖不遗漏**：所有写操作 + 高敏读操作均留痕，禁止绕过。
- **不可篡改（Append-Only）**：业务侧无修改/删除入口，归档文件带 SHA-256 校验与对象存储 WORM 保护。
- **冷热分离、可查证**：热数据支持后台实时检索，全量日志按天自动归档到 S3/OSS 长期留存。

## 2. 必须记录的操作范围

1. **所有写操作（强制兜底）**：
   - 业务接口使用 `@AuditLog(module, action, bizType, bizIdSpEL)` 注解声明语义与变更快照。
   - 同时配置全局兜底拦截器：对所有未标注 `@AuditLog` 且非白名单的 `POST / PUT / PATCH / DELETE` 请求自动记录基础操作日志，防止开发人员漏加注解。
2. **高敏读与导出操作（显式必记）**：
   - 查看收件人明文 PII（姓名、手机号、详细地址）。
   - 导出 Excel/CSV（订单、库存、财务对账等，记录筛选条件与导出行数）。
   - 登录、登出、登录失败、踢人下线、密码/角色/数据权限变更。
   - 店铺 OAuth 授权/解绑、库存手工调整/盘盈盘亏、强制审单/拆合单/取消订单、下载历史审计归档。

## 3. 数据模型（`sys_audit_log`）

表采用 MySQL 按月范围分区（`PARTITION BY RANGE`），全表强制带 `tenant_id`：

| 字段 | 说明 |
| :--- | :--- |
| `id` | 全局有序雪花 ID（主键，复合分区键含 `occurred_at`） |
| `tenant_id` | 租户 ID（仅从登录态/受控上下文获取） |
| `trace_id` | 全链路追踪 ID（关联系统运行日志与 MQ 消息） |
| `operator_id` / `operator_name` | 操作人 ID 与当时姓名快照 |
| `client_type` / `client_ip` / `user_agent` | 来源端（`PC` / `MP_WEIXIN` / `H5`）、IP 与终端信息 |
| `module` / `action` | 业务域（如 `order`/`inventory`）与动作码（如 `APPROVE_ORDER`/`VIEW_PII`） |
| `biz_type` / `biz_id` | 业务对象类型与业务主键（订单号、SKU、运单号等，建联合索引方便按单查证） |
| `request_summary` | 脱敏后的请求参数摘要（JSON，严禁记录密码/Token/明文密钥） |
| `before_snapshot` / `after_snapshot` | 变更前/变更后关键字段快照（JSON，便于一眼核对改了什么） |
| `status` / `error_code` / `error_msg` | 执行结果（`SUCCESS` / `FAIL`）与失败原因 |
| `cost_ms` / `occurred_at` | 耗时与精确到毫秒的操作时间 |
| `record_hash` | `SHA-256` 行摘要（基于关键字段计算，用于防篡改校验） |

## 4. 写入策略（性能与不丢日志的平衡）

- **高敏/资金库存关键动作（同步落库）**：权限变更、店铺授权、库存手工调整、查看 PII、批量发货等，在业务事务内或紧随事务同步写入 `sys_audit_log`，确保绝对不丢。
- **高频普通操作（RocketMQ 异步批量落库）**：通过独立 Topic 发送审计事件并批量写库；若 MQ 异常，降级写本地安全缓冲文件并触发告警，由补偿任务补入数据库。
- **不可变约束**：应用层不提供任何 `UPDATE` / `DELETE` 接口；数据库账号对 `sys_audit_log` 仅保留 `INSERT` / `SELECT`（分区清理使用独立运维任务账号）。

## 5. 每日自动归档到 OSS / S3

### 5.1 归档任务流程
- 每日凌晨 `02:00`（带 Redisson 分布式锁）扫描 **T-1（昨日 00:00:00 ~ 23:59:59.999）** 全量审计日志，按 `tenant_id` 分片导出并上传至 S3 兼容对象存储（阶段 1 为 MinIO + 异地同步到低成本云 OSS，阶段 2 直连云 OSS/COS）。
- 上传完成后写入归档台账表 `sys_audit_archive_record`（记录 `tenant_id`、`archive_date`、`row_count`、`object_key`、`sha256`、`status`）；任何租户归档失败自动延迟重试并触发告警。

### 5.2 对象路径与格式
- **数据文件**：`audit-logs/{tenant_id}/{yyyy}/{MM}/{yyyy-MM-dd}.jsonl.gz`
  - 采用 GZIP 压缩的 **JSON Lines**（每行一条完整审计 JSON），压缩比高且支持流式读取、直接导入分析工具或人工下载查证。
- **校验清单**：`audit-logs/{tenant_id}/{yyyy}/{MM}/{yyyy-MM-dd}.manifest.json`
  - 记录 `tenantId`、`archiveDate`、`rowCount`、`firstId`、`lastId`、`sha256`、`archivedAt`，查证时先验哈希再读数据。

### 5.3 防删改与生命周期（冷热分层）
- **热数据（MySQL）**：默认保留 **90 天**（可配置为 180 天），支持 PC 后台按单号、操作人、模块、时间实时筛选；过期按月 `DROP PARTITION` 清理（清理前必须校验对应月份每日 `sys_audit_archive_record` 均为 `VERIFIED`）。
- **冷数据（OSS/S3）**：
  - 启用 **合规保留策略（WORM / Object Lock）**，在保留期（建议 **3 年**）内禁止任何账号覆盖或删除。
  - 配置 OSS 生命周期：如 90 天转低频访问、365 天转归档存储，降低长期存储成本。

## 6. 事后查证方式

- **90 天内（热查）**：PC 后台「审计日志」页按 `biz_id`（订单号/SKU）、操作人、动作、时间范围秒级查询，支持查看变更前后 Diff。
- **90 天外（冷查）**：PC 后台「历史归档查证」按租户 + 日期定位归档记录，后端校验 `manifest.json` 的 `sha256` 后提供临时预签名下载链接（或服务端流式按单号过滤返回结果），且**本次查证行为本身也会记入审计日志**。
