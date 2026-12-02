# 08 · 工具箱与扩展（已实施）

> 覆盖：工具总览、文生图页、模型对比、模型健康检测、工具策略、Skill / Agent 管理。

## 要迁的代码

```text
src/renderer/legacy/src/windows/main/
├── pages/more/                  # 2491 行（skill / agent / tool）
├── pages/extend/                # 8708 行（image / compare / test / humanize / watermark）
├── modules/tool/                # 9255 行（工具注册表 + 各工具实现 + 策略）
├── modules/api/skillhub/        # 386 行（技能市场）
├── modules/skill/ modules/memory/ modules/subagent/
└── modules/updater/             # 删除（步骤 03）
```

## 8.1 工具注册表（`modules/tool`）

这是「AI 能调用的能力」的总表。每个工具声明 schema 并实现 `run`。
迁移要点：

- 工具本身是纯前端调用（多数最终落到 `inject.*` / `fs` / `http`）
- `policies/` 里有按场景的白名单，纯配置，直接搬
- **OCR 工具**（`design/ocrImage.ts`）整条删除，同时从工具注册表里摘掉

## 8.2 文生图页（`pages/extend/image`）

原页面依赖 `window.preload.image`（服务端生图）。改成新的 core 方法（步骤 03 已设计）：

```ts
// 渲染层
const { taskNo } = await api.aiImageCreate({ modelKey, prompt, size, resolution })
listen('image:progress', ({ id, progress }) => update(id, progress))
listen('image:done', ({ id, record }) => refresh())
```

页面要改的地方：

- 「模型下拉」来自 `api.aiImageModels()`（含单价），替换原本地模型列表
- 生成前弹确认，显示 `priceCredits × n`（**消耗用户积分**）
- 记录列表来自 `api.dbImageList`，其余 UI 不动

## 8.3 模型对比 & 健康检测

两块都在 `pages/extend/compare` 与 `pages/extend/test`，使用 `db.compare` / `db.health`（已迁）。

主要改动：

- `useModelCompare.ts` / `useHealthChecks.ts` 里的 `existsSync`（报告导出前判断目录）
- 报告模板 `resources/templates/*.ejs` **已在 core**，走 `api.templateRender`
- 导出用 `dialog.save` 选路径 → `fs.requestAccess` → `writeTextFile`

注意：对比/检测会并发打很多请求。宿主 `http:allow-fetch` 有**并发 4** 与 **8MB/包** 限制，
而插件自己的 core 请求走 `appAxios`（无此限制）。所以**检测逻辑应放 core**，
用事件推进度，而不是在窗口里逐个请求。

## 8.4 Skill 管理

`SkillService.ts` 管本机技能目录（原 `~/.mistrelle/skills`），7 处 `existsSync`。

改造：

- 目录改 `data/skills`
- 「系统技能 / 用户技能」两栏里，把 `~/.claude/skills` 之类的**外部目录去掉**（搭手不授权访问）
- 市场（`skillhub`）走 `requestJson`/`requestDownload`，走 core 的 http 即可

## 8.5 Agent 管理

`AiAgentService.ts` 存 `data/setting/agent.json`，纯 fs，改 `existsSync` 即可。

## 8.6 记忆系统

`MemoryService.ts` 6 处 `existsSync`，目录改 `data/soul`：

```text
data/soul/
├── IDENTITY.md DESIGN.md WRITE.md AGENT.md USER.md
├── MEMORY.md  MEMORY.md.bak
├── memory/YYYY-MM-DD.md
└── state.json
```

**保持 Markdown**，不要改 JSON —— 用户会直接读和改这些文件。

## 8.7 已删除能力的收尾

删掉后必须在 UI 上同步隐藏入口，否则点进去是空白：

| 能力 | 要处理的入口 |
|---|---|
| OCR | 工具列表项、设计页「识别文字」按钮、`mosaicRegion` 的 OCR 选区 |
| 登录 / 积分 / 会员 | 设置 → 账户、侧栏头像、用量看板 |
| 自动更新 | 设置 → 全局 → 版本与更新 |
| 系统字体 | 字体页分组、字体选择器的「系统」分区 |
| 串口（buddy 已删） | 无（渲染层随 buddy 窗口一起删了） |

## 验收

- [ ] 工具总览列出所有工具，OCR 相关项不存在
- [ ] 文生图能出图并落盘，确认弹窗显示积分
- [ ] 模型对比能跑完一轮并导出 md 报告
- [ ] 健康检测能完成，结果入库，历史可查
- [ ] 技能能导入、启用、删除；市场能下载
- [ ] 记忆能写入、读取、按日归档
- [ ] 所有已删能力在 UI 上都没有残留入口

## 风险

| 风险 | 应对 |
|---|---|
| 并发请求超限 | 检测 / 对比放 core，队列串行 |
| 报告模板路径 | core 用 `$plugin-resource` 读包内 `resources/templates` |
| 删除能力后的死链 | 上表逐条自查，加一张 UI 入口清单 |
