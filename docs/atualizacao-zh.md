<p align="center">
  <a href="atualizacao.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <a href="atualizacao-en.md"><strong>🇺🇸&nbsp;English</strong></a> &nbsp;
  <a href="atualizacao-es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="atualizacao-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <kbd>🇨🇳&nbsp;简体中文</kbd>
</p>

[AI Universe](zh.md) / 安装与更新 &nbsp; · &nbsp; [快速入门](guia-zh.md)

# 如何在 Windows x64 上安装和更新 AI Universe

| 当前情况 | 建议选择 |
| --- | --- |
| 首次安装 | [2.0.3 版安装程序](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe) |
| 想直接运行程序，无需创建快捷方式 | [2.0.3 版独立可执行文件](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe) |
| 正在使用 AI Universe 1.x 版 | [保留旧版用户配置](#从-1x-版升级) |
| 正在使用 Rust 版 | [在应用内检查更新](#更新提醒机制) |

## 从 1.x 版升级

**首次启动时，Rust 版会使用独立的用户配置。** 替换可执行文件后，旧版文件夹仍会保留在磁盘上。2.0.3 版不会自动迁移 1.x 版的对话、登录信息、设置或 GitHub 备份。

1. 完成正在执行的任务，关闭应用，并确认时钟旁的系统托盘中已没有应用图标。
2. 按 `Win+R`，粘贴 `%LOCALAPPDATA%\AI-Universe-Dados`，然后按 Enter。将该文件夹备份到安全的私人存储位置。项目文件请另行备份。
3. 打开官方 1.4.1 版，等待应用检查更新。你也可以关闭旧版，运行上方的安装程序。两种更新方式任选其一即可。
4. 在新版中配置账户。打开**已同步**，查找这台电脑上已有的、支持同步的 Codex 和 Claude Code 会话。

如果需要查看旧版对话，可以在另一个文件夹中运行[官方 1.4.1 版可执行文件](https://github.com/Dounty67/AI-Universe/releases/download/v1.4.1/AI-Universe-1.4.1.exe)，并推迟更新提醒。请勿用 1.x 版的内部文件覆盖 Rust 版的用户配置。

## 首次安装

打开安装程序。选择 **Install**（安装）即可为当前 Windows 账户安装，无需为所有用户安装。选择 **Customize**（自定义）可以指定要创建的快捷方式。如果应用已在运行，请先完成当前任务，按 **Ctrl+Q** 退出后再试。

[![安装程序中的安装和自定义选项](v2/instalador.png)](v2/instalador.png)

独立可执行文件也会将数据写入 `%LOCALAPPDATA%\AI-Universe-Rust`。只将 EXE 文件移到另一台电脑上不会转移对话或登录凭据。要接收更新，请将 EXE 文件保存在你有写入权限的文件夹中。

## 更新提醒机制

启用自动检查且能够访问 GitHub 时，应用会在启动约 25 秒后检查版本，此后每 6 小时检查一次。Rust 版仅在有新版本时提醒，**每 24 小时最多提醒一次**，即使重启应用也是如此。你也可以将提醒推迟 24 小时。

- **官方 1.4.1 版**会通过现有的更新提示提供稳定渠道的更新。接受更新前，请按上面的说明备份。没有此更新渠道的测试版需要使用安装程序。
- **Rust 版**可在**设置 → 更新**中立即检查更新或更改偏好设置。阅读版本说明，选择**下载更新**。保存工作后，选择**重启并安装**。

[![Rust 版的更新提醒示例](v2/atualizacao.png)](v2/atualizacao.png)

*图中的新版本仅用于模拟更新提示。实际可用版本请查看[发布页面](https://github.com/Dounty67/AI-Universe/releases/latest)。*

## 验证下载文件

请将下载文件的 SHA-256 值与 [SHA256SUMS.txt](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt) 中同名文件所在行的值进行对比。在保存下载文件的文件夹中打开 PowerShell，执行对应的命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-Setup-2.0.3.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-2.0.3.exe"
```

如果两者不一致，请删除下载的文件，返回[官方发布页面](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3)重新下载。Rust 版更新程序会验证更新清单的 Ed25519 签名，以及更新包的来源、大小和 SHA-256 值。此签名仅供更新程序验证。打开 EXE 文件时，Windows 仍可能提示发布者未知。

## 故障排除

| 问题 | 排查方法 |
| --- | --- |
| 关闭后窗口消失了 | 点击时钟旁的狐狸图标，或重新打开快捷方式。要完全退出，请按 **Ctrl+Q**。 |
| 重新打开后窗口一片黑 | 确认当前版本为 2.0.3。如果问题仍然存在，请记下重新打开窗口的操作步骤和 Windows 显示缩放比例。 |
| 对话列表为空 | 核对应用版本和 Windows 用户配置。1.x 版和 Rust 版的文件分别保存在不同的文件夹中。 |
| 没有看到更新提醒 | 检查是否有更高版本可用、是否启用了自动检查，以及是否推迟过提醒。在 Rust 版中也可手动检查。 |
| 应用无法重启以安装更新 | 结束通话和任务，完成尚未结束的登录或其他操作，并检查 EXE 所在文件夹的写入权限。 |
| 找不到已同步的会话 | 核对原客户端的用户配置，确认这台电脑上是否有相应的历史记录。打开**已同步**并刷新列表。 |

要卸载应用，请依次打开 **Windows 设置 → 应用 → 安装的应用 → AI Universe → 卸载**。用户配置数据会保留在电脑上。

[报告问题](https://github.com/Dounty67/AI-Universe/issues) · 请提供版本号、复现步骤和预期结果。请遮盖截图中的对话、电子邮箱地址、个人文件路径、密钥和访问码。
