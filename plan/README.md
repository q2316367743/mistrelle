# plan/ —— 预研与方案储备

> 本目录存放**尚未实施**的功能预研、技术调研与落地方案，目的是让后续接手时**跳过调研阶段**直接进入实现。
>
> 与 `docs/` 的分工：`docs/` 记录**已落地**功能的技术实现；`plan/` 记录**待实施**方案的调研结论与设计取舍。
> 功能落地后，应把最终实现整理进 `docs/<模块>/`，本目录对应条目标记「已实施」或删除。

## 索引

| 文档 | 描述 |
|------|------|
| [xiaomi-remote/01-reference-projects.md](./xiaomi-remote/01-reference-projects.md) | 三个开源参考项目逐仓精读：MiVibe-Remote（Win/C#）、remote-bridge-hub（Win/Python）、pub-ai-inputs 小米遥控器（macOS/Swift）—— 技术栈、BLE 连接、按键处理、语音实现、目录结构、已知限制 |
| [xiaomi-remote/02-atvv-protocol.md](./xiaomi-remote/02-atvv-protocol.md) | ATVV（Android TV Voice over BLE）协议全量事实：UUID、opcode 序列、caps 版本差异、ADPCM 帧格式与后处理、虚拟声卡方案（macOS CoreAudio HAL / Windows VB-CABLE） |
| [xiaomi-remote/03-native-key-suppression.md](./xiaomi-remote/03-native-key-suppression.md) | 「按遥控器时不让系统产生原生键盘事件」三平台做法对比与可行性定论：macOS CGEventTap 路线（推荐）、Windows 钩子关联抑制、驱动级方案成本 |
| [xiaomi-remote/04-mistrelle-integration.md](./xiaomi-remote/04-mistrelle-integration.md) | 本项目接入方案：`hold` 动作（按住语义）、动作体系下沉、域/契约/页面结构、Swift sidecar、分阶段交付、风险清单 |
| [migration/README.md](./migration/README.md) | **整体迁移到搭手插件**的总纲：10.5 万行工程的路径映射、技术取舍（内置 AI / 去 OCR / 字体库 / sharp 纯 JS 解码）、10 步分批计划与风险清单 |

## 搭手插件迁移（2026-12 起）

原工程正在整体迁移为搭手插件，目标工程在工作区同级目录 **`mistrelle-plugin/`**
（插件 id `com.dashou.mistrelle`，端口 5218）。

**注意：不要新建 `Mistrelle/` 目录** —— macOS 默认文件系统大小写不敏感，
`Mistrelle/` 会直接落到本工程上，造成覆盖事故（本次会话已发生过一次，靠 git 恢复）。

| 文档 | 内容 | 状态 |
|------|------|------|
| [migration/README.md](./migration/README.md) | 迁移总纲：目录映射、已确认的技术决策、10 步总览、风险清单 | 总纲 |
| [migration/01-skeleton.md](./migration/01-skeleton.md) | 工程骨架、core 主干通道（fs / SQLite / 网络 / 内置 AI / 字体 / 子进程）、渲染层兼容层、可打包 | **已实施** |
| [migration/02-api-bridge.md](./migration/02-api-bridge.md) | 补齐 23 个 `window.preload` 桥、`existsSync` await 化、`convertFileSrc` 替换本地事件服务 | 待实施 |
| [migration/03-ai-and-settings.md](./migration/03-ai-and-settings.md) | AI 改接搭手内置（聊天非流式 / 生图走 aiImage），删除自建登录、积分、中转、更新器 | 待实施 |
| [migration/04-data-and-fs.md](./migration/04-data-and-fs.md) | `~/.mistrelle` → `$plugin-data` 的路径映射、运行时授权、旧数据一键导入 | 待实施 |
| [migration/05-chat.md](./migration/05-chat.md) | 聊天主链路：会话 / 消息 / Agent / 流式 / 场景配置 | 待实施 |
| [migration/06-writing.md](./migration/06-writing.md) | 写作家族：长文 / 短篇小说 / 公众号 / 小红书（含侧栏浮层） | 待实施 |
| [migration/07-design-and-canvas.md](./migration/07-design-and-canvas.md) | 设计页、卡片、leafer 画布、字体库、sharp 像素算法（宿主 sharp + 纯 JS 解码） | 待实施 |
| [migration/08-toolbox.md](./migration/08-toolbox.md) | 工具箱：文生图改内置、模型对比与健康检测下沉 core、Skill / 记忆、已删能力的 UI 收尾 | 待实施 |
| [migration/09-cleanup.md](./migration/09-cleanup.md) | 删 legacy、拆除兼容层、文件长度红线、依赖瘦身、docs 落地 | 待实施 |
| [migration/10-verification.md](./migration/10-verification.md) | 每步通用检查、真机验收方式、故障对照表、发布流程 | 待实施 |

**当前状态：第 01 步（基础骨架）已实施并产出可安装的 `.dsp`，02–10 待按计划推进。**
