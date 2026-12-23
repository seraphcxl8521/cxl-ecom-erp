# ARCHITECTURE.md

`cxl-ecom-erp`（多租户 SaaS 电商 ERP）系统架构总览。具体专题设计见 `docs/design-docs/index.md`，前端细则见 `docs/FRONTEND.md`，可靠性与安全标准见 `docs/RELIABILITY.md`、`docs/SECURITY.md`。

## 1. 技术栈总览

- **仓库与架构形态**：Monorepo + 模块化单体（Modular Monolith），保证订单/库存强事务一致性，同时通过模块边界为后期按角色独立扩缩容留口。
- **后端（`backend/`）**：
  - Java 21 (LTS) + Spring Boot 3.x + Maven
  - MySQL 8 + MyBatis-Plus（含多租户拦截器）+ Flyway（DDL 版本管理）
  - Redis 7 + Redisson（缓存、Session、分布式锁、幂等防重）
  - RocketMQ 5.x（订单履约事件、顺序消息、延迟重试、异步拉单削峰）
  - Sa-Token（统一租户员工账号体系、RBAC + 店铺/仓库数据权限、PC 与移动端多端登录）
  - SpringDoc OpenAPI 3（前后端接口契约）+ FastExcel（批量导入导出）
  - 对象存储：统一 S3 兼容协议（前期 Docker MinIO，后期切阿里云 OSS / 腾讯云 COS）
- **前端**：
  - PC 管理端（`web/`）：Vue 3 + TypeScript + Vite + Pinia + Vue Router + Ant Design Vue
  - 内部移动端（`mobile/`）：uni-app（Vue 3 + TypeScript + Vite）+ Wot Design Uni，一套代码编译**微信小程序 + H5**（仅限租户内部员工操作使用）
- **首批对接渠道**：淘宝（TOP / 奇门/聚石塔合规预留）、抖店、微信小店。

## 2. 规划仓库目录（Monorepo）

```text
cxl-ecom-erp/
├── backend/              # Java 21 + Spring Boot 3 模块化单体
├── web/                  # PC 管理端（Vue 3 + Ant Design Vue）
├── mobile/               # 内部移动端（uni-app Vue 3 → 微信小程序 + H5）
├── deploy/               # Docker Compose、Nginx 配置与备份脚本
└── docs/                 # 架构、产品、执行计划与参考文档
```

## 3. 领域划分（Domains，一二期统一边界）

详细模块规则与 Phase 2 前置兼容设计见 `docs/design-docs/module-architecture-and-phase2-readiness.md`。

| 阶段 | 领域模块 | 核心职责 |
| :--- | :--- | :--- |
| **MVP 底座** | `tenant-iam` | 租户管理、员工账号、RBAC、店铺/仓库数据权限、PC + 内部移动端统一登录 |
| **MVP 底座** | `audit-log` | 严格用户操作审计（全写兜底 + 高敏读留痕 + Diff）与每日 OSS 归档查证 |
| **MVP 底座** | `job-export` | FastExcel 异步导入导出与定时任务监控 |
| **MVP 核心** | `product` | 内部商品/SKU、**组合装 BOM**、**批次/效期属性**、多平台商品映射、**带货达人 & 招商团长/MCN 档案** |
| **MVP 核心** | `channel-adapter` | 淘宝、抖店、微信小店开放平台对接（授权续期、拉单含达人/团长归因、验签、隐私解密、发货回传、预留电子面单 SPI） |
| **MVP 核心** | `order` | 平台原始单（只读，含行级达人/团长/MCN 归因与双轨佣金快照）与内部履约单分离、审单、异常拦截、拆合单、组合装自动拆解 |
| **MVP 核心** | `inventory` | 多仓 + 默认库位 + **批次/效期库存（FEFO 先到期先出）**、三层库存口径、临期预警/冻结、**简易入库单**、不可变成本流水 |
| **MVP 核心** | `fulfillment` / `after-sale` | 配货拣货（含移动端扫码）、**导入/扫码录运单号 + 自动回传平台**、退款拦截与退货验货入库 |
| **Phase 2（已前置兼容）** | `waybill` / `procurement` / `finance` / `wms` / `analytics` | 电子面单取号云打印、完整采购审批对账、平台资金账单与毛利核算、多库位精细 WMS、经营分析报表 |

## 4. 分层与依赖方向

后端每个业务域内遵循单向依赖：

`interfaces (Controller / MQ Consumer / Job)` → `application (UseCase / 事务编排)` → `domain (领域模型 / 状态机 / 领域服务)` → `infrastructure (MyBatis-Plus Mapper / Redis / RocketMQ / S3 / Channel SDK)`

- **硬约束**：
  - `channel-adapter` 是唯一允许引用外部电商平台 SDK/协议的模块；`order`/`inventory`/`fulfillment` 只依赖内部标准模型。
  - 禁止跨领域直接查对方 Mapper 表；跨领域协作通过 Application Service 或 RocketMQ 领域事件完成。
  - 严格无状态：应用容器不落本地业务文件、不存内存 Session、定时任务必须带 Redisson 分布式锁。

## 5. 多租户 SaaS 隔离约定

- 采用 **共享库共享表 + `tenant_id` 行级隔离**（MyBatis-Plus `TenantLineInnerInterceptor` 全局自动注入），即使前期仅部署单客户也强制按租户模型建表与运行。
- `tenant_id` 全链路透传：HTTP 上下文 → MySQL 行过滤 → Redis Key 前缀 → RocketMQ 消息属性 → S3/OSS 路径前缀 → 日志 MDC。具体安全约束见 `docs/SECURITY.md`。

## 6. 部署与演进架构（前期全 Docker → 后期云托管多租户）

所有基础设施统一通过标准协议与环境变量注入，**两阶段切换零业务代码改造**：

| 组件 | 阶段 1：单客户起步（1~2 台 ECS 全 Docker） | 阶段 2：多租户 SaaS 扩展（云托管集群） |
| :--- | :--- | :--- |
| **接入与应用** | Nginx + Spring Boot 容器（推荐 ECS-1 独立部署应用层） | SLB/ALB + 多台无状态 ECS / K8s；按 Spring Profile 拆分 API 节点与渠道同步 Worker 节点 |
| **MySQL** | Docker MySQL 8（ECS-2，挂云盘卷 + binlog + 每日外部备份） | 云 RDS 主备高可用 + 报表只读库 |
| **Redis** | Docker Redis 7（AOF 持久化） | 云托管 Redis 主备版 |
| **RocketMQ** | Docker RocketMQ 5.x（NameServer + Broker 内嵌 Proxy） | 云托管 RocketMQ 5.x（如阿里云 Serverless/标准版） |
| **对象存储** | Docker MinIO（S3 协议） | 阿里云 OSS / 腾讯云 COS（同 S3 协议） |

- **起步机器建议**：推荐 **2 台 4C8G**（ECS-1 跑无状态应用，ECS-2 仅内网跑数据中间件）或 **1 台 8C16G**，确保 MySQL、JVM 与 RocketMQ 5.x 内存充裕。
