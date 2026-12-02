# mistrelle → 搭手插件 迁移计划

> 本目录是**待实施**的分步迁移计划，按 `mistrelle/plan/README.md` 的约定编写：
> 每一步都能独立验收，失败时不需要回滚整条链路。
> 落地完成后，把最终实现整理进本工程的 `docs/<模块>/`，并在这里标注「已实施」。

## 背景与结论

原工程 `mistrelle/` 是 electron-vite 应用（Vue 3 + TDesign + UnoCSS），规模约 10.5 万行：

| 部分 | 规模 | 迁移处理 |
|---|---|---|
| `src/renderer` | 708 文件 / 91k 行 | 整体搬入，靠 `window.preload` 兼容层续命，再逐批清理 |
| `src/main` | 94 文件 / 10.5k 行 | 重写为 `src-dashou/`（core），删掉窗口 / 托盘 / 更新器 |
| `src/preload` | 52 文件 / 2.6k 行 | 删除，改由 core API + 渲染层兼容层承担 |

**已确认的技术决策**（本次会话拍板）：

1. AI 能力**改用搭手内置**：聊天走 `ctx.ai`，生图走 `ctx.aiImage`；
   删除自建登录 / 积分 / 中转 / 更新器（`auth` `relay` `updater`）。
2. **删除 OCR**（`@arcships/light-ocr` 是原生模块，搭手无等价能力）。
3. **系统字体枚举改为只读插件字体库**（`$plugin-data/assets/fonts`）。
4. sharp 像素级算法**用宿主 sharp + 纯 JS 解码**实现（不引入原生依赖）。
5. `tray`、`buddy` 相关代码**全部删除**。
6. 交付方式：先做出**能启动的基础骨架**，其余按本计划分批实施。

## 目标形态

```text
mistrelle-plugin/
├── src/
│   ├── renderer/src/          # 窗口代码
│   │   ├── plugin/            # 兼容层（coreApi / preloadShim / path / bootstrap）
│   │   ├── windows/main/      # 主窗口页面（逐批迁入）
│   │   ├── components/ utils/ entity/ hooks/ global/
│   │   └── main.ts App.vue
│   ├── common/types/          # 与 core 共用的纯类型
│   └── legacy/                # 搬迁素材暂存（迁完即删）
└── src-dashou/                # 插件根
    ├── index.ts               # api 表（唯一的 core 出口）
    ├── lib/ paths db types
    ├── fs/ net/ repo/ font/ shell/ sharp/ ai/ gzh/ xhs/
    └── resources/templates
```

## 步骤总览

| # | 文档 | 内容 | 状态 |
|---|---|---|---|
| 01 | [01-skeleton.md](./01-skeleton.md) | 工程骨架、core 主干通道、兼容层、可打包 | **已实施** |
| 02 | [02-api-bridge.md](./02-api-bridge.md) | 补齐 23 个 `window.preload` 桥 + 把同步调用 await 化 | 待实施 |
| 03 | [03-ai-and-settings.md](./03-ai-and-settings.md) | AI 供应商改接内置、删除登录/积分/中转/更新器页面 | **已实施**（真机验收留到第 10 步） |
| 04 | [04-data-and-fs.md](./04-data-and-fs.md) | 数据目录搬迁、旧数据导入、文件路径常量改造 | **已实施**（真机验收留到第 10 步） |
| 05 | [05-chat.md](./05-chat.md) | 聊天主链路（会话 / 消息 / Agent / 流式） | **已实施**（真机验收留到第 10 步） |
| 06 | [06-writing.md](./06-writing.md) | 写作家族（长文 / 短篇 / 公众号 / 小红书） | **已实施**（真机验收留到第 10 步） |
| 07 | [07-design-and-canvas.md](./07-design-and-canvas.md) | 设计页、卡片、画布、字体库、sharp 像素算法 | **已实施**（真机验收留到第 10 步） |
| 08 | [08-toolbox.md](./08-toolbox.md) | 工具箱（水印 / 生图 / 模型对比与健康检测 / Skill） | **已实施**（真机验收留到第 10 步） |
| 09 | [09-cleanup.md](./09-cleanup.md) | 删除 legacy、清理孤儿代码、文件长度红线 | **已实施**（真机验收留到第 10 步） |
| 10 | [10-verification.md](./10-verification.md) | 验收清单与真机验证脚本 | **清单已落地**（`mistrelle-plugin/docs/modules/acceptance.md`），真机待执行 |

## 通用约定

- **每步都可独立交付**：改完必须 `pnpm typecheck` 清零 + `pnpm plugin:build` 成功。
- **不动已上线的方法**：core 的 `api` 表只增不改；要调整语义就加新方法，旧方法标 `@deprecated`。
- **路径只从 `paths()` 取**：任何地方都不要再拼 `~/.mistrelle`。
- **窗口不碰 Node**：需要文件 / 网络 / 数据库，一律加 core 方法。
- **权限最小化**：新增能力先在 `src-dashou/plugin.json` 的 `core-base` 里声明。

## 风险清单

| 风险 | 说明 | 应对 |
|---|---|---|
| 目录名大小写 | macOS 默认大小写不敏感，`Mistrelle/` 会直接落到 `mistrelle/` | 目录名固定 `mistrelle-plugin/`，见 README |
| 同步调用 `existsSync` | 76 处同步存在性判断，窗口侧没有同步 IPC | 步骤 02 统一 await 化；组合场景改用「读失败即视为不存在」 |
| 大文件红线 | 原工程 5 个 ts > 500 行、7 个 vue > 300 行 | 步骤 09 拆分 |
| 单次调用 30s 超时 | 宿主对 `plugin:api|*` 有 30s 上限 | 长任务（生图轮询、批量检测）走事件推进度 |
| 包体积 | 原依赖含 monaco / leafer / echarts，前端产物会很大 | 按页面动态 import，实测超 30MB 再拆 |
