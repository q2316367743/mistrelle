# 04 · 数据目录与文件路径（已实施，真机验收留到第 10 步）

> 目标：把「用户家目录下的 `~/.mistrelle`」彻底换成插件私域，并提供旧数据导入。

## 路径映射表

| 原路径 | 新路径 | 令牌 |
|---|---|---|
| `~/.mistrelle` | `ctx.paths.data` | `$plugin-data` |
| `~/.mistrelle/setting` | `data/setting` | 同上 |
| `~/.mistrelle/db/mistrelle.db` | `data/db/mistrelle.db` | 同上 |
| `~/.mistrelle/workspace` | `data/workspace` | 同上 |
| `~/.mistrelle/image/generate` | `data/image/generate` | 同上 |
| `~/.mistrelle/assets/fonts` | `data/assets/fonts` | 同上 |
| `~/.mistrelle/cache` | `ctx.paths.cache` | `$plugin-cache` |
| `app.getPath('appData')/mistrelle` | 废弃（原工程只存了空壳） | — |

## 改造点

### 4.1 渲染层的 `Constant.ts`

`global/Constant.ts` 现在是模块级同步计算路径，改造后：

```ts
import { bootstrapInfo } from '@/plugin/bootstrap'
import { pathShim } from '@/plugin/path'

const boot = bootstrapInfo()

/** 插件数据根，等价原 ~/.mistrelle */
export const dataFolder = boot.dataDir
/** 即将废弃：原 appData 目录，保留导出避免大批 import 报错 */
export const appData = boot.dataDir

export const getDataForWorkspace = () => pathShim.join(dataFolder, 'workspace')
export const getSoulDir = () => pathShim.join(dataFolder, 'soul')
// …其余函数保持同签名，只换根目录
```

**要点**：`bootstrapInfo()` 必须在模块加载前就绪。目前 `main.ts` 是
`await loadBootstrap()` → `installPreloadShim()` → `mount()`，因此页面模块的模块级代码执行时已经就绪。
如果以后有 `import` 顺序风险，把 `Constant.ts` 改成惰性 getter。

### 4.2 core 侧

core 已经在 `lib/paths.ts` 里集中了所有目录，**不要再在业务模块里拼路径**：

```ts
import { paths } from '../lib/paths'
const p = paths()
p.data      // 数据根
p.setting   // data/setting
p.db        // data/db
p.image     // data/image/generate
p.workspace // data/workspace
p.fonts     // data/assets/fonts
p.cache     // $plugin-cache
p.temp      // $temp:plugin
```

### 4.3 需要用户授权的外部路径

工作区（`data/workspace`）在插件私域内，**不需要授权**。
但「把产物导出到桌面 / 用户自选目录」需要：

```ts
const picked = await dialog.open({ directory: true })  // 选目录
if (!picked) return
const granted = await fs.requestAccess(picked, { write: true })
if (!granted) return
```

规则：

- 静态 scope 只覆盖 `$plugin-data` / `$plugin-config` / `$plugin-cache` / `$plugin-log` / `$temp:plugin` / `$plugin-resource`
- 用户选定位置一律 `requestAccess`，**`dialog.open` 选完不会自动授权**
- 批量预览建议先授权整个目录，避免逐文件弹框

## 旧数据导入（一次性）

给老用户做「从 `~/.mistrelle` 导入」入口（设置页 → 数据）：

```ts
// core：src-dashou/migrate/legacy.ts
async function importLegacy(sourceRoot: string, ctx) {
  const granted = await ctx.fs.requestAccess(sourceRoot)
  if (!granted) return { ok: false, reason: '需要读取权限' }

  // 1. 数据库：直接拷 .db（WAL 要一起拷，或先 checkpoint）
  await copyIfExists(`${sourceRoot}/db/mistrelle.db`, join(paths().db, 'mistrelle.db'))

  // 2. 设置：逐文件拷贝（model.json / global.json / agent.json …）
  for (const file of LEGACY_SETTING_FILES)
    await copyIfExists(`${sourceRoot}/setting/${file}`, join(paths().setting, file))

  // 3. 工作区 / 生成图 / 字体：递归拷贝（大，给进度事件）
  await copyTree(`${sourceRoot}/workspace`, paths().workspace, onProgress)

  return { ok: true }
}
```

注意事项：

- **先关库再拷**：`closeDb()` → 拷贝 → `initDb()`，否则 WAL 里可能有未落盘事务。
- **不要静默覆盖**：目标已存在时提示「覆盖 / 跳过」。
- 导完写一个 `data/.legacy-imported` 标记，避免重复导入。

## 存储取舍复查

| 数据 | 原实现 | 建议 |
|---|---|---|
| 聊天列表 + 消息体 | SQLite | 保持 SQLite（已迁） |
| 卡片风格 / 公众号排版风格 / 设计风格 | 每项一个 json 文件 + index | **保持文件**（用户可能手改） |
| 记忆系统（`soul/*.md`） | Markdown 文件 | **保持文件**（用户要读要改） |
| 模型 / Agent / 全局设置 | json | 保持 |
| 图片缓存 / 应用图标 | 文件 | 挪 `$plugin-cache`（可清理） |
| 技能（`skills/*.md`） | 文件 | 保持，位置改 `data/skills` |

## 验收

- [ ] 全新安装：`$plugin-data` 下自动生成 `db/ setting/ workspace/ image/ assets/fonts/`
- [ ] 聊天可以新建 / 改名 / 删除，重启后数据还在
- [ ] 设置项保存后重启仍生效
- [ ] 一键导入旧数据：会话、设置、字体、工作区产物都回来
- [ ] `$plugin-cache` 清空后功能正常（图标重建）

## 坑

| 现象 | 原因 |
|---|---|
| SQLite 报 `database is locked` | 导入时没先 `closeDb()` |
| 字体页空白 | 字体库路径没建好；`initPaths` 里只建了目录，索引文件首次写入时创建 |
| 图片 403 | 用户自选目录没 `requestAccess` |
