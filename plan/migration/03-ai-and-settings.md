# 03 · AI 改接内置 + 删除自建服务（已实施，真机验收留到第 10 步）

> 目标：把「自建服务端」整条链路拆干净，AI 能力全部落到搭手内置能力上。

## 要删的东西

| 模块 | 位置 | 说明 |
|---|---|---|
| `AuthService` / `authIpc` | `src/main/src/modules/auth/` | 自建登录、积分、会员 |
| `RelayService` / `relayIpc` | `src/main/src/modules/relay/` | `/v1/*` 中转站 |
| `UpdaterService` / `updaterIpc` | `src/main/src/modules/updater/` | electron-updater |
| `ImageService`（服务端生图） | 重写 | 见下 |
| 渲染层 `AuthStore` / `SettingAccount*` / `PointsLedger*` / `startAppUpdater` | `src/renderer/legacy/src/windows/main/{store,pages,modules}/` | 页面整体删除 |

删除后要顺手清掉的引用点：

```bash
grep -rn "preload.auth\|preload.relay\|preload.updater\|useAuthStore" src/renderer/legacy/src
```

## AI 聊天：流式 → 一次性

宿主 `ctx.ai.chat` 的特点（`app/da-shou/src/main/src/plugins/gateway/handlers/ai.ts`）：

- **非流式**：内部流式聚合后一次返回 `{ text, reasoning, usage, model }`
- **纯文本**：`messages[].content` 必须是 string，**不支持图片块**
- 上限：64 条消息、总字符 200,000
- 模型引用是 `供应商id/模型名`，缺省用用户在搭手设置里的默认模型

因此渲染层的 AI 层要拆成两条路：

```ts
// modules/ai/service.ts
export async function* createChatStream(params: AiRequestParams) {
  if (params.builtin) {
    yield* builtinAsStream(params)   // 新：包一层假流
    return
  }
  // 原逻辑：用户自配供应商走 core 的 httpStream（步骤 02.6）
}

/** 把一次性结果按句子切片吐出来，保留「打字机」观感 */
async function* builtinAsStream(params: AiRequestParams) {
  const result = await api.aiChat({
    messages: toPlainMessages(params.messages),
    model: params.model,
    temperature: params.temperature,
    maxTokens: params.maxTokens
  })
  for (const piece of splitBySentence(result.text)) {
    yield { choices: [{ delta: { content: piece } }] }
    await sleep(20)
  }
  if (result.reasoning) yield { choices: [{ delta: { reasoning_content: result.reasoning } }] }
}
```

注意事项：

- **工具调用不支持**：内置 AI 没有 `tools` 参数，Agent 循环（`agentLoop.ts`）里
  依赖 function calling 的部分要改成「让模型输出结构化文本再解析」，或对内置供应商关闭 Agent 工具。
- **图片输入不支持**：`visionBlocks.ts` 在内置供应商下直接降级为「只发文字 + 提示无法识图」。
- **思考回显**：`reasoning_content` 用 `result.reasoning` 填。

## AI 生图：改 `ctx.aiImage`

核心差异：

| 项 | 原自建 | 搭手内置 |
|---|---|---|
| 计费 | 自建积分 | **搭手用户积分**，创建即扣，失败自动退 |
| 任务 | 自建 taskId | `create()` 返回 `taskNo`，自己轮询 `get()` |
| 图片地址 | 长期路径 | **限时签名地址（默认 24h）**，过期 `imagesExpired=true` |
| 参考图 | 本地路径 | 需传 `referenceImages`（图生图） |

要点：

1. **立刻下载转存**：拿到的图片地址会过期，生成成功后马上 `httpDownload` 到
   `$plugin-data/image/generate/{yyyy-MM}/{id}.png`，数据库里存本地路径（原表结构不用改）。
2. **轮询放 core**：`ImageService` 原逻辑（3s 间隔、最多 100 次、连续失败 5 次判定）搬进 core，
   用事件推进度，避免单次调用撞上 30s 上限。
3. **删除 `taskTerminal` 语义**的续轮询：搭手任务失败会自动退回，不需要「续轮询同一任务」。

```ts
// core：src-dashou/image/service.ts
async function runGenerate(record) {
  const created = await ctx.aiImage.create({ modelKey, prompt, size, resolution })
  if (!created.ok) → 标记 failed（message 直接落库）
  for (;;) {
    await sleep(3000)
    const task = await ctx.aiImage.get(created.data.taskNo)
    ctx.event.emit('image:progress', { id, progress: task.data.progress })
    if (terminal) break
  }
  // 下载所有图 → resolvePath → upsert success
}
```

## 设置页改造

原来的「账户 / 积分 / 会员 / 内置供应商模型刷新」整组删掉，替换为：

- **模型**：只列用户自配供应商（`setting/model.json` 原样保留），
  加一段只读说明「内置模型由搭手统一提供，在搭手设置里管理」。
- **体验点**：把「内置供应商」从可编辑列表里摘掉，改成独立的「内置模型」卡片，
  显示 `aiModels()` 返回的清单（只读）。

## 权限调整

```jsonc
// plugin.json core-base
"permissions": [
  "ai:default",                 // 聊天 + 模型清单
  "ai-image:allow-models",
  "ai-image:allow-generate"
]
```

`ai:default` 已含 `allow-chat` / `allow-models`；生图单独声明，因为要显式告知用户会**消耗积分**。

## 验收

- [ ] `aiModels()` 返回当前默认模型与供应商清单
- [ ] 内置模型对话能拿到完整回答（打字机效果）
- [ ] 用户自配供应商仍走流式（SSE）
- [ ] 内置采购的生图任务能完成并落盘，`imagesExpired` 不会踩到
- [ ] 全局搜索不到 `preload.auth` / `preload.relay` / `preload.updater` 引用

## 风险

| 风险 | 应对 |
|---|---|
| 内置 AI 不支持工具体，Agent 模式能力下降 | 给用户显式提示；自配供应商仍保留完整 Agent |
| 生图消耗真实积分 | 生成前二次确认弹窗，且显示单价（`aiImage.models()` 的 `priceCredits`） |
| 轮询时插件被关掉 | 记录 `taskNo` 到库，插件重新启动时补一次 `get()` 收尾 |
