<p align="center">
  <a href="guia.md"><strong>🇧🇷&nbsp;Português</strong></a> &nbsp;
  <kbd>🇺🇸&nbsp;English</kbd> &nbsp;
  <a href="guia-es.md"><strong>🇪🇸&nbsp;Español</strong></a> &nbsp;
  <a href="guia-ja.md"><strong>🇯🇵&nbsp;日本語</strong></a> &nbsp;
  <a href="guia-zh.md"><strong>🇨🇳&nbsp;简体中文</strong></a>
</p>

[AI Universe](english.md) / Quick start &nbsp; · &nbsp; [Installation and updates](atualizacao-en.md)

# AI Universe for Windows user guide

## Choose a language

Press `Ctrl+,` and go to **General → Language**. When set to **Automatic**, AI Universe follows your Windows display language at startup. If that language isn't available, the app opens in English.

Choose **Português (Brasil)**, **English**, **Español**, **日本語** or **简体中文**. The change takes effect immediately and stays in your profile. Existing messages and filenames stay as they are.

[![Settings → General → Language](v2/idioma-en.png)](v2/idioma-en.png)

## Choose how to work

| Option | What to set up | Best for |
| --- | --- | --- |
| **Local AI** | Download a model in **Settings → Local AI**. Once the app verifies the download, select the model with `Ctrl+M`. | Working with text on your CPU, even offline after download. |
| **Codex or Claude Code** | Install the appropriate client and sign in. Open **Synced** to find chats stored on this PC. | Resuming an existing session in its original client. |
| **OpenCode** | Set up the client, provider and model. Check access to the project folder. | Exploring files and making changes with compatible tools. |
| **Connections** | Enter the server address and any required credentials. | Connecting to a compatible service or a local server you already run. |

The app doesn't include subscriptions, credits or API keys. Available features depend on the option you choose. Check the account and workspace in **Profile and usage**. Limits and reset dates appear when the provider reports them. An empty balance field doesn't mean unlimited usage.

## Try a first request

Open a familiar folder with `Ctrl+O`. Choose an agent with read access, such as OpenCode, and start a chat. If you use the built-in local model, paste the text you want to analyze directly into the chat.

> Explain how this project starts. Point me to the entry files and suggest a simple test. Leave everything unchanged.

Check the sources in **Summary**. To try a small edit, choose **Build** if available. Ask for a change to one file and open **Changes** to compare the lines before accepting it.

[![Project chat showing sources and subagents in Summary](v2/conversa.png)](v2/conversa.png)

The comparison can include changes made by other tools while the agent was running. Hidden files, generated folders and parts of large projects may be missing. Check Git before restoring any files.

## Resume a conversation

1. Press `Ctrl+U`. Filter by **Codex** or **Claude Code** and search for your project. The app reads compatible histories from the current profile on this PC.
2. Open a chat. Recent messages appear first. With sync enabled, earlier messages load in the background. Use **Load earlier messages** if any sections are still missing.
3. Click the destination button above the message box. You can return to that button to change your choice.

| Destination | Where the reply goes |
| --- | --- |
| **Original session** | The original client's history, using its account and quota. Avoid sending messages to the same session from two windows at once. |
| **Copy in AI Universe** | A separate conversation with the model of your choice. Review the context before sending. |
| **Always ask** | You choose each time you send a message. |

If you see **Check delivery**, click **Refresh history** before resending. The original client may have saved a reply even if the connection dropped. Local sync can't retrieve chats stored only on a provider's website.

## Reasoning and attachments

Open **Reasoning** next to the model picker. Supported models show **Fast** at the top. It can use more of your quota. In Codex, changing the reasoning level or toggling Fast on the same model keeps the chat’s access settings.

Use **+** or drag UTF-8 text files into the chat. With local file access, Codex and OpenCode support up to **32 MiB per file** and **64 MiB per request**. Temporary copies of large files are available during the request. Other connections accept up to **4 MiB** of attached text, subject to the model’s context limit.

Click a thumbnail to open a photo or video the AI analyzed. To show a preview, the app needs confirmation that the tool read the media and access to the local file.

## Skills and subagents

- **Skills** contains reusable instructions. Review the source and requirements before installing a skill. Enabled skills work across compatible chats. Turn them off under **Enabled**. Type `/` and part of a name to request a specific skill.
- In **Skills → Updates**, choose automatic updates, checks only, or turn checks off. Review locally modified skills before replacing them.
- **Subagents** share compatible tasks. In automatic mode, the main agent can also work alone. In the chat's **Summary**, open the list and select an agent to see the details the client recorded. Larger teams can use more of your quota.

## Manage context and queued messages

For **local chats and copies**, wait until the response finishes and the queue is empty. Type `/context` to see how much history the app plans to send and adjust the automatic compaction threshold. The default is **80%**. The app measures the space used by the outgoing history. Model token counts can differ.

When the app shortens the history sent to the model, you’ll see **Conversation optimized**. Hover over the notice to compare the text size in bytes before and after compaction.

Use `/compact` to shorten older context for the next request. The last two exchanges stay intact and your messages remain in the chat. Use `/expand` to restore the context. You can turn automatic compaction back on with `/context`. In an **original session**, Codex or Claude Code manages the context.

Under **Settings → General → While the AI is responding**, **Wait** queues the next request. You can edit or discard it before it goes out. **Redirect** requests an interruption and sends the new message after the previous task stops. Persistent mode redirects without showing the queue. Stopping a task leaves changes already saved on disk.

## Data and permissions

- Original sessions start with **Read only**. In OpenCode, **Analyze** follows the client's permissions. Planning mode alone doesn't isolate processes.
- **Full access** lets an agent run commands, use the network, and change or delete files even outside the project. Only authorize trusted conversations. The choice persists when you reopen the same chat in the same context. OpenCode can grant full access in new chats if you selected **Remember for all OpenCode chats**. To revoke it, stop the task and choose a more restrictive mode next to **+**.
- Your profile lives in `%LOCALAPPDATA%\AI-Universe-Rust`. Chats and drafts may contain private data. When you use an external service, it can receive prompts, selected context, attachments and tool results. Check skill instructions before sending as well.
- Use **Export** to save a readable Markdown file or a JSON file for **Projects → Import chat**. Back up attachments, project files and external histories separately. A chat export doesn't include the entire profile.

## Release highlights

Click the **sparkle icon next to Accounts & sign-in**. It opens the highlights for the installed version, even offline. Click **Updates** in that window to check for a newer version.

[![What’s new in AI Universe](v2/novidades.png)](v2/novidades.png)

## Keyboard shortcuts

| Action | Keys |
| --- | --- |
| New chat · Search chats | `Ctrl+N` · `Ctrl+K` |
| Open folder · Choose model | `Ctrl+O` · `Ctrl+M` |
| Synced · Summary | `Ctrl+U` · `Ctrl+L` |
| Accept suggestion · Show commands | `Tab` · `/` |
| Send · New line | `Enter` · `Shift+Enter` |
| Stop task · Quit application | `Esc` · `Ctrl+Q` |

By default, clicking **X** keeps the app running in the system tray. Click the fox icon near the clock or open the shortcut again to return. Change this under **Settings → General → Keep running in background**.

[Installation and troubleshooting](atualizacao-en.md) · [Home](english.md)
