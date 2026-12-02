# 02 · 补齐窗口 API 桥（待实施）

> 目标：让 `src/renderer/legacy/` 里的页面**在不改业务代码的前提下**大部分能跑起来，
> 只把真正做不到的部分暴露成编译错误。

## 现状盘点

渲染层里 `window.preload.*` 的调用点共 600+，按桥聚合（数量 = 调用点）：

| 桥 | 调用点 | 目标实现 |
|---|---:|---|
| `path.*` | 190 | 已完成（纯 JS） |
| `fs.*` | 320 | 大致完成，`existsSync` 待 await 化 |
| `inject.*` | 170 | **本步重点** |
| `net.*` | 22 | 需补 `pathToHref`（改走 `convertFileSrc`） |
| `db.*` | 42 | 已完成 |
| `font.*` | 28 | 已完成（只读字体库） |
| `auth.*` | 24 | 步骤 03 删除 |
| `relay.*` | 12 | 步骤 03 删除 |
| `updater.*` | 8 | 步骤 03 删除 |
| `image.*` | 11 | 需接 `ctx.aiImage` |
| `template.*` | 4 | 需在 core 渲染 EJS |
| `gzh.*` / `xhs.*` | 3 | 需搬 core（取数脚本） |
| `webUtils.*` | 4 | 用 `@dashou/api` 的 `getPathForFile` |
| `safeStorage.*` | 3 | 改 `store` 或明文（见下） |
| `serial.*` | 4 | **删除**（硬件能力不迁） |
| `aiStream.*` | 9 | 改走 core 的 `httpStream` |
| `iconv.*` `zip.*` `crypto.*` `shellExec.*` | 6 | 需搬 core |

## 任务分解

### 2.1 `inject` 桥（最大一块）

原 `window.preload.inject` 是「platform 六域 + sharp + ocr + browser」的聚合。按搭手能力重新拼：

```ts
// core：src-dashou/inject/index.ts
injectShellOpenExternal(url)   → ctx.opener.openUrl
injectShellOpenPath(p)         → ctx.opener.openPath
injectShellTrashItem(p)        → ctx.fs.trash          （注意：不是 fs.remove）
injectShellShowItemInFolder(p) → ctx.opener.revealItemInDir
injectShellBeep()              → ctx.app.beep          （core 无，用 notification 或删除）

injectDialogOpen(options)      → ctx.dialog.open
injectDialogSave(options)      → ctx.dialog.save

injectClipboardCopyText(t)     → ctx.clipboardManager.writeText
injectClipboardCopyFile(paths) → ctx.clipboardManager.writeFiles
injectClipboardCopyImage(img)  → ctx.clipboardManager.writeImage
injectClipboardGetCopyedFiles  → ctx.clipboardManager.readFiles  + fs.stat 补类型
injectOsIsDarkColors()         → ctx.window.theme() === 'dark'
injectOsGetPath(name)          → 见 2.2
injectDisplay*                 → ctx.window.primaryMonitor / availableMonitors
injectNotificationShow(body)   → ctx.notification.notify({ title, body })
injectRunBrowser(payload)      → ctx 无 browser 域 → **窗口侧直调 `@dashou/api/browser`**
injectSharp*                   → 见步骤 07
injectOcr*                     → **删除**
```

要点：

- **`copyFile` 语义不同**：原 `inject.clipboard.copyFile` 是「按路径把文件放进剪贴板」，
  对应 `clipboardManager.writeFiles(paths)`，不是 `fs.copyFile`。
- **`trashItem` 用 `fs.trash`**（进回收站），不要退化成 `fs.remove`。
- **`runBrowser` 走窗口侧**：`@dashou/api/browser` 有完整链式 API，
  原 `inject.runBrowser({kind:'fetch'|'actions'})` 的两种形态分别映射到
  `Browser` 的 `goto + markdown` 与逐步 `click/input/evaluate`。
- **`display.desktopCaptureSources`** 用 `@dashou/api/screen`。

### 2.2 `os.getPath` 的终局

原桥是**同步**的，且被 `global/Constant.ts` 在模块级调用。搭手没有同步路径查询，
本步的做法：

1. `bootstrap()` 一次性把 `dataDir` / `homeDir` / `tempDir` 带回来（已完成）；
2. `os.getPath(name)` 改为从这份快照里取，**保持同步**：

```ts
// 渲染层
const boot = bootstrapInfo()
const PATHS = {
  home: boot.homeDir,
  temp: boot.tempDir,
  appData: boot.dataDir,
  userData: boot.dataDir,
  // 其余（desktop / documents / downloads / pictures …）用 home 拼
}
```

3. 需要系统标准目录的地方，改成在 `bootstrap()` 里补齐字段
   （core 侧 `app.paths()` 现在只给了 `$plugin-*`，系统目录用 `os.homedir()` 拼，已在 `lib/paths.ts` 里做了）。

### 2.3 `fs.existsSync` → `await fs.exists`

76 处调用点。分三类处理：

| 场景 | 处理 |
|---|---|
| `if (!existsSync(p)) return null/[]` | 直接 `await fs.exists(p)` |
| 「读文件，不存在就当空」 | **不要**再判存在，改成 `try { read } catch { return null }`，少一次往返 |
| 目录扫描 / 批量判断 | 改用 `fs.readDir` 的返回值，避免逐项 stat |

推荐批量改造脚本（只对 `if (!window.preload.fs.existsSync(x))` 形态）：

```bash
# 先列出来，人工过一遍再改
grep -rn "existsSync" src/renderer/src src/renderer/legacy/src | grep -v '\.d\.ts'
```

### 2.4 `net.pathToHref` → `convertFileSrc`

32 处。原实现拼本地事件服务地址，现在：

```ts
import { convertFileSrc } from '@dashou/api'
const href = convertFileSrc(absolutePath)
```

注意事项：

- 绝对路径不在插件私域时会弹**授权框**（`fs:default` 已含 `fs:allow-request-access`）；
  批量预览先 `fs.requestAccess(目录)` 一次授权整目录。
- `pathToFileHref`（`file://` 形态）在窗口里加载会被拦，只有下载 / 复制路径场景才用。
- 原是带 `?_t=Date.now()` 防缓存，`convertFileSrc` 不需要。

### 2.5 `safeStorage` 的三个调用点

原实现用 OS 密钥链加密 `setting/account.json`。搭手没有密钥链 API，两个选择：

- **推荐**：只加密「用户自配供应商的 API Key」，改用 `ctx.store`（宿主 KV，落盘在插件私域）
  并把文件权限设为 600；不上系统密钥链（与内置 AI 一致，宿主已经统一托管平台密钥）。
- 次选：用 `crypto.subtle` + 固定设备盐做轻量混淆（**不算安全**，只是防肉眼读取）。

`SettingAccountService` 里已有「加密失败降级明文」的分支，直接让它永远走降级即可，
并在设置页标注「密钥保存在插件数据目录」。

### 2.6 `aiStream` → core 流式通道

9 处，只服务于「用户自配供应商的 SSE」。已在骨架里留好接口：

```ts
// core：net/bridge.ts
httpStream(ctx, windowLabel, config) → 每块 emitTo(target, 'http:stream:chunk')
httpStreamAbort(requestId)
```

渲染层 `plugin/http.ts` 要重写 `requestStream`：

1. 调 `api.httpStream(config)` 拿到 `requestId`；
2. `listen('http:stream:start' | 'chunk' | 'end')` 按 requestId 过滤，喂给原有队列；
3. `signal.abort` → `api.httpStreamAbort(requestId)`。

这一步做完，原 `plugin/http.ts` 的 45 处调用点无需改动（对外签名不变）。

### 2.7 搬进 core 的小工具

| 原 preload 模块 | core 位置 | 依赖 |
|---|---|---|
| `iconv.ts` | `src-dashou/text/iconv.ts` | `iconv-lite`（加进 dependencies） |
| `zip.ts` | `src-dashou/archive/zip.ts` | `adm-zip`（加进 dependencies） |
| `template.render` | `src-dashou/text/template.ts` | `ejs`（加进 dependencies） |
| `crypto.ts` | 窗口侧已用纯 JS md5；AES/DES 留在 core | 无 |

**加依赖的代价**：`package.json.dependencies` 非空时 CLI 会把 `node_modules` 一起打包，
包体积会增加。`iconv-lite` / `adm-zip` / `ejs` 都很小（几十 KB），可接受；
**不要**再引入 `sharp` / `serialport` / `koffi` / `better-sqlite3` 这类原生模块。

## 验收

```bash
pnpm typecheck          # 只剩步骤 03 要删的模块的报错
pnpm plugin:build
```

真机逐项点：

- [ ] 打开文件选择器、保存对话框
- [ ] 复制文本 / 复制图片到剪贴板
- [ ] 「在文件夹中显示」
- [ ] 打开外部链接
- [ ] 图片预览（`convertFileSrc` 首次会弹授权）
- [ ] 浏览器取数（`@dashou/api/browser`）

## 坑

| 现象 | 原因 |
|---|---|
| `An object could not be cloned` | 传给 core 的参数里有 Vue reactive proxy；用 `JSON.parse(JSON.stringify(x))` |
| 图片白屏 | `file://` 被拦，必须用 `convertFileSrc` |
| 大文件读取卡住 | 走 base64 过桥，>32MB 会被截断；大文件改走 core `httpDownload` 或路由 `{ file }` |
