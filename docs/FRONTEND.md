# FRONTEND.md

`cxl-ecom-erp` 前端工程架构与开发约定，覆盖 PC 管理端（`web/`）与内部移动端（`mobile/`）。界面规范见 `docs/DESIGN.md`。

## 1. 技术栈

| 端 | 目录 | 核心技术栈 | 目标平台 |
| :--- | :--- | :--- | :--- |
| **PC 管理端** | `web/` | Vue 3 + TypeScript + Vite + Pinia + Vue Router + **Ant Design Vue** + Axios | 现代桌面浏览器 |
| **内部移动端** | `mobile/` | **uni-app（Vue 3 + TypeScript + Vite）** + **Wot Design Uni** | 微信小程序 + H5（内部员工专用） |

## 2. 认证与接口契约

- 两端共用后端统一租户员工账号体系（Sa-Token 多端登录），请求头统一携带 Token；当前租户上下文由后端基于登录态解析，不信任前端伪造的 `tenant_id`。
- 后端通过 SpringDoc OpenAPI 3 输出接口文档，前端 API 类型定义与 OpenAPI 契约保持一致。
- 统一封装 HTTP 客户端：处理 Token 过期跳转、业务错误码提示、请求防重与大文件下载（FastExcel 导出）。

## 3. 目录与状态管理约定

- 按业务域组织页面与 API（与后端 `product` / `channel` / `order` / `inventory` / `fulfillment` / `after-sale` 对齐），避免把所有接口堆在单一全局文件。
- Pinia 只放跨页面共享状态（登录用户信息、权限/菜单、当前选中店铺或仓库过滤条件）；列表筛选与表单状态保留在页面/组件局部。
- 移动端需注意微信小程序主包体积限制，按业务模块合理使用分包（`subPackages`），扫码/相机等能力通过 uni-app 标准 API 封装，兼容小程序与 H5 降级提示。

## 4. 校验与测试要求

- 强制开启 TypeScript 严格类型检查（`vue-tsc --noEmit`）与 ESLint/Prettier。
- 核心表单（SKU 编码、库存变动、拆合单数量、发货单号）必须在前端做即时校验，同时以后端校验为最终真相源。
