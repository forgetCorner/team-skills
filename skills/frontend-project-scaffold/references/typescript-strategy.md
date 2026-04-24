# TypeScript Strategy

## Default Rule

- 框架默认完整启用 TypeScript
- 初始化阶段直接生成 TypeScript 项目结构

## Required Files

- `tsconfig.json`
- `tsconfig.app.json`
- `tsconfig.node.json`
- `src/env.d.ts`
- `src/types/api.ts`
- `src/types/app.ts`
- `src/types/router.ts`
- `src/types/chart.ts`
- `src/types/index.ts`

## Baseline Decisions

- 新建 Vue 组件默认使用 `script setup lang="ts"`
- 新建 `store / composables / api / utils` 默认使用 TypeScript
- 示例 API 模块中的请求参数、响应数据、实体类型，一旦出现复用或数量增长，必须提升到 `src/types`

## Type File Responsibilities

- `src/types/api.ts`：承载 `ApiResponseEnvelope`、`ApiError`、分页与通用请求响应类型
- `src/types/app.ts`：承载 `AppState`、主题、布局、全局状态相关类型
- `src/types/router.ts`：承载 `RouteMeta` 与路由扩展元信息
- `src/types/chart.ts`：承载 `TrendPoint` 等图表数据结构
- `src/types/index.ts`：仅做聚合导出，不长期承载具体类型实现

## Type First

优先类型化以下高风险结构：

- 接口返回体外壳类型，如 `ApiResponseEnvelope<T>`
- `ApiError`
- `PageParams`
- `PageResult<T>`
- `TableColumn<T>`
- 图表数据结构
- store state
- props / emits
- `import.meta.env`

## Recommended Starter Types

- `ApiResponseEnvelope<T>`: 描述 `code / success / message / msg / data` 等统一字段，供请求层解包前后复用
- `ApiError`: 标准化请求错误对象，统一承载状态码、错误码、可读错误信息与原始异常
- `PageParams`: 页码、分页大小、排序字段
- `PageResult<T>`: 列表分页结果
- `SelectOption`: 下拉选项
- `TableColumn<T>`: 表格列配置
- `RouteMeta`: 路由扩展元信息（如 `title`、`requiresAuth`、`keepAlive`）
- `TrendPoint`: 趋势图单点数据结构（如时间维度与数值维度），用于 ECharts 系列数据建模
- `AppState`: 应用级状态类型（如主题、侧边栏折叠、全局 loading）

## Type Export Convention

- 所有跨模块共享类型优先落在 `src/types` 子模块
- 每个子模块可维护独立类型文件，但必须统一由 `src/types/index.ts` 二次导出
- 业务模块通过 `@/types` 导入公共类型，避免深层相对路径
- 请求层可以通过 `@/types` 聚合出口导入公共类型，也可以按需从具体子模块导入
- 不把 `src/types/index.ts` 当作唯一类型实现文件长期堆放全部类型定义
- 不把页面组件中的复杂类型、图表类型、接口实体类型长期内联在 `HomeView.vue` 或 `api/modules/example.ts`

## Avoid

- 为了“看起来用了 TS”只加配置不加类型
- 把所有类型都堆进单个大文件，导致边界不清
