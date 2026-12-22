# THE ELEVATOR — 游戏开发基础环境

这是一个**干净、可直接开发的浏览器游戏工程环境**：只装了工具链与最小占位页，**没有放入任何游戏内容**。
用 Claude Code（或任何能读仓库的工程 AI）打开本仓库，即可从零开始制作游戏。

## 环境内容

| 项 | 说明 |
| --- | --- |
| 构建 | Vite 7 + `vite-plugin-singlefile`：`npm run build` 产出**单个离线 `dist/index.html`** |
| 语言 | TypeScript 5.9（`strict`、`noUnusedLocals`、`noUnusedParameters`） |
| 3D | Three.js `^0.188`（含 `@types/three`） |
| UI | React 19 + Tailwind CSS 4（`@tailwindcss/vite`）+ `clsx` / `tailwind-merge` |
| 占位页 | `src/App.tsx`：仅一行「工作区已就绪」文字，可整体替换 |
| 规范 | `CLAUDE.md`：环境约定、硬约束、验证清单（Claude Code 会自动读取） |
| CI | `.github/workflows/ci.yml`：push / PR 自动 `npm ci` → `typecheck` → `build`，上传 `dist/index.html` |
| 其他 | `index.html`（内联 data-URI 图标，无外链）、`.gitignore`（忽略 `node_modules/`、`dist/`） |

## 快速开始

要求 Node.js ≥ 20（已验证 Linux/Windows 下 Node 22 可用）。

```bash
npm install        # 安装依赖（CI 用 npm ci）
npm run dev        # 本地开发：http://localhost:5173
npm run typecheck  # TypeScript 检查（tsc --noEmit）
npm run build      # 类型检查 + 构建 → dist/index.html（单文件）
npm run preview    # 预览构建产物
```

## 目录结构

```text
THE-ELEVATOR/
├─ CLAUDE.md                  # 给 Claude Code 的环境约定 / 硬约束 / 验证清单
├─ README.md
├─ index.html
├─ package.json
├─ package-lock.json
├─ tsconfig.json
├─ vite.config.ts             # React + Tailwind + singlefile + @ 别名
├─ .github/workflows/ci.yml
└─ src/
   ├─ main.tsx                # React 入口
   ├─ App.tsx                 # 最小占位页（替换它开始做游戏）
   └─ index.css               # Tailwind 入口 + 基础样式
```

`node_modules/`、`dist/` 不入库（构建后本地生成）。

## 给 Claude 的用法

在 Claude Code（或任何能读仓库的工程 AI）里直接说：

> 阅读仓库根目录的 CLAUDE.md，按里面的环境约定，在这个仓库里从零开始制作游戏。

Claude Code 会自动读取 `CLAUDE.md`，其中写明：可用命令、技术栈、单文件离线 / 中英双语 / 性能 / 存档等硬约束，以及怎样算「做完」的验证清单。