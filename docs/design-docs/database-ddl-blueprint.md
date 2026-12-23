# Database DDL Blueprint（核心数据库表结构蓝图）

> 状态：Active（已确认：61 表全量蓝图，后续拆分编写 Flyway `V1__init_*.sql` 并自动生成 `docs/generated/db-schema.md`）

## 1. 全表统一公共字段约定（下文表清单省略重复列举）

遵循 `docs/references/spring-boot-mybatis-plus-llms.txt` 与 `docs/design-docs/money-and-allocation.md`：

- **全表必备**：
  - `id BIGINT PRIMARY KEY`（雪花 ID）
  - `created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)`
  - `updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3)`
  - `ext_bigint BIGINT NULL`、`ext_decimal DECIMAL(18,6) NULL`、`ext_varchar VARCHAR(256) NULL`、`ext_json JSON NULL`
- **租户隔离表必备**（除系统级白名单表 `sys_tenant`、`sys_permission`、`sys_platform`、`sys_carrier`、`sys_platform_carrier_mapping` 外所有表）：`tenant_id BIGINT NOT NULL`
- **可编辑主档/单据表必备**：`created_by BIGINT NULL`、`updated_by BIGINT NULL`、`deleted_at BIGINT NOT NULL DEFAULT 0`
- **不可变表（禁止逻辑删除与人工编辑）**：`platform_order`、`platform_order_item`、`platform_after_sale`、`platform_after_sale_item`、`inventory_txn`、`sys_audit_log`、`sys_audit_archive_record`、`mq_consume_log`（注：平台原始单/明细的核心交易字段不可变，仅允许系统受控回填少数派生/同步字段如 `platform_status`、`refunded_cents`、`sku_id` 补映射、`bundle_bom_snapshot_json` 首次冻结及淘宝异步达人归因）
- **金额与状态**：所有金额 `BIGINT NOT NULL DEFAULT 0`（后缀 `*_cents`，单位分）；所有状态/枚举 `VARCHAR(32)` 语义码；生产/到期日 `DATE`。

---

## 2. 底座域：`tenant-iam`（8 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `sys_tenant` | 租户主档（无 `tenant_id`） | `tenant_code`、`tenant_name`、`status`（`ACTIVE`/`SUSPENDED`）、`plan_code`、`accounting_lock_date`（`DATE`，财务月结锁账截止日，早于此日单据禁改/禁补录）、`expire_at`；`UNIQUE(tenant_code, deleted_at)` |
| `sys_dept` | 租户树形部门主档 | `parent_id`（顶级为 `0`）、`dept_code`、`dept_name`、`level`、`path`（如 `/1/5/12/`，支持按部门及子部门聚合）、`leader_user_id`、`sort_order`、`status`；`UNIQUE(tenant_id, dept_code, deleted_at)`、`INDEX(tenant_id, parent_id)` |
| `sys_user` | 租户员工账号（PC + 移动端统一） | `dept_id`、`employee_no`、`username`、`password_hash`、`real_name`、`job_title`、`mobile_cipher/mask/hash`、`wx_open_id`、`status`；`UNIQUE(tenant_id, username, deleted_at)`、`INDEX(tenant_id, dept_id)` |
| `sys_role` | 角色主档 | `role_code`、`role_name`、`data_scope_mode`（`ALL`/`DEPT_AND_CHILD`/`CUSTOM`/`SELF`）、`is_system`；`UNIQUE(tenant_id, role_code, deleted_at)` |
| `sys_user_role` | 员工-角色关联 | `user_id`、`role_id`；`UNIQUE(tenant_id, user_id, role_id, deleted_at)` |
| `sys_permission` | 系统级菜单/按钮/接口权限目录（全 SaaS 共享，无 `tenant_id`） | `parent_id`、`perm_code`（如 `order:approve`、`pii:view`）、`perm_name`、`perm_type`（`MENU`/`BUTTON`/`API`）、`client_scope`（`PC`/`MOBILE`/`ALL`）、`sort_order`、`status`；`UNIQUE(perm_code, deleted_at)` |
| `sys_role_permission` | 角色-功能权限码 | `role_id`、`perm_code`；`UNIQUE(tenant_id, role_id, perm_code, deleted_at)` |
| `sys_user_data_scope` | 员工自定义数据权限（联动部门与通用分组） | `user_id`、`scope_type`（`SHOP`/`WAREHOUSE`/`SHOP_GROUP`/`WAREHOUSE_GROUP`/`DEPT`）、`scope_id`；`UNIQUE(tenant_id, user_id, scope_type, scope_id, deleted_at)` |

---

## 3. 审计、异步任务、通用标签/分组与幂等域（8 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `sys_audit_log` | 用户操作审计日志（不可变、按月分区） | 复合主键 `(id, occurred_at)`；`trace_id`、`operator_id`、`operator_name`、`client_type`（`PC`/`MP_WEIXIN`/`H5`）、`client_ip`、`user_agent`、`module`、`action`、`biz_type`、`biz_id`、`request_summary`（JSON）、`before_snapshot`（JSON）、`after_snapshot`（JSON）、`status`、`error_code`、`error_msg`、`cost_ms`、`occurred_at`、`record_hash`；`INDEX(tenant_id, biz_type, biz_id, occurred_at)`、`INDEX(tenant_id, operator_id, occurred_at)` |
| `sys_audit_archive_record` | 每日 OSS 归档台账（不可变） | `archive_date`（`DATE`）、`row_count`、`object_key`、`manifest_key`、`file_sha256`、`status`（`PENDING`/`VERIFIED`/`FAILED`）、`archived_at`；`UNIQUE(tenant_id, archive_date)` |
| `sys_async_job` | 异步导入导出与任务表 | `job_type`（`EXPORT_ORDER`/`IMPORT_WAYBILL` 等）、`status`、`source_file_key`、`result_file_key`、`error_file_key`、`total_rows`、`success_rows`、`fail_rows`、`error_msg`；`INDEX(tenant_id, created_by, created_at)` |
| `mq_consume_log` | RocketMQ 消费去重表（不可变） | `topic`、`tag`、`msg_id`、`biz_key`、`consumed_at`；`UNIQUE(tenant_id, topic, biz_key)` |
| `biz_tag` | 租户自定义业务标签主档（全员共享） | `tag_name`（≤32 字）、`tag_color`、`biz_scope`（默认 `ALL` 全局通用，可选限定到具体单据或系统商品 `PRODUCT_SPU`/`PRODUCT_SKU` 分组）、`tag_type`（`MANUAL`/`SYSTEM_RULE`）、`sort_order`、`status`（`ENABLED`/`DISABLED`，已引用标签只停用不删除）；`UNIQUE(tenant_id, biz_scope, tag_name, deleted_at)` |
| `biz_tag_rel` | 业务对象 ↔ 标签通用关联表（覆盖 9 大单据 + 系统商品 `PRODUCT_SPU`/`PRODUCT_SKU`，不改原始主表） | `biz_type`、`biz_id`、`tag_id`、`source`（`MANUAL`/`RULE`）、`tagged_by`、`tagged_at`（单对象上限 20 标签）；`UNIQUE(tenant_id, biz_type, biz_id, tag_id, deleted_at)`、`INDEX(tenant_id, biz_type, tag_id, biz_id)`（支撑单标/AND/OR/NOT 高效筛选） |
| `biz_group` | 租户通用树形分组主档（支持平台/店铺/仓库/商品/品牌等） | `group_type`（`PLATFORM`/`SHOP`/`WAREHOUSE`/`BRAND`/`PRODUCT_SPU`/`PRODUCT_SKU`，可扩展 `CREATOR`/`SUPPLIER`）、`parent_id`（顶级为 `0`）、`group_code`、`group_name`、`level`、`path`（如 `/1/12/`，支持按父分组聚合）、`sort_order`、`status`；`UNIQUE(tenant_id, group_type, group_code, deleted_at)`、`INDEX(tenant_id, group_type, parent_id)` |
| `biz_group_rel` | 通用分组 ↔ 业务对象多对多关联表（支持一对象归属多分组） | `group_type`、`group_id`、`biz_id`；`UNIQUE(tenant_id, group_type, group_id, biz_id, deleted_at)`、`INDEX(tenant_id, group_type, biz_id)`（报表跨组总计须按业务主键去重并在分析口径中明示） |

---

## 4. 商品（系统/线上双层）、组合装与带货合作档案：`product`（13 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `product_brand` | 品牌主档 | `brand_code`、`brand_name`、`logo_url`、`status`；`UNIQUE(tenant_id, brand_code, deleted_at)` |
| `product_category` | 多级商品分类主档（树形） | `parent_id`（顶级为 `0`）、`category_code`、`category_name`、`level`、`path`（如 `/1/12/105/`，支持按任意父级类目高效汇总）、`sort_order`、`status`；`UNIQUE(tenant_id, category_code, deleted_at)`、`INDEX(tenant_id, parent_id)` |
| `product_spu` | 内部货品 SPU | `spu_code`、`spu_name`、`category_id`、`brand_id`、`status`；`UNIQUE(tenant_id, spu_code, deleted_at)`、`INDEX(tenant_id, category_id)`、`INDEX(tenant_id, brand_id)` |
| `product_sku` | 内部 SKU（单品/组合装/耗材 + 效期规则） | `spu_id`、`sku_code`、`sku_name`、`base_unit`（最小库存计量单位，如 `瓶`/`盒`/`件`）、`spec_json`、`barcode`（主条码）、`sku_type`（`SINGLE`/`BUNDLE`/`CONSUMABLE`，耗材复用库存与出入库单，0 新表）、`batch_enabled`、`expiry_enabled`、`shelf_life_days`、`warning_days`、`forbid_sale_days`、`weight_grams`、`ref_cost_cents`、`status`；`UNIQUE(tenant_id, sku_code, deleted_at)`、`INDEX(tenant_id, barcode)` |
| `product_sku_barcode` | 一物多码与箱规换算表（库存永远存最小单位） | `sku_id`、`barcode`（支持多 69 码与外箱码）、`unit_name`（如 `瓶`/`箱`）、`unit_qty`（换算率，如 `1` 或 `24`，入库/盘点扫箱码自动折算最小单位）、`is_primary`；`UNIQUE(tenant_id, barcode, deleted_at)`、`INDEX(tenant_id, sku_id)` |
| `product_bundle_item` | 组合装 BOM 配比 | `bundle_sku_id`、`child_sku_id`、`quantity`、`alloc_weight_cents`（组合装金额分摊基准权重）；`UNIQUE(tenant_id, bundle_sku_id, child_sku_id, deleted_at)` |
| `platform_product` | 线上商品主表（各店铺在售/下架链接） | `platform_type`、`shop_id`、`platform_item_id`、`title`、`main_image_url`、`outer_item_code`（平台商家编码）、`sale_status`（`ON_SALE`/`OFF_SALE`）、`last_synced_at`；`UNIQUE(tenant_id, platform_type, shop_id, platform_item_id, deleted_at)` |
| `platform_product_sku` | 线上商品 SKU（含售价与库存同步配置） | `platform_product_id`、`shop_id`、`platform_sku_id`、`spec_text`、`outer_sku_code`、`sale_price_cents`、`platform_stock_qty`、`sync_stock_enabled`、`sync_stock_ratio_bp`（库存回推万分比）、`mapping_status`（`MAPPED`/`UNMAPPED`）；`UNIQUE(tenant_id, platform_product_id, platform_sku_id, deleted_at)`、`INDEX(tenant_id, shop_id, mapping_status)` |
| `platform_sku_mapping` | 线上 SKU → 系统 SKU 绑定关系 | `platform_product_sku_id`、`platform_type`、`shop_id`、`platform_item_id`、`platform_sku_id`、`sku_id`（绑定系统单品或组合装）；`UNIQUE(tenant_id, platform_type, shop_id, platform_item_id, platform_sku_id, deleted_at)`、`INDEX(tenant_id, sku_id)`（支撑按系统商品品牌/分类/标签反查筛选线上商品） |
| `partner_org` | 合作机构主档（招商团长 / MCN） | `org_code`、`org_name`、`org_type`（`MCN`/`PROMOTION_LEADER`）、`contact_name`、`contact_mobile_mask`、`status`；`UNIQUE(tenant_id, org_code, deleted_at)` |
| `creator` | 内部达人主档 | `creator_code`、`creator_name`、`default_mcn_org_id`、`level_tag`、`status`；`UNIQUE(tenant_id, creator_code, deleted_at)` |
| `creator_platform_account` | 跨平台达人账号映射（拉单自动建档） | `creator_id`、`platform_type`、`platform_creator_id`、`platform_nickname`；`UNIQUE(tenant_id, platform_type, platform_creator_id, deleted_at)` |
| `live_session` | 直播场次 / 达人专场主档（管坑位费、投流费与单场 ROI） | `session_code`、`session_name`、`platform_type`、`shop_id`、`platform_room_id`（平台直播间/场次 ID）、`session_type`（`SELF_LIVE` 自播 / `CREATOR_SPECIAL` 达人专场 / `CREATOR_MIX` 达人混播）、`creator_id`、`leader_org_id`、`mcn_org_id`、`start_at`、`end_at`、`pit_fee_cents`（坑位费）、`ad_spend_cents`（千川/随心推/微信豆投流费）、`status`；`UNIQUE(tenant_id, session_code, deleted_at)`、`INDEX(tenant_id, platform_type, platform_room_id)`、`INDEX(tenant_id, creator_id, start_at)` |

---

## 5. 渠道平台、快递与店铺：`channel-adapter`（6 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `sys_platform` | 系统级渠道平台主档（全 SaaS 共享，无 `tenant_id`） | `platform_code`（业务平台码：`TAOBAO`/`TMALL`/`DOUDIAN`/`WECHAT_SHOP`/`OFFLINE` 等）、`platform_name`、`adapter_code`（底层技术适配器路由码，如 `TAOBAO` 与 `TMALL` 均路由至 `TAOBAO_TOP`）、`logo_url`、`tag_color`、`auth_type`、`oauth_url_template`、`app_key`、`app_secret_cipher`、`default_qps_limit`、`capabilities_json`、`sort_order`、`status`；`UNIQUE(platform_code, deleted_at)` |
| `sys_carrier` | 系统级标准快递公司主档（全 SaaS 共享，无 `tenant_id`） | `carrier_code`（标准码：`SF`/`ZTO`/`YTO`/`YD`/`STO`/`JD`/`EMS` 等）、`carrier_name`、`waybill_regex`（运单号格式正则校验，防误扫商品码）、`tracking_url_template`、`sort_order`、`status`；`UNIQUE(carrier_code, deleted_at)` |
| `sys_platform_carrier_mapping` | 系统级平台快递编码映射（无 `tenant_id`） | `platform_code`、`std_carrier_code`（关联 `sys_carrier.carrier_code`）、`platform_carrier_code`、`platform_carrier_name`、`status`；`UNIQUE(platform_code, std_carrier_code, deleted_at)` |
| `tenant_carrier` | 租户合作快递网点与月结账号（同家快递可配多个网点） | `carrier_code`（关联 `sys_carrier`）、`account_name`（如「顺丰冷链-上海网点」）、`warehouse_id`（默认绑定发货仓，可空）、`monthly_account_cipher`（月结账号/网点编码加密，二期电子面单与运费对账用）、`contact_name`、`contact_mobile_cipher/mask/hash`、`is_default`、`status`；`INDEX(tenant_id, carrier_code, warehouse_id)` |
| `platform_shop` | 授权店铺（带 `version`） | `shop_code`、`shop_name`、`platform_type`（关联 `sys_platform.platform_code`）、`platform_shop_id`、`access_token_cipher`、`refresh_token_cipher`、`token_expire_at`、`auth_status`、`default_warehouse_id`、`version`；`UNIQUE(tenant_id, platform_type, platform_shop_id, deleted_at)` |
| `channel_sync_cursor` | 增量补偿拉单游标 | `shop_id`、`sync_type`（`ORDER`/`AFTER_SALE`/`PRODUCT`）、`cursor_time`、`cursor_token`、`last_sync_status`、`last_error_msg`；`UNIQUE(tenant_id, shop_id, sync_type, deleted_at)` |

---

## 6. 订单中心：`order`（5 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `platform_order` | 平台原始单（禁删、禁人工编辑） | `platform_type`、`shop_id`、`platform_order_no`、`platform_status`、`is_presale`（是否预售单）、`promised_ship_before`（`DATETIME(3)`，平台承诺最晚发货时间 SLA）、`goods_amount_cents`、`platform_discount_cents`（平台补贴）、`seller_discount_cents`、`shipping_fee_cents`、`buyer_paid_cents`、`seller_receivable_cents`（商家应收 = 买家实付 + 平台补贴）、`estimated_platform_fee_cents`、`refunded_cents`、`has_creator_attribution`、`primary_creator_id`、`primary_leader_org_id`、`receiver_name_cipher/mask/hash`、`receiver_phone_cipher/mask/hash`、`receiver_address_cipher/mask/hash`（归一化地址盲索引，供合单判等）、`province/city/district`、`buyer_remark`、`seller_remark`、`ordered_at`、`paid_at`、`raw_payload_cipher`；`UNIQUE(tenant_id, platform_type, shop_id, platform_order_no)`、`INDEX(tenant_id, receiver_phone_hash)`、`INDEX(tenant_id, primary_creator_id, paid_at)`、`INDEX(tenant_id, promised_ship_before)` |
| `platform_order_item` | 平台原始单明细（禁删、禁人工编辑，含行级达人/团长归因与双轨佣金） | `platform_order_id`、`platform_sub_order_no`、`platform_item_id`、`platform_sku_id`、`sku_id`（映射结果）、`bundle_bom_snapshot_json`（组合装下单/首次映射时的 BOM 配比与分摊权重快照，一旦非空永不覆盖）、`qty`、`unit_price_cents`、`goods_amount_cents`、`allocated_discount_cents`、`paid_amount_cents`、`seller_receivable_cents`（行级商家应收快照）、`attribution_type`（`NATURAL`/`LIVE_CREATOR`/`VIDEO_CREATOR`/`WINDOW_CREATOR`/`AFFILIATE_LEADER`）、`creator_id`、`platform_creator_id`、`platform_creator_name`、`live_room_id`、`live_session_id`（关联内部直播场次 `live_session.id`，可按 `platform_room_id` 自动匹配或手工挂接）、`leader_org_id`、`platform_leader_id`、`platform_leader_name`、`mcn_org_id`（下单时快照）、`creator_commission_bp`、`creator_commission_cents`、`leader_service_bp`、`leader_service_cents`、`pit_fee_allocation_cents`（Phase 2 坑位费分摊）；`UNIQUE(tenant_id, platform_order_id, platform_sub_order_no)`、`INDEX(tenant_id, creator_id)`、`INDEX(tenant_id, leader_org_id)`、`INDEX(tenant_id, live_session_id)` |
| `fulfillment_order` | 内部履约单（带 `version`） | `fulfillment_no`、`order_type`（`NORMAL_SALE`/`GIFT_ORDER`/`SAMPLE_ORDER`/`RESEND_ORDER`）、`source_fulfillment_order_id`（独立赠品单/售后补发单关联的原主履约单 ID）、`shop_id`、`warehouse_id`、`status`（`PENDING_AUDIT`/`INTERCEPTED`/`ALLOCATED`/`PICKING`/`PARTIALLY_SHIPPED`/`SHIPPED`/`CANCELLED`）、`intercept_reason`、`is_presale`（是否预售单）、`promised_ship_before`（合单取各来源单最早的承诺发货时间 SLA）、`is_merged`、`is_split`、`creator_id`、`partner_org_id`、`total_paid_cents`、`total_goods_cost_cents`（含赠品实际批次成本）、`total_shipping_cost_cents`、`total_packaging_cost_cents`（耗材/包材成本汇总）、`receiver_name_cipher/mask/hash`、`receiver_phone_cipher/mask/hash`、`receiver_address_cipher/mask/hash`、`province/city/district`、`approved_at`、`shipped_at`、`completed_at`、`version`；`UNIQUE(tenant_id, fulfillment_no, deleted_at)`、`INDEX(tenant_id, status, warehouse_id, promised_ship_before)`、`INDEX(tenant_id, source_fulfillment_order_id)` |
| `fulfillment_order_source` | 平台单 ↔ 履约单关联（支撑拆单/合单） | `platform_order_id`、`fulfillment_order_id`；`UNIQUE(tenant_id, platform_order_id, fulfillment_order_id, deleted_at)` |
| `fulfillment_order_item` | 内部履约单明细（组合装已拆解为子 SKU，合单不合并不同来源明细行） | `fulfillment_order_id`、`platform_order_id`（冗余，1 跳溯源原始线上订单）、`platform_order_item_id`、`source_bundle_sku_id`（非套装为 NULL）、`sku_id`、`qty`、`shipped_qty`（已发数量，默认 `0`，支撑一单多包裹部分发货）、`allocated_paid_cents`（组合装拆解分摊快照，赠品为 `0`）、`is_gift`、`gift_source`（`PLATFORM`/`MANUAL`/`AUTO_RULE`[二期]）、`gift_rule_id`（二期预留）、`out_of_stock_policy`（`BLOCK_ORDER`/`SKIP_GIFT`）、`status`；`INDEX(tenant_id, fulfillment_order_id)`、`INDEX(tenant_id, platform_order_id)` |

---

## 7. 库存、批次效期与出入库/调拨：`inventory`（13 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `supplier` | 供应商主档（Phase 2 采购直接复用） | `supplier_code`、`supplier_name`、`contact_name`、`contact_mobile_cipher/mask/hash`、`address`、`settlement_type`（`CASH`/`MONTHLY` 等，二期对账预留）、`status`；`UNIQUE(tenant_id, supplier_code, deleted_at)` |
| `warehouse` | 仓库主档 | `warehouse_code`、`warehouse_name`、`warehouse_type`（`PHYSICAL` 物理仓 / `VIRTUAL_EVENT` 虚拟直播专场仓，MVP 承接专场独占库存隔离）、`province/city/address`、`status`；`UNIQUE(tenant_id, warehouse_code, deleted_at)` |
| `warehouse_location` | 库位主档（Phase 2 WMS 零迁移） | `warehouse_id`、`location_code`（一期自动建 `DEFAULT_PICK`/`DEFAULT_DEFECT`/`DEFAULT_RECEIVE`）、`location_type`（`PICKING`/`DEFECTIVE`/`RECEIVING`）、`status`；`UNIQUE(tenant_id, warehouse_id, location_code, deleted_at)` |
| `inventory_batch` | 商品批次与效期主档 | `sku_id`、`batch_no`（未开批次管理的商品使用默认虚拟批次 `DEFAULT`）、`production_date`（`DATE`）、`expiry_date`（`DATE`）、`expiry_status`（`NORMAL`/`WARNING`/`FORBID_SALE`/`EXPIRED`）、`init_unit_cost_decimal`（`DECIMAL(18,6)`）；`UNIQUE(tenant_id, sku_id, batch_no, deleted_at)`、`INDEX(tenant_id, expiry_status, expiry_date)` |
| `inventory_balance` | 库存余额（带 `version`，FEFO 核心表） | `warehouse_id`、`location_id`、`sku_id`、`batch_id`、`stock_quality`（`GOOD` 正品 / `DEFECTIVE` 次品；次品行 `frozen_qty` 恒为 `0`，`frozen_qty` 专用于正品临时不可售锁定）、`physical_qty`、`reserved_qty`、`frozen_qty`、`total_cost_cents`、`version`（正品可用数 = `physical_qty - reserved_qty - frozen_qty`）；`UNIQUE(tenant_id, warehouse_id, location_id, sku_id, batch_id, stock_quality, deleted_at)` |
| `inventory_reservation` | 履约单批次预占明细（锁定 FEFO 结果，仅限 `GOOD` 正品；二期可扩展 `LIVE_QUOTA` 专场配额） | `reservation_type`（默认 `ORDER`，二期预留 `LIVE_QUOTA` 专场配额）、`fulfillment_order_id`、`fulfillment_order_item_id`、`live_session_id`（二期专场配额用）、`warehouse_id`、`location_id`、`sku_id`、`batch_id`、`reserved_qty`、`status`（`LOCKED`/`DEDUCTED`/`RELEASED`）；`INDEX(tenant_id, fulfillment_order_id)` |
| `inventory_txn` | 不可变库存与成本流水（严禁修改/删除，纠错仅红冲） | `idempotency_key`、`txn_type`（`STOCK_IN`/`RESERVE`/`RELEASE`/`SALE_OUT`/`RETURN_IN`/`OTHER_OUT`/`SCRAP_OUT`/`TRANSFER_OUT`/`TRANSFER_IN`/`QUALITY_CHANGE_OUT`/`QUALITY_CHANGE_IN`/`COUNT_ADJUST`/`EXPIRE_FREEZE`/`MANUAL_FREEZE`/`UNFREEZE`）、`biz_type`、`biz_id`、`biz_no`（冗余业务单号）、`reversal_txn_id`（红冲指向原流水）、`warehouse_id`、`location_id`、`sku_id`、`batch_id`、`stock_quality`（`GOOD`/`DEFECTIVE`）、`delta_physical_qty`、`delta_reserved_qty`、`delta_frozen_qty`、`physical_before/after`、`reserved_before/after`、`frozen_before/after`、`available_after`、`unit_cost_decimal`、`delta_cost_cents`、`cost_before_cents/after_cents`、`operator_id`、`occurred_at`；`UNIQUE(tenant_id, idempotency_key)`、`INDEX(tenant_id, biz_no)`、`INDEX(tenant_id, sku_id, batch_id, occurred_at)` |
| `stock_order` | 统一出入库单主表（带 `version`，Phase 2 接 PO） | `stock_order_no`、`direction`（`IN`/`OUT`）、`biz_type`（`MANUAL_PURCHASE`/`PURCHASE_ORDER`/`RETURN_IN`/`OTHER_IN`/`EXPIRE_SCRAP`/`DAMAGE_SCRAP`/`INTERNAL_USE`/`SUPPLIER_RETURN`/`OTHER_OUT`）、`source_type`、`source_order_id`、`warehouse_id`、`supplier_id`、`status`（`DRAFT`/`CONFIRMED`/`CANCELLED`）、`total_cost_cents`、`reason`、`confirmed_at`、`version`；`UNIQUE(tenant_id, stock_order_no, deleted_at)`、`INDEX(tenant_id, direction, biz_type, status)` |
| `stock_order_item` | 统一出入库单明细 | `stock_order_id`、`sku_id`、`location_id`、`stock_quality`（`GOOD`/`DEFECTIVE`）、`batch_id`（出库必填，入库确认自动匹配/建批并回填）、`batch_no`、`production_date`（`DATE`）、`expiry_date`（`DATE`）、`qty`、`total_cost_cents`（入库录入/带入，出库系统按批次累计倒挤计算）、`unit_cost_decimal`；`INDEX(tenant_id, stock_order_id)` |
| `stock_transfer_order` | 调拨与正次品转换单主表（带 `version`） | `transfer_no`、`transfer_type`（`WAREHOUSE_TRANSFER` 仓间调拨 / `QUALITY_CHANGE` 库内正转次或次转正）、`from_warehouse_id`、`to_warehouse_id`、`status`（`DRAFT`/`IN_TRANSIT`/`COMPLETED`/`CANCELLED`）、`total_cost_cents`、`shipped_at`、`received_at`、`version`；`UNIQUE(tenant_id, transfer_no, deleted_at)` |
| `stock_transfer_order_item` | 调拨/正次品转换单明细（严格沿用原批次效期与成本） | `transfer_order_id`、`sku_id`、`from_location_id`、`to_location_id`、`from_quality`（`GOOD`/`DEFECTIVE`）、`to_quality`（`GOOD`/`DEFECTIVE`）、`batch_id`、`plan_qty`、`shipped_qty`、`received_qty`、`total_cost_cents`、`unit_cost_decimal`；`INDEX(tenant_id, transfer_order_id)` |
| `stock_count_order` / `stock_count_order_item` | 盘点单主表与明细（支持移动端扫码盘点） | 主表：`count_no`、`warehouse_id`、`status`、`confirmed_at`；明细：`sku_id`、`location_id`、`stock_quality`、`batch_id`、`system_qty`、`actual_qty`、`diff_qty` |

---

## 8. 拣货波次、发货包裹与售后（平台/内部双层）：`fulfillment` & `after-sale`（8 表）

| 表名 | 定位 | 核心字段与索引 |
| :--- | :--- | :--- |
| `picking_wave` | 拣货波次单主表（带 `version`） | `wave_no`、`warehouse_id`、`wave_type`（`SINGLE_SKU`/`MULTI_SKU`/`CREATOR_SPECIAL`）、`picker_id`、`order_count`、`total_sku_qty`、`status`（`CREATED`/`PICKING`/`PICKED`/`CANCELLED`）、`started_at`、`completed_at`、`version`；`UNIQUE(tenant_id, wave_no, deleted_at)` |
| `picking_wave_order` | 波次 ↔ 履约单关联（分播格口） | `wave_id`、`fulfillment_order_id`、`sort_no`（分播格口号）；`UNIQUE(tenant_id, wave_id, fulfillment_order_id, deleted_at)`、`INDEX(tenant_id, fulfillment_order_id)` |
| `fulfillment_package` | 发货包裹与运单（Phase 2 电子面单与运费对账） | `package_no`、`fulfillment_order_id`、`warehouse_id`、`tenant_carrier_id`（合作快递网点，可空）、`waybill_source`（`MANUAL_SCAN`/`EXCEL_IMPORT`/`CAINIAO`/`DOUDIAN`/`WECHAT`）、`carrier_code`、`waybill_no`、`waybill_payload_cipher`、`print_status`、`print_count`、`weight_grams`、`shipping_cost_cents`、`packaging_cost_cents`（包材/耗材成本，支持耗材 SKU 自动汇总或估算录入）、`platform_sync_status`（`PENDING`/`SYNCED`/`FAILED`）、`sync_retry_count`、`shipped_at`；`UNIQUE(tenant_id, package_no, deleted_at)`、`INDEX(tenant_id, waybill_no)` |
| `fulfillment_package_item` | 包裹实发批次明细（支持食品/美妆批次召回与耗材出库） | `package_id`、`fulfillment_order_item_id`（耗材行可为 NULL）、`item_usage`（`GOODS`/`GIFT`/`CONSUMABLE`）、`sku_id`、`batch_id`、`qty`、`cost_cents`（本次实发出库成本快照）；`INDEX(tenant_id, package_id)`、`INDEX(tenant_id, batch_id)` |
| `platform_after_sale` | 平台原始售后单（只读、不可删，供追溯与对账） | `platform_type`、`shop_id`、`platform_refund_no`、`platform_order_id`、`after_sale_type`（`REFUND_ONLY`/`RETURN_REFUND`/`EXCHANGE`）、`platform_status`、`buyer_return_carrier_code`、`buyer_return_waybill_no`、`refund_amount_cents`、`reason`、`applied_at`、`raw_payload_cipher`；`UNIQUE(tenant_id, platform_type, shop_id, platform_refund_no)`、`INDEX(tenant_id, platform_order_id)` |
| `platform_after_sale_item` | 平台原始售后明细（只读、不可删） | `platform_after_sale_id`、`platform_order_item_id`、`platform_item_id`、`platform_sku_id`、`sku_id`、`apply_qty`、`refund_amount_cents`；`INDEX(tenant_id, platform_after_sale_id)` |
| `internal_after_sale` | 内部售后处理单（可编辑、带 `version`，可无平台单手工建或登记无主件） | `after_sale_no`、`platform_after_sale_id`（手工建单/无主件为 NULL）、`platform_order_id`、`fulfillment_order_id`、`handle_type`（`REFUND_INTERCEPT`/`RETURN_IN`/`EXCHANGE`/`RESEND`/`CLAIM`）、`status`（`UNCLAIMED` 无主待认领 / `PENDING`/`INTERCEPTED`/`WAIT_RETURN`/`RECEIVED`/`COMPLETED`/`CLOSED`）、`intercept_status`（`NOT_NEEDED`/`INTERCEPTED`/`ALREADY_SHIPPED`）、`receive_warehouse_id`、`return_carrier_code`、`return_waybill_no`（支持客服修正实际单号）、`evidence_images_json`（无主件/破损验货拍照留证）、`return_stock_order_id`（关联退货入库单 `stock_order.id`）、`resend_fulfillment_order_id`（关联补发/换货履约单）、`refund_amount_cents`、`version`；`UNIQUE(tenant_id, after_sale_no, deleted_at)`、`INDEX(tenant_id, return_waybill_no)`、`INDEX(tenant_id, platform_after_sale_id)` |
| `internal_after_sale_item` | 内部售后验货明细（允许同履约明细按实发多批次拆行验收，全链路溯源至系统/线上订单明细） | `internal_after_sale_id`、`fulfillment_order_id`、`fulfillment_order_item_id`（关联系统履约明细，可按实发 `batch_id` 拆多行）、`platform_order_id`、`platform_order_item_id`（关联线上子单，核减对应达人/团长佣金与行毛利）、`source_bundle_sku_id`、`sku_id`、`batch_id`、`expected_qty`、`good_qty`（回良品库）、`defective_qty`（入次品区）、`shortage_qty`（缺件/空包数）、`refund_amount_cents`；`INDEX(tenant_id, internal_after_sale_id)`、`INDEX(tenant_id, fulfillment_order_item_id)`、`INDEX(tenant_id, platform_order_item_id)` |
