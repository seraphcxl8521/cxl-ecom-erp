# Domain Ontology（领域本体论）

> 状态：Active（定义 `cxl-ecom-erp` 业务世界的全部核心概念、本体分类、关系拓扑与不可违背的公理，高于代码与 SQL 实现）

## 1. 本体分类体系（Entity Taxonomy）

整个电商 ERP 世界由 **6 大类本体** 构成，覆盖全部 70 张核心表与业务/财务单据体系：

### 1.1 主体与组织（Actors & Organizations）
- **租户（`Tenant`）**：多租户 SaaS 最高数据隔离边界，持有财务月结锁账日 `accounting_lock_date`。
- **组织与员工（`Department` / `User`）**：树形部门架构 + 租户员工（PC 与内部移动端统一身份）。
- **权限体系（`Role` / `Permission` / `DataScope`）**：系统级菜单/按钮/接口权限目录树 + 角色功能权限 + 联动店铺/店铺组/仓库/仓库组/部门的数据权限。
- **外部合作伙伴**：
  - **供应商（`Supplier`）**：货品采购与退供主体。
  - **带货达人与合作机构（`Creator` / `PartnerOrg` / `LiveSession`）**：跨平台归一化达人主档 + 招商团长（`PROMOTION_LEADER`）与 MCN 机构（`MCN`）+ 直播场次/专场（`LiveSession`，归集坑位费、投流费与单场 ROI）。
  - **快递公司与合作网点（`Carrier` / `TenantCarrier`）**：系统级标准快递字典（含运单号正则）+ 租户私有合作网点与月结账号。

### 1.2 渠道与物理场域（Channels & Spaces）
- **渠道平台（`Platform`）**：业务显示平台（淘宝/天猫/抖店/微信小店/线下）与底层技术适配器（如淘宝与天猫共用 `TAOBAO_TOP`）解耦。
- **授权店铺（`Shop`）**：租户在某平台上授权经营的线上店铺实体。
- **仓库与库位（`Warehouse` / `Location`）**：物理仓储空间；每仓内置默认良品/次品/收货区，平滑兼容二期多货架 WMS。

### 1.3 货品与包装（Goods & Packaging）
- **品牌与分类（`Brand` / `Category`）**：品牌主档 + 货品固有自然属性的多级树形分类。
- **系统商品（`SPU` / `SKU`）**：仓库真实流转的唯一货品真相源，分 3 种形态：
  - `SINGLE`（普通单品，含正装与非卖品小样/赠品）
  - `BUNDLE`（虚组合装，1 层 BOM，不独立存实物库存，审单按订单快照拆解）
  - `CONSUMABLE`（耗材，如纸箱/泡沫箱/冰袋，复用库存体系管预警与成本）
- **条码与箱规（`Barcode` / `UnitConversion`）**：一物多码与外箱换算（如 `1箱=24瓶`），库存账面永远只记最小计量单位。
- **线上商品（`PlatformProduct` / `PlatformProductSku`）**：挂在各店铺的在售链接、售价与库存回推配置，通过映射绑定系统 SKU。
- **批次与效期（`Batch`）**：食品/美妆/保健品的生产日期、到期日与生命周期状态（`NORMAL` → `WARNING` → `FORBID_SALE` → `EXPIRED`）。

### 1.4 账实状态与不可变账本（State & Ledgers）
- **库存余额（`InventoryBalance`）**：由五维 `(仓库, 库位, SKU, 批次, 正次品)` 唯一确定的实物、预占、冻结数量与结存成本。
- **批次预占（`InventoryReservation`）**：履约单通过 FEFO 锁定的具体正品批次明细。
- **不可变库存成本流水（`InventoryTxn`）**：记录每次数量与成本的变动前后完整快照，仅允许红冲（`reversal_txn_id`）。
- **不可变操作审计与冷归档（`AuditLog` / `AuditArchive`）**：全写兜底 + 高敏读留痕，每日归档至 OSS（`.jsonl.gz` + SHA-256 + WORM）。
- **不可变外部资金/运费/广告账单与对账台账（`PlatformFundBill` / `CarrierFreightBill` / `AdSpendBill` / `ReconciliationRecord`）**：外部资金流、物流与广告投放只读凭证（API + 文件双轨防重），驱动订单/售后/包裹/供应商对账与实结毛利/净利固化。

### 1.5 驱动状态跃迁的 9 大核心单据（Documents）
- **交易双层**：`PlatformOrder`（平台原始单）↔ `FulfillmentOrder`（内部履约单：`NORMAL_SALE` / `GIFT_ORDER` / `SAMPLE_ORDER` / `RESEND_ORDER`）
- **仓配执行**：`PickingWave`（拣货波次单）→ `FulfillmentPackage`（发货包裹单，含实发批次明细、运单、运费与包材成本）
- **售后双层**：`PlatformAfterSale`（平台原始售后单）↔ `InternalAfterSale`（内部售后处理单，含无主退货 `UNCLAIMED`、拦截、验货与换货/补发联动）
- **库存作业**：`StockOrder`（统一出入库单：`IN` / `OUT`）、`StockTransferOrder`（仓间调拨与库内正次品转换单）、`StockCountOrder`（盘点单）
- **财务对账（Phase 2 骨架）**：`BillImportBatch`（外部账单接入批次）、`OperatingExpenseBill`（其他经营与合作费用单）、`SupplierStatement`（供应商应付对账单）、`ReconciliationTask` / `ReconciliationDiff`（对账任务与差异核销工单）

### 1.6 横切维度（Cross-Cutting Dimensions）
- **通用自定义标签（`BizTag`）**：租户内全员共享的多对多自由标记，覆盖全部 9 大单据 + 系统商品（`PRODUCT_SPU`/`PRODUCT_SKU`），支持单标/AND/OR/NOT 筛选与拆合单继承。
- **通用树形分组（`BizGroup`）**：支持平台、店铺、仓库、品牌、系统商品的多对多树形经营归类，支撑分组看板与按组数据权限。

---

## 2. 核心本体关系拓扑（Ontology Graph）

```mermaid
flowchart LR
    subgraph 外部线上视角["外部线上层（平台事实 / 禁人工改）"]
        P["Platform 平台"] --> SH["Shop 店铺"]
        SH --> PP["PlatformProduct / SKU 线上商品"]
        SH --> PO["PlatformOrder 平台原始单"]
        PO --> PAS["PlatformAfterSale 平台售后单"]
        CR["Creator / PartnerOrg\n达人·团长·MCN"] -.行级归因 & 双轨佣金.-> PO
    end

    subgraph 内部系统视角["内部作业层（履约与账实真相）"]
        BR["Brand / Category 品牌与分类"] --> SKU["System SKU\n单品 / 虚组合 / 耗材"]
        PP <-->|Mapping 映射| SKU
        PO <-->|拆单/合单/BOM快照| FO["FulfillmentOrder 内部履约单\n销售/独立赠品/寄样/补发"]
        FO --> PW["PickingWave 拣货波次"] --> PK["FulfillmentPackage 发货包裹"]
        PAS <-->|自动触发或手工建单| IAS["InternalAfterSale 内部售后单"]
        IAS -.退货入库.-> SO["StockOrder 统一出入库单"]
        IAS -.补发/换货.-> FO
    end

    subgraph 账实底座["五维库存与不可变账本"]
        WH["Warehouse / Location 仓与库位"] --> IB["InventoryBalance\n仓×位×SKU×批次×正次品"]
        SKU --> BA["Batch 批次效期"] --> IB
        FO & PK & SO & TR["StockTransfer\n调拨/正次品转换"] & SC["StockCount 盘点"] -->|单据驱动| TXN["InventoryTxn 不可变流水"]
        IB --- TXN
    end

    subgraph 资金流与对账["财务对账层（Phase 2 骨架）"]
        FB["PlatformFundBill / CarrierFreightBill / AdSpendBill\n只读外部账单（API+文件双轨防重）"]
        SS["SupplierStatement & OperatingExpenseBill\n供应商应付 & 其他经营费用"]
        PO & PAS & PK & SO --> REC["ReconciliationRecord & Diff\n对账核销与实结毛利/净利"]
        FB & SS --> REC
    end

    subgraph 横切治理["横切治理（全系统覆盖）"]
        TG["BizTag 自定义标签\n(9单据 + 系统商品)"]
        GP["BizGroup 多对多分组\n(平台/店铺/仓/品牌/商品)"]
        AU["AuditLog & OSS WORM\n操作审计与每日归档"]
    end
```

---

## 3. 领域公理与不变式（Ontology Axioms）

以下 7 条公理为本系统的底层宪法，任何需求迭代、数据库变更与代码实现均不得违背：

1. **租户边界公理**：一切业务本体与账本严格归属唯一 `Tenant`；仅系统级公共字典（`Platform`、`Carrier`、`PlatformCarrierMapping`、`Permission`）跨租户共享。
2. **内外双层分离公理**：商品、订单、售后及资金账单均严格分离「外部原始凭证层」与「内部作业/对账层」；线上订单、平台售后与外部资金/运费账单只读留痕，内部履约、验货与差异调账独立流转，互不污染。
3. **单据驱动与不可变账本公理**：任何库存数量与成本变动必须由合法单据触发，并原子写入不可变流水 `InventoryTxn`；历史纠错只允许在未关账期写红冲流水，早于 `accounting_lock_date` 的账期永久冻结。
4. **五维库存正交公理**：实物余额由 `(仓库, 库位, SKU, 批次, 正次品)` 五维唯一标识；`DEFECTIVE` 次品天然不参与 FEFO 销售分配且 `frozen_qty ≡ 0`；`frozen_qty` 专用于正品 `GOOD` 的临时不可售锁定。
5. **历史快照固化公理**：下单/映射时的组合装 `bundle_bom_snapshot_json`、下单时 `mcn_org_id`、分摊金额 `allocated_paid_cents`、实发批次与出库成本 `cost_cents` 一旦固化永不随主档变更而漂移；重审、拆合单与售后退货一律只读快照。
6. **金额守恒公理**：全系统金额以 `BIGINT`（分）存储，任意多行分摊（最大余数法）与分次执行（累计倒挤法）严格满足总和守恒；商家应收包含平台补贴，赠品/独立赠品单/寄样/补发 0 收入但照常计提真实批次、运费与包材成本。
7. **多归属统计去重公理**：`BizTag` 与 `BizGroup` 均为多对多关系；单维度分组展示独立口径小计，跨组总计必须按业务主键去重聚合，并在报表界面与导出表头显式声明口径。
