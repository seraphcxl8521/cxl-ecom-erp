# Money & Allocation Standard（金额精度与分摊规范）

> 状态：Active（全局硬约束，适用于所有业务域建表、接口契约与结算计算）

## 1. 金额与费率存储规范

- **金额字段**：全系统统一使用 `BIGINT`（单位：**分**），字段命名统一以 `_cents` 结尾（如 `paid_amount_cents`、`total_cost_cents`、`creator_commission_cents`）；严禁使用 `FLOAT` / `DOUBLE`。
- **比例/费率字段**：使用整数万分比（`INT`，单位 `bp`，如 `1500` 表示 `15.00%`）或定点数 `DECIMAL(8,6)`；所有中间运算在 Java 层使用 `BigDecimal`，落库结果归整为 `BIGINT` 分。
- **库存/批次单位成本**：
  - 以 `total_cost_cents`（`BIGINT` 分）为账务唯一真相源。
  - 展示或单价参考字段可使用 `DECIMAL(18,6)`（避免采购大批量单价除不尽导致累乘漂移）。
  - 批次分次出库成本按 `批次剩余总成本 × 本次出库数 / 批次剩余数` 计算，最后一件出库直接取全部剩余总成本，严格满足：`总入库成本 = 剩余库存成本 + 累计出库成本`。
  - 退货入库（含归零批次重入）成本按降级链取值：`原包裹 fulfillment_package_item.cost_cents 按件折算` → `inventory_batch.init_unit_cost_decimal` → `product_sku.ref_cost_cents`，禁止用 `total_cost_cents / physical_qty` 引发除零异常。

## 2. 统一分摊算法

后端在公共基础模块提供确定性工具 `MoneyAllocator`，严禁各业务模块手写临时四舍五入分摊逻辑。

### 2.1 一次性总额分摊到多行 → 最大余数法（Largest Remainder）
适用场景：整单满减/平台券分摊至订单明细行、组合装实付分摊至子 SKU、运费分摊至明细、直播专场坑位费分摊至场次各订单。

1. 用 `BigDecimal` 计算每行精确值：`exact_i = total_cents * weight_i / sum(weight)`。
2. 每行向下取整得基础分：`base_i = floor(exact_i)`。
3. 计算总尾差：`remainder = total_cents - sum(base_i)`（必满足 `0 <= remainder < N`）。
4. 按小数部分 `exact_i - base_i` **降序**排列（小数相同按 `weight_i` 降序，再按行 `id` 升序，保证 100% 确定性），前 `remainder` 行各 `+1` 分。

### 2.2 同一行拆分为多次执行 → 累计倒挤法
适用场景：单行多件商品分批发货、分批部分退款、同批次库存分次出库。

- 第 `k` 次分摊额 = `floor(行总金额 × 累计已处理数量 / 行总数量) - 累计已分摊金额`。
- 最后一次（`累计已处理数量 == 行总数量`）直接取 `行总金额 - 累计已分摊金额`，保证累计分摊额与行总额绝对相等。

## 3. 四条工程兜底红线

1. **上限裁剪（防优惠超额/负实付）**：分摊优惠或扣减时，单行分摊额不得超过该行上限（如行原价）；若某行触顶，锁定该行并将剩余待分摊额在未触顶行中迭代二次分摊。
2. **零权重降级链**：默认按金额权重分摊；若总权重为 `0`（如全额赠品单分摊运费），自动降级按数量（`qty`）权重分摊；若仍为 `0` 则按行数均分。
3. **分摊结果落库快照**：订单入库、组合装拆解、入出库记账与费用归账时，将分摊结果与分摊基数**直接落库固化**；后续退款、报表与对账只读快照，禁止动态重算。
4. **总和守恒断言**：`MoneyAllocator` 执行前后必须校验 `sum(allocated) == total_cents`（含负数冲销场景），不满足直接抛出领域异常阻断提交。

## 4. 订单收入、平台补贴、耗材与赠品/寄样/补发成本口径

- **商家应收区分平台补贴**：`platform_order` 与 `platform_order_item` 同时保留 `buyer_paid_cents`（买家实付）与 `seller_receivable_cents`（商家应收 = 买家实付 + 平台补贴券），毛利核算以商家应收（扣除退款后）为收入基数。
- **耗材（`CONSUMABLE`）成本**：支持两种租户模式——开启耗材库存管理时，打包自动扣减 `CONSUMABLE` SKU 批次库存并按实扣成本汇总写入 `fulfillment_package.packaging_cost_cents`；未开启时允许按包材方案估算或手工录入 `packaging_cost_cents`。
- **赠品、寄样单与补发单**：同单赠品（`is_gift = true`）、独立赠品单（`GIFT_ORDER`）、达人寄样单（`SAMPLE_ORDER`）、售后补发单（`RESEND_ORDER`）实付收入为 `0`，出库时**照常按 FEFO 真实批次计提商品成本、运费与包材成本**；其中通过 `source_fulfillment_order_id` 关联原主履约单的 `GIFT_ORDER` 与 `RESEND_ORDER`，其商品、运费与包材成本在毛利核算时自动归集回原订单，确保单笔订单与达人维度毛利无隐藏损耗。
- **财务月结锁账**：`sys_tenant.accounting_lock_date` 为租户关账截止日；单据业务日期早于或等于锁账日的，严禁修改、反审、补录历史单据或作废对应账期的 `bill_import_batch` / 调整已关账 `reconciliation_diff`，任何纠错一律在当前未关账期间生成红冲或调账流水。
- **双口径毛利与对账容差**：
  - **预估毛利**：发货即算，以 `seller_receivable_cents`（扣已确认退款）、预估达人/团长佣金、实扣批次商品/赠品成本、包材成本及预估运费 `shipping_cost_cents` 核算。
  - **实结真实毛利与经营净利**：`reconciliation_record` 核对 `platform_fund_bill` 与 `carrier_freight_bill` 平账（差额在 `tolerance_cents` 容差内）或差异核销后，用账单实收、实退、平台扣点/手续费/运费险/小额打款、实扣佣金及实付运费 `actual_freight_cents` 覆盖固化订单级毛利；广告投放（仅计 `ad_spend_bill.cash_spend_cents`，店铺资金账单里的 `AD_RECHARGE` 划转不计损益以防重复计费）及其他经营费用（`operating_expense_bill`，含坑位费、MCN 保底、仓租、软件费等）按归属维度与期间汇总计算店铺/直播场次/达人/经营期间净利。
