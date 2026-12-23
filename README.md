# cxl-ecom-erp

面向多租户 SaaS 场景的现代电商 ERP 系统，聚焦**多平台订单履约、组合装拆解、食品/美妆/保健品批次效期 FEFO 管理、带货达人/招商团长/MCN 归因**与**严格防篡改操作审计**。

> 当前处于架构与设计定稿阶段（MVP 执行计划 M0 即将启动）。

## 核心特性（MVP + Phase 2 前置兼容）

- **多租户 SaaS 与渐进部署**：全链路 `tenant_id` 隔离，前期支持 1~2 台 ECS 全 Docker 快速交付单客户，后期零业务代码改造平滑切换至云 RDS / 云 Redis / 云托管 RocketMQ 5.x / 云 OSS 多租户集群。
- **核心域内外双层解耦**：商品（线上商品 ↔ 系统商品）、订单（平台原始单 ↔ 内部履约单）、售后（平台原始售后 ↔ 内部售后处理单）及外部财务账单全链路双层分离，支持拆单、合单、跨仓独立赠品单与无主退货件管理。
- **多渠道对接**：首批支持 **淘宝 / 天猫、抖店、微信小店**（业务平台码与底层技术适配器解耦），内置 `MOCK` 驱动支持全链路联调测试。
- **批次效期与五维库存**：支持组合装（1 层 BOM + 订单快照防变更）、耗材（`CONSUMABLE` SKU）、一物多码与箱规换算、正次品显式管理及正转次/次转正、FEFO（先到期先出）防死锁锁库与临期禁发自动冻结。
- **直播带货、达人 / 招商团长 / MCN 归因与金额守恒**：支持直播场次（`live_session`）管理、预售与承诺发货 SLA 排程及大促库存配额；订单行级记录达人佣金与团长服务费双轨快照；全系统金额采用 `BIGINT`（分）+ 确定性分摊算法（最大余数法 / 累计倒挤法），支持财务月结锁账。
- **全链路账单接入与财务对账（Phase 2 骨架一次到位）**：覆盖平台资金账单、快递月结运费账单、广告投放消耗账单（千川/万相台/腾讯广告/小红书聚光，严格区分现金实耗与赠款消耗并防充值重算）、其他经营费用单（坑位费/MCN 保底/仓租/软件费）及供应商应付对账；采用 API + Excel/CSV 双轨接入与三道防重机制，打通发货预估毛利 → 对账实结毛利与经营净利。
- **严格操作审计与每日 OSS 归档**：全写兜底拦截 + 高敏读留痕，MySQL 按月分区热存 90 天 + 每日自动归档 `.jsonl.gz` & SHA-256 清单至 OSS（WORM 保留 3 年）。
- **PC + 内部移动端统一作业**：PC 管理端承载高频批量作业；内部移动端（微信小程序 + H5）聚焦仓管扫码拣货/盘点/退货验货与老板经营看板。

## 技术栈

| 层级 | 选型 |
| :--- | :--- |
| **后端** | Java 21 (LTS) · Spring Boot 3.x · Maven · MySQL 8 · MyBatis-Plus · Flyway · Redis 7 / Redisson · RocketMQ 5.x · Sa-Token · SpringDoc OpenAPI 3 · FastExcel · S3/MinIO/OSS |
| **PC 管理端** | Vue 3 · TypeScript · Vite · Pinia · Vue Router · Ant Design Vue |
| **内部移动端** | uni-app（Vue 3 + TypeScript + Vite）· Wot Design Uni（一套代码输出微信小程序 + H5） |
| **基础设施** | Docker · Docker Compose · Nginx |

## 仓库结构（规划）

```text
cxl-ecom-erp/
├── AGENTS.md           # Agent 知识查询入口地图与协作约定
├── ARCHITECTURE.md     # 系统总览、技术栈、领域边界与两阶段部署演进
├── docs/               # 领域本体论、核心设计文档、执行计划与技术栈参考
├── backend/            # Java 21 + Spring Boot 3 模块化单体（M0 初始化）
├── web/                # PC 管理端（M0 初始化）
├── mobile/             # 内部移动端（M0 初始化）
└── deploy/             # Docker Compose、Nginx 与备份脚本（M0 初始化）
```

## 文档导航

所有设计与规范遵循单真相源（Single Source of Truth），查阅入口如下：

- **Agent 入口地图与协作规范**：[AGENTS.md](./AGENTS.md)
- **系统架构总览**：[ARCHITECTURE.md](./ARCHITECTURE.md)
- **领域本体论（6 大本体与 7 条公理）**：[docs/design-docs/domain-ontology.md](./docs/design-docs/domain-ontology.md)
- **全部设计文档索引（70 表蓝图 / 状态机 / 渠道 / 金额分摊 / 财务对账 / 审计归档）**：[docs/design-docs/index.md](./docs/design-docs/index.md)
- **产品定位与 MVP 范围**：[docs/PRODUCT_SENSE.md](./docs/PRODUCT_SENSE.md)
- **MVP 分阶段开发执行计划（M0–M6）**：[docs/exec-plans/active/mvp-order-fulfillment-plan.md](./docs/exec-plans/active/mvp-order-fulfillment-plan.md)

## License

详见 [LICENSE](./LICENSE)。
