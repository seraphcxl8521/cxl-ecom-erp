# AGENTS.md

`cxl-ecom-erp`（多租户 SaaS 电商 ERP）的 Agent 入口地图。本文件只做索引与路由，不堆放长篇细节；具体事实以对应文档为唯一真相源（Single Source of Truth）。

## 知识查询规则

遇到项目背景、业务规则、架构边界、设计决策、执行计划、质量/安全/可靠性要求或外部技术参考时，先按下方目录定位并读取对应文档，再动手检索代码或修改实现：

```text
AGENTS.md                 # 入口地图与知识路由（本文件）
ARCHITECTURE.md           # 系统总览、技术栈、领域划分、多租户与部署演进
docs/
├── design-docs/          # 设计文档与核心工程原则
│   ├── index.md          # 设计文档索引与验证状态
│   └── core-beliefs.md   # Agent-first 工程信念与底层约束
├── exec-plans/           # 执行计划与技术债
│   ├── active/           # 进行中的执行计划
│   ├── completed/        # 已归档的执行计划
│   └── tech-debt-tracker.md
├── generated/            # 脚本自动生成的文档（勿手改）
│   └── db-schema.md      # 数据库 Schema 快照（由 Flyway/DDL 生成）
├── product-specs/        # 产品规格说明
│   ├── index.md          # 产品规格索引
│   └── new-user-onboarding.md
├── references/           # 供 Agent 查阅的外部技术参考（*-llms.txt）
│   ├── design-system-reference-llms.txt
│   ├── spring-boot-mybatis-plus-llms.txt
│   ├── rocketmq-5-llms.txt
│   └── uniapp-vue3-llms.txt
├── DESIGN.md             # 系统设计与视觉/交互规范总览
├── FRONTEND.md           # 前端（PC + 内部移动端）架构与开发约定
├── PLANS.md              # 规划方式与执行计划生命周期说明
├── PRODUCT_SENSE.md      # 产品直觉、MVP 范围与业务取舍标准
├── QUALITY_SCORE.md      # 各领域/模块质量评分与缺口追踪
├── RELIABILITY.md        # 可靠性目标、容错、MQ/备份与可观测性标准
└── SECURITY.md           # 多租户隔离、认证授权、渠道安全与合规要求
```

## 按场景查阅

- **了解整体架构、技术栈、模块边界或部署演进** → `ARCHITECTURE.md`
- **查阅历史设计决策或编写新设计** → `docs/design-docs/index.md`、`docs/design-docs/core-beliefs.md`
- **查询需求、MVP 范围或验收口径** → `docs/product-specs/index.md`、`docs/PRODUCT_SENSE.md`
- **接手/拆分/归档任务或排查技术债** → `docs/PLANS.md`、`docs/exec-plans/active/`、`docs/exec-plans/tech-debt-tracker.md`
- **查阅数据库表结构** → `docs/generated/db-schema.md`
- **处理界面、设计系统或 PC/移动端实现** → `docs/DESIGN.md`、`docs/FRONTEND.md`
- **评估模块质量、稳定性或安全合规** → `docs/QUALITY_SCORE.md`、`docs/RELIABILITY.md`、`docs/SECURITY.md`
- **查阅外部框架/工具链规范** → `docs/references/` 下对应 `*-llms.txt`

## 文档与协作约定

- 事实只写在一个权威文档里，其他位置用链接引用。
- 变更影响架构、产品规格或执行状态时，在同一轮改动中同步更新对应文档与索引。
- `docs/generated/` 下的文件由生成脚本产出，不直接手工编辑。
- Git 提交信息（Commit Message）与 PR 标题/正文统一使用简体中文。
