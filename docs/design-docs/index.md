# Design Docs Index

所有架构与技术设计文档的唯一索引。新增或更新设计文档时，同步维护下表。

## 文档目录

| 文档 | 主题 | 状态 | 最后验证 |
| :--- | :--- | :--- | :--- |
| [core-beliefs.md](./core-beliefs.md) | Agent-first 核心工程信念与约束 | Active | 2026-12-23 |
| [domain-ontology.md](./domain-ontology.md) | 领域本体论（6 大类本体、关系拓扑图与 7 条不可违背公理） | Active | 2026-12-23 |
| [audit-log-and-oss-archive.md](./audit-log-and-oss-archive.md) | 严格用户操作审计日志与每日 OSS 归档设计 | Active | 2026-12-23 |
| [module-architecture-and-phase2-readiness.md](./module-architecture-and-phase2-readiness.md) | MVP 8 模块划分与 Phase 2（电子面单/采购/财务/WMS/报表）前置兼容设计 | Active | 2026-12-23 |
| [money-and-allocation.md](./money-and-allocation.md) | 全局金额（BIGINT 分）与确定性分摊规范 | Active | 2026-12-23 |
| [database-ddl-blueprint.md](./database-ddl-blueprint.md) | 核心数据库表结构蓝图（70 表，含 MVP 与 Phase 2 财务对账等前置兼容字段） | Active | 2026-12-23 |
| [core-state-machines-and-flows.md](./core-state-machines-and-flows.md) | 核心状态机与异常流转（审单拆合单、FEFO 锁库、运单回传、退货拦截） | Active | 2026-12-23 |
| [channel-adapter-design.md](./channel-adapter-design.md) | 淘宝 / 抖店 / 微信小店渠道适配设计（授权、拉单、归因、PII、Mock） | Active | 2026-12-23 |

## 状态说明

- `Draft`：起草中，尚未评审通过。
- `Active`：已生效，当前实现应与其保持一致。
- `Superseded`：已被新设计取代，保留作历史参考（需注明替代文档链接）。
