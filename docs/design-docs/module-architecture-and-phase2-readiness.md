# Module Architecture & Phase 2 Readiness（模块全景与二期前置兼容设计）

> 状态：Active（已确认：覆盖 MVP 8 模块与 Phase 2 五大扩展模块的前置兼容设计）

## 1. 设计原则

**实现分期，模型一次到位**：MVP 聚焦电商订单履约闭环，但所有核心表结构、领域边界、事件契约和 SPI 扩展点在第一版即按 Phase 2 完整形态预留，确保二期接入电子面单、完整采购、财务对账、精细化 WMS 与经营报表时**不推倒重来、不做破坏性数据迁移**。所有金额与分摊计算严格遵循 `docs/design-docs/money-and-allocation.md`。

---

## 2. MVP 模块边界与核心规则（第一阶段实现）

### 2.1 底座模块
1. **`tenant-iam`**：多租户管理、员工账号、RBAC 功能权限、店铺/仓库数据权限、PC + 内部移动端统一登录（Sa-Token）。
2. **`audit-log`**：严格用户操作审计日志（全写兜底 + 高敏读/导出留痕 + 前后 Diff）与每日 OSS 归档查证（详见 `docs/design-docs/audit-log-and-oss-archive.md`）。
3. **`job-export`**：FastExcel 异步批量导入导出、任务进度/失败明细下载、定时任务调度监控。

### 2.2 核心业务模块
4. **`product`（商品、映射与带货合作档案中心）**
   - 内部 SPU / SKU、条码、重量、默认采购参考价。
   - **组合装（Bundle SKU）**：维护套装与子 SKU 的 BOM 配比；组合装不独立存实物库存，可用库存由子 SKU 动态折算，审单通过后自动拆解为子 SKU 履约。
   - **批次与效期属性**：支持 SKU 级开关 `batch_enabled`、`expiry_enabled`、保质期天数 `shelf_life_days`、临期预警天数 `warning_days`、禁发天数 `forbid_sale_days`。
   - **平台商品映射**：独立映射淘宝、抖店、微信小店的平台商品/SKU 至内部 SKU（含组合装）。
   - **带货达人与招商团长/MCN 档案**：维护 `creator`（达人主档）、`creator_platform_account`（跨平台达人账号映射，陌生达人拉单时自动建档、支持人工合并跨平台账号）与 `partner_org`（招商团长 / MCN 机构主档）。
5. **`channel-adapter`（渠道适配中心）**
   - 首批对接：**淘宝、抖店、微信小店**。
   - 职责：OAuth 授权与自动续期、Webhook 推送验签 + 定时增量兜底拉单（含达人/精选联盟/招商团长归因及预估佣金字段解析）、限流退避、收件人 PII 隐私解密、发货运单号回传平台。
6. **`order`（订单中心）**
   - **平台原始单（`platform_order` + `platform_order_item`）**与**内部履约单（`fulfillment_order`）**彻底分离：原始单只读存档用于对账追溯；内部履约单承载审单、异常拦截、拆合单、加赠品、改地址、组合装拆解。
   - **行级带货归因与双轨佣金快照**：在 `platform_order_item` 精确记录 `attribution_type`（自然流量/直播达人/短视频/橱窗推客/招商团长）、`creator_id`、`live_room_id`、`leader_org_id`、`mcn_org_id`（下单时 MCN 快照，防后期换机构污染历史账目），以及独立拆开的**达人佣金**（`creator_commission_rate/amount`）与**团长服务费**（`leader_service_rate/amount`）；主表冗余 `has_creator_attribution`、`primary_creator_id`、`primary_leader_org_id` 方便快速筛选与按达人/团长命中审单打标规则。
   - **履约单类型预留**：`fulfillment_order.order_type` 区分 `NORMAL_SALE`（正常销售）、`SAMPLE_ORDER`（达人/团长寄样单，关联 `creator_id`/`partner_org_id`）、`RESEND_ORDER`（售后补发单）。
7. **`inventory`（库存与简易入库中心）**
   - **三层库存口径**：实物库存（Physical）、预占库存（Reserved）、可用库存（Available = Physical - Reserved）+ 冻结库存（Frozen，含过期/次品）。
   - **批次/效期与 FEFO**：按批次独立记账；开启效期管理的商品入库必录批次号与生产/到期日；分配库存默认 **FEFO（先到期先出）** 并自动跳过超禁发天数批次；每日扫描临期预警与过期自动冻结。
   - **单据驱动**：所有库存变动必须通过单据（简易入库单、销售出库单、退货入库单、盘点单、移库/调拨单）并写不可变流水 `inventory_txn`。
   - **简易入库单（MVP 承接采购入库）**：录入供应商（关联供应商档案）、仓库、SKU、数量、入库成本价、批次/生产日期/到期日。
8. **`fulfillment` & `after-sale`（发货与基础售后中心）**
   - 配货拣货（支持移动端扫码核对 SKU 与批次）。
   - **MVP 发货方式**：PC 批量导入运单号（FastExcel）或 PC/移动端扫码录入运单号 → 确认出库扣减实占库存 → RocketMQ 异步回传平台发货。
   - 平台退款/取消实时拦截未发货单；已发货生成退货单 → 移动端扫码收货验货（区分良品回库/次品报损，效期商品需录批次）。

---

## 3. Phase 2 扩展模块的前置兼容设计（第一阶段即落入表结构与接口）

| Phase 2 模块 | 二期目标能力 | 一期必须前置落地的表结构 / 契约设计 |
| :--- | :--- | :--- |
| **1. 电子面单与云打印（`waybill`）** | 对接菜鸟、抖店、微信小店电子面单取号、模板管理、批量云打印、一单多包裹 | 1. 一期即拆分 `fulfillment_order`（履约单）与 `fulfillment_package`（包裹表），原生支持一单多包裹与合单单包裹。<br>2. `fulfillment_package` 预留 `waybill_source`（`MANUAL_SCAN`/`EXCEL_IMPORT`/`CAINIAO`/`DOUDIAN`/`WECHAT`）、`carrier_code`、`waybill_no`、`waybill_payload`（面单打印密文/模板 JSON）、`print_status`、`print_count`。<br>3. `channel-adapter` 定义统一 `WaybillProvider` SPI，一期仅实现手工/导入策略，二期直接插入三平台电子面单实现。 |
| **2. 完整采购与供应商（`procurement`）** | 采购计划、采购单（PO）、多级审批、部分到货入库、供应商对账与退货 | 1. 一期即建正式的供应商主档表 `supplier`（而非自由文本字段），简易入库单强制关联 `supplier_id`。<br>2. 统一入库单表 `stock_in_order` 预留 `source_type`（`MANUAL_PURCHASE`/`PURCHASE_ORDER`/`RETURN_IN`/`OTHER_IN`）与 `source_order_id`；二期新增 `purchase_order` 后直接下推生成 `stock_in_order`，库存逻辑零改动。 |
| **3. 财务与平台对账（`finance`）** | 淘宝/抖店/微信小店资金账单自动拉取、订单/达人/团长级毛利核算、达人佣金与团长服务费结算、坑位费分摊、快递运费核对、应收应付 | 1. **成本快照从第一天记录**：`inventory_batch` 与每条 `inventory_txn`（入库/出库/退货）强制记录 `unit_cost` 与 `total_cost`，确保二期可直接反算任意历史订单的精确商品成本与毛利。<br>2. `platform_order` / `platform_order_item` 完整保留金额拆解与**双轨佣金快照**（达人佣金 + 招商团长服务费 + 下单时 MCN 归属快照），并预留 `pit_fee_allocation`（坑位费分摊）核算单笔真实毛利：`毛利 = 实收 - 批次成本 - 运费 - 平台扣点 - 达人佣金 - 团长服务费 - 坑位费分摊`。<br>3. `fulfillment_package` 预留 `weight_grams`（称重克重）与 `shipping_cost`（实际快递运费），直接对接二期运费对账。 |
| **4. 精细化 WMS（`wms`）** | 多库位/货架管理、上架推荐、波次拣货策略、PDA 复核与库内移位 | 1. 一期即建库位表 `warehouse_location`，每个仓库初始化时自动生成默认库位（如 `DEFAULT_PICK` 良品区、`DEFAULT_DEFECT` 次品区、`DEFAULT_RECEIVE` 收货暂存区）。<br>2. 库存余额表核心唯一键从第一天定为 `(tenant_id, warehouse_id, location_id, sku_id, batch_id)`。<br>3. MVP 界面隐藏库位选择（默认落 `DEFAULT_PICK` / `DEFAULT_DEFECT`）保持极简体验；二期开启多库位管理时**库存表零迁移**。 |
| **5. 经营报表中心（`analytics`）** | 多维销售看板、SKU 动销/滞销、临期风险统计、店铺/渠道利润分析 | 1. 一期通过 RocketMQ 发布标准化领域事件（`OrderSynced`、`OrderShipped`、`InventoryChanged`、`AfterSaleCompleted`）。<br>2. 所有核心业务单据强制保留标准业务时间字段（`paid_at`、`approved_at`、`shipped_at`、`completed_at`），二期消费事件或查 RDS 只读库生成日汇总表（`rpt_*`），不拖慢主交易库。 |

---

## 4. 关键实体关系总览（一二期统一骨架）

```text
partner_org (招商团长 / MCN 机构) ◀── creator (达人主档) ◀── creator_platform_account (跨平台达人映射)
                                         │
                                         ▼ (行级归因 + 双轨佣金/团长服务费快照)
platform_order + platform_order_item (只读原始单 + 完整金额与达人/团长归因明细)
   │  1:N / N:1（支持拆单、合单）
   ▼
fulfillment_order (内部履约单，组合装已拆解为子 SKU；支持 NORMAL_SALE / SAMPLE_ORDER / RESEND_ORDER)
   │  1:N（支持一单多包裹）
   ▼
fulfillment_package (包裹 + 运单来源 + 称重/运费 + 电子面单载荷预留)

supplier ──▶ [Phase 2: purchase_order] ──▶ stock_in_order (source_type / source_order_id)
                                                 │
                                                 ▼
warehouse ──▶ warehouse_location (一期默认库位) ──▶ inventory_balance (仓 × 库位 × SKU × 批次)
                                                 ▲
                                                 │ 所有变动必写
                                           inventory_txn (不可变流水 + unit_cost 成本快照)
```
