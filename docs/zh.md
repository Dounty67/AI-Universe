# AI Universe · Windows AI 桌面应用

AI Universe 将 **Codex**、**Claude Code** 和 **OpenCode** 整合到一个 Windows AI 桌面应用中。你可以继续本机保存的对话，让编程智能体分析项目，逐个文件审查改动。应用界面用 Rust 编写，也支持与本地模型对话。

<div align="center">
  <img src="v2/universo.png" alt="AI Universe" width="100%">
</div>

<p align="center">
  <strong>🌐 AI Universe 支持 5 种语言</strong><br>
  <a href="../README.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <a href="english.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <kbd>🇨🇳&nbsp;简体中文</kbd>
</p>

<div align="center">
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3"><img src="https://img.shields.io/github/v/release/Dounty67/AI-Universe?style=for-the-badge&amp;label=%E7%89%88%E6%9C%AC&amp;labelColor=2c213c&amp;color=d1a6ff" height="28" alt="版本 2.0.3"></a>
    <a href="atualizacao-zh.md"><img src="https://img.shields.io/badge/UI-100%25%20Rust-ff91ba?style=for-the-badge&amp;logo=rust&amp;logoColor=ffffff&amp;labelColor=2c213c" height="28" alt="UI 100% Rust"></a>
    <a href="https://github.com/Dounty67/AI-Universe/releases"><img src="https://img.shields.io/github/downloads/Dounty67/AI-Universe/total?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff&amp;labelColor=2c213c&amp;color=ffae66&amp;label=%E4%B8%8B%E8%BD%BD%E9%87%8F&amp;cacheSeconds=300" height="28" alt="所有版本的文件下载总次数"></a>
  </p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe"><img src="v2/instalar-zh.svg" height="46" alt="下载安装程序"></a>
    &nbsp;
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe"><img src="v2/avulso-zh.svg" height="46" alt="独立版 EXE"></a>
    <br>
    <sub>Windows x64 &nbsp; · &nbsp; 个人及组织内部使用免费</sub>
  </p>
</div>

<p align="center">
  <a href="guia-zh.md"><strong>快速入门</strong></a> &nbsp; · &nbsp;
  <a href="atualizacao-zh.md"><strong>安装与更新</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3"><strong>发行说明</strong></a>
</p>

## ✨ 2.0.3 版更新内容

- 在支持的模型中，打开推理菜单即可启用 **Fast**。使用同一个 Codex 模型时，切换推理级别会保留访问权限。
- Codex 和 OpenCode 支持添加文本文件，**单个文件最大 32 MiB**。
- 点击缩略图即可放大 AI 分析过的照片和视频。
- 查看**自动精简上下文**后发送的文本减少了多少。原始对话记录完整保留。

## 🧭 AI Universe 的更多功能

| 🧑‍🤝‍🧑 为每个对话设置子智能体 | 🔑 按服务商管理账户 |
| :--- | :--- |
| 在 **Codex** 的原始会话或副本中，点击多人图标设置上限。可以试着说“请用 5 个子代理审查这些模块并汇总结果”。 | 在**账户和登录**中，通过 WinGet 安装缺少的客户端，添加多个账户，并为 Codex、Claude Code 或 OpenCode 选择要使用的账户。 |

上限指 Codex 可同时使用的子代理数量。实际数量取决于任务、客户端和服务。每个子代理都可能消耗额外额度。

## 💬 同步对话与本地模型

**🔄 自动同步 Codex 和 Claude Code 对话**<br>
按 `Ctrl+U` 查找这台电脑上保存的 **ChatGPT（通过 Codex）** 和 **Claude Code** 对话。新消息会自动出现在**已同步**中，无需重新导入历史记录。

**🦊 继续同一段对话的两种方式**<br>
你可以直接在原会话中回复，也可以保留最近的上下文，创建一份副本。在副本中，你可以通过 **OpenCode** 试用其他服务提供商，也可以选择**本地模型**。原对话会保持不变。

**⚡ 界面和安装程序 100% 使用 Rust 编写**<br>
运行 AI Universe 无需安装 Python、Node.js 或 Electron。外部智能体使用各自的客户端。

**🌐 支持五种语言**<br>
AI Universe 默认跟随 Windows 的显示语言。你可以在[**设置 → 常规 → 语言**](guia-zh.md#选择语言)中选择 **Português (Brasil)**、**English**、**Español**、**日本語** 或 **简体中文**。

> [!IMPORTANT]
> **正在使用 1.x 版？** Rust 版使用独立的用户配置。旧对话会保留在电脑上，不会自动迁移。[查看升级前需要备份的内容](atualizacao-zh.md#从-1x-版升级)。

[![AI Universe 操作演示，涵盖对话、文件审查、Workshop 和主题设置](v2/demonstracao.gif)](guia-zh.md)

<p align="center"><sub>在示例项目 Atlas 中，从提出请求到审查更改的全过程。点击演示即可打开使用指南。</sub></p>

## 🔎 探索 AI Universe

| 💬 **对话与子智能体** | 🧑‍💻 **逐个文件审查更改** |
| :--- | :--- |
| [![项目对话与子智能体](v2/conversa.png)](v2/conversa.png) | [![对比发生更改的代码行](v2/revisao.png)](v2/revisao.png) |
| 按 `Ctrl+L` 打开**摘要**，查看哪些智能体正在处理当前对话中的任务。点击智能体即可查看结果。 | 查看新增和删除的行。选择一个文件，了解具体更改后再继续。 |
| **🧩 技能工坊（Workshop）** | **🌗 外观** |
| [![技能库](v2/skills.png)](v2/skills.png) | [![界面颜色和偏好设置](v2/aparencia.png)](v2/aparencia.png) |
| 技能只需安装一次，即可在支持它的对话中使用。输入 `/` 调用技能，或在**已启用**列表中将其停用。 | 选择主题，调整颜色、文字大小和界面动效。 |

<p align="center"><sub>截图展示的是葡萄牙语界面，使用示例数据。点击图片即可放大。</sub></p>

## 🚀 在自己的项目中试一试

1. 按 `Ctrl+M` **选择智能体**。要浏览文件夹，请选择能读取文件的智能体，例如已为该项目配置好的 **OpenCode**。
2. 按 `Ctrl+O` **打开文件夹**，再按 `Ctrl+N` 新建对话。试着让智能体阅读项目。

   > 我该从哪里开始阅读这个项目？请列出最重要的文件，并建议一个简单的测试。不要改动任何内容。

3. 在**摘要**中**核对来源**。打开引用的文件，对照智能体的解释阅读。允许编辑前，请先[了解各级访问权限](guia-zh.md#数据与权限)。

**想先用一段文字试试？** 在**设置 → 本地 AI** 中下载模型，然后把文字粘贴到对话中。内置模型下载完成后即可离线使用，仅支持文本输入。

## 💡 常见问题

<details>
<summary><strong>哪些对话会出现在“已同步”中？</strong></summary>

自动查找功能默认开启，会读取 Codex 和 Claude Code 的本地历史记录。仅保存在 ChatGPT 或 Claude 网站上的对话不会出现在列表中。要在原会话中回复，请先登录相应的客户端。[了解如何选择发送位置](guia-zh.md#继续之前的对话)。

</details>

<details>
<summary><strong>AI 处理任务时，我能继续输入吗？</strong></summary>

可以。在**设置 → 常规 → AI 回复时**中，你可以让下一条消息排队等待，也可以用它调整当前任务的方向。等待中的消息可以编辑或删除。Persistent 模式会直接调整任务方向。[了解消息队列的工作方式](guia-zh.md#管理上下文和消息队列)。

</details>

<details>
<summary><strong>使用需要付费吗？在哪里查看用量限额？</strong></summary>

应用可供个人或组织内部免费使用。服务提供商可能按用量收费或要求订阅。在**个人资料和用量**中选择账户和工作区，即可查看服务提供商给出的用量限额和重置日期。你也可以使用兼容的本地模型。

</details>

<details>
<summary><strong>应该下载哪个文件？如何了解更新内容？</strong></summary>

要创建快捷方式，请使用安装程序。你也可以直接运行独立的 EXE 文件。两者都适用于 Windows x64。内置浏览器会按需使用 WebView2。

点击**账户和登录**旁的**星光图标**即可查看更新内容。启用自动检查后，Rust 版只在有新版本时发出提醒，每 24 小时最多提醒一次。[查看安装与更新说明](atualizacao-zh.md)。

[![安装程序预览](v2/instalador.png)](atualizacao-zh.md)

</details>

---

<div align="center">
  <img src="v2/icone.png" width="54" alt="">
  <p><a href="https://github.com/Dounty67/AI-Universe/issues"><strong>报告问题</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt">验证下载文件</a> &nbsp; · &nbsp; <a href="../LICENSE">许可证</a> &nbsp; · &nbsp; <a href="AVISOS.txt">第三方声明</a></p>
  <sub>© 2026 Dounty67。保留所有权利。</sub>
</div>
