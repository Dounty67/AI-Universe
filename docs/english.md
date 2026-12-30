<div align="center">
  <img src="v2/universo.png" alt="AI Universe" width="100%">
  <h3>Your AI tools and projects in one window</h3>
  <p>Resume a <strong>Codex</strong> or <strong>Claude Code</strong> conversation, switch models and review changes file by file.</p>
  <p>
    <a href="https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.1"><img src="https://img.shields.io/github/v/release/Dounty67/AI-Universe?style=for-the-badge&amp;label=Version&amp;labelColor=2c213c&amp;color=d1a6ff" height="28" alt="Current version"></a>
    <a href="https://github.com/Dounty67/AI-Universe/releases"><img src="https://img.shields.io/github/downloads/Dounty67/AI-Universe/total?style=for-the-badge&amp;logo=github&amp;logoColor=ffffff&amp;labelColor=2c213c&amp;color=ffae66&amp;label=Downloads&amp;cacheSeconds=300" height="28" alt="Total downloads across all files and releases"></a>
  </p>
  <p><a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/AI-Universe-Setup-2.0.1.exe"><strong>Download the Windows x64 installer</strong></a> &nbsp; · &nbsp; <a href="https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/AI-Universe-2.0.1.exe">Standalone EXE</a> &nbsp; · &nbsp; <a href="../README.md">Português</a></p>
</div>

> [!IMPORTANT]
> **Upgrading from 1.x?** The Rust edition starts with a separate profile. Close the old app and back up `%LOCALAPPDATA%\AI-Universe-Dados` before upgrading. Your existing files stay on disk. Version 2.0.1 does not automatically migrate 1.x chats, settings, logins or GitHub backups.

## ✨ What's new in 2.0.1

- **Automatic sync.** Press `Ctrl+U` to resume local Codex and Claude Code sessions. New messages appear automatically. Chats saved only on the ChatGPT or Claude website aren't included.
- **Switch providers.** Keep working in the original session, or make a separate copy with recent context to try OpenCode or a local model.
- **A 36% smaller installer.** The installer and chat interface are written entirely in Rust. The installer download went from 34.4 to 22.1 MiB.
- **Five languages.** The app follows your Windows display language and defaults to English if it is unsupported. Open **Settings → General → Language** to switch to Brazilian Portuguese, English, Spanish, Japanese or Simplified Chinese.

![Chat, file review, skills and appearance settings in a sample project](v2/demonstracao.gif)

## Get started

1. Run the installer under your Windows account or use the standalone executable. Both use `%LOCALAPPDATA%\AI-Universe-Rust` for local data. Moving the EXE alone does not transfer conversations.
2. Sign in to a supported provider or download a local model in Settings. Press **Ctrl+M** to select a model. External providers may require their own software, subscription or credits.
3. To explore files, choose an agent with read access to the project. Press **Ctrl+O** to select a folder, then **Ctrl+N** for a new chat. Ask where the project starts. Press **Ctrl+L** to inspect sources, subagents and changes for this chat. The built-in local model accepts text only, so paste a snippet when using it.
4. Press **Ctrl+U** to find local Codex or Claude Code sessions. Continue in the original client with its account, or create a separate copy and choose the context to send to the new model. Avoid sending simultaneous requests to the same original session.

## Work with your project

- Open **Skills** to inspect instructions and requirements. Installed skills are available across compatible chats. Disable them in the library. Type `/` in the composer for commands and skills.
- Review changed lines before restoring files. A review can include edits made by other programs while the agent was running. Keep version control and independent backups.
- Full access lets an agent run commands, use the network and change or delete files outside the project. Use it only in trusted chats. The choice persists when you reopen the same chat in the same context. Switch to a more restrictive mode to revoke it.
- Your selected provider can receive prompts, attached files, tool results and shared context. Review them before sending. Export a chat as Markdown for reading or JSON for importing into AI Universe. Back up attachments and projects separately.

## Updates and troubleshooting

The chat interface and installer are native Rust applications. The optional embedded browser uses WebView2. The main chat does not require Python, Node.js or Electron to launch.

The installer download shrank from 34.4 MiB in 1.4.1 to **22.1 MiB** in 2.0.1. The standalone executable grew from 22.5 to 27.1 MiB.

With automatic checks enabled, the app looks for updates shortly after launch and then every six hours. Official 1.4.1 installations use their existing update prompt. To read an older chat, run the [1.4.1 executable](https://github.com/Dounty67/AI-Universe/releases/download/v1.4.1/AI-Universe-1.4.1.exe) from a separate folder and postpone the upgrade.

Click the **sparkle icon** next to the accounts button to see what changed in the installed version, even offline. The Rust edition shows an automatic notice only when a newer version is available, at most once per 24 hours. Check **Settings → Updates** to download a release at any time. Save your work and end running tasks before restarting. The updater checks a signed manifest, file size and SHA-256. You can compare manual downloads with the [published checksums](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.1/SHA256SUMS.txt).

By default, closing the window keeps the app running in the system tray. Click the fox icon or launch the shortcut to return. Use **Ctrl+Q** to exit completely.

[Release notes](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.1) · [Report a problem](https://github.com/Dounty67/AI-Universe/issues) · [License](../LICENSE) · [Third-party notices](AVISOS.txt)

© 2026 Dounty67. All rights reserved. The official binaries are free for personal or internal use. Screenshots show the application with simulated project and account data.
