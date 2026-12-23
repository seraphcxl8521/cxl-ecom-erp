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
                  │                               PICKING ───┘(拣货中退款拦截)
                  │                                  │
                  │                     (录运单号 + 确认出库实扣)
                  │                                  ▼
                  │                               SHIPPED (终态)
                  │
                  └──(全额退款/拆合单废弃/人工关闭)──▶ CANCELLED (终态)
```

### 1.1 审单与异常拦截规则
自动审单或人工审单时按顺序校验，任意不通过则进入 `INTERCEPTED` 并记录明确 `intercept_reason`：
- `UNMAPPED_SKU`：平台商品/SKU 未映射内部 SKU。
- `INSUFFICIENT_STOCK` / `NO_VALID_BATCH`：可用库存不足，或仅剩已过禁发天数（`forbid_sale_days`）的临期/过期批次。
- `REFUND_PENDING`：关联平台原始单存在进行中的退款申请。
- `RULE_REVIEW`：命中租户自定义复核规则（如买家有留言、大额订单、高风险地区、指定大达人专场人工确认）。

### 1.2 组合装拆解与拆合单硬约束
- **组合装拆解**：生成/审核 `fulfillment_order` 时，按 `product_bundle_item` 自动把 `BUNDLE` SKU 展开为子 SKU 明细行；同时用 `MoneyAllocator`（最大余数法）按 `alloc_weight_cents × quantity` 将组合装行实付金额分摊固化到子 SKU 的 `allocated_paid_cents`。
- **拆合单前置条件**：只允许在 `PENDING_AUDIT` 或 `INTERCEPTED`（无预占锁）状态下执行；若已在 `ALLOCATED`，必须先释放全部预占回退到 `PENDING_AUDIT`。
- **合单约束**：必须同租户、同仓库、同收件人哈希（`receiver_phone_hash` + `receiver_address_cipher` 一致）；生成新履约单（`is_merged = true`），在 `fulfillment_order_source` 关联多条 `platform_order_id`，原草稿履约单置为 `CANCELLED`。
- **拆单约束**：拆分明细生成多条子履约单（`is_split = true`），均关联原 `platform_order_id`；若同一明细行拆数量，实付金额按**累计倒挤法**严格守恒。

---

## 2. FEFO 批次锁库、实扣与临期自动冻结流转

### 2.1 FEFO 预占（`PENDING_AUDIT` → `ALLOCATED`）
1. **防死锁加锁顺序**：对履约单内所有子 SKU 按 `(tenant_id, warehouse_id, sku_id)` **升序排列**，依次获取 Redisson 分布式锁后开启本地数据库事务。
2. **合格批次过滤**：仅选取 `location_type = PICKING` 且 `available_qty > 0` 的余额行；若 SKU 开启 `expiry_enabled`，额外过滤 `expiry_status IN ('NORMAL', 'WARNING')` 且 `expiry_date > CURDATE() + forbid_sale_days`。
3. **FEFO 排序分配**：按 `expiry_date ASC, production_date ASC, batch_id ASC` 逐批预占（支持单行跨多批次拆分预占）：
   - 乐观锁更新 `inventory_balance.reserved_qty += qty`（校验 `physical_qty - reserved_qty - frozen_qty >= qty`）；
   - 写入 `inventory_reservation(status = LOCKED)` 与 `inventory_txn(txn_type = RESERVE)`。
4. **原子失败回滚**：任一子 SKU 可用不足时整单事务回滚，履约单转 `INTERCEPTED (INSUFFICIENT_STOCK)`，严禁留下半拉子预占。

### 2.2 确认出库实扣（`PICKING` / `ALLOCATED` → `SHIPPED`）
- 按已锁定的 `inventory_reservation`（或仓管扫码复核并经授权换批后的实际 `batch_id`，换批强制记审计日志）执行实扣：
  - `inventory_balance.physical_qty -= qty`、`reserved_qty -= qty`；
  - 本次出库成本按批次剩余总成本**累计倒挤法**计算 `cost_cents`，同步扣减 `inventory_balance.total_cost_cents`；
  - 写入 `fulfillment_package_item`（精确到 `batch_id` 与 `cost_cents`）与 `inventory_txn(txn_type = SALE_OUT)`；
  - `inventory_reservation` 置为 `DEDUCTED`。

### 2.3 每日临期预警与禁发自动冻结
- 每日凌晨定时任务（带 Redisson 分布式锁）扫描开启 `expiry_enabled` 的批次：
  - 剩余天数 `<= warning_days` 且 `> forbid_sale_days`：`expiry_status = WARNING`，推送 PC/移动端临期预警；
  - 剩余天数 `<= forbid_sale_days`：`expiry_status = FORBID_SALE`（已过到期日则为 `EXPIRED`），自动将该批次**未预占的可用库存**转入 `frozen_qty` 并写 `inventory_txn(EXPIRE_FREEZE)`；若存在未发出的已预占订单，生成异常提醒通知仓管换批。

---

## 3. 运单录入与平台异步回传重试流转

仓库现场打包绝不被外部电商平台接口抖动阻塞：

1. **本地事务提交**：仓管通过 PC Excel 批量导入或 PC/移动端扫码录入 `carrier_code + waybill_no` → 在同一本地事务内完成实扣库存、生成 `fulfillment_package(platform_sync_status = PENDING)`、履约单转 `SHIPPED`，并通过 **RocketMQ 事务消息**发布 `PackageShippedEvent`（顺序分区键 `tenant_id:fulfillment_order_id`）。
2. **异步回传三平台（淘宝 / 抖店 / 微信小店）**：
   - 回传成功 → `platform_sync_status = SYNCED`。
   - 可恢复异常（网络超时、平台 QPS 限流、5xx）→ RocketMQ **延迟消息**指数退避重试（`10s → 30s → 2m → 10m → 30m`，递增 `sync_retry_count`）。
   - 不可恢复异常（平台订单已退款、运单号格式非法、店铺 Token 失效）或超过最大重试次数 → `platform_sync_status = FAILED`，落入租户异常处理队列并告警；人工修正运单号或重新授权后一键重推。

---

## 4. 平台退款拦截与退货入库逆向流转

收到淘宝/抖店/微信小店的退款/退货推送（或补偿拉单）后，创建/更新 `after_sale_order` 并按履约单实时状态分流：

| 履约单当前状态 | 系统自动动作 | `intercept_status` |
| :--- | :--- | :--- |
| `PENDING_AUDIT` / `INTERCEPTED` | 整单全退直接将履约单置为 `CANCELLED`；部分退则标记 `INTERCEPTED (REFUND_PENDING)` 交人工核对拆单 | `INTERCEPTED` |
| `ALLOCATED` / `PICKING` | 立即加锁拦截：释放 `inventory_reservation`（`RELEASED` + `inventory_txn(RELEASE)`），履约单转 `CANCELLED`（全退）或 `INTERCEPTED`（部分退），并向移动端仓管发送高优拦截提醒防误发 | `INTERCEPTED` |
| `SHIPPED`（已出库） | 无法截单；若为 `RETURN_REFUND`（退货退款），进入待收货状态等待买家回寄 | `ALREADY_SHIPPED` |

### 退货验货入库闭环（`RETURN_REFUND`）
1. 仓管在移动端扫码退货快递单号 `return_waybill_no`（或按原订单号检索）定位 `after_sale_order`。
2. 逐 SKU 清点验收，区分 **良品数（`good_qty`）** 与 **次品/破损数（`defective_qty`）**；效期商品必须核对/录入回库批次（默认带出原包裹实发 `batch_id` 供核对）。
3. 确认入库生成 `stock_in_order(source_type = RETURN_IN, source_order_id = after_sale_order.id)`：
   - 良品回 `DEFAULT_PICK`（若已过禁发天数自动转冻结区）；
   - 次品入 `DEFAULT_DEFECT` 冻结区；
   - 按原出库成本快照写入 `inventory_txn(RETURN_IN)`，闭环账实与成本。
