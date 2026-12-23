# Module Architecture & Phase 2 Readiness（模块全景与二期前置兼容设计）

> 状态：Active（已确认：覆盖 MVP 8 模块与 Phase 2 五大扩展模块的前置兼容设计）

## 1. 设计原则

**实现分期，模型一次到位**：MVP 聚焦电商订单履约闭环，但所有核心表结构、领域边界、事件契约和 SPI 扩展点在第一版即按 Phase 2 完整形态预留，确保二期接入电子面单、完整采购、财务对账、精细化 WMS 与经营报表时**不推倒重来、不做破坏性数据迁移**。所有金额与分摊计算严格遵循 `docs/design-docs/money-and-allocation.md`。

---

## 2. MVP 模块边界与核心规则（第一阶段实现）

### 2.1 底座模块
1. **`tenant-iam`**：多租户管理、员工账号、RBAC 功能权限、店铺/仓库数据权限、PC + 内部移动端统一登录（Sa-Token）。
2. **`audit-log`**：严格用户操作审计日志（全写兜底 + 高敏读/导出留痕 + 前后 Diff）与每日 OSS 归档查证（详见 `docs/design-docs/audit-log-and-oss-archive.md`）。
3. **`job-export` & `biz-tag` & `biz-group`**：FastExcel 异步批量导入导出、任务进度/失败明细下载、定时任务调度监控；覆盖全部 9 大单据与系统商品（`PRODUCT_SPU`/`PRODUCT_SKU`）的**通用自定义标签**（默认 `biz_scope = ALL` 全局通用且支持按对象分组、租户全员共享、人工批量打标与审单规则自动打标、拆合单继承、AND/OR/NOT 筛选、已引用只停用不删）；以及支持平台、店铺、仓库、品牌、系统商品的**通用树形多对多分组（`biz_group` / `biz_group_rel`）**（允许同一对象同时归属多个分组，便于经营归类、批量筛选与权限辅助）。

### 2.2 核心业务模块
4. **`product`（商品、映射与带货合作档案中心）**
   - 品牌主档（`product_brand`）、多级树形商品分类（`product_category`）、内部 SPU / SKU、条码、重量、默认采购参考价。
   - **组合装与耗材（`product_sku.sku_type`）**：区分 `SINGLE`（普通单品）、`BUNDLE`（组合装，限定 1 层 BOM、不独立存实物库存、审单自动拆解为子 SKU 履约）与 `CONSUMABLE`（耗材如纸箱/泡沫箱/冰袋，复用库存与出入库单管预警和成本，亦兼容租户仅录估算包材费）。
   - **赠品统一复用 `product_sku` 与 FEFO 库存池**：不建独立赠品库存；MVP 支持**平台自带赠品 + 审单手工加赠**（含缺货策略 `BLOCK_ORDER`/`SKIP_GIFT`），`fulfillment_order_item` 预留 `gift_source = AUTO_RULE` 与 `gift_rule_id` 供 Phase 2 接入自动满赠/达人加赠规则引擎。
   - **批次与效期属性**：支持 SKU 级开关 `batch_enabled`、`expiry_enabled`、保质期天数 `shelf_life_days`、临期预警天数 `warning_days`、禁发天数 `forbid_sale_days`。
   - **线上商品与系统商品双层解耦**：`platform_product` / `platform_product_sku` 同步各店铺在售/下架链接、标题、主图、售价、商家编码 `outer_sku_code` 及库存回推开关/比例；`platform_sku_mapping` 将线上 SKU 绑定至系统内部 SKU（含组合装），支持按商家编码一键自动匹配、未映射预警，以及**通过映射关联系统商品的品牌、分类与自定义标签反查筛选线上商品**（无需给线上商品重复维护标签）。
   - **带货达人、招商团长/MCN 与直播场次档案**：维护 `creator`（达人主档）、`creator_platform_account`（跨平台达人账号映射，陌生达人拉单时自动建档、支持人工合并跨平台账号）、`partner_org`（招商团长 / MCN 机构主档）与 `live_session`（直播场次/专场，归集坑位费、投流费与单场 ROI；直播专场独占库存一期通过 `VIRTUAL_EVENT` 虚拟活动仓 + 调拨单实现，二期扩展 `inventory_reservation(reservation_type = LIVE_QUOTA)` 零改库存主键）。
5. **`channel-adapter`（渠道适配中心）**
   - 首批对接：**淘宝、抖店、微信小店**。
   - 职责：OAuth 授权与自动续期、Webhook 推送验签 + 定时增量兜底拉单（含达人/精选联盟/招商团长归因及预估佣金字段解析）、限流退避、收件人 PII 隐私解密、发货运单号回传平台。
6. **`order`（订单中心）**
   - **平台原始单（`platform_order` + `platform_order_item`）**与**内部履约单（`fulfillment_order`）**彻底分离：原始单只读存档用于对账追溯；内部履约单承载审单、异常拦截、拆合单、加赠品、改地址、组合装拆解。
   - **行级带货归因与双轨佣金快照**：在 `platform_order_item` 精确记录 `attribution_type`（自然流量/直播达人/短视频/橱窗推客/招商团长）、`creator_id`、`live_room_id`、`leader_org_id`、`mcn_org_id`（下单时 MCN 快照，防后期换机构污染历史账目），以及独立拆开的**达人佣金**（`creator_commission_rate/amount`）与**团长服务费**（`leader_service_rate/amount`）；主表冗余 `has_creator_attribution`、`primary_creator_id`、`primary_leader_org_id` 方便快速筛选与按达人/团长命中审单打标规则。
   - **履约单类型预留**：`fulfillment_order.order_type` 区分 `NORMAL_SALE`（正常销售）、`GIFT_ORDER`（独立赠品单，如跨仓单发赠品/事后补发赠品）、`SAMPLE_ORDER`（达人/团长寄样单，关联 `creator_id`/`partner_org_id`）、`RESEND_ORDER`（售后补发单）；`GIFT_ORDER` 与 `RESEND_ORDER` 通过 `source_fulfillment_order_id` 关联原主履约单（并按需经 `fulfillment_order_source` 关联原平台单），便于客服一页追踪全链路包裹及二期成本归集。
7. **`inventory`（库存与简易入库中心）**
   - **三层库存口径**：实物库存（Physical）、预占库存（Reserved）、可用库存（Available = Physical - Reserved）+ 冻结库存（Frozen，含过期/次品）。
   - **批次/效期与 FEFO**：按批次独立记账；开启效期管理的商品入库必录批次号与生产/到期日；分配库存默认 **FEFO（先到期先出）** 并自动跳过超禁发天数批次；每日扫描临期预警与过期自动冻结。
   - **单据驱动**：所有库存变动必须通过单据（统一出入库单 `stock_order`、仓间调拨单、销售履约出库、盘点单）并写不可变流水 `inventory_txn`。
   - **统一出入库单（`stock_order`，按 `direction = IN | OUT` + `biz_type` 区分）**：合并简易采购入库、退货入库、其他入库与过期销毁/破损报损/内部领用/退供应商出库；应用层拆分 `StockInConfirmHandler` 与 `StockOutConfirmHandler` 独立过账，菜单与 RBAC 权限按 `direction + biz_type` 隔离；仓间调拨单（双仓在途）与盘点单（同单并存盈亏）保持独立。
8. **`fulfillment` & `after-sale`（发货与基础售后中心）**
   - 拣货波次单（支持单品/多品/达人专场波次汇总拣货与分播，移动端扫码核对 SKU 与批次）。
   - **MVP 发货方式**：PC 批量导入运单号（FastExcel）或 PC/移动端扫码录入运单号 → 确认出库扣减实占库存 → RocketMQ 异步回传平台发货。
   - **平台售后与内部售后双层分离**：`platform_after_sale`（只读存档，供财务对账）与 `internal_after_sale`（内部操作流转单，可由平台售后触发或客服无平台单手工创建，支持退款拦截、组合装拆解验货入库、换货/补发自动生成 `RESEND_ORDER` 与丢件索赔）。

---

## 3. Phase 2 扩展模块的前置兼容设计（第一阶段即落入表结构与接口）

| Phase 2 模块 | 二期目标能力 | 一期必须前置落地的表结构 / 契约设计 |
| :--- | :--- | :--- |
| **1. 电子面单与云打印（`waybill`）** | 对接菜鸟、抖店、微信小店电子面单取号、模板管理、批量云打印、一单多包裹 | 1. 一期即拆分 `fulfillment_order`（履约单）与 `fulfillment_package`（包裹表），原生支持一单多包裹与合单单包裹。<br>2. `fulfillment_package` 预留 `waybill_source`（`MANUAL_SCAN`/`EXCEL_IMPORT`/`CAINIAO`/`DOUDIAN`/`WECHAT`）、`carrier_code`、`waybill_no`、`waybill_payload`（面单打印密文/模板 JSON）、`print_status`、`print_count`。<br>3. `channel-adapter` 定义统一 `WaybillProvider` SPI，一期仅实现手工/导入策略，二期直接插入三平台电子面单实现。 |
| **2. 完整采购与供应商（`procurement`）** | 采购计划、采购单（PO）、多级审批、部分到货入库、供应商对账与退货 | 1. 一期即建正式的供应商主档表 `supplier`（而非自由文本字段），简易入库单强制关联 `supplier_id`。<br>2. 统一出入库单表 `stock_order` 预留 `source_type` 与 `source_order_id`（`direction = IN, biz_type = PURCHASE_ORDER`）；二期新增 `purchase_order` 后直接下推生成 `stock_order`，库存逻辑零改动。<br>3. 已前置落位供应商应付对账单骨架 `supplier_statement` / `supplier_statement_item`，一期简易采购入库与二期完整 PO 均可无缝归集对账。 |
| **3. 财务与平台对账（`finance`）** | 淘宝/抖店/微信小店资金账单双轨接入、订单/售后/佣金/快递运费/供应商三域对账、差异核销、订单/达人/团长/直播场次真实毛利核算 | 1. **成本快照从第一天记录**：`inventory_batch` 与每条 `inventory_txn`（入库/出库/退货）强制记录 `unit_cost` 与 `total_cost`，赠品/寄样/补发照常计提真实批次成本。<br>2. **账单与对账骨架一次到位**：已完整设计 11 张 `finance` 表（`bill_import_batch`、`platform_fee_type_mapping`、`platform_fund_bill`、`carrier_freight_bill`、`ad_spend_bill`、`operating_expense_bill`、`supplier_statement`/`item`、`reconciliation_task`/`record`/`diff`）与 `BillSyncAdapter` SPI，支持 API + Excel/CSV 双轨接入与三道防重；涵盖平台资金、快递运费、广告投流（区分现金实耗与赠款消耗，防资金充值与消耗重算）、其他经营/合作费用（坑位费、MCN 保底、仓租、软件费）与供应商应付对账。<br>3. **双口径毛利演进**：`platform_order` / `platform_order_item` 保留 `seller_receivable_cents` 与双轨佣金快照，`fulfillment_package` 预留 `shipping_cost_cents`（预估）与 `actual_freight_cents`（实付）及 `packaging_cost_cents`；发货即得预估毛利，对账平账后在 `reconciliation_record` 固化实结真实毛利。 |
| **4. 精细化 WMS（`wms`）** | 多库位/货架管理、上架推荐、波次拣货策略、PDA 复核与库内移位 | 1. 一期即建库位表 `warehouse_location`，每个仓库初始化时自动生成默认库位（如 `DEFAULT_PICK` 良品区、`DEFAULT_DEFECT` 次品区、`DEFAULT_RECEIVE` 收货暂存区）。<br>2. 库存余额表核心唯一键从第一天定为 `(tenant_id, warehouse_id, location_id, sku_id, batch_id, stock_quality)`。<br>3. MVP 界面隐藏库位选择（默认落 `DEFAULT_PICK` / `DEFAULT_DEFECT`）保持极简体验；二期开启多库位管理时**库存表零迁移**。 |
| **5. 经营报表中心（`analytics`）** | 多维销售看板、SKU 动销/滞销、临期风险统计、店铺/渠道/分组/标签利润分析 | 1. 一期通过 RocketMQ 发布标准化领域事件（`OrderSynced`、`OrderShipped`、`InventoryChanged`、`AfterSaleCompleted`）。<br>2. 所有核心业务单据强制保留标准业务时间字段（`paid_at`、`approved_at`、`shipped_at`、`completed_at`），二期消费事件或查 RDS 只读库生成日汇总表（`rpt_*`），不拖慢主交易库。<br>3. **多归属分组与多标签统计口径约定**：因 `biz_group_rel` 与 `biz_tag_rel` 均为多对多关系，各分组/标签行展示独立口径小计；**计算总计行或跨组汇总时严禁直接累加各组小计**，必须按业务主键（如 `order_id`/`sku_id`）去重后聚合，并在报表界面与导出文件表头显式注明「多归属口径，分组小计之和可能大于去重总计」。 |

---

## 4. 关键实体关系总览（一二期统一骨架）

```text
partner_org (招商团长 / MCN 机构) ◀── creator (达人主档) ◀── creator_platform_account (跨平台达人映射)
                                         │
                                         ▼ (行级归因 + 双轨佣金/团长服务费快照)
platform_order + platform_order_item (只读原始单 + 完整金额与达人/团长归因明细)
   │  1:N / N:1（支持拆单、合单）
   ▼
fulfillment_order (内部履约单，组合装已拆解为子 SKU；支持 NORMAL_SALE / GIFT_ORDER / SAMPLE_ORDER / RESEND_ORDER，含 source_fulfillment_order_id 父子关联)
   │  1:N（支持一单多包裹）
   ▼
fulfillment_package (包裹 + 运单来源 + 称重/运费 + 电子面单载荷预留)

supplier ──▶ [Phase 2: purchase_order] ──▶ stock_order (direction=IN/OUT, biz_type, source_order_id)
                                                 │                     │
                                                 ▼                     ▼
warehouse ──▶ warehouse_location ──▶ inventory_balance       supplier_statement (+ item)
                                           ▲                       (供应商应付对账)
                                           │ 所有变动必写
                                     inventory_txn (不可变流水 + unit_cost 成本快照)

[Phase 2: finance 账单接入与财务对账]
bill_import_batch (API / Excel 双轨防重)
   ├──▶ platform_fund_bill (只读) ──▶ 对账 platform_order / platform_after_sale ──┐
   ├──▶ carrier_freight_bill (只读) ─▶ 对账 fulfillment_package ─────────────────┼─▶ reconciliation_record & diff
   ├──▶ ad_spend_bill (只读，现金实耗) ──▶ 归集店铺/场次/达人/SKU 经营净利 ──────┤    (差异核销 + 实结毛利/净利)
   └──▶ operating_expense_bill (坑位/仓租/软件等) ──▶ 归集经营损益 ──────────────┤
                                       supplier_statement ───────────────────────┘
```
