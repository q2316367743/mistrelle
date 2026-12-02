# 09 · 收尾清理（待实施）

> 目标：删掉全部迁移脚手架，代码回到「一个正常插件工程」的状态。

## 9.1 删除 `src/renderer/legacy/`

当步骤 02–08 全部迁完，`legacy/` 里应该只剩空壳。删除前先确认：

```bash
# 1. 没有任何文件 import legacy
grep -rn "legacy/" src/renderer/src src/common || echo "干净"

# 2. 逐个目录核对是否已迁入 src/renderer/src
for d in $(ls src/renderer/legacy/src); do
  [ -e "src/renderer/src/$d" ] && echo "已迁：$d" || echo "未迁：$d"
done
```

把 `legacy/src` 下有、`src/renderer/src` 下没有的目录**逐个确认**：
是真的要删（如 `windows/buddy` 已删），还是漏迁。确认后 `rm -rf`。

## 9.2 拆除 `window.preload` 兼容层

这是最重要的一步：兼容层是过渡产物，留着会一直背着 600 个间接调用。

用「按桥逐个替换」的方式，不要一把梭：

```bash
# 当前用量，从高到低替换
grep -ro "window\.preload\.\w*\.\w*" src/renderer/src | sort | uniq -c | sort -rn
```

推荐替换顺序与对应写法：

| 桥 | 替换为 |
|---|---|
| `window.preload.path.*` | 直接 `import * as path from 'node:path'` **不行**（无 Node）；改为引入 `@/utils/path`（就是现在的 `plugin/path.ts` 改名） |
| `window.preload.fs.*` | `import { fs } from '@dashou/api'`（签名需包成对象参数） |
| `window.preload.db.*` | `import { useApi }` + `api.dbXxx({...})` |
| `window.preload.inject.*` | 各能力的原生 API（`opener` / `dialog` / `clipboardManager` / `notification` / `screen`） |
| `window.preload.font.*` | `api.fontXxx({...})` |
| `window.preload.network.*` | `api.networkGetSetting()` / `api.networkSaveSetting()` |

全部替换完后：

1. 删除 `src/renderer/src/plugin/preloadShim/`
2. 删除 `main.ts` 里的 `installPreloadShim()` 调用
3. 删除 `vite-env.d.ts` 里对 `window.preload` 的声明

**注意**：`fs` 的签名差异（`fs.writeTextFile(path, text)` vs 对象参数）。
建议在 `@/utils/fs` 里做一层**位置参数包装**，业务代码就不用改：
这样兼容层消失，但调用风格保持。

## 9.3 文件长度红线

原工程超标的文件（迁移后仍会超标）：

```bash
find src -name "*.vue" | xargs wc -l | awk '$1>300 && $2!="total"' | sort -rn
find src -name "*.ts"  | xargs wc -l | awk '$1>500 && $2!="total"' | sort -rn
```

已知清单（迁移前）：

- vue > 300：7 个（侧栏浮层、编辑器、设置页为主）
- ts > 500：5 个（`chat` 场景配置、`tool` 注册表为主）

拆分原则：

- Vue：抽 `components/` 子组件、抽 `composables/`
- TS：按职责拆文件（如 `agentTools.ts` 按工具族拆）
- **拆的时候不要改行为**，每次拆完跑一遍 typecheck + 手点相关页面

## 9.4 清理孤儿代码

删掉能力后一定会留下孤儿：

```bash
# 1. 找没人 import 的模块（简单启发式）
npx ts-prune -p tsconfig.app.json 2>/dev/null | head -50

# 2. 找未使用的导出 / 变量（tsc 已经用 noUnusedLocals 报出来了）
pnpm typecheck
```

重点检查：

- `src/renderer/src/types/*.d.ts`：`auth.d.ts` / `relay.d.ts` / `updater.d.ts` 应删
- `src/common/types/`：删掉只服务于已删能力的类型
- `src-dashou/`：删掉没有被 `api` 表引用的模块

## 9.5 依赖瘦身

```bash
# 看谁没被 import
npx depcheck
```

应当可以删掉的：

- `leafer-editor` / `leafer-ui` / `@leafer-in/animate` —— 只在画布页用，确认保留再留
- `monaco-editor` —— 只在代码编辑场景，可考虑改独立窗口
- `virtua` / `fuse.js` / `ag-psd` —— 逐个确认

**注意**：`package.json.dependencies`（运行时）目前只有 4 个：
`axios` / `https-proxy-agent` / `socks-proxy-agent` / `undici`。
如果步骤 02/07 加了 `iconv-lite` / `adm-zip` / `ejs` / `pngjs`，这里会变成 8 个，
包体积增加可接受（都是纯 JS 小包）。

## 9.6 文档落地

按搭手工作区约定，功能落地后要把实现整理进 `docs/`：

```text
docs/
├── README.md                 # 索引
├── architecture/
│   ├── 01-overview.md        # 架构总览（窗口 / core / 数据流）
│   ├── 02-data-model.md      # SQLite 表 + 文件目录
│   └── 03-permissions.md     # 能力与权限清单
└── modules/
    ├── chat.md  writing.md  design.md  toolbox.md
    └── ai.md  data.md
```

同时：

- 在 `plan/migration/README.md` 的表格里把对应行状态改成「已实施」
- 更新工作区根 `AGENTS.md` 的插件清单（新增 `mistrelle-plugin/` 一行）

## 验收

- [ ] `src/renderer/legacy/` 不存在
- [ ] 全局搜 `window.preload` 无结果
- [ ] 没有超过红线的文件
- [ ] `pnpm typecheck` / `pnpm plugin:build` 都通过
- [ ] `package.json` 没有未使用依赖
- [ ] `docs/` 有完整模块文档
- [ ] 工作区 `AGENTS.md` 插件清单已更新
