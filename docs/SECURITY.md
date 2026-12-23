# SECURITY.md

`cxl-ecom-erp` 多租户安全边界、认证授权、渠道对接与数据合规要求。

## 1. 多租户隔离红线

- **强制行级隔离**：所有业务表包含 `tenant_id` 并建联合索引；MyBatis-Plus 启用 `TenantLineInnerInterceptor` 自动附加条件，手写复杂 XML SQL 必须显式校验 `tenant_id`。
- **上下文来源唯一**：`tenant_id` 仅从已验证的登录态（Sa-Token Session）或受控的异步消息/任务上下文解析，**严禁信任前端请求参数中的 `tenant_id`**。
- **中间件隔离**：Redis Key 统一格式 `{env}:{tenantId}:{domain}:{key}`；RocketMQ 消息属性携带 `tenantId` 并在消费端恢复租户上下文；S3/OSS 对象路径以 `{tenantId}/` 为前缀。

## 2. 认证与权限（PC + 内部移动端统一）

- 采用 **Sa-Token** 统一管理租户员工账号（支持 PC 管理端与微信小程序/H5 多端登录、踢人下线与设备管理）。
- **权限模型**：包含两层：**功能权限（RBAC 菜单/按钮/接口，基于系统级 `sys_permission` 权限目录树）** + **数据权限（按角色默认范围及员工授权的店铺、店铺分组、仓库、仓库分组与部门隔离）**。
- **操作审计与防篡改**：所有写操作及高敏读/导出操作强制留痕（Append-Only），按天归档至 S3/OSS 并做 SHA-256 校验与 WORM 保留，详见 `docs/design-docs/audit-log-and-oss-archive.md`。

## 3. 渠道安全与隐私合规（淘宝 / 抖店 / 微信小店）

- **凭证保护**：各平台 AppSecret、店铺 OAuth AccessToken / RefreshToken 在数据库中**加密存储**，禁止硬编码在代码、配置文件或日志中。
- **回调验签**：所有平台 Webhook 回调必须先校验平台签名与时间戳防重放，验签失败直接拒绝。
- **收件人 PII 与隐私合规**：收件人姓名、手机号、详细地址采用「`*_cipher` 密文 + `*_mask` 脱敏展示 + `*_hash`（HMAC-SHA256）盲索引」三列法落库；列表默认展示脱敏列，按手机号精确检索走盲索引，查看明文需权限校验并强制记入 `VIEW_PII` 审计日志；淘宝线上正式环境预留奇门/聚石塔合规部署边界。

## 4. 基础设施安全

- 阶段 1 双机部署时，MySQL、Redis、RocketMQ、MinIO 仅监听内网地址，不暴露公网端口；公网仅开放 Nginx 443（HTTPS）。
- Actuator、SpringDoc 生产环境关闭或仅限内网访问。
