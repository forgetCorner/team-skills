---
name: frontend-project-scaffold
description: Use when scaffolding a Vue 3 frontend project and initializing its technical stack, config files, directory structure, and baseline tooling, especially for admin panels, content systems, and visualization apps that use TypeScript, Router, Pinia, Element Plus, Tailwind CSS, Sass, Axios, and ECharts.
---

# Frontend Project Scaffold

## Overview

用于初始化 Vue 3 前端“轻演示骨架”。重点是一次性搭好技术栈、工程配置、目录结构与基础接线，产出可运行、可扩展的起步工程，不预置复杂业务抽象与重型架构。

## When to Use

- 需要从 0 初始化一个 `Vue 3 + Vite + TypeScript` 前端脚手架
- 希望一次性接好 `Router / Pinia / Element Plus / Tailwind / Sass / Axios / ECharts` 等基础能力
- 需要为中后台或可视化项目统一目录结构、请求层、状态层、样式层与类型层
- 需要产出一个后续可复用的前端起步模板

不要用于：

- 非 Vue 项目或纯后端项目
- 已进入业务页面、业务组件或具体功能开发阶段
- 基于既有复杂项目做定制化迁移、重构或架构改造

## Workflow

1. 初始化 `Vue 3 + Vite + TypeScript` 基础工程，并安装基线依赖。
2. 按 `references/framework-baseline.md` 创建并接线目录结构、配置文件、`router / store / api / views` 基础模块。
3. 按 `references/typescript-strategy.md` 补齐 `src/types` 类型文件、导出方式与 TypeScript 约束。
4. 按 `references/execution-checklist.md` 逐项验收，并至少验证 `dev / build / lint / type-check`。

## Default Decisions

- 默认脚手架形态：轻演示骨架
- 默认包管理器：`npm`
- 运行时基线：`Vue 3 + Vite + TypeScript`
- 状态与路由：`Pinia + Vue Router`
- UI 与样式：`Element Plus + Tailwind CSS + Sass`
- 数据与图表：`Axios + ECharts`
- 工程配置：`ESLint 9 flat config + Prettier + vue-tsc`
- 默认页面：生成 `HomeView` 作为唯一演示入口
- 默认请求层产物：生成 `src/api/http.ts`、`src/api/index.ts`、`src/api/modules/example.ts`
- 默认类型产物：生成 `src/types/api.ts`、`src/types/app.ts`、`src/types/router.ts`、`src/types/chart.ts`、`src/types/index.ts`
- Vue SFC 顺序：`template -> script -> style`
- 新增模块默认使用 `script setup lang="ts"`

## References

- 技术基线与目录模板：`references/framework-baseline.md`
- TypeScript 策略：`references/typescript-strategy.md`
- 实施与验证清单：`references/execution-checklist.md`
