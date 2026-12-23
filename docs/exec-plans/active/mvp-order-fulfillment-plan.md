# MVP Execution Plan：电商订单履约闭环（阶段 1）

> 状态：Active（待开发启动）  
> 创建日期：2026-12-23  
> 适用范围：多租户 SaaS 电商 ERP 第一阶段（兼容 1~2 台 ECS 全 Docker 交付与后期云托管多租户演进）

## 1. 目标与背景

在严格遵循已生效架构与设计规范的前提下，按垂直切片完成 `cxl-ecom-erp` 第一阶段 MVP：跑通 **淘宝、抖店、微信小店** 的商品/组合装映射、批次/效期 FEFO 库存管理、带货达人/招商团长/MCN 归因、审单拆合单、导入/扫码录运单号并异步回传发货、退款拦截与退货入库，以及严格用户操作审计日志与每日 OSS 归档。

**本计划明确不做（留待 Phase 2，表结构与接口已前置兼容）**：
- 电子面单取号与云打印；
- 完整采购审批与供应商对账；
- 平台资金账单自动拉取与财务总账；
- 多库位/货架精细化 WMS；
- 外部客户/分销商/C 端买家订货端。

## 2. 关键决策与权威引用

所有实现必须直接遵循以下 `Active` 权威文档（不在此重复定义）：
- 总体技术栈、领域边界与两阶段部署：[ARCHITECTURE.md](../../../ARCHITECTURE.md)
- 模块边界与 Phase 2 前置兼容：[module-architecture-and-phase2-readiness.md](../../design-docs/module-architecture-and-phase2-readiness.md)
- 39 表数据库蓝图：[database-ddl-blueprint.md](../../design-docs/database-ddl-blueprint.md)
- 金额（`BIGINT` 分）与确定性分摊：[money-and-allocation.md](../../design-docs/money-and-allocation.md)
- 核心状态机与异常流转：[core-state-machines-and-flows.md](../../design-docs/core-state-machines-and-flows.md)
- 三平台渠道适配：[channel-adapter-design.md](../../design-docs/channel-adapter-design.md)
- 审计日志与每日 OSS 归档：[audit-log-and-oss-archive.md](../../design-docs/audit-log-and-oss-archive.md)
- 建表与框架硬约束：[spring-boot-mybatis-plus-llms.txt](../../references/spring-boot-mybatis-plus-llms.txt)

---

## 3. 分阶段实施步骤与验证标准

### M0：Monorepo 工程骨架、Docker 基础设施与 Flyway DDL
- **交付物**：
  - `deploy/docker-compose.yml`（MySQL 8 + Redis 7 + RocketMQ 5.x 内嵌 Proxy + MinIO + Nginx）及 MySQL 每日备份脚本模板。
  - `backend/`：Java 21 + Spring Boot 3 + Maven 模块化单体骨架（配好 MyBatis-Plus、Flyway、Redisson、RocketMQ 5.x、Sa-Token、SpringDoc OpenAPI 3、FastExcel、S3 客户端、Jackson `Long→String`）。
  - Flyway `V1__init_*.sql` 落地 61 张核心表 + 自动生成 `docs/generated/db-schema.md` 的脚本。
  - `web/`（Vue 3 + TS + Vite + Pinia + Ant Design Vue）与 `mobile/`（uni-app Vue 3 + TS + Wot Design Uni）基础工程与统一 HTTP/鉴权封装。
- **验证标准**：
  - `docker compose up -d` 全部容器健康；
  - 后端启动自动完成 Flyway 迁移并生成 `docs/generated/db-schema.md`；
  - `mvn test`、`web`（`vue-tsc --noEmit && build`）、`mobile`（H5 & 微信小程序编译）全部通过。

### M1：多租户底座、IAM 权限、金额分摊工具与严格审计归档
- **交付物**：
  - `tenant-iam`：租户初始化、树形部门（`sys_dept`）、员工账号、系统权限目录树（`sys_permission`）、RBAC 功能权限、店铺/店铺组/仓库/仓库组/部门数据权限、PC + 移动端统一登录与设备管理。
  - 公共能力：`MoneyAllocator`（最大余数法 + 累计倒挤 + 上限裁剪 + 零权重降级）、PII 三列加解密与盲索引工具。
  - `audit-log`：`@AuditLog` + 全局写请求兜底拦截器、高敏同步落库 + 普通异步批量落库、每日 `02:00` 归档 `.jsonl.gz` + `.manifest.json` 到 MinIO/S3 与后台查证接口。
  - `job-export` & `biz-tag` & `biz-group`：FastExcel 异步导入导出任务框架与下载接口；全单据与系统商品通用自定义标签管理、批量打标/去标与单标/AND/OR/NOT 高效筛选；支持平台/店铺/仓库/品牌/系统商品的树形多对多通用分组管理。
- **验证标准**：
  - 多租户隔离集成测试通过（租户 A 无法读/改租户 B 数据，前端伪造 `tenant_id` 无效）；
  - `MoneyAllocator` 单元测试覆盖尾差、上限裁剪、零权重与多次部分退款累计倒挤 100% 通过；
  - 手动触发审计归档任务生成 `.jsonl.gz` 与 `.manifest.json`，SHA-256 校验通过且查证下载行为本身入审计日志。

### M2：商品/组合装、批次效期档案、仓库/供应商与简易入库
- **交付物**：
  - `product`：品牌主档、多级商品分类、系统 SPU/SKU（含组合装 BOM、批次/效期规则）、线上商品档案（`platform_product`/`platform_product_sku`）与映射、`partner_org`（招商团长/MCN）、`creator` & `creator_platform_account`。
  - `inventory`：供应商/仓库/默认库位自动初始化、统一出入库单（`stock_order`，含简易采购入库与过期销毁/破损报损/其他出库）、仓间调拨单、盘点单、不可变成本流水 `inventory_txn`、每日临期预警与过禁发期自动冻结任务。
  - PC 管理端对应页面 + 内部移动端扫码盘点/入库核对页。
- **验证标准**：
  - 简易入库单确认后准确生成 `inventory_batch`、`inventory_balance`、`inventory_txn` 且成本守恒；
  - 模拟临期/过期日期执行扫描任务，正确流转 `WARNING` / `FORBID_SALE` 并将未预占可用库存转入 `frozen_qty`。

### M3：渠道适配骨架 + `MOCK` 驱动、订单审单拆合单与 FEFO 锁库
- **交付物**：
  - `channel-adapter`：系统级平台与快递主档（`sys_platform`、`sys_carrier`、`sys_platform_carrier_mapping`）、租户快递网点（`tenant_carrier`）、6 个统一 SPI、`platform_shop`、`channel_sync_cursor` 与内置 `MOCK` 渠道驱动（可一键生成含组合装、效期 SKU、达人/团长/MCN 归因与双轨佣金的模拟平台订单）。
  - `order`：平台原始单只读入库、达人自动建档、履约单生成与组合装拆解分摊、4 类异常拦截、无预占态拆合单、FEFO 防死锁批次预占与释放。
  - PC 端审单工作台（支持按店铺、达人、团长、异常原因筛选、拆合单、查看脱敏/审计明文 PII）。
- **验证标准**：
  - Mock 推单全链路跑通：原始单幂等入库 → 达人/团长归因与双轨佣金落库 → 组合装拆解金额一分不差 → FEFO 优先锁定最早合格批次并跳过禁发批次；
  - 并发锁库压测下无死锁、无负可用库存、无超卖。

### M4：拣货发货、运单导入/扫码出库、异步回传与基础售后退货
- **交付物**：
  - `fulfillment`：拣货波次单（支持单品/多品/达人专场波次）、PC FastExcel 批量导入运单号、PC/移动端扫码核对批次与录入运单号、确认出库实扣库存与批次成本、RocketMQ 事务消息 + 延迟退避重试异步回传平台与失败队列一键重推。
  - `after-sale`：平台原始售后单（只读）与内部售后单双层分离，支持退款推送实时拦截、无平台单手工补发/换货、已发货退货移动端扫码验货区分良品/次品/缺件回库并联动 `RESEND_ORDER`。
- **验证标准**：
  - 端到端自动化集成测试全绿：简易入库 → Mock 拉单 → 审单 FEFO → 扫码/导入运单出库 → 异步回传成功与限流延迟重试 → 退款拦截与退货良品/次品回库（全程库存与成本账实一致）。

### M5：淘宝 / 抖店 / 微信小店真实开放平台对接与联调
- **交付物**：
  - 落地三平台真实 `ChannelAuthAdapter`、`OrderSyncAdapter`、`FulfillmentSyncAdapter`、`AfterSaleSyncAdapter`、`PiiDecryptAdapter` 及标准快递编码映射配置。
- **验证标准**：
  - 三平台沙箱或真实测试店铺跑通 OAuth 授权续期、Webhook 验签 + 增量补偿拉单、达人/团长归因解析、按需 PII 解密审计与发货运单回传。

### M6：老板/主管看板、阶段 1 生产 ECS 部署包与种子客户验收
- **交付物**：
  - PC 首页 + 移动端老板/主管实时看板（今日单量/销售额/待审异常/待发货/临期预警/按达人单量与退款率）。
  - `deploy/prod-ecs/`：2 台 ECS（应用机 + 数据机）生产 Docker Compose、Nginx HTTPS 配置、MySQL `binlog` + 每日外部 OSS 定时备份与恢复演练手册。
- **验证标准**：
  - 按 [new-user-onboarding.md](../../product-specs/new-user-onboarding.md) 验收：新租户 15 分钟内完成仓库创建、店铺授权、商品映射并跑通首笔订单履约闭环；
  - 完成一次 MySQL 备份恢复演练与一次 OSS 审计归档冷查验哈希演练。

---

## 4. 进度日志

- `2026-12-23`：完成全部 7 份核心设计文档定稿（`Active`），创建本 MVP 执行计划；待确认后启动 M0。
