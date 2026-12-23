# Database DDL Blueprint（核心数据库表结构蓝图）

> 状态：Active（已确认：39 表全量蓝图，后续拆分编写 Flyway `V1__init_*.sql` 并自动生成 `docs/generated/db-schema.md`）

## 1. 全表统一公共字段约定（下文表清单省略重复列举）

遵循 `docs/references/spring-boot-mybatis-plus-llms.txt` 与 `docs/design-docs/money-and-allocation.md`：

- **全表必备**：
  - `id BIGINT PRIMARY KEY`（雪花 ID）
  - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
  - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3)`
  - `ext_bigint BIGINT NULL`、`ext_decimal DECIMAL(18,6) NULL`、`ext_varchar VARCHAR(256) NULL`、`ext_json JSON NULL`
- **租户隔离表必备**（除 `sys_tenant` 外所有表）：`tenant_id BIGINT NOT NULL`
- **可编辑主档/单据表必备**：`created_by BIGINT NULL`、`updated_by BIGINT NULL`、`deleted_at BIGINT NOT NULL DEFAULT 0`
- **不可变表（禁止逻辑删除）**：`platform_order`、`platform_order_item`、`inventory_txn`、`sys_audit_log`、`sys_audit_archive_record`、`mq_consume_log`
- **金额与状态**：所有金额 `BIGINT NOT NULL DEFAULT 0`（后缀 `*_cents`，单位分）；所有状态/枚举 `VARCHAR(32)` 语义码；生产/到期日 `DATE`。

---

## 2. 底座域：`tenant-iam`（6 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `sys_tenant` | 租户主档（无 `tenant_id`） | `tenant_code`、`tenant_name`、`status`（`ACTIVE`/`SUSPENDED`）、`plan_code`、`expire_at`；`UNIQUE(tenant_code, deleted_at)` |
| `sys_user` | 租户员工账号（PC + 移动端统一） | `username`、`password_hash`、`real_name`、`mobile_cipher/mask/hash`、`wx_open_id`、`status`；`UNIQUE(tenant_id, username, deleted_at)` |
| `sys_role` | 角色主档 | `role_code`、`role_name`、`is_system`；`UNIQUE(tenant_id, role_code, deleted_at)` |
| `sys_user_role` | 员工-角色关联 | `user_id`、`role_id`；`UNIQUE(tenant_id, user_id, role_id, deleted_at)` |
| `sys_role_permission` | 角色-功能权限码 | `role_id`、`perm_code`（如 `order:approve`、`pii:view`）；`UNIQUE(tenant_id, role_id, perm_code, deleted_at)` |
| `sys_user_data_scope` | 员工数据权限（店铺/仓库） | `user_id`、`scope_type`（`SHOP`/`WAREHOUSE`）、`scope_id`；`UNIQUE(tenant_id, user_id, scope_type, scope_id, deleted_at)` |

---

## 3. 审计、异步任务与幂等域（4 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `sys_audit_log` | 用户操作审计日志（不可变、按月分区） | 复合主键 `(id, occurred_at)`；`trace_id`、`operator_id`、`operator_name`、`client_type`（`PC`/`MP_WEIXIN`/`H5`）、`client_ip`、`user_agent`、`module`、`action`、`biz_type`、`biz_id`、`request_summary`（JSON）、`before_snapshot`（JSON）、`after_snapshot`（JSON）、`status`、`error_code`、`error_msg`、`cost_ms`、`occurred_at`、`record_hash`；`INDEX(tenant_id, biz_type, biz_id, occurred_at)`、`INDEX(tenant_id, operator_id, occurred_at)` |
| `sys_audit_archive_record` | 每日 OSS 归档台账（不可变） | `archive_date`（`DATE`）、`row_count`、`object_key`、`manifest_key`、`file_sha256`、`status`（`PENDING`/`VERIFIED`/`FAILED`）、`archived_at`；`UNIQUE(tenant_id, archive_date)` |
| `sys_async_job` | 异步导入导出与任务表 | `job_type`（`EXPORT_ORDER`/`IMPORT_WAYBILL` 等）、`status`、`source_file_key`、`result_file_key`、`error_file_key`、`total_rows`、`success_rows`、`fail_rows`、`error_msg`；`INDEX(tenant_id, created_by, created_at)` |
| `mq_consume_log` | RocketMQ 消费去重表（不可变） | `topic`、`tag`、`msg_id`、`biz_key`、`consumed_at`；`UNIQUE(tenant_id, topic, biz_key)` |

---

## 4. 商品、组合装与带货合作档案：`product`（7 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `product_spu` | 内部货品 SPU | `spu_code`、`spu_name`、`category_name`、`brand_name`、`status`；`UNIQUE(tenant_id, spu_code, deleted_at)` |
| `product_sku` | 内部 SKU（单品/组合装 + 效期规则） | `spu_id`、`sku_code`、`sku_name`、`spec_json`、`barcode`、`sku_type`（`SINGLE`/`BUNDLE`）、`batch_enabled`、`expiry_enabled`、`shelf_life_days`、`warning_days`、`forbid_sale_days`、`weight_grams`、`ref_cost_cents`、`status`；`UNIQUE(tenant_id, sku_code, deleted_at)`、`INDEX(tenant_id, barcode)` |
| `product_bundle_item` | 组合装 BOM 配比 | `bundle_sku_id`、`child_sku_id`、`quantity`、`alloc_weight_cents`（组合装金额分摊基准权重）；`UNIQUE(tenant_id, bundle_sku_id, child_sku_id, deleted_at)` |
| `platform_sku_mapping` | 平台商品/SKU → 内部 SKU 映射 | `platform_type`（`TAOBAO`/`DOUDIAN`/`WECHAT_SHOP`）、`shop_id`、`platform_item_id`、`platform_sku_id`、`platform_title`、`sku_id`；`UNIQUE(tenant_id, platform_type, shop_id, platform_item_id, platform_sku_id, deleted_at)` |
| `partner_org` | 合作机构主档（招商团长 / MCN） | `org_code`、`org_name`、`org_type`（`MCN`/`PROMOTION_LEADER`）、`contact_name`、`contact_mobile_mask`、`status`；`UNIQUE(tenant_id, org_code, deleted_at)` |
| `creator` | 内部达人主档 | `creator_code`、`creator_name`、`default_mcn_org_id`、`level_tag`、`status`；`UNIQUE(tenant_id, creator_code, deleted_at)` |
| `creator_platform_account` | 跨平台达人账号映射（拉单自动建档） | `creator_id`、`platform_type`、`platform_creator_id`、`platform_nickname`；`UNIQUE(tenant_id, platform_type, platform_creator_id, deleted_at)` |

---

## 5. 渠道与店铺：`channel-adapter`（2 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `platform_shop` | 授权店铺（带 `version`） | `shop_code`、`shop_name`、`platform_type`、`platform_shop_id`、`access_token_cipher`、`refresh_token_cipher`、`token_expire_at`、`auth_status`、`default_warehouse_id`、`version`；`UNIQUE(tenant_id, platform_type, platform_shop_id, deleted_at)` |
| `channel_sync_cursor` | 增量补偿拉单游标 | `shop_id`、`sync_type`（`ORDER`/`AFTER_SALE`/`PRODUCT`）、`cursor_time`、`cursor_token`、`last_sync_status`、`last_error_msg`；`UNIQUE(tenant_id, shop_id, sync_type, deleted_at)` |

---

## 6. 订单中心：`order`（5 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `platform_order` | 平台原始单（只读、不可删） | `platform_type`、`shop_id`、`platform_order_no`、`platform_status`、`goods_amount_cents`、`platform_discount_cents`、`seller_discount_cents`、`shipping_fee_cents`、`buyer_paid_cents`、`estimated_platform_fee_cents`、`refunded_cents`、`has_creator_attribution`、`primary_creator_id`、`primary_leader_org_id`、`receiver_name_cipher/mask/hash`、`receiver_phone_cipher/mask/hash`、`receiver_address_cipher/mask`、`province/city/district`、`buyer_remark`、`seller_remark`、`ordered_at`、`paid_at`、`raw_payload_cipher`；`UNIQUE(tenant_id, platform_type, shop_id, platform_order_no)`、`INDEX(tenant_id, receiver_phone_hash)`、`INDEX(tenant_id, primary_creator_id, paid_at)` |
| `platform_order_item` | 平台原始单明细（只读、不可删，含行级达人/团长归因与双轨佣金） | `platform_order_id`、`platform_sub_order_no`、`platform_item_id`、`platform_sku_id`、`sku_id`（映射结果）、`qty`、`unit_price_cents`、`goods_amount_cents`、`allocated_discount_cents`、`paid_amount_cents`、`attribution_type`（`NATURAL`/`LIVE_CREATOR`/`VIDEO_CREATOR`/`WINDOW_CREATOR`/`AFFILIATE_LEADER`）、`creator_id`、`platform_creator_id`、`platform_creator_name`、`live_room_id`、`leader_org_id`、`platform_leader_id`、`platform_leader_name`、`mcn_org_id`（下单时快照）、`creator_commission_bp`、`creator_commission_cents`、`leader_service_bp`、`leader_service_cents`、`pit_fee_allocation_cents`（Phase 2 坑位费分摊）；`UNIQUE(tenant_id, platform_order_id, platform_sub_order_no)`、`INDEX(tenant_id, creator_id)`、`INDEX(tenant_id, leader_org_id)` |
| `fulfillment_order` | 内部履约单（带 `version`） | `fulfillment_no`、`order_type`（`NORMAL_SALE`/`SAMPLE_ORDER`/`RESEND_ORDER`）、`shop_id`、`warehouse_id`、`status`（`PENDING_AUDIT`/`INTERCEPTED`/`ALLOCATED`/`PICKING`/`SHIPPED`/`CANCELLED`）、`intercept_reason`、`is_merged`、`is_split`、`creator_id`、`partner_org_id`、`receiver_name_cipher/mask/hash`、`receiver_phone_cipher/mask/hash`、`receiver_address_cipher/mask`、`province/city/district`、`approved_at`、`shipped_at`、`completed_at`、`version`；`UNIQUE(tenant_id, fulfillment_no, deleted_at)`、`INDEX(tenant_id, status, warehouse_id)` |
| `fulfillment_order_source` | 平台单 ↔ 履约单关联（支撑拆单/合单） | `platform_order_id`、`fulfillment_order_id`；`UNIQUE(tenant_id, platform_order_id, fulfillment_order_id, deleted_at)` |
| `fulfillment_order_item` | 内部履约单明细（组合装已拆解为子 SKU） | `fulfillment_order_id`、`platform_order_item_id`、`source_bundle_sku_id`（非套装为 NULL）、`sku_id`、`qty`、`allocated_paid_cents`（组合装拆解分摊快照）、`is_gift`、`status`；`INDEX(tenant_id, fulfillment_order_id)` |

---

## 7. 库存、批次效期与简易入库：`inventory`（11 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `supplier` | 供应商主档（Phase 2 采购直接复用） | `supplier_code`、`supplier_name`、`contact_name`、`contact_mobile_mask`、`status`；`UNIQUE(tenant_id, supplier_code, deleted_at)` |
| `warehouse` | 仓库主档 | `warehouse_code`、`warehouse_name`、`warehouse_type`、`province/city/address`、`status`；`UNIQUE(tenant_id, warehouse_code, deleted_at)` |
| `warehouse_location` | 库位主档（Phase 2 WMS 零迁移） | `warehouse_id`、`location_code`（一期自动建 `DEFAULT_PICK`/`DEFAULT_DEFECT`/`DEFAULT_RECEIVE`）、`location_type`（`PICKING`/`DEFECTIVE`/`RECEIVING`）、`status`；`UNIQUE(tenant_id, warehouse_id, location_code, deleted_at)` |
| `inventory_batch` | 商品批次与效期主档 | `sku_id`、`batch_no`（未开批次管理的商品使用默认虚拟批次 `DEFAULT`）、`production_date`（`DATE`）、`expiry_date`（`DATE`）、`expiry_status`（`NORMAL`/`WARNING`/`FORBID_SALE`/`EXPIRED`）、`init_unit_cost_decimal`（`DECIMAL(18,6)`）；`UNIQUE(tenant_id, sku_id, batch_no, deleted_at)`、`INDEX(tenant_id, expiry_status, expiry_date)` |
| `inventory_balance` | 库存余额（带 `version`，FEFO 核心表） | `warehouse_id`、`location_id`、`sku_id`、`batch_id`、`physical_qty`、`reserved_qty`、`frozen_qty`、`total_cost_cents`、`version`（可用数 = `physical_qty - reserved_qty - frozen_qty`）；`UNIQUE(tenant_id, warehouse_id, location_id, sku_id, batch_id, deleted_at)` |
| `inventory_reservation` | 履约单批次预占明细（锁定 FEFO 结果） | `fulfillment_order_id`、`fulfillment_order_item_id`、`warehouse_id`、`location_id`、`sku_id`、`batch_id`、`reserved_qty`、`status`（`LOCKED`/`DEDUCTED`/`RELEASED`）；`INDEX(tenant_id, fulfillment_order_id)` |
| `inventory_txn` | 不可变库存与成本流水 | `idempotency_key`、`txn_type`（`STOCK_IN`/`RESERVE`/`RELEASE`/`SALE_OUT`/`RETURN_IN`/`COUNT_ADJUST`/`EXPIRE_FREEZE`）、`biz_type`、`biz_id`、`warehouse_id`、`location_id`、`sku_id`、`batch_id`、`delta_physical_qty`、`delta_reserved_qty`、`delta_frozen_qty`、`unit_cost_decimal`、`total_cost_cents`、`balance_physical_after`；`UNIQUE(tenant_id, idempotency_key)`、`INDEX(tenant_id, sku_id, batch_id, created_at)` |
| `stock_in_order` | 入库单主表（带 `version`，Phase 2 接 PO） | `stock_in_no`、`source_type`（`MANUAL_PURCHASE`/`PURCHASE_ORDER`/`RETURN_IN`/`OTHER_IN`）、`source_order_id`、`supplier_id`、`warehouse_id`、`status`（`DRAFT`/`CONFIRMED`/`CANCELLED`）、`total_cost_cents`、`confirmed_at`、`version`；`UNIQUE(tenant_id, stock_in_no, deleted_at)` |
| `stock_in_order_item` | 入库单明细 | `stock_in_order_id`、`sku_id`、`location_id`、`batch_no`、`production_date`（`DATE`）、`expiry_date`（`DATE`）、`qty`、`total_cost_cents`、`unit_cost_decimal`；`INDEX(tenant_id, stock_in_order_id)` |
| `stock_count_order` / `stock_count_order_item` | 盘点单主表与明细（支持移动端扫码盘点） | 主表：`count_no`、`warehouse_id`、`status`、`confirmed_at`；明细：`sku_id`、`location_id`、`batch_id`、`system_qty`、`actual_qty`、`diff_qty` |

---

## 8. 发货包裹与基础售后：`fulfillment` & `after-sale`（4 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `fulfillment_package` | 发货包裹与运单（Phase 2 电子面单与运费对账） | `package_no`、`fulfillment_order_id`、`warehouse_id`、`waybill_source`（`MANUAL_SCAN`/`EXCEL_IMPORT`/`CAINIAO`/`DOUDIAN`/`WECHAT`）、`carrier_code`、`waybill_no`、`waybill_payload_cipher`、`print_status`、`print_count`、`weight_grams`、`shipping_cost_cents`、`platform_sync_status`（`PENDING`/`SYNCED`/`FAILED`）、`sync_retry_count`、`shipped_at`；`UNIQUE(tenant_id, package_no, deleted_at)`、`INDEX(tenant_id, waybill_no)` |
| `fulfillment_package_item` | 包裹实发批次明细（支持食品/美妆批次召回） | `package_id`、`fulfillment_order_item_id`、`sku_id`、`batch_id`、`qty`、`cost_cents`（本次实发出库成本快照）；`INDEX(tenant_id, package_id)`、`INDEX(tenant_id, batch_id)` |
| `after_sale_order` | 平台退款/退货单（带 `version`） | `platform_type`、`shop_id`、`platform_refund_no`、`platform_order_id`、`fulfillment_order_id`、`after_sale_type`（`REFUND_ONLY`/`RETURN_REFUND`）、`platform_status`、`intercept_status`（`NOT_NEEDED`/`INTERCEPTED`/`ALREADY_SHIPPED`）、`return_carrier_code`、`return_waybill_no`、`refund_amount_cents`、`receive_status`、`version`；`UNIQUE(tenant_id, platform_type, shop_id, platform_refund_no, deleted_at)` |
| `after_sale_order_item` | 退货验货入库明细 | `after_sale_order_id`、`platform_order_item_id`、`sku_id`、`batch_id`、`apply_qty`、`good_qty`（回良品库）、`defective_qty`（入次品区/报损）、`refund_amount_cents`；`INDEX(tenant_id, after_sale_order_id)` |
