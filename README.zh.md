# Awesome DeepSeek Harness (DSH) Plugin [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![awesome · DSH plugin](https://awesome-dsh-plugin.com/badge.svg) ![插件数量](https://img.shields.io/endpoint?url=https%3A%2F%2Fawesome-dsh-plugin.com%2Fcount.json&label=%E6%8F%92%E4%BB%B6)

[![Awesome DSH Plugin](https://awesome-dsh-plugin.com/banner-zh.png)](https://awesome-dsh-plugin.com/zh/)

[English](README.md) | 中文

> [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）插件精选列表。

DeepSeek Harness 是 DeepSeek 开源的 agent harness——既是可直接运行的 Coding Agent（提供 Web 与 headless 两种形式），底层又是一套「一切皆插件」的框架：模型、工具、沙箱、会话存储、UI、乃至 Agent Loop 本身都是插件。插件既可以扩展官方 Coding Agent，也可以替换其核心部件，甚至组装出完全不同的东西。

本列表收录可通过 `dsh plugin add` 安装的社区插件（均声明了 `dsh.bundle` manifest）。欢迎 [PR](#贡献)。

> 📡 **这份列表也可以当作插件市场索引。** dsh 0.2.1 起，打开 **插件 → 发现（Discover）→ 索引源（Index sources）**，添加 `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json`。它就是这份列表的 format 1 索引，放在 npm 上分发，所以在哪里都快：dsh 给索引源的时间只有 15 秒，而同一份文档的 GitHub Pages 地址——`https://awesome-dsh-plugin.com/index.json` 及其镜像 `https://dshmarket.com/index.json`——在部分网络下会超过这个时间。官方的发现页和 `plugin_market` 智能体工具就能搜索同一份条目。索引收录在 npm 上发布、有明确版本的插件；仅 GitHub 的条目仍可用每个插件旁边的命令安装。

> 🛒 **推荐安装 [dsh-market](https://github.com/dsh-market/dsh-market#readme)**（可选）——DeepSeek Harness 里的插件市场，本列表的插件都在里面。界面简单好上手，一键安装、升级插件，一键切换主题：

```sh
dsh plugin --profile web add dshmarket
```

<a href="https://raw.githubusercontent.com/dsh-market/dsh-market/main/assets/demo-zh.png"><img src="https://raw.githubusercontent.com/dsh-market/dsh-market/main/assets/demo-zh.png" width="320" alt="dsh-market 插件市场界面：设置页内的插件卡片列表，支持搜索、分类筛选、一键安装，以及主题 Tab"></a>

<sub><i>设置页里的插件市场——点击查看大图。</i></sub>

> 💡 更喜欢对话式？装 [dsh-find-plugin](https://github.com/awesome-dsh-plugin/dsh-find-plugin#readme)，想要什么插件直接问 agent（`dsh plugin --profile web add dsh-find-plugin`）。


> ℹ️ **关于桌面客户端。** 本列表与客户端无关：一个插件被收录，是因为它遵守官方协议——声明 `dsh.bundle` manifest、可通过 `dsh plugin add` 安装——而不是因为它适配了某个特定客户端。
>
> 值得一试的客户端：[dsh-desktop](https://github.com/dataelement/dsh-desktop)、[deepseek-harness-desktop](https://github.com/hairyf/deepseek-harness-desktop)，以及 anywhere-labs 的 [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop)——均内嵌 dsh-market，本列表的插件一键即达。其他优秀的第三方客户端同样可以。

> [!WARNING]
> 安装插件等于在你的机器上跑第三方代码，权限和你本人一样大——能读你的文件、用你的凭据、访问网络，工具审批管不到插件自己的代码。收录不等于做过安全审查：装之前先看一眼源码，不熟的插件尽量放在没有密钥、没有重要资料的环境里试。完整免责声明见页面底部。

<details>
<summary><b>什么样的插件会被收录</b></summary>

一个条目被加进来，是因为它能用 `dsh plugin add` 装上、做的事与那一行描述一致、分类没放错、且仍在维护。每份投稿在合并前都会对着源码核一遍——描述里写「46 个工具」，就真的会有人去数。

标准就这些。**本列表不给插件排名，也不评判优劣，我们也无意这么做。** 很多优秀的软件永远不会出现在这里，而出现在这里也仅说明它符合上述规则，不说明别的。这些规则只为一件事存在：让你挑中的插件能装上，并且确实做描述里写的那件事。

收录也不是永久的：仓库消失、停止维护、或被发现有明显缺陷的条目会被移除。完整标准与评审清单见[收录如何评审](contributing.md#how-submissions-are-reviewed--收录如何评审)。

</details>

## 目录

<!-- BEGIN TOC -->
- [插件](#插件)
  - [🧭 AGI 架构探索](docs/catalog/agi-architecture-exploration.md)
  - [🎨 UI 增强](docs/catalog/ui-enhancements.md)
  - [💰 用量与计费](docs/catalog/usage-and-billing.md)
  - [🎭 主题与外观](docs/catalog/themes-and-appearance.md)
  - [🔌 模型与账号接入](docs/catalog/models-and-providers.md)
  - [🆔 身份与通信](docs/catalog/identity-and-communication.md)
  - [💬 会话与消息](docs/catalog/sessions-and-messages.md)
  - [🧠 记忆](docs/catalog/memory.md)
  - [🛠️ 工具与能力](docs/catalog/tools-and-capabilities.md)
  - [🐧 WSL 与 Windows 互操作](docs/catalog/wsl-and-windows-interop.md)
  - [🌐 浏览器与网页](docs/catalog/browser-and-web.md)
  - [🖼️ 视觉与多模态](docs/catalog/vision-and-multimodal.md)
  - [🎙️ 语音与音频](docs/catalog/voice-and-audio.md)
  - [📄 文档与渲染](docs/catalog/docs-and-rendering.md)
  - [🧩 技能包](docs/catalog/skills.md)
  - [🔁 工作流与自动化](docs/catalog/workflow-and-automation.md)
  - [🔀 Git 与代码评审](docs/catalog/git-and-code-review.md)
  - [🔔 通知与集成](docs/catalog/notifications-and-integrations.md)
  - [🧑‍💻 开发与运行时](docs/catalog/development-and-runtime.md)
  - [🔒 安全与权限](docs/catalog/security-and-permissions.md)
  - [📱 远程与移动端](docs/catalog/remote-and-mobile.md)
  - [🛒 插件市场与管理](docs/catalog/plugin-markets-and-managers.md)
  - [🎮 娱乐](docs/catalog/just-for-fun.md)
- [徽章](#徽章)
- [免责声明](#免责声明)
<!-- END TOC -->

## 插件

**14,283 个插件，23 个分类。**

每个分类单独一页。这个文件原本包含全部内容，5.2 MB，GitHub 打不开 —— 内容没问题，容器有问题。

| 分类 | 条目 |
|---|---:|
| [🧭 AGI 架构探索](docs/catalog/zh/agi-architecture-exploration.md) | 113 |
| [🎨 UI 增强](docs/catalog/zh/ui-enhancements.md) | 2835 |
| [💰 用量与计费](docs/catalog/zh/usage-and-billing.md) | 750 |
| [🎭 主题与外观](docs/catalog/zh/themes-and-appearance.md) | 502 |
| [🔌 模型与账号接入](docs/catalog/zh/models-and-providers.md) | 719 |
| [🆔 身份与通信](docs/catalog/zh/identity-and-communication.md) | 170 |
| [💬 会话与消息](docs/catalog/zh/sessions-and-messages.md) | 1130 |
| [🧠 记忆](docs/catalog/zh/memory.md) | 594 |
| [🛠️ 工具与能力](docs/catalog/zh/tools-and-capabilities.md) | 2105 |
| [🐧 WSL 与 Windows 互操作](docs/catalog/zh/wsl-and-windows-interop.md) | 90 |
| [🌐 浏览器与网页](docs/catalog/zh/browser-and-web.md) | 278 |
| [🖼️ 视觉与多模态](docs/catalog/zh/vision-and-multimodal.md) | 246 |
| [🎙️ 语音与音频](docs/catalog/zh/voice-and-audio.md) | 204 |
| [📄 文档与渲染](docs/catalog/zh/docs-and-rendering.md) | 298 |
| [🧩 技能包](docs/catalog/zh/skills.md) | 516 |
| [🔁 工作流与自动化](docs/catalog/zh/workflow-and-automation.md) | 886 |
| [🔀 Git 与代码评审](docs/catalog/zh/git-and-code-review.md) | 224 |
| [🔔 通知与集成](docs/catalog/zh/notifications-and-integrations.md) | 467 |
| [🧑‍💻 开发与运行时](docs/catalog/zh/development-and-runtime.md) | 770 |
| [🔒 安全与权限](docs/catalog/zh/security-and-permissions.md) | 357 |
| [📱 远程与移动端](docs/catalog/zh/remote-and-mobile.md) | 401 |
| [🛒 插件市场与管理](docs/catalog/zh/plugin-markets-and-managers.md) | 163 |
| [🎮 娱乐](docs/catalog/zh/just-for-fun.md) | 465 |

## 贡献

欢迎提 PR 收录你的插件。**本页面由脚本生成，请不要手工编辑。** 改为新增一个 `data/plugins/<owner>__<repo>.yml` 文件：

```yaml
url: https://github.com/owner/repo
name: owner/repo
category: ui
description:
  en: One-line description ending with a period.
  zh: 一句话描述，以句号结尾。
```

一个插件一个文件，两份投稿永远不会碰同一个文件，PR 之间不再互相冲突。你不需要跑任何命令：两个 README 会在你的 PR 合并后由 `main` 重新生成。想在本地预览可以跑，把结果一起提交也照样接受，但不是必需的。

你的仓库需要满足：

- `package.json` 声明 **`dsh.bundle`** —— 只有 `dsh.client` 无法安装；每个 PR 都会自动校验这一项
- 仓库**创建满 1 天** —— 刚建的仓库达标后可以重新提交。（没有提交数门槛：历史长短反映的是开发习惯而非质量。）
- 已添加 [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic

主题/皮肤类插件：放进**主题与外观**分类，会自动出现在 [dsh-market](https://github.com/dsh-market/dsh-market) 插件市场的**主题 Tab**，用户可一键安装、切换。

完整规则、示例与截图格式见[贡献指南](contributing.md)。

## 徽章

插件已被收录？欢迎在你的 README 里挂上徽章：

[![Awesome DSH Plugin](https://awesome-dsh-plugin.com/badge.svg)](https://awesome-dsh-plugin.com)

```markdown
[![Awesome DSH Plugin](https://awesome-dsh-plugin.com/badge.svg)](https://awesome-dsh-plugin.com)
```

## 免责声明

本项目是社区维护的索引。插件由各自作者开发与维护，收录不构成背书，亦不对任何插件的安全性、质量或维护状态作出保证。安装插件即在你的机器上运行第三方代码——请自行审阅源码、风险自担。本项目与 DeepSeek 无隶属关系。

本仓库的 issue 只处理清单与网站本身。插件市场界面里的问题请提到 [dsh-market](https://github.com/dsh-market/dsh-market/issues)；`dsh` 本体的问题请提到 [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/issues)；某个插件的 bug 请到该插件自己的仓库提。
