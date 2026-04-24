# Framework Baseline

## Default Tech Stack

- Vue 3
- Vite
- TypeScript
- Vue Router
- Pinia
- Element Plus
- Tailwind CSS
- Sass
- Axios
- ECharts

## Default Dependencies

### Runtime Dependencies

- `vue`
- `vue-router`
- `pinia`
- `element-plus`
- `axios`
- `echarts`

### Development Dependencies

- `vite`
- `typescript`
- `vue-tsc`
- `@types/node`
- `@vitejs/plugin-vue`
- `unplugin-auto-import`
- `unplugin-vue-components`
- `tailwindcss`
- `postcss`
- `autoprefixer`
- `sass`
- `eslint`
- `@eslint/js`
- `typescript-eslint`
- `eslint-plugin-vue`
- `eslint-config-prettier`
- `prettier`

## Default Config And Generated Files

- `tsconfig.json`
- `tsconfig.app.json`
- `tsconfig.node.json`
- `src/env.d.ts`
- `src/auto-imports.d.ts`
- `src/components.d.ts`
- `vite.config.ts`
- `eslint.config.js`
- `.prettierrc`
- `postcss.config.js`
- `tailwind.config.js`
- `.env.development`
- `.gitignore`

## Env And Proxy Rules

- 开发环境默认提供 `.env.development`。
- 默认不创建 `.env.production`。
- `.env.development` 默认包含 `VITE_API_BASE_URL=/api` 与 `VITE_API_PROXY_TARGET=...`。
- `vite.config.ts` 需要读取环境变量，并基于 `VITE_API_BASE_URL` 与 `VITE_API_PROXY_TARGET` 生成开发代理配置。
- `server.proxy` 作为默认配置生成。
- 代理转发前默认移除命中的前缀。

## Path Alias Rules

- `vite.config.ts` 默认声明 `@ -> src`。
- `tsconfig` 需要同步声明 `@` 路径别名，保证构建、编辑器提示与类型检查一致。

## API Layer Rules

- `baseURL` 在 `src/api/http.ts` 中集中处理，默认从 `import.meta.env.VITE_API_BASE_URL` 读取，未配置时回退到空字符串；页面层不直接拼接请求地址与域名。
- `timeout` 默认设置为 `10000ms`。
- 鉴权在请求拦截器统一注入，token 默认从 `localStorage` 读取，页面层不直接拼接请求头。
- 响应拦截器统一做协议识别与解包，页面层直接消费解包后的 `data`，不再判断 `code`、`success` 等协议字段。
- 协议解包需要兼容 `code / success / message / msg` 等常见字段；成功判断默认兼容 `success === true`、`code === 200`、`code === '200'`，若返回不是响应壳则允许直接透传原始数据。
- 失败分支统一抛出 `ApiError`，页面层只处理展示与交互，不处理协议细节。
- 二进制响应（`blob`、`arraybuffer`）与文件下载请求默认跳过协议解包，仅做传输层错误处理后原样返回。
- 统一导出 `request / get / post / put / del`，保留原始请求配置透传能力，并提供泛型返回类型，避免页面层直接散落调用裸 `axios` 实例。

## Import And Loading Rules

- 默认接入 `unplugin-auto-import`，自动导入范围只覆盖 `vue` 与 `vue-router`。
- 自动导入需要生成 `src/auto-imports.d.ts`，并将产生的全局 API 同步到 ESLint 配置。
- 默认接入 `unplugin-vue-components` 与 `ElementPlusResolver`。
- `Element Plus` 按需加载，不使用全量 `app.use(ElementPlus)` 与全量样式引入。
- 按需组件加载需要生成 `src/components.d.ts`。
- `ECharts` 默认使用 `echarts/core` 模块化导入，不直接从 `echarts` 入口全量引入。

## Directory Template

```txt
src/
  api/
    http.ts
    index.ts
    modules/
      example.ts
  assets/
    fonts/
    images/
    json/
    svg/
  components/
    common/
  composables/
    useChart.ts
  router/
    index.ts
  store/
    index.ts
    modules/
      app.ts
  styles/
    index.scss
    core/
    components/
    pages/
  types/
    api.ts
    app.ts
    router.ts
    chart.ts
    index.ts
  utils/
  views/
    HomeView.vue
  App.vue
  main.ts
```

## Directory Responsibilities

- `api`：请求封装与接口模块，按业务域拆分。
- `api/http.ts`：唯一请求实例、请求/响应拦截器与统一请求方法包装。
- `api/index.ts`：命名空间聚合导出 API 模块。
- `api/modules`：按业务域维护 API 函数，不直接处理 UI 行为。
- `assets`：静态资源根目录。
- `assets/fonts`：字体资源。
- `assets/images`：位图与通用图片资源。
- `assets/json`：本地 JSON 数据与静态配置资源。
- `assets/svg`：SVG 图标与矢量资源。
- `components`：业务模块组件。
- `components/common`：通用基础组件。
- `composables`：沉淀可复用的组合式逻辑。
- `composables/useChart.ts`：封装图表实例初始化、更新、销毁与 resize 等通用逻辑，不写死具体业务图表配置；内部继续遵守 `echarts/core` 模块化导入规则。
- `router`：路由注册与路由元信息。
- `router/index.ts`：创建并导出 router 实例，挂载路由守卫与滚动行为。
- `store`：Pinia store 聚合入口。
- `store/index.ts`：创建 Pinia 实例并统一导出各模块 store。
- `store/modules/app.ts`：全局应用级状态（主题、布局、语言等）与对应 action。
- `styles/index.scss`：统一聚合导入基础样式、组件样式与页面样式。
- `styles/core`：颜色、字体、变量、mixins、动画。
- `styles/components`：通用组件与第三方组件覆盖样式。
- `styles/pages`：页面级样式。
- `types`：公共类型定义。
- `types/api.ts`：请求层相关类型与通用响应外壳、错误类型。
- `types/app.ts`：应用级状态与全局 UI 配置类型。
- `types/router.ts`：路由扩展元信息与路由相关类型。
- `types/chart.ts`：图表数据结构与图表配置辅助类型。
- `types/index.ts`：聚合导出 `types` 子模块，不承载具体类型实现。
- `utils`：纯工具函数。
- `views`：路由页和页面级布局装配。
- `views/HomeView.vue`：默认首页容器，演示页面结构与基础状态装配，不写入复杂业务逻辑。
- `App.vue`：应用根组件，承载全局布局壳与路由视图出口。
- `main.ts`：应用启动入口，负责挂载应用、注册 `router`、`store` 与全局样式。

## Scope Boundaries

- 模板负责初始化技术栈、工程配置、目录结构与基础模块接线。
- 模板提供单页演示入口，用于验证路由、状态、请求、样式与图表能力已打通。
- 模板不负责填充具体业务接口、业务文案、业务素材与多页面业务实现。
- 模板不预置权限体系、多环境网关、复杂插件编排或重型业务架构。
