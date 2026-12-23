# Core Beliefs

`cxl-ecom-erp` 团队与 Agent 共同遵循的工程信念（Agent-first Operating Principles）。

## 1. 仓库即唯一真相源

- 所有关键决策、业务约束与架构约定都沉淀在仓库内的版本化文档中；口头约定或外部聊天记录对 Agent 不可见，视为不存在。
- `AGENTS.md` 保持精简，只做目录与路由；细节下沉到 `docs/` 下各专项文档。

## 2. 结构化约束优先于人工记忆

- 能用类型系统、Linter、结构测试或自动生成脚本守住的规则，不依赖人工 Code Review 记忆。
- 数据库表统一规范（`tenant_id`、必填 `created_at`/`updated_at`、4 个预留扩展字段 `ext_bigint`/`ext_decimal`/`ext_varchar`/`ext_json`、金额 `BIGINT` 分）作为建表硬约束执行，详见 `docs/references/spring-boot-mybatis-plus-llms.txt` 与 `docs/design-docs/money-and-allocation.md`。
- 自动生成的文档（如 `docs/generated/db-schema.md`）由脚本产出，避免手写文档漂移。

## 3. 小步闭环与可验证交付

- 复杂变更先在 `docs/exec-plans/active/` 立项，明确步骤、决策与验证标准，完成后移入 `docs/exec-plans/completed/`。
- 发现但暂不处理的折中或欠债，登记到 `docs/exec-plans/tech-debt-tracker.md`。

## 4. 渐进式披露（Progressive Disclosure）

- 每个文档聚焦单一主题，避免把无关背景塞进公共入口文件。
- 当实现与文档不一致时，先核对事实并同步修正，不留陈旧说明。
