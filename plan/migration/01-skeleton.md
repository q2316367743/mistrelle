# 01 · 工程骨架（已实施）

> 本步的目标只有一个：**插件能装、能开窗、主干通道全通**。
> 业务页面一律不迁，打开后是一个自检页。

## 交付内容

### 工程结构

```text
mistrelle-plugin/
├── package.json          # name/version/scripts/deps
├── pnpm-workspace.yaml   # onlyBuiltDependencies（esbuild / vue-demi）
├── vite.config.ts        # base './'、root src/renderer、@ / @common / @core 别名
├── uno.config.ts         # 基础预设 + 两条 shortcuts
├── tsconfig.json         # references: app / node / dashou
├── tsconfig.app.json     # 窗口 + core 纯类型
├── tsconfig.dashou.json  # core 实现
├── src/renderer/
│   ├── index.html
│   ├── src/main.ts       # 取 bootstrap → 写主题 → 装 shim → 挂载
│   ├── src/App.vue       # 自检页
│   └── src/plugin/       # 兼容层
└── src-dashou/
    ├── plugin.json
    ├── index.ts
    ├── api.ts / contract.ts / apiTypes.ts
    ├── lib/  fs/  net/  repo/  font/  shell/
    └── resources/templates
```

### core（`src-dashou/index.ts`）已实现的方法

| 组 | 方法 |
|---|---|
| 运行态 | `bootstrap` |
| 文件 | `fsReadDir` `fsReadTextFile` `fsWriteTextFile` `fsReadBinaryFile` `fsWriteBinaryFile` `fsReadFileLines` `fsExists` `fsMkdir` `fsRm` `fsCopyFile` `fsRename` `fsStat` `fsGlob` `fsGrep` |
| 数据库 | chat 9 个、image 4 个、health 3 个、compare 7 个 |
| 网络设置 | `networkGetSetting` `networkSaveSetting` |
| 网络请求 | `httpRequest`（宿主代发） |
| 内置 AI | `aiModels` `aiChat` `aiImageModels` `aiImageCreate` `aiImageGet` |
| 字体库 | `fontListLibrary` `fontAdd` `fontUpdateMeta` `fontRemove` `fontParseFamilyName` `fontReadBase64` `fontAssetsDir` |
| 子进程 | `cliRun` |

### 关键实现决定

1. **SQLite 用 `node:sqlite`**，手写 `CREATE TABLE IF NOT EXISTS`，不再有 drizzle 迁移流水线。
   表结构与原 drizzle schema 一一对应（列名 / 可空性不变），旧库可直接拷进来用。
2. **出站 HTTP 全部走 core**：`net/appAxios.ts` 保留原工程的代理 / TLS / UA 拦截器；
   `net/bridge.ts` 额外支持流式与下载（事件推送 + abort）。
3. **`ctx.ai` 负责内置 AI**：宿主是**非流式、纯文本**的（64 条消息上限），
   因此原工程的 SSE 流式只对「用户自配供应商」保留，内置供应商在步骤 03 改成一次性返回。
4. **渲染层兼容层**（`src/renderer/src/plugin/`）：
   - `path.ts`：纯 JS 实现的 node:path 子集（`join`/`resolve`/`basename`/`dirname`/`extname`/`normalizePath`），
     **同步**可用，210 处调用点不改。
   - `bootstrap.ts`：mount 前取一次运行态。
   - `coreApi.ts`：把位置参数桥翻译成 core 的对象参数。
   - `preloadShim/`：挂 `window.preload`（本轮只接 fs / shellExec / font / db / network）。

### 权限（`plugin.json`）

- `main-ui`：窗口能力 + `fs:default` + `opener:default` + `clipboard-manager:default` + `dialog:default`
- `core-base`：`fs:default` `http:allow-fetch` `store:default` `log:allow-log` `notification:allow-notify`
  `dialog:allow-open` `dialog:allow-save` `ai:default` `ai-image:allow-models` `ai-image:allow-generate`
- `http:allow-fetch` 的 scope 只放两个取数源（公众号 / 小红书），**新增域名必须显式加白名单**。

## 验收

```bash
pnpm typecheck        # 两个工程都 0 error
pnpm plugin:build     # 产出 .dsp，含 core.mjs + ui/ + node_modules(axios 等)
pnpm plugin:dev --mock
```

浏览器打开 `http://localhost:5218/`，自检页应显示：

- 文件读写 · 正常
- 数据库 · 已连接
- 网络设置 · 已加载
- 内置 AI · mock 下显示「未实现」（真机应显示模型数）

截图见会话记录；深浅色切换都正常。

## 已知遗留

| 项 | 处理步骤 |
|---|---|
| `src/renderer/legacy/` 4.5MB 原渲染层 | 步骤 02–08 逐批迁出，步骤 09 删除 |
| `window.preload` 只接了 5 个桥 | 步骤 02 |
| core 未接 `inject`（shell/dialog/clipboard/os/display/notification） | 步骤 02 |
| 未接 gzh / xhs / template / zip / crypto / image 域 | 步骤 02、03、08 |
| `@core` 路径通过 tsconfig include 白名单引入，新增 core 目录要同步加 | 各步实现时注意 |
