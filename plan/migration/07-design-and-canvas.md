# 07 · 设计与画布（已实施）

> 覆盖：设计列表 / 详情、卡片风格、画布（leafer）、字体库、sharp 像素算法、去水印。

## 要迁的代码

```text
src/renderer/legacy/src/windows/main/
├── pages/design/                # 3301 行（list / detail / card / font）
├── modules/canvas/              # 4965 行（leafer 画板）
├── modules/design/ modules/designHtml/ modules/card/
├── components/aside/design/     # 设计侧栏
├── components/design/ components/mosaic/    # 1281 行
├── global/DesignStylePresets.ts global/CardStylePresets.ts global/card-style-*.ts
└── pages/extend/watermark/      # 去水印
```

## 7.1 字体库（本次已定：只读插件字体库）

core 已实现：

```ts
fontListLibrary()      // 只列 $plugin-data/assets/fonts
fontAdd({srcPath})     // 导入，同名覆盖
fontUpdateMeta/Remove
fontParseFamilyName    // 按文件名兜底（不解析 name 表）
fontReadBase64         // 窗口侧转 ArrayBuffer 给 FontFace
fontAssetsDir          // 库目录
```

渲染层要改的：

| 原调用 | 改法 |
|---|---|
| `font.listFonts()`（系统 + 库） | 直接可用，现在只返回库字体 |
| `font.listSystemFonts()` | 返回 `[]`；设置页把「系统字体」入口隐藏或置灰 |
| `canvas/fontRegistry.ts` | 依赖系统字体的枚举，改为遍历库字体 |
| `TypographyFields.vue` / `FontPickChatTool.vue` | 系统/库分组去掉，只留库 |

**用户体验补丁**：首次进入字体页时，如果库为空，给一条引导「导入字体文件」，
避免用户以为是坏了。

## 7.2 sharp 像素算法（宿主 sharp + 纯 JS 解码）

原 `src/main/src/modules/sharp/image.ts`（356 行）有 5 个算法：

| 方法 | 原实现 | 新实现 |
|---|---|---|
| `metadata` | `sharp(input).metadata()` | `ctx.sharp.run({ input:{kind:'path'}, output:{kind:'metadata'} })` |
| `crop` | `.extract().png().toFile()` | 直接可映射成 operations |
| `removeBackground` | `.ensureAlpha().raw()` + flood fill | **宿主 sharp 出 PNG → 纯 JS 解码像素** |
| `colorMap` | `.raw()` + LAB 聚类 | 同上 |
| `mask` | 底图 + 逐区域替换 | 同上 |

关键问题：宿主的 `sharp|run` **只开放白名单链式方法，不返回 raw 像素**
（`output` 只有 buffer / dataUrl / file / metadata / stats）。

因此像素算法必须走「编码 → 解码」：

```ts
// core：src-dashou/sharp/pixels.ts
import { inflateSync } from 'node:zlib'

/** 从 PNG 里解出 RGBA 像素（只用 DEFLATE + 5 种 filter，PNG 规范的一部分） */
export function decodePng(bytes: Uint8Array): { width: number; height: number; data: Uint8Array }
```

流程：

```text
输入图 → ctx.sharp.run({ input, operations:[], output:{kind:'dataUrl'} })
      → 得到 PNG 字节 → decodePng → 原算法（纯 JS，原样搬）→ 拼 PNG → 写文件
```

**注意**：

- 原算法里 `.blur()` 的高斯模糊是 sharp 做的，纯 JS 版要自己实现（或用盒式模糊近似）。
- 大图（> 4000×4000）解码后内存会到 60MB+，要加尺寸上限与提示。
- PNG 编码自己写会很长；**建议引入 `pngjs`**（纯 JS，~50KB）替代手写编解码。

## 7.3 画布（leafer）

`leafer-ui` / `leafer-editor` / `@leafer-in/animate` 是纯前端库，**不用改**。

需要改的：

- `canvasUploads.ts` / `canvasImage.ts` 的图片读写路径（`data/workspace`）
- `canvasMosaic.ts` 调 `inject.sharp.*`（步骤 7.2 之后自动可用）
- `canvasDocOps.ts` 的 `requestDownload`（走 core 的 `httpDownload`）

**体积警告**：leafer + monaco + echarts 一起会让包很大。三种编辑器（画布 / 代码 / 图表）
建议全部改成**路由级动态 import**，首屏只加载聊天和写作。

## 7.4 卡片风格 / 设计风格

纯 JSON + 模板，直接搬：

- `data/card-style/index.json` + `card-style-{id}.json`
- `data/gzh-style/...`
- `data/design/...`

`CardStyleService` / `DesignStyleService` / `GzhStyleService` 三个 service 都只有
`existsSync` 要改，逻辑不动。

## 7.5 去水印（extend/watermark）

`mosaicExport.ts` 依赖 `inject.sharp` 的 `mask`（7.2）与 `pathToHref`（步骤 02.4）。
算法本身是纯前端（选区 + 调 sharp 落盘），搬过来即可。

## 验收

- [ ] 字体页能导入 ttf/otf，并出现在所有字体选择器里
- [ ] 卡片能排版、导出 PNG/JPG/PDF
- [ ] 设计详情能保存、再次打开还原
- [ ] 画布能新建、拖入图片、保存、导出
- [ ] 去水印：马赛克 / 毛玻璃 两种遮盖都能落盘，且倾斜文字贴合（如 OCR 移除则改为矩形选区）
- [ ] 大图（4000×4000）不崩，有明确提示

## 风险

| 风险 | 应对 |
|---|---|
| PNG 解码性能 | 用 `pngjs`；超大图先 `resize` 到可处理尺寸再算 |
| 模糊算法差异 | 纯 JS 盒式模糊与 sharp 高斯有肉眼差异，接受并记录 |
| 包体积（leafer/monaco/echarts） | 全部动态 import，必要时把重型编辑器做成独立窗口 |
