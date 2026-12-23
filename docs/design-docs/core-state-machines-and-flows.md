# Core State Machines & Exception Flows（核心状态机与异常流转设计）

> 状态：Active（已确认：定义订单履约、FEFO 批次库存、运单异步回传与逆向退货拦截的确定性状态机与并发防线）

## 1. 内部履约单状态机（`fulfillment_order.status`）

```text
                  ┌──(命中异常/缺货/未映射/退款中)──▶ INTERCEPTED (异常拦截)
                  │                                      │   ▲
[拉单生成] ─▶ PENDING_AUDIT ◀──(人工解决异常/解冻)────────┘   │
                  │                                          │
                  ├──(审单通过 + FEFO 锁库成功)──▶ ALLOCATED ──┤(释放预占回退/拦截)
                  │                                  │       │
                  │                                  ▼       │
                  │                               PICKING ───┘(拣货中退款/改址拦截)
                  │                                  │
                  │                     (录运单号 + 分包裹实扣出库)
                  │                          ┌───────┴───────┐
                  │                          ▼               │
                  │                 PARTIALLY_SHIPPED        │
                  │                     (部分已发)            │
                  │                          │ (尾包出库完成)  │
                  │                          ▼               ▼
                  │                       SHIPPED (全部已发终态)
                  │
                  └──(全额退款/拆合单废弃/人工关闭)──▶ CANCELLED (终态)
```

### 1.1 审单与异常拦截规则
自动审单或人工审单时按顺序校验，任意不通过则进入 `INTERCEPTED` 并记录明确 `intercept_reason`：
- `UNMAPPED_SKU`：平台商品/SKU 未映射内部 SKU。
- `INSUFFICIENT_STOCK` / `NO_VALID_BATCH`：可用库存不足，或仅剩已过禁发天数（`forbid_sale_days`）的临期/过期批次。
- `REFUND_PENDING`：关联平台原始单存在进行中的退款申请。
- `ADDRESS_CHANGED` / `REMARK_CHANGED`：买家在发货前于平台自助修改收货地址，或客服在平台修改高优旗帜/备注；若履约单尚未 `SHIPPED` 则同步新地址，若已进入 `PICKING` 立即拦截并向移动端仓管发高优防误发提醒。
- `RULE_REVIEW`：命中租户自定义复核规则（如买家有留言、大额订单、高风险地区、指定大达人专场人工确认）。

### 1.2 组合装拆解与拆合单硬约束
- **审单与锁库优先级（防预售单抢占现货导致逾期罚款）**：自动审单队列按「`is_presale = false`（现货）优先于预售单、`promised_ship_before ASC`（越临近平台承诺最晚发货时间越优先）」调度锁库；合单时新履约单的 `promised_ship_before` 取所有来源单中的最早截止时间；看板与移动端实时高亮即将超时的未发单。
- **组合装快照与拆解**：订单明细映射为 `BUNDLE` SKU 时，立刻将当时的 `product_bundle_item` 配比与分摊权重冻结到 `platform_order_item.bundle_bom_snapshot_json`；生成/审核 `fulfillment_order` 时严格按该快照展开为子 SKU 明细行，并用 `MoneyAllocator`（最大余数法）将实付金额固化到子 SKU 的 `allocated_paid_cents`。后续即使运营修改 `product_bundle_item` 主档，已下单的重审、拆合单与售后退货一律以订单快照为准，**禁止回查当前主档 BOM**。
- **拆合单前置条件**：只允许在 `PENDING_AUDIT` 或 `INTERCEPTED`（无预占锁）状态下执行；若已在 `ALLOCATED`，必须先释放全部预占回退到 `PENDING_AUDIT`。
- **合单约束**：必须同租户、同仓库、同收件人盲索引（`receiver_phone_hash` + **`receiver_address_hash`** 一致，严禁用随机 IV 的 `*_cipher` 密文直接判等）；生成新履约单（`is_merged = true`），把参与合单的各来源履约单对应的 `platform_order_id` **取并集继承**写入新单的 `fulfillment_order_source`，原草稿履约单置为 `CANCELLED`。
- **明细防丢红线（拆单后再合单可 100% 溯源）**：合单只合并主单，**严禁将不同 `platform_order_item_id` 的相同 SKU 合并为一行**；每条 `fulfillment_order_item` 始终保留 `platform_order_id` + `platform_order_item_id`（仓库拣货/波次展示层再按 `sku_id` 汇总数量），保证任意轮次拆合单后仍能精准回溯原始线上单、达人/团长归因及分单回传平台发货。
- **拆单约束**：拆分明细生成多条子履约单（`is_split = true`），均关联原 `platform_order_id`；若同一明细行拆数量，实付金额按**累计倒挤法**严格守恒。

---

## 2. FEFO 批次锁库、实扣与临期自动冻结流转

### 2.1 FEFO 预占（`PENDING_AUDIT` → `ALLOCATED`）
1. **防死锁加锁顺序**：对履约单内所有子 SKU 按 `(tenant_id, warehouse_id, sku_id)` **升序排列**，依次获取 Redisson 分布式锁后开启本地数据库事务。
2. **合格批次过滤**：仅选取 `location_type = PICKING`、**`stock_quality = GOOD`（严禁次品参与正常销售分配）**且 `available_qty > 0` 的余额行；若 SKU 开启 `expiry_enabled`，额外过滤 `expiry_status IN ('NORMAL', 'WARNING')` 且 `expiry_date > CURDATE() + forbid_sale_days`。
3. **FEFO 排序分配**：按 `expiry_date ASC, production_date ASC, batch_id ASC` 逐批预占（支持单行跨多批次拆分预占）：
   - 乐观锁更新 `inventory_balance.reserved_qty += qty`（校验 `physical_qty - reserved_qty - frozen_qty >= qty`）；
   - 写入 `inventory_reservation(status = LOCKED)` 与 `inventory_txn(txn_type = RESERVE)`。
4. **原子失败回滚**：任一子 SKU 可用不足时整单事务回滚，履约单转 `INTERCEPTED (INSUFFICIENT_STOCK)`，严禁留下半拉子预占。
5. **大促热点 SKU 抗冲突优化**：头部达人爆单导致同 SKU 高并发锁库时，审单消费端按 `(tenant_id, warehouse_id, sku_id)` 走 RocketMQ 顺序队列串行/微批合并扣减余额，避免数千笔订单同时争抢同一行 `inventory_balance.version` 引发重试风暴。

### 2.2 确认出库实扣（`PICKING` / `ALLOCATED` / `PARTIALLY_SHIPPED` → `PARTIALLY_SHIPPED` / `SHIPPED`）
- 按已锁定的 `inventory_reservation`（或仓管扫码复核并经授权换批后的实际 `batch_id`，换批强制记审计日志）执行实扣：
  - `inventory_balance.physical_qty -= qty`、`reserved_qty -= qty`；
  - 本次出库成本按批次剩余总成本**累计倒挤法**计算 `cost_cents`，同步扣减 `inventory_balance.total_cost_cents`；
  - 写入 `fulfillment_package_item`（精确到 `batch_id` 与 `cost_cents`）、`inventory_txn(txn_type = SALE_OUT)`，并递增 `fulfillment_order_item.shipped_qty`；
  - 对应 `inventory_reservation` 置为 `DEDUCTED`；当所有非取消明细 `shipped_qty == qty` 时履约单转终态 `SHIPPED`，否则转 `PARTIALLY_SHIPPED`（支撑一单多包裹分批出库）。

### 2.3 每日临期预警与禁发自动冻结
- 每日凌晨定时任务（带 Redisson 分布式锁）扫描开启 `expiry_enabled` 的批次：
  - 剩余天数 `<= warning_days` 且 `> forbid_sale_days`：`expiry_status = WARNING`，推送 PC/移动端临期预警；
  - 剩余天数 `<= forbid_sale_days`：`expiry_status = FORBID_SALE`（已过到期日则为 `EXPIRED`），自动将该批次**未预占的可用库存**转入 `frozen_qty` 并写 `inventory_txn(EXPIRE_FREEZE)`；若存在未发出的已预占订单，生成异常提醒通知仓管换批。

---

## 3. 运单录入与平台异步回传重试流转

仓库现场打包绝不被外部电商平台接口抖动阻塞：

1. **本地事务提交**：仓管通过 PC Excel 批量导入或 PC/移动端扫码录入 `carrier_code + waybill_no` → 在同一本地事务内完成实扣库存、递增 `fulfillment_order_item.shipped_qty`、生成 `fulfillment_package(platform_sync_status = PENDING)`、履约单按实发进度转 `PARTIALLY_SHIPPED` 或 `SHIPPED`，并通过 **RocketMQ 事务消息**发布 `PackageShippedEvent`（顺序分区键 `tenant_id:fulfillment_order_id`）。
2. **异步回传三平台（淘宝 / 抖店 / 微信小店）**：
   - 回传成功 → `platform_sync_status = SYNCED`。
   - 可恢复异常（网络超时、平台 QPS 限流、5xx）→ RocketMQ **延迟消息**指数退避重试（`10s → 30s → 2m → 10m → 30m`，递增 `sync_retry_count`）。
   - 不可恢复异常（平台订单已退款、运单号格式非法、店铺 Token 失效）或超过最大重试次数 → `platform_sync_status = FAILED`，落入租户异常处理队列并告警；人工修正运单号或重新授权后一键重推。

---

## 4. 平台售后同步、拦截与内部售后闭环（双层分离）

收到淘宝/抖店/微信小店的退款/退货推送（或补偿拉单）后，先只读写入/更新 **`platform_after_sale` / `item`**，再自动生成或更新 **`internal_after_sale` / `item`**（客服也可无平台单手工创建内部补发/换货/线下退货单），并按履约单实时状态分流：

| 履约单当前状态 | 系统自动动作 | `intercept_status` |
| :--- | :--- | :--- |
| `PENDING_AUDIT` / `INTERCEPTED` | 整单全退直接将履约单置为 `CANCELLED`；部分退则标记 `INTERCEPTED (REFUND_PENDING)` 交人工核对拆单 | `INTERCEPTED` |
| `ALLOCATED` / `PICKING` | 立即加锁拦截：释放 `inventory_reservation`（`RELEASED` + `inventory_txn(RELEASE)`），若在波次中则剔除并向移动端仓管发高优拦截提醒防误发 | `INTERCEPTED` |
| `PARTIALLY_SHIPPED`（部分已发） | 仅拦截并释放**未发部分**预占库存；已发包裹标记为无法截单，按退货流程处理 | `INTERCEPTED` / `ALREADY_SHIPPED`（按包） |
| `SHIPPED`（全部已出库） | 无法截单；若需退货，内部售后单进入 `WAIT_RETURN` 等待买家回寄 | `ALREADY_SHIPPED` |

### 内部售后验货入库与换货/补发闭环（`internal_after_sale`）
1. 平台售后触发生成 `internal_after_sale_item` 时，若原单为组合装，**严格按已固化的 `fulfillment_order_item`（或 `platform_order_item.bundle_bom_snapshot_json`）展开子 SKU**，不回查当前可能已变更的 `product_bundle_item` 主档；若原履约明细经 FEFO 跨多批次发出，直接按 `fulfillment_package_item` 预拆为**多批次验收行**，确保每条明细精准关联 `fulfillment_order_item_id` 与 `platform_order_item_id`。
2. 仓管在移动端扫码退货快递单号 `return_waybill_no`（支持客服修正买家填错的单号）定位 `internal_after_sale`；**若扫码未命中任何售后单（无主包裹）**，支持一键创建 `status = UNCLAIMED` 的待认领内部售后单（录运单号 + 拍照存入 `evidence_images_json` 暂存），待客服认领补挂原单后再行验货入库。
3. 逐子 SKU × 批次清点验收，区分 **良品数（`good_qty`）**、**次品/破损数（`defective_qty`）** 与 **缺件/空包数（`shortage_qty`）**。
4. 确认入库生成 `stock_order(direction = IN, biz_type = RETURN_IN, source_order_id = internal_after_sale.id)` 并回写 `internal_after_sale.return_stock_order_id`：
   - 良品回 `DEFAULT_PICK`（`stock_quality = GOOD`；若已过禁发天数则入库同时记 `frozen_qty` 冻结）；
   - 次品入 `DEFAULT_DEFECT`（`stock_quality = DEFECTIVE`，**次品行 `frozen_qty` 恒为 `0`**，天然不参与 FEFO 销售）；
   - 入库成本按安全降级链计算（**原包裹 `fulfillment_package_item.cost_cents` 折算 → `inventory_batch.init_unit_cost_decimal` → `product_sku.ref_cost_cents`**，即使该批次当前库存已归 `0` 也绝不除零），写入 `inventory_txn(RETURN_IN)` 闭环账实与成本。
5. 若内部售后为 `RESEND`（补发）或 `EXCHANGE`（换货），确认后自动生成 `fulfillment_order(order_type = RESEND_ORDER)` 并回写 `resend_fulfillment_order_id`。

---

## 5. 统一出入库、仓间调拨与拣货波次流转

- **统一出入库单（`stock_order`）**：`DRAFT` → `CONFIRMED`（或 `CANCELLED`）。应用层按 `direction` 拆分为 `StockInConfirmHandler`（按批次/生产/到期日自动匹配或建批回填 `batch_id` 并入账成本）与 `StockOutConfirmHandler`（按指定 `location_id + batch_id + stock_quality` 实扣 `physical_qty`；仅当扣减的是正品 `GOOD` 的过期/手工冻结库存时同步扣 `frozen_qty`，次品 `DEFECTIVE` 行 `frozen_qty` 恒为 `0` 直接扣 `physical_qty`，按批次剩余总成本累计倒挤写 `inventory_txn(OTHER_OUT / SCRAP_OUT)`）。
- **不可变流水与红冲约束（`inventory_txn`）**：每次库存与成本变动必须记录变动前后完整快照（`physical/reserved/frozen/available` 与 `cost_before_cents/after_cents`）及 `biz_no`、`operator_id`、`occurred_at`；已确认单据纠错或取消严禁修改旧流水，一律生成反向红冲流水并通过 `reversal_txn_id` 指向原流水；手工冻结/解冻对应 `MANUAL_FREEZE` / `UNFREEZE`。
- **仓间调拨与正次品转换单（`stock_transfer_order`）**：
  - `WAREHOUSE_TRANSFER`（仓间调拨）：`DRAFT` → `IN_TRANSIT`（源仓调出实扣，写 `TRANSFER_OUT`）→ `COMPLETED`（目标仓移动端/PC 验收入库，严格沿用原 `batch_id`、`stock_quality` 与效期属性，写 `TRANSFER_IN`）。
  - `QUALITY_CHANGE`（库内正转次 / 次转正，`from_warehouse_id == to_warehouse_id`）：`DRAFT` → `COMPLETED` 一步原子完成，扣减原质量与库位余额、增加目标质量与库位余额（正转次自动移至 `DEFAULT_DEFECT`，次转正回 `DEFAULT_PICK`），成对写入 `QUALITY_CHANGE_OUT` / `QUALITY_CHANGE_IN` 流水，严格沿用原 `batch_id` 与批次成本。
- **盘点单防动态漂移（`stock_count_order`）**：MVP 采用静态盘点（盘点确认窗口锁定目标仓/SKU 出入库）或在确认瞬间重取实时 `physical_qty` 核对盈亏差异，禁止使用过期快照直接轧差导致在途发货被误算为盘亏。
- **拣货波次单（`picking_wave`）**：`CREATED` → `PICKING`（关联履约单同步转 `PICKING`）→ `PICKED`（汇总拣货并按 `sort_no` 分播至各包裹打包）；波次中任一履约单遇平台退款或地址变更拦截时，剔除出波次并向移动端仓管高优提醒。

---

## 6. 账单接入与三域对账流转（Phase 2 `finance` 蓝图）

1. **账单接入批次状态机（`bill_import_batch.status`）**：`PARSING` → `IMPORTED` / `PARTIAL_FAILED`；发现外部文件错发时，仅允许在账期晚于 `accounting_lock_date` 时置为 `VOIDED`（联动置位明细 `voided_batch_id = batch_id` 释放幂等唯一键，禁止物理删除）。
2. **科目归一化兜底**：解析 `platform_fund_bill` 时按 `platform_fee_type_mapping` 翻译为标准 `std_fee_type`；遇平台新增未识别科目一律落 `UNMAPPED` 并自动生成 `reconciliation_diff(UNMAPPED_FEE)`，绝不丢账、不阻塞导入。
3. **单据级对账状态机（`reconciliation_record.status`）**：
   ```text
   UNRECONCILED (未出账/待结算)
     ├──▶ PARTIALLY_SETTLED (部分结算：如货款已结但跨月退款/佣金待结)
     ├──▶ MATCHED           (差额在 tolerance_cents 容差内，自动平账并固化实结毛利)
     └──▶ DIFF_PENDING      (金额不符、单边账或佣金/运费异常，生成 reconciliation_diff)
            └──▶ RESOLVED   (财务核销/调账确认，受 accounting_lock_date 关账保护)
   ```
4. **三域核心对账规则**：
   - **平台资金对账（`PLATFORM_FUND`）**：按 `platform_order_no` / `platform_refund_no` 聚合 `platform_fund_bill`，核对实收货款 vs `seller_receivable_cents`、实退 vs `platform_after_sale.refund_amount_cents`、实扣佣金/团长费 vs `platform_order_item` 双轨快照，归集平台扣点/手续费/运费险/小额打款；无单费用（广告/罚款/保证金）不强绑订单，归属店铺或 `live_session` 经营损益。
   - **快递运费对账（`CARRIER_FREIGHT`）**：按 `waybill_no` 核对 `fulfillment_package.shipping_cost_cents` 与 `carrier_freight_bill.billed_freight_cents`，识别超重/重复计费/退件未减免，平账后回写 `fulfillment_package.actual_freight_cents`。
   - **供应商应付对账（`SUPPLIER_AP`）**：按 `supplier_id × 账期` 拉取已确认的 `stock_order(PURCHASE_IN / PURCHASE_RETURN)` 生成 `supplier_statement`，经 `DRAFT` → `PENDING_CONFIRM` → `CONFIRMED` → `PARTIALLY_PAID` → `PAID` 闭环核算应付净额与开票状态。
   - **广告与其他经营费用归集（防重复计费红线）**：
     - `ad_spend_bill` 严格区分 `cash_spend_cents`（计入真实经营成本）与 `grant_spend_cents`（赠款/返点仅展示）；`platform_fund_bill` 中从店铺余额划转到广告账户的流水标记为 `std_fee_type = AD_RECHARGE`（资产内部调拨，**不计损益**），彻底避免「充值扣款 + 每日消耗」重复计费。
     - `operating_expense_bill` 承载坑位费、MCN 保底、云仓仓租、软件费等，按 `allocation_scope + allocation_target_id` 及 `period_start..period_end` 归集到对应店铺、直播场次、达人或期间经营损益（P&L）。
