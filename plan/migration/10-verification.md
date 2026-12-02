# 10 · 验收清单（清单已落地，真机待执行）

> 合并后的可勾选清单、2026-12-03 基线结果与已知问题见
> `mistrelle-plugin/docs/modules/acceptance.md`；本文件保留为步骤正文与来源索引。

> 每完成一步，跑一遍对应小节。**浏览器 mock 只能验证 UI 与 core 逻辑**，
> 权限、截图、OCR、AI、生图、串口等必须真机装 `.dsp` 验证。

## 10.1 每步通用检查

```bash
cd mistrelle-plugin
pnpm typecheck        # 两工程 0 error
pnpm plugin:build     # 产出 .dsp
```

真机：

1. 搭手 → 插件管理 → 安装插件 → 选 `src-dashou/dashou-dist/com.dashou.mistrelle-<version>.dsp`
2. 搜索关键词打开窗口
3. 打开开发者工具（开发版 F12）看 console 是否有报错

## 10.2 开发期联调

```bash
# 终端 A：开发者工具加载 src-dashou/（不是工程根）
pnpm plugin:dev

# 终端 B（可选）：不开搭手，浏览器里跑
pnpm plugin:dev --mock
# 打开 http://localhost:5218/
```

改 `core` 后：`plugin:dev` 会重建 `core.mjs`，但宿主**不会自动重载** ——
要在开发者工具里点「重新加载」。改 UI 走 HMR。

## 10.3 分步验收表

### 步骤 02 · API 桥

| 项 | 真机验证方式 |
|---|---|
| 文件选择 | 设置页「选择目录」能弹框并返回路径 |
| 保存对话框 | 导出报告能选保存位置 |
| 剪贴板文本 | 复制按钮 → 粘贴到别处 |
| 剪贴板文件 | 复制文件 → 在 Finder 里粘贴 |
| 打开外部链接 | 点帮助链接 → 系统浏览器 |
| 在文件夹中显示 | 产物卡片右键 → 打开 Finder 并选中 |
| 图片预览 | 预览区能看到图（首次会弹授权） |
| 浏览器取数 | 公众号 / 小红书取数有结果 |

### 步骤 03 · AI

| 项 | 验证 |
|---|---|
| 内置模型清单 | 设置页显示模型（真机，非 mock） |
| 内置对话 | 发一句话能出完整回答 |
| 自配供应商流式 | 配置第三方 → 逐字输出 |
| 生图 | 出图、落盘、积分确认弹窗 |

### 步骤 04 · 数据

| 项 | 验证 |
|---|---|
| 全新安装 | `~/Library/Application Support/搭手/plugins/com.dashou.mistrelle/data/` 下有 `db/ setting/ workspace/` |
| 重启保活 | 新建会话 → 重启搭手 → 会话还在 |
| 旧数据导入 | 走导入入口 → 会话 / 设置 / 字体都能看到 |

> macOS 上插件数据目录可用 `ctx.paths.data` 打印出来确认真实位置，
> 不要凭经验猜路径。

### 步骤 05–08 · 业务页面

按各步骤的验收清单逐条点，重点：

- [ ] 长文编辑器插入图片能显示
- [ ] 字体库导入后能应用
- [ ] 画布导出 PNG
- [ ] 模型对比导出 md
- [ ] 已删能力（OCR / 登录 / 更新）在 UI 上无入口

### 步骤 09 · 清理

```bash
grep -rn "window.preload" src || echo "兼容层已移除"
test -d src/renderer/legacy && echo "legacy 还在" || echo "legacy 已删"
find src -name "*.vue" | xargs wc -l | awk '$1>300 && $2!="total"' | wc -l   # 应为 0
```

## 10.4 常见故障对照

| 现象 | 先查 |
|---|---|
| 窗口打开但方法全 404 | `src-dashou/core.mjs` 是否生成；改完 core 是否「重新加载」 |
| `PERMISSION_DENIED` | `plugin.json` 的 `targets` 是否命中窗口 label；权限是否声明 |
| `SCOPE_MISS` | 路径是否在 `$plugin-*` 内；`http:allow-fetch` 是否漏了域名 |
| 首屏白屏 | `bootstrap()` 是否抛错（看 console）；`loadBootstrap` 是否在 mount 前 |
| 图片 403 | 用了 `file://`；应改 `convertFileSrc` |
| `An object could not be cloned` | 传了 Vue reactive proxy 给 core |
| 大文件读取失败 | base64 过桥有大小上限，改走路由 `{ file }` 或 `httpDownload` |
| 调 core 超时 | 单次 30s 上限；长任务改事件推进度 |
| 包体积爆炸 | 重型库没做动态 import |

## 10.5 发布前

```bash
# 版本号：package.json 与 plugin.json 必须一致且大于线上版本
pnpm plugin:build
# 记下输出的 SHA-256

export DASHOU_PUBLISH_TOKEN=...
pnpm exec dashou-plugin publish --category <分类> --min-app-version <版本> --changelog "..."
```

插件未在插件中心登记过时，首次发布会创建为**下架状态**，需要到管理端上架。
