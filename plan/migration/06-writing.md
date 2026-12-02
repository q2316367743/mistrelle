# 06 · 写作家族（已实施）

> 覆盖：长文 / 短篇小说 / 公众号 / 小红书，以及它们的侧栏浮层与工具栏。

## 要迁的代码

```text
src/renderer/legacy/src/windows/main/
├── components/aside/writing/           # 10942 行，最大一块
│   ├── article/                        # 长文（Tiptap 编辑器）
│   ├── novelShort/                     # 短篇小说
│   ├── gzh/                            # 公众号
│   └── xhs/                            # 小红书
├── components/aside/LChatAside.vue     # 侧栏容器
├── pages/design/...                    # 部分排版与写作共用
└── modules/gzh/  modules/tool/components/gzh|xhs|article|novel/
```

## 依赖

先完成步骤 02（`inject` 桥）与 03（AI），否则编辑器里的图片 / 导出 / 润色全都不通。

## 关键改造

### 6.1 Tiptap（长文 / 短篇）

Tiptap 是纯前端，**不用改**。要注意的是：

- `ArticleCoverThumb.vue` / `articleEditorImages.ts` 用 `pathToHref` 显示本地图片 → 改 `convertFileSrc`
- 图片插入后的相对路径：产物统一落在 `data/workspace/{chatId}/outputs`
- `@tiptap/markdown` 导出 md 走 `fs.writeTextFile`，路径改插件私域

### 6.2 公众号排版

`gzhLayoutPipeline.ts` 把文章转成公众号 HTML，是纯函数，直接搬。
`gzhStyleService.ts` 读写 `data/gzh-style/*.json`（每风格一个文件 + index），
把 `existsSync` 改掉即可。

爆款取数（`gzhTrends.ts`）**已在 core 里预留接口** `gzhTrends`，需要：

1. 把原 `src/main/src/modules/gzh/gzhTrends.ts` 搬进 `src-dashou/gzh/`
2. 在 core `api` 里实现 `gzhTrends`
3. 已经加了 `http:allow-fetch` 白名单 `https://onetotenvip.com/skill/cozeSkill/getWxCozeSkillData`
4. **注意**：原实现有「TLS 回退到裸 socket no-SNI」的特殊路径；
   走宿主 `ctx.http.fetch` 时无法这么做，需要实测该域名能否正常握手，失败则降级提示

### 6.3 小红书

同上：`xhsHotNotes` 接口已在 core 预留，把原 `xhs/xhsHotNotes.ts` 搬进 `src-dashou/xhs/`，
白名单已含 `https://redfox.hk/story/api/xhs/search/search`。
鉴权 Key 由渲染层传入（原设计），保持。

`scenes/xhs/skills/*.md` 是提示词，随源码 `?raw` 打包，不要放 resources。

### 6.4 短篇小说

`novelStore.ts` 用 fs 存章节，21 处调用。统一把根改到 `data/workspace/novel`，
`existsSync` 改 await。**注意**：这里有多处「目录存在才遍历」，
改成 `try { readDir } catch { return [] }`。

### 6.5 侧栏浮层（10942 行）

这是文件长度红线重灾区。**先原样搬进来保证能跑**，拆分留给步骤 09：

```bash
# 搬完后先看有多大
find src/renderer/src/windows/main/components/aside/writing -name "*.vue" | xargs wc -l | sort -rn | head
```

## 验收

- [ ] 长文：新建、编辑、插图、导出 md/html、AI 润色
- [ ] 短篇：章节增删改、字数统计、导出
- [ ] 公众号：排版预览、复制到公众号、爆款榜取数
- [ ] 小红书：笔记生成、封面、热点取数、定时发布（原功能）
- [ ] 四个场景的 AI 提示词都生效

## 风险

| 风险 | 应对 |
|---|---|
| 公众号爆款接口 TLS 握手失败 | 实测；失败则隐藏入口并提示「暂不支持」 |
| 侧栏组件过大，构建慢 | 步骤 09 拆分；构建先接受 |
| 小红书定时发布 | 依赖后台常驻，宿主只在搭手进程活着时运行 —— 必须在文档里说明 |
