# Execution Checklist

## Required Files

以下文件或目录必须存在并可通过导入检查：

- `src/api/http.ts`
- `src/api/index.ts`
- `src/api/modules/example.ts`
- `src/assets/fonts`
- `src/assets/images`
- `src/assets/json`
- `src/assets/svg`
- `src/components/common`
- `src/composables/useChart.ts`
- `src/router/index.ts`
- `src/store/index.ts`
- `src/store/modules/app.ts`
- `src/styles/index.scss`
- `src/types/api.ts`
- `src/types/app.ts`
- `src/types/router.ts`
- `src/types/chart.ts`
- `src/types/index.ts`
- `src/utils`
- `src/views/HomeView.vue`
- `src/App.vue`
- `src/auto-imports.d.ts`
- `src/components.d.ts`
- `src/env.d.ts`
- `src/main.ts`
- `.env.development`
- `eslint.config.js`
- `postcss.config.js`
- `tailwind.config.js`
- `tsconfig.app.json`
- `tsconfig.json`
- `tsconfig.node.json`
- `vite.config.ts`

## Type Checks

- Vue SFC 统一采用 `template -> script -> style` 顺序。
- 新增 `store / composables / api / utils` 默认使用 TypeScript。
- 公共类型已按职责拆分到 `src/types`，而不是堆在单个类型文件、API 模块或页面组件中。
- `src/types/index.ts` 仅做聚合导出，不长期承载具体类型实现。
- 请求层使用公共类型时，可通过 `@/types` 聚合出口导入，也可按需从具体子模块导入。

## Import And Loading Checks

- 已启用 `unplugin-auto-import`，自动导入范围只包含 `vue` 与 `vue-router`。
- 自动导入已生成 `src/auto-imports.d.ts`，并将产生的全局 API 同步到 ESLint 配置。
- 已启用 `unplugin-vue-components + ElementPlusResolver`。
- 按需组件加载已生成 `src/components.d.ts`。
- `main.ts` 未使用全量 `app.use(ElementPlus)`。
- `ECharts` 使用 `echarts/core` 模块化导入，不直接从 `echarts` 入口全量引入。

## Env And Proxy Checks

- 已提供 `.env.development`。
- `.env.development` 包含 `VITE_API_BASE_URL=/api` 与 `VITE_API_PROXY_TARGET=...`。
- `vite.config.ts` 已基于 `VITE_API_BASE_URL` 与 `VITE_API_PROXY_TARGET` 生成开发代理配置。
- `server.proxy` 已生成。
- 代理转发前会移除命中的前缀。
- `vite.config.ts` 与 `tsconfig` 已同步声明 `@ -> src` 路径别名。

## API Layer Checks

- `baseURL` 已在 `src/api/http.ts` 中集中处理，默认读取 `VITE_API_BASE_URL`，未配置时回退到空字符串。
- `timeout` 默认设置为 `10000ms`。
- 鉴权已在请求拦截器统一注入，token 默认从 `localStorage` 读取。
- 响应拦截器已统一完成协议识别与解包，页面层直接消费解包后的 `data`。
- 协议解包兼容 `code / success / message / msg`。
- 成功判断兼容 `success === true`、`code === 200`、`code === '200'`，非响应壳允许直接透传原始数据。
- 失败分支统一抛出 `ApiError`。
- 二进制响应直接返回 `data`。
- 已统一导出 `request / get / post / put / del`，并保留原始请求配置透传能力与泛型返回类型。

## Demo Entry Checks

- `HomeView.vue` 仅用于轻量能力展示，用于验证路由、状态、请求、样式与图表能力已打通。
- `HomeView.vue` 不引入强 dashboard 叙事，不预设复杂 BI 场景，不绑定重型业务文案。
- `App.vue` 承载全局布局壳与路由视图出口。
- `main.ts` 负责挂载应用、注册 `router`、`store` 与全局样式。
- `styles/index.scss` 已统一聚合导入基础样式、组件样式与页面样式。
- `composables/useChart.ts` 只封装图表通用逻辑，不写死具体业务图表配置。

## Verification

- `npm run dev`
  - 预期：开发服务器正常启动，无致命报错。
- `npm run build`
  - 预期：生产构建成功。
- `npm run lint`
  - 预期：`ESLint 9 flat config` 可正常执行。
- `npm run type-check`
  - 预期：`vue-tsc` 通过，关键入口文件有类型提示。
