<p align="center">
  <a href="atualizacao.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <kbd>🇺🇸&nbsp;English</kbd> &nbsp;
  <a href="atualizacao-es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="atualizacao-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="atualizacao-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](english.md) / Installation and updates &nbsp; · &nbsp; [Quick start](guia-en.md)

# How to install and update AI Universe on Windows x64

| What you need | Choose |
| --- | --- |
| First installation | [Installer 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-Setup-2.0.3.exe) |
| Run the app without installing shortcuts | [Standalone EXE 2.0.3](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/AI-Universe-2.0.3.exe) |
| Upgrade from AI Universe 1.x | [Back up your previous profile](#upgrading-from-1x) |
| Update the Rust edition | [Check for updates in the app](#update-notifications) |

## Upgrading from 1.x

**The Rust edition starts with a separate profile.** Replacing the executable leaves your old folder on disk. Version 2.0.3 does not automatically migrate chats, sign-ins, settings or GitHub backups from 1.x.

1. Finish any tasks, exit the app and check that it has closed in the system tray.
2. Press `Win+R`, paste `%LOCALAPPDATA%\AI-Universe-Dados` and press Enter. Keep a copy of the folder in a private location. Back up project files separately.
3. Open the official 1.4.1 release and wait for the update check. Alternatively, close it and run the installer above. Choose just one method.
4. Set up your accounts in the new version. Open **Synced** to find compatible Codex and Claude Code sessions on this PC.

To read a chat from the previous edition, run the [official 1.4.1 executable](https://github.com/Dounty67/AI-Universe/releases/download/v1.4.1/AI-Universe-1.4.1.exe) in a separate folder and postpone the update. Avoid copying 1.x internal files over the Rust profile.

## First installation

Run the installer. **Install** sets up AI Universe for your current Windows account. Choose **Customize** to select shortcuts. If the app is running, finish your work and press **Ctrl+Q** to quit before trying again.

[![Installer showing the Install and Customize options in Portuguese](v2/instalador.png)](v2/instalador.png)

The standalone executable also stores data in `%LOCALAPPDATA%\AI-Universe-Rust`. Moving just the EXE to another PC leaves conversations and credentials behind. Keep the executable in a writable folder so the app can update itself.

## Update notifications

With automatic checks enabled and GitHub accessible, the app checks for updates about 25 seconds after launch and every six hours after that. The Rust edition shows a notification only if a newer version exists and **at most once every 24 hours**, even if you restart the app. You can postpone the reminder for 24 hours.

- **Official 1.4.1** offers updates through the stable channel. Back up your profile as described above before accepting. Test builds without that channel need the installer.
- **Rust edition** users can open **Settings → Updates** to check now or change their preferences. Read the release notes and select **Download update**. Save your work, then select **Restart and install**.

[![Sample update notification in the Rust edition](v2/atualizacao.png)](v2/atualizacao.png)

*This example shows a simulated future version. Check the [releases page](https://github.com/Dounty67/AI-Universe/releases/latest) for the latest available version.*

## Verify a download

Compare the downloaded file's SHA-256 hash with the matching filename in [SHA256SUMS.txt](https://github.com/Dounty67/AI-Universe/releases/download/v2.0.3/SHA256SUMS.txt). Open PowerShell in your download folder and run the command for your file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-Setup-2.0.3.exe"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AI-Universe-2.0.3.exe"
```

If the values differ, discard the download and return to the [official release](https://github.com/Dounty67/AI-Universe/releases/tag/v2.0.3). The Rust updater verifies the manifest's Ed25519 signature, the package origin, its size and its SHA-256 hash. This signature applies to the update manifest. Windows may still show an unknown publisher warning when you open the EXE.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| The window disappeared when I closed it | Click the fox near the clock or reopen the shortcut. Press **Ctrl+Q** to quit completely. |
| The window turned black when I restored it | Check that you're running 2.0.3. If it persists, note how you reopened it and your Windows display scale. |
| My chat list is empty | Check your app edition and Windows profile. The 1.x and Rust editions use different folders. |
| No update notification appeared | Check whether a newer version exists, whether checks are enabled and whether you postponed the reminder. You can check manually in the Rust edition. |
| The app won't restart to install | Finish calls and tasks, complete pending sign-ins or operations and check write access to the folder containing the EXE. |
| A synced session is missing | Check the original client's profile and confirm the chat history exists on this PC. Open **Synced** and refresh the list. |

To uninstall, open **Windows Settings → Apps → Installed apps → AI Universe → Uninstall**. Your profile stays on this PC.

[Report an issue](https://github.com/Dounty67/AI-Universe/issues) · Include your version, steps to reproduce and what you expected. Hide conversations, email addresses, personal paths, keys and access codes in screenshots.
