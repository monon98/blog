# MONON98's Blog

[![Deploy VitePress site to Pages](https://github.com/monon98/blog/actions/workflows/deploy.yml/badge.svg)](https://github.com/monon98/blog/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![VitePress 2.0](https://img.shields.io/badge/VitePress-2.0-brightgreen)](https://vitepress.dev/)
[![Node.js 22](https://img.shields.io/badge/Node.js-22-green)](https://nodejs.org/)

基于 [VitePress 2.0](https://vitepress.dev/) 构建的个人技术博客，系统化沉淀前端面试题、面试代码题、开发笔记与可交互的案例展示，并通过 GitHub Actions 自动部署到 GitHub Pages。

🌐 在线访问：[https://monon98.github.io/blog/](https://monon98.github.io/blog/)

## 目录

- [核心特性](#核心特性)
- [技术栈](#技术栈)
- [栏目与内容规模](#栏目与内容规模)
- [项目结构](#项目结构)
- [快速开始](#快速开始)
- [可用脚本](#可用脚本)
- [内容约定](#内容约定)
- [部署](#部署)
- [参与贡献](#参与贡献)
- [许可证](#许可证)
- [作者](#作者)

## 核心特性

- **零配置侧边栏**：基于文件系统自动生成侧边栏，按数字前缀排序，标题自动去除数字前缀，新增文章无需改配置。
- **面试题体系**：覆盖 JavaScript、CSS、TypeScript、Vue、React、浏览器、网络、Node.js、Redis、MySQL、PostgreSQL、Flutter、Python 等方向的理论题（`src/docs/interview/`）；LeetCode 算法题、前端手写题与数据库编程题独立成「面试代码题」栏目（`src/docs/code/`）。
- **案例展示体系**：Vue 组件与原生 HTML 双形态 demo 并存，分文章、视觉、面试题、小工具四组展示，每组配分组页与独立详情页（`src/showcase/` + `src/components/` + `src/public/html/`）。
- **有声文章**：通过自定义 Markdown 插件为面试题等文章注入朗读能力（`.vitepress/theme/ttsPlugin.ts`）。
- **本地搜索**：启用 VitePress 本地全文搜索，无需第三方搜索服务。
- **VitePress 2.0（Vite 8 + Rolldown）**：冷启动快、构建快、HMR 极速。
- **GitHub Actions 自动部署**：推送到 `master` 分支自动构建并部署到 GitHub Pages。

## 技术栈

| 类别 | 选型 |
| --- | --- |
| 站点框架 | [VitePress](https://vitepress.dev/) 2.0.0-alpha.21 |
| 构建工具 | Vite 8 / Rolldown |
| UI 框架 | Vue 3（VitePress 内置） |
| 运行时 | Node.js 22 |
| 包管理 | pnpm 9.12.3 |
| 扩展插件 | [`@leelaa/vitepress-plugin-extended`](https://www.npmjs.com/package/@leelaa/vitepress-plugin-extended) |
| 部署 | GitHub Actions → GitHub Pages |

## 栏目与内容规模

导航栏目：首页 / 收藏箱 / 开发笔记 / 面试题 / 面试代码题 / 案例展示。

下表为当前仓库快照（随内容持续新增而增长）：

| 栏目 | 目录 | Markdown 篇数 |
| --- | --- | --- |
| 收藏箱（个人 + 转载） | `src/docs/collection/` | 46 |
| 开发笔记 | `src/docs/develop/` | 12 |
| 面试代码题（LeetCode / 前端手写 / 数据库编程等） | `src/docs/code/` | 635 |
| 面试题（JS/TS/CSS/Vue/React/浏览器/Node/Redis/MySQL 等） | `src/docs/interview/` | 200 |
| **文档合计** | `src/docs/` | **893** |

案例展示共 61 个 demo（21 个 Vue 组件 + 40 个原生 HTML），按四组分布：

| 分组 | Vue 组件 | 原生 HTML | 说明 |
| --- | --- | --- | --- |
| article | 1 | 4 | 文章类演示 |
| visual | 9 | 23 | 视觉 / 动画类演示 |
| interview | 5 | 2 | 面试题相关手写演示 |
| widget | 5 | 10 | 小工具类演示 |

## 项目结构

```
├── .vitepress/           # VitePress 配置
│   ├── config.mts        # 站点配置（标题、搜索、别名、有声文章插件等）
│   ├── nav.ts            # 顶部导航栏
│   ├── sidebar.ts        # 侧边栏（基于文件系统自动生成）
│   └── theme/            # 主题扩展（ttsPlugin 等）
├── src/
│   ├── index.md          # 首页
│   ├── docs/             # 文档内容
│   │   ├── collection/   # 收藏箱（personal/ 个人 + reposts/ 转载）
│   │   ├── develop/      # 开发笔记（汇总/ 为各类收集文件）
│   │   ├── code/         # 面试代码题（LeetCode / 前端手写 / 数据库编程）
│   │   └── interview/    # 面试题（按方向分子目录）
│   ├── components/       # Vue 组件（article/visual/interview/widget 分组）
│   ├── showcase/         # 案例展示页（分组页 + 详情页）
│   └── public/html/      # 原生 HTML 案例，经 iframe 内嵌展示
├── scripts/              # 辅助脚本（掘金文章抓取与导入）
├── .github/workflows/    # GitHub Actions 部署
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── LICENSE               # MIT 许可证（作者：monon98）
└── README.md
```

## 快速开始

前置要求：Node.js 22 与 pnpm（CI 使用 pnpm 9.12.3）。

```bash
# 克隆仓库
git clone https://github.com/monon98/blog.git
cd blog

# 安装依赖
pnpm install

# 启动开发服务器（默认自动打开浏览器）
pnpm dev

# 构建生产版本（输出到 dist/）
pnpm build

# 本地预览构建产物
pnpm preview
```

## 可用脚本

定义于 `package.json`：

| 脚本 | 命令 | 说明 |
| --- | --- | --- |
| `dev` | `vitepress dev` | 启动本地开发服务器 |
| `build` | `vitepress build` | 构建生产站点到 `dist/` |
| `preview` | `vitepress preview` | 本地预览已构建产物 |

开发别名：`@` 指向 `src/`，`@components` 指向 `src/components/`。

## 内容约定

- 文档放在 `src/docs/` 对应分类目录下，文件名使用数字前缀排序：`01. 标题.md`、`02. 标题.md`；侧边栏自动根据目录结构生成。
- 面试题统一使用 `::: details` 折叠块，包含题目、原理说明、代码示例、复杂度与权衡。
- 案例展示：原生 HTML 放 `src/public/html/<group>/`，Vue 组件放 `src/components/<group>/`；分组页与详情页规范见站点内的 `demo-showcase` Skill 说明。
- 辅助脚本位于 `scripts/`（如 `fetch-juejin.mjs`、`import-juejin.mjs`），用于掘金文章的抓取与导入，不参与站点构建。

## 部署

推送到 `master` 分支即触发 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)：检出代码 → 缓存并安装 pnpm 依赖 → Node 22 构建 → 上传 `dist/` 并部署到 GitHub Pages。工作流同时支持在 Actions 页面手动触发（`workflow_dispatch`），且同一时间只允许一次部署在途构建。

访问地址：[https://monon98.github.io/blog/](https://monon98.github.io/blog/)

## 参与贡献

欢迎通过 Issue 反馈问题、纠错与建议，以及提交 Pull Request：

1. Fork 本仓库并克隆到本地；
2. 从 `master` 拉出新分支进行修改；
3. 本地运行 `pnpm build` 确认构建通过；
4. 提交 Pull Request 并说明改动内容。

提交即表示你同意相关改动以本仓库的 [MIT 许可证](#许可证) 发布。转载类内容请注明原文出处。

## 许可证

本项目采用 [MIT License](LICENSE)，作者为 **monon98**。你可以自由地使用、复制、修改、合并、发布、分发、转授权和/或销售本软件的副本，但须在所有副本或实质性部分中包含上述版权声明与本许可证声明。软件按“原样”提供，不附带任何明示或默示担保，详见 [LICENSE](LICENSE) 文件。

项目依赖的第三方库（如 VitePress、Vue 等）各自遵循其自身开源许可证。

## 作者

- **monon98** — [GitHub](https://github.com/monon98)
