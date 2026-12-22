# CLAUDE.md — 游戏开发环境说明

> 给 Claude Code / 其他工程 AI 的工作说明。**开始前先读完本文件。**
> 这是一个**干净的空白游戏工作区**：只有工具链、配置和 `src/App.tsx` 占位页，**没有任何游戏内容**。游戏需要你在本轮从零制作。

## 0. 当前状态

- 仓库只有：Vite + React 19 + TypeScript + Three.js + Tailwind CSS 4 + `vite-plugin-singlefile` 的工程配置，以及一个最小占位页（`src/App.tsx`，可整体替换）。
- 没有游戏逻辑、没有关卡、没有存档、没有预先写好的设计。
- 用户会另行给出本轮要做的游戏要求；如果要求与下面的环境约定冲突，以用户本轮的要求为准。

## 1. 常用命令

```bash
npm install        # 安装依赖（CI 用 npm ci）
npm run dev        # 开发服务器：http://localhost:5173
npm run typecheck  # tsc --noEmit（strict + noUnusedLocals / noUnusedParameters）
npm run build      # tsc --noEmit && vite build -> dist/index.html（单文件）
npm run preview    # 预览 dist
```

- Node ≥ 20。
- 没有安装测试框架；需要自动化检查时可用自带 `?debug` 调试钩子 + 浏览器验证，或自行写纯函数自检（不要因此引入外链资源）。

## 2. 已装依赖（可直接用，不要重复引入）

- 运行时：`react`、`react-dom`、`three`、`clsx`、`tailwind-merge`
- 开发：`typescript`、`vite`、`@vitejs/plugin-react`、`@tailwindcss/vite`、`tailwindcss`、`vite-plugin-singlefile`、`@types/three`、`@types/react`、`@types/react-dom`、`@types/node`

除非有充分理由，**不要新增 npm 依赖**；更不要引入任何运行时需要联网加载的库 / 字体 / 样式 / 图片 / 音频。

## 3. 环境约定（硬约束）

1. **离线单文件交付**：`npm run build` 必须产出单个 `dist/index.html`（`vite-plugin-singlefile` 已配置好，JS/CSS 内联）。
   - 运行时**禁止外链**：无 CDN、无外部字体、无外部图片/音频/视频请求；所有素材用本地内联、Canvas 程序化贴图或 WebAudio 合成。
   - `index.html` 的 `<title>` 保持 `THE ELEVATOR`（除非用户另行指定）。
2. **中英双语**：所有玩家可见文案同时支持 **English / 简体中文**；默认跟随浏览器语言，并提供可点击的语言切换入口。
   - 建议自己建 `src/i18n.ts`，用 `L('English', '中文')` 之类的统一入口；不要只写中文或只写英文。
3. **TypeScript 严格模式**：`strict`、`noUnusedLocals`、`noUnusedParameters`、`noFallthroughCasesInSwitch` 已开启。**不要用大面积 `any`、`@ts-ignore` 或改松 `tsconfig` 来绕过类型问题**；保持 `npm run typecheck` 0 错误。
4. **性能预算（桌面 Chrome，1080p 目标 60fps）**：
   - `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5))` 不要调高；
   - 静态几何尽量合并（合并 BufferGeometry / InstancedMesh），动态点光源数量受控；
   - 贴图/材质/几何体做缓存并复用，不要在 `requestAnimationFrame` 里每次 `new`；
   - 3D 场景用 Three.js，2D/UI 用 React + Tailwind。
5. **存档**（如有）：`localStorage`，带版本字段；读取时容错损坏数据、兼容旧结构。
6. **状态与 UI 分离**：建议核心逻辑（Three.js 世界/规则）用纯 TS class 管理，React 只做 HUD/菜单展示（可用 `useSyncExternalStore` 或订阅回调驱动刷新）；不要每帧触发 React 全树重渲染。
7. **调试钩子（建议）**：支持 URL 带 `?debug` 时把游戏实例挂到 `window.__game` 并允许在不锁定鼠标的情况下推进流程，方便自动化冒烟。
8. **仓库卫生**：`node_modules/`、`dist/` 已在 `.gitignore` 中，不要提交它们；不要提交临时日志/截图；不要删 `.github/workflows/ci.yml`。
9. **不谎报**：没有实际验证的内容（例如鼠标指针锁定、帧率、长时游玩）要明确写「未验证」，不要写成「已通过」。

## 4. 建议的代码组织（可自行调整，保持清晰即可）

```text
src/
├─ main.tsx          # React 入口（已有）
├─ App.tsx           # 根组件（占位页，替换为游戏 UI 挂载点）
├─ index.css         # Tailwind 入口 + 全局样式（已有）
├─ i18n.ts           # 双语字典与切换（建议）
├─ game/             # 游戏核心（Three.js 世界、玩法逻辑、实体、事件、音频）
│  ├─ game.ts        #   主循环 / 状态机
│  ├─ world.ts       #   场景与碰撞/导航等
│  └─ ...
├─ ui/               # HUD / 菜单 / 面板组件
└─ utils/
```

- 工具函数、调参常量集中放，避免散落魔法数字。
- 每加一个系统就问自己：是否可离线、是否双语、是否 60fps 友好、是否会软锁/崩溃。

## 5. 验证清单（定义「做完了」）

改完任何东西，按顺序执行并如实报告：

1. `npm run typecheck` → 0 错误。
2. `npm run build` → 成功；确认 `dist/index.html` 存在，`<script src=` 0 个、无 http(s) 外链资源请求（内联 data-URI 与 SVG 命名空间字符串不算请求）。
3. 浏览器实测（能开浏览器就实际打开 `npm run dev` 或 `npm run preview`；不能测就写「未验证」）：
   - 页面正常加载，主流程可走通（根据本轮游戏要求逐项走一遍）；
   - 中文 / 英文 切换正常，无漏翻；
   - 控制台无报错（F12）；
   - 刷新页面后存档（如有）能恢复。
4. 报告格式：实际改了哪些文件、为什么、跑了哪些命令及结果、哪些验证做了/没做、还有什么已知问题。

## 6. 工作方式

- 先读本文件 → 再读用户本轮的要求 → 列出简短实现计划 → 动手写代码 → 按第 5 节验证 → 报告。
- 优先保证：能运行、不崩溃、不软锁、可验证；再追求内容量、美术与玩法深度。
- 不要为了省事把用户明确要求的内容降级成占位或静态假页面。