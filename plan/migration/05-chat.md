# 05 · 聊天主链路（已实施，真机验收留到第 10 步）

> 目标：聊天能开、能发、能流式回、能存、能续。

## 要迁的代码

```text
src/renderer/legacy/src/windows/main/
├── pages/chat/                     # PageChat
├── pages/new/                      # PageNew
├── modules/chat/
│   ├── engine/                     # ChatCommon / UseChatName / userContent
│   ├── service/ChatService.ts      # 已有 db 桥，只需改 existsSync
│   ├── agent/                      # AgentChat / loop / tools / prompts / resume
│   └── scenes/                     # writing / office / design / gzh / xhs 场景配置
├── components/
│   ├── chat-assistant/             # 助手消息（含 tool 卡片）
│   ├── chat-user/
│   ├── sender/                     # 输入框 + 附件
│   └── LChatEngine.vue RChatList.vue AiWorkspace.vue
└── store/ai/                       # 模型 / 供应商 store（步骤 03 改）
```

## 依赖顺序

```text
ChatService（db）→ 消息渲染组件 → 发送器 → 流式 → Agent 工具 → 场景配置
```

## 关键改造

### 5.1 `ChatService` 的存储调用

已是 db 桥，只需把 `existsSync` 改掉；另外注意**消息体整聊读写**：

```ts
// 原：节流保存完整 AiChatContent JSON
// 现在：同样的粒度，只是换成 api.dbChatSetContent
await api.dbChatSetContent({ chatId, data: JSON.stringify(content), updatedTime: Date.now() })
```

不要改成逐条消息入库 —— 会把渲染层的 diff 逻辑全部作废。

### 5.2 发送器的附件

`sender/useChatSenderEditor.ts` 用 `existsSync` 判断临时目录，改为：

```ts
await fs.mkdir(tmpDir, { recursive: true })   // 幂等，不需要先判存在
```

拖入文件取路径：

```ts
import { getPathForFile } from '@dashou/api'
const paths = Array.from(event.dataTransfer.files).map(getPathForFile).filter(Boolean)
```

### 5.3 流式

`modules/ai/service.ts` 的 `createChatStream` 是唯一出口（步骤 03 已改造）。
内部 `plugin/http.ts` 的 `requestStream` 换成 core 的 `httpStream`（步骤 02.6）。
**下游 `agentStream.ts` / `RChatList.vue` 不用改。**

### 5.4 Agent 循环

`agent/agentLoop.ts` 依赖 function calling。内置 AI 不支持，处理方式：

- 自配供应商：原样保留
- 内置供应商：把 `tools` 折叠进系统提示，要求模型输出 JSON 格式的工具调用，
  由 `agentFunctions.ts` 解析后执行。**建议先关闭该模式**，只在自配供应商下开放 Agent。

### 5.5 会话命名 / 摘要

`engine/UseChatName.ts` 调 `createChatCompletion`（非流式）。内置 AI 天然非流式，直接可用；
注意 64 条消息上限 —— 命名只取首条用户消息，没问题。

### 5.6 场景（scene）

`scenes/*.ts` 是纯配置 + 提示词，直接搬。其中 `scenes/xhs/skills/*.md` 与
`scenes/gzh/skills/*.md` 是**提示词文本**，随源码打包即可（Vite 的 `?raw` 导入）。
如果改放 `src-dashou/resources/`，则要走 core 读取，不推荐。

## 验收

- [ ] 新建会话 → 发送 → 流式逐字出 → 刷新后内容还在
- [ ] 多会话切换、置顶、改名、删除
- [ ] 拖入图片 / 文件能作为附件发出
- [ ] 隐私会话标记生效（不写入记忆）
- [ ] 子 Agent（`chat_sub` 表）能存能读
- [ ] 用户自配供应商的完整 Agent 工具链可用

## 风险

| 风险 | 应对 |
|---|---|
| 会话很长时一次性 JSON 很大 | 原工程就是整聊读写，保持一致；如遇卡顿再考虑分片 |
| Agent 模式在内置供应商下能力下降 | 显式提示，不静默降级 |
| `AiWorkspace` 里的工作区路径 | 统一指向 `data/workspace`（步骤 04） |
