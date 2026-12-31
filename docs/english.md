<div align="center">
  <img src="v2/universo.png" alt="AI Universe" width="100%">
</div>

<p align="center">
  <strong>🌐 AI Universe is available in 5 languages</strong><br>
  <a href="../README.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <kbd>🇺🇸&nbsp;English</kbd> &nbsp;
  <a href="es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

<div align="center">
  <h3>Your AI tools and projects in one window</h3>
  <p>Automatically sync local <strong>Codex</strong> and <strong>Claude Code</strong> conversations, switch models and review changes file by file.</p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2"><img src="https://img.shields.io/github/v/release/Dounty67/AI-Universe?style=for-the-badge&amp;label=Version&amp;labelColor=2c213c&amp;color=d1a6ff" height="28" alt="Version 2.0.2"></a>
    <a href="atualizacao-en.md"><img src="https://img.shields.io/badge/Interface-100%25%20Rust-ff91ba?style=for-the-badge&amp;logo=rust&amp;logoColor=ffffff&amp;labelColor=2c213c" height="28" alt="Interface 100% Rust"></a>
    <a href="https://github.com/Dounty67/AI-Universe/releases"><img src="https://img.shields.io/github/downloads/Dounty67/AI-Universe/total?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff&amp;labelColor=2c213c&amp;color=ffae66&amp;label=Downloads&amp;cacheSeconds=300" height="28" alt="Total downloads across all files and releases"></a>
  </p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/AI-Universe-Setup-2.0.2.exe"><img src="v2/instalar-en.svg" height="46" alt="Download installer"></a>
    &nbsp;
    <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/AI-Universe-2.0.2.exe"><img src="v2/avulso-en.svg" height="46" alt="Standalone EXE"></a>
    <br>
    <sub>Windows x64 &nbsp; · &nbsp; 22.2 MiB installer &nbsp; · &nbsp; Free for personal and internal use</sub>
  </p>
</div>

<p align="center">
  <a href="guia-en.md"><strong>Quick start</strong></a> &nbsp; · &nbsp;
  <a href="atualizacao-en.md"><strong>Installation and updates</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2"><strong>Release notes</strong></a>
</p>

## ✨ What’s new in 2.0.2

- Choose Codex models directly in the picker.
- Open OpenCode previews in the AI Universe browser.
- See project images opened by OpenCode in the chat.
- Choose which skills update automatically.

## 🧭 More in AI Universe

| 🧑‍🤝‍🧑 Up to 200 subagents in one chat | 🔑 Accounts grouped by provider |
| :--- | :--- |
| In **Codex**, use the people icon to set a limit in the original session or a copy. Try “Use 5 subagents to review these modules and summarize their findings.” | In **Accounts & sign-in**, install missing clients with WinGet, add accounts and choose which one to use in Codex, Claude Code or OpenCode. |

The limit controls how many subagents Codex can run at once. Actual concurrency depends on the task, client and service. Each subagent may use additional quota.

## ✨ What's new in 2.0.1

**🔄 Automatic sync with Codex and Claude Code**<br>
Press `Ctrl+U` to find conversations saved on this PC by **ChatGPT through Codex** and **Claude Code**. New messages show up in **Synced** without another import.

**🦊 Two ways to continue a conversation**<br>
Reply in the original session or start a copy with recent context. In the copy, try another provider through **OpenCode** or switch to a **local model**. Your original conversation stays intact.

**⚡ Interface and installer written entirely in Rust**<br>
The installer is **36% smaller** than in version 1.4.1. The download went from **34.4 to 22.1 MiB**. You can launch the app without installing Python, Node.js or Electron.

**🌐 Five interface languages**<br>
AI Universe follows your Windows display language. In **[Settings → General → Language](guia-en.md#choose-a-language)**, choose **Português (Brasil)**, **English**, **Español**, **日本語** or **简体中文**.

> [!IMPORTANT]
> **Upgrading from 1.x?** The Rust edition starts with a separate profile. Your older conversations stay on this PC and don't migrate automatically. [See what to back up before upgrading](atualizacao-en.md#upgrading-from-1x).

[![A conversation, file review, the Workshop and appearance settings in AI Universe](v2/demonstracao.gif)](guia-en.md)

<p align="center"><sub>From the first request to a review in the Atlas sample project. Click the demo to open the guide.</sub></p>

## 🔎 Explore AI Universe

| 💬 **Conversations and subagents** | 🧑‍💻 **Review by file** |
| :--- | :--- |
| [![Project conversation and subagents](v2/conversa.png)](v2/conversa.png) | [![Changes shown line by line](v2/revisao.png)](v2/revisao.png) |
| Press `Ctrl+L` to open **Summary**. See which agents are working in this chat and click a name to read the result. | Pick a file to see which lines changed. Review additions and deletions before moving on. |
| **🧩 Skills Workshop** | **🌗 Appearance** |
| [![Skills library](v2/skills.png)](v2/skills.png) | [![Theme and interface preferences](v2/aparencia.png)](v2/aparencia.png) |
| Install a skill once and use it across compatible chats. Type `/` to call a skill or turn it off under **Enabled**. | Pick a theme, adjust colors and text size, and control interface animations. |

<p align="center"><sub>Screenshots show the app in Portuguese with sample data. Click any image to enlarge it.</sub></p>

## 🚀 Try it on a project

1. **Choose an agent** with `Ctrl+M`. To explore a folder, use an agent with permission to read files, such as OpenCode configured for your project.
2. **Open a folder** with `Ctrl+O` and start a new chat with `Ctrl+N`. Try asking the agent to look around.

   > Where should I start reading this project? Show me the most important files and suggest a simple test. Leave the files unchanged.

3. **Check the sources** in **Summary**. Open the files the agent mentions to follow along. Before allowing edits, [review the access levels](guia-en.md#data-and-permissions).

**Prefer to try a text sample?** Download a model in **Settings → Local AI** and paste a snippet into the chat. The built-in model accepts text only and works offline after download.

## 💡 Frequently asked questions

<details>
<summary><strong>Which conversations appear in Synced?</strong></summary>

Automatic discovery is on by default. It reads local Codex and Claude Code histories. Chats saved only on the ChatGPT or Claude website won't appear. To reply in an original session, sign in through the corresponding client. [Choose where to continue](guia-en.md#resume-a-conversation).

</details>

<details>
<summary><strong>Can I type another message while the AI is working?</strong></summary>

Yes. In **Settings → General → While the AI is responding**, choose whether the next message waits in a queue or redirects the task. You can edit or discard a queued message. Persistent mode redirects immediately. [Learn how the queue works](guia-en.md#manage-context-and-queued-messages).

</details>

<details>
<summary><strong>Is the app free? Where can I see my usage limits?</strong></summary>

AI Universe is free for personal or internal use. Providers may charge for usage or require a subscription. In **Profile and usage**, select an account and workspace to see the limits and reset dates the provider reports. You can also use a compatible local model.

</details>

<details>
<summary><strong>Which file should I download? How do I get updates?</strong></summary>

Use the installer to create shortcuts or open the standalone EXE. Both run on Windows x64. The embedded browser loads WebView2 on demand.

| Download | [1.4.1](https://github.com/Dounty67/AI-Universe/releases/tag/v1.4.1) | [2.0.1](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.2) |
| --- | ---: | ---: |
| Installer | 34.4 MiB | **22.1 MiB** |
| Standalone EXE | 22.5 MiB | 27.1 MiB |

Click the **sparkle icon** next to **Accounts & sign-in** for release highlights. With automatic checks enabled, the Rust edition shows a notification only when a newer version is available, at most once every 24 hours. [Installation and updates](atualizacao-en.md).

[![Installer preview](v2/instalador.png)](atualizacao-en.md)

</details>

---

<div align="center">
  <img src="v2/icone.png" width="54" alt="">
  <p><a href="https://github.com/Dounty67/AI-Universe/issues"><strong>Report an issue</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.2/SHA256SUMS.txt">Verify downloads</a> &nbsp; · &nbsp; <a href="../LICENSE">License</a> &nbsp; · &nbsp; <a href="AVISOS.txt">Third-party notices</a></p>
  <sub>© 2026 Dounty67. All rights reserved.</sub>
</div>
