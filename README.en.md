<div align="center">
  <img src="assets/logo.png" width="80" height="80" alt="Codex Local">
  <h1>Codex Local</h1>
  <p>Your Codex — on your PC, in a browser and on your phone.</p>
  <p><strong>Windows x64 · local panel · web access and PWA</strong></p>
  <p><a href="https://github.com/DenisG1302/codex-local/releases/latest"><strong>Download installer</strong></a> · <a href="https://github.com/DenisG1302/codex-local/releases">Release notes</a> · <a href="README.md">Русский</a></p>
</div>

---

Codex Local is an independent Windows app that connects to your installed Codex through App Server. Organize chats by project, run several tasks at once and access your workspace in the desktop app, a local browser or another device.

This repository contains **installers and documentation**. Application source code is maintained separately and is not published here. This app is not an official OpenAI product.

![Codex Local desktop workspace with projects, a launch checklist and usage limits](assets/screenshots/en/workspace-light.png)

<p align="center"><sub>Codex Local 0.8.132 · Actual interface with demo projects and conversations.</sub></p>

## Features

The interface is available in English and Russian. Choose your language in Settings → Appearance.

| Feature | What it adds |
| --- | --- |
| Projects and pinned chats | Move chats between projects and pin them in the main list or within a project |
| Chat search | Search by text or description; “By meaning” finds and opens the matching chat |
| Limits at a glance | Remaining allowance, renewal times and estimated request usage in one place |
| Resets and forecasts | Available resets with confirmation, plus announcements of possible resets from Codex Resets |
| Multiple chats at once | Up to five side-by-side panes, or Focus: one large chat with cards for active and unread tasks |
| Overlay | Follow progress above other apps and switch between chats |
| Read answers aloud | Russian Silero voices, custom models and speech for the selected chat |
| Replies to messages | Reply to a message or selected passage without copying the text |
| Forwarding between chats | Prepare a message with files and photos in another chat, add a comment and send when ready |
| Quick commands | Send a saved reply with one click; add your own choices and remove ones you do not need |
| Rules with Codex | Edit global instructions or a project’s AGENTS.md; review the assistant’s proposed changes before applying them |
| Model and speed | Choose a model, reasoning level and available speed, including Ultrafast; change the current task's speed |
| Task preparation | Choice between Sol and Astra, reasoning advice, and clearer task wording to review before applying |
| Message queue | Edit text, attachments and model settings for each waiting message, and rearrange their order |
| Your own web access | Use the panel in a local browser, over your network or through your own HTTPS domain |
| Phone and PWA | Access chats from your phone and add the panel to your home screen |
| Notification preferences | Choose events, Windows and Web Push delivery, notification sounds, and message previews |
| Themes that fit you | Ten light and ten dark palettes, high contrast, and custom background and accent colors with live previews |

Projects and chats sync regardless of when they were created. To apply changes from Codex Local to Codex, fully close Codex, wait for synchronization confirmation in Codex Local’s “Settings → Connection”, then reopen Codex.

Use the waveform button to start GPT Live in the current chat. The button next to the microphone opens the [conversation window](assets/screenshots/en/gpt-live.png). The transcript stays in your chat history. Choose a voice and speaking style in Settings → GPT Live. Phones require HTTPS.

For Computer Use, keep the official Codex app running with its Computer Use plugin enabled.

In the “Pin chat” menu, choose “Within project” or “In the main list”. Project pins are saved only in Codex Local and do not sync with Codex.

[![Project pins, two regular chats and the choice of where to pin a chat](assets/screenshots/en/project-pins.png)](assets/screenshots/en/project-pins.png)

Choose “Move to project” in the chat menu. History and attachments stay with the chat; its working folder and files stay in place. Model and usage details appear on the left below a message, with its send date and time on the right.

![Moving a chat and message date](assets/screenshots/en/chat-move.png)

Open search with Ctrl+K and describe the chat in “By meaning” mode. Queries such as “Plex setup” find matches in messages locally, without a model request; more complex descriptions automatically use a lightweight model and its available fast mode. If several chats match, choose one from the list; the temporary search chat is never saved in history.

![Search by description with project filtering and matching chats](assets/screenshots/en/chat-search.png)

The arrow beside the scrollbar smoothly returns to the latest message when you are reading earlier in the conversation.

![Arrow beside the scrollbar for jumping to the latest message](assets/screenshots/en/scroll-to-bottom.png)

## Overlay

The overlay shows task progress above other apps and tells you when an answer or approval is needed. Open it from the chat’s status row or enable automatic opening when Codex Local is hidden or covered. Switch between running and unread chats, pin the window’s position or open the selected chat. Viewing the overlay does not mark answers as read.

In Settings → Overlay, choose the appearance, size, position and opacity; Test overlay previews your choices before saving. Long text can scroll or expand the window. On Windows, select the overlay with Alt+Tab or enable “Use controls without Alt+Tab” to keep mouse controls available.

| Progress window | Compact settings |
| --- | --- |
| [![Always-on-top window with latest progress, status, pinning and chat switching](assets/screenshots/en/overlay.png)](assets/screenshots/en/overlay.png) | [![Dedicated overlay tab with visual style cards and a real test window](assets/screenshots/en/overlay-settings.png)](assets/screenshots/en/overlay-settings.png) |

## Listen to answers

Download Silero in Settings → Speech to choose one of five standard Russian voices or import a compatible .pt model with your own voices. Set speed from 0.5× to 3× in 0.5× steps, volume, and CPU or NVIDIA GPU processing; “Preview voice” uses the selected voice, speed and volume. Enabled speech loads when the app starts. Download the module again when switching to GPU.

Listen to final answers or include progress updates; tables are skipped. The speech button in a chat or overlay pins that chat or stops all reading. You can disable automatic switching to another working chat, or use “Read aloud” in a message menu to hear one answer. Available in the Windows app; the model downloads separately from the installer.

![Speech settings: voice, rate, device and automatic chat switching](assets/screenshots/en/speech-settings.png)

## Rules with the Codex assistant

In Settings → Instructions, edit global rules or a project’s AGENTS.md. The Codex assistant changes and organizes rules at your request. Review the proposed changes and select Apply. New rules take effect in new chats.

## Task preparation advisor

Draft a task, attach photos if needed and choose “Suggest for this task” in the model menu. The advisor uses the text and images to suggest GPT-6.1 Sol or GPT-6 Astra, a suitable reasoning effort including Max and Ultra, and clearer wording with questions about missing details.

Apply the model and effort separately from the text. Review and edit the proposed wording, and restore your original text whenever needed.

![Suggested model and reasoning effort](assets/screenshots/en/reasoning-advisor.png)

![Reviewing and editing task wording](assets/screenshots/en/task-wording.png)

## Model, fast mode and message queue

Choose the model, reasoning level and available speed beside the composer, including Ultrafast. In Settings → Models, choose which models appear in the chat menu; unavailable models disappear automatically. Change the current task’s speed beside its status; faster modes use more credits.

![Choosing which models appear in the chat menu](assets/screenshots/en/models-settings.png)

Messages sent during a task wait in a queue. Change their order, text, attachments and settings; Steer sends a message into the current task. The queue survives a restart and works without an open window. If a separate Codex process owns the chat, sending waits until it releases the chat.

## Replies, forwarding and quick commands

Choose Write a reply from a message’s ⋯ menu, or select a passage and press Reply. The quote appears above the composer so you can answer with context.

Forward prepares a message with its attachments in another chat. Choose the chat, add a comment if needed and press Send.

Quick commands send saved replies with one click. Add your own phrases through Manage quick replies. Replies go first in a busy chat’s queue.

In the Windows app, a clipboard photo appears as a thumbnail above the active chat's composer, even before its first message. Insert attaches it to the draft; hide the thumbnail in Settings → Appearance.

![Clipboard photo thumbnail and Insert button in a new chat](assets/screenshots/en/clipboard-new-chat.png)

![Clipboard photo thumbnail switch in Appearance settings](assets/screenshots/en/clipboard-setting.png)

## Review rule changes before applying them

Choose the rules to edit, describe the change and compare the assistant’s proposal with the current text. Apply it when you are ready.

![Project rules and the Codex assistant, with a proposed rule highlighted and Apply and Decline controls](assets/screenshots/en/instructions.png)

## Saved permissions

Choose Always approve in a Computer Use app-access request to approve repeat access to that app in the background. Review and remove saved permissions in Settings → Permissions.

![Confirm once or always approve app access](assets/screenshots/en/approval-remember.png)

![Saved automatic approvals with a Remove button](assets/screenshots/en/auto-approvals.png)

## Plan the next messages

Each queued message has its own model, reasoning level and speed. Edit a waiting message while the current task continues.

![Message queue with different model settings and an open model, reasoning and fast-mode picker](assets/screenshots/en/queue-model.png)

## Keep several tasks in view

Focus mode gives the current conversation more room while keeping running tasks and unread results alongside it. When you reach the end of a reply, all earlier replies in that chat are marked as read too.

![Focus mode in the dark Polar theme with one large conversation and four task cards](assets/screenshots/en/focus-dark.png)

## Open files beside the conversation

Read code with syntax highlighting and line numbers, search within a file, and stay in the same chat. The file menu shows the full path; click it to copy. Photos from attachments and links open in a separate image viewer; Ctrl + mouse wheel zooms the picture, and holding the left mouse button pans the enlarged image.

![TypeScript component open in the file viewer beside its conversation](assets/screenshots/en/code-preview.png)

![File menu showing the full path to copy](assets/screenshots/en/file-path-menu.png)

## Make the workspace yours

Pick separate light and dark palettes, then choose the events, delivery channels and message previews you want.

| Appearance and language | Notification preferences |
| --- | --- |
| [![Appearance settings with English selected and light and dark color palettes](assets/screenshots/en/appearance.png)](assets/screenshots/en/appearance.png) | [![Notification settings with event filters, PC and Web Push channels, and message preview controls](assets/screenshots/en/notifications.png)](assets/screenshots/en/notifications.png) |

## Take your chats with you

The mobile layout keeps conversations, projects and usage limits within reach. Your Windows PC continues to run the tasks.

<p align="center">
  <a href="assets/screenshots/en/mobile-chat.png"><img src="assets/screenshots/en/mobile-chat.png" width="340" alt="Mobile conversation with a completed navigation review and the message composer"></a>
  <a href="assets/screenshots/en/mobile-projects.png"><img src="assets/screenshots/en/mobile-projects.png" width="340" alt="Mobile project list with active tasks, usage limits and settings"></a>
</p>

To reply to a passage, select the text and press Reply.

<p align="center"><a href="assets/screenshots/en/mobile-reply.png"><img src="assets/screenshots/en/mobile-reply.png" width="340" alt="Selected passage in a mobile chat with Reply on the right, aligned with the message field's first line"></a></p>

## Ways to connect

| Option | How to open it |
| --- | --- |
| On this PC | Use the Codex Local app or open `http://127.0.0.1:4317` in a browser; the port is configurable |
| On your network | Open **Settings → Connection → Local network**, copy the PC address and open it on another device |
| Over the internet | Configure an HTTPS domain and reverse proxy to the panel, then enter the address in **Settings → Connection → Domain** |
| As a phone app | Open the HTTPS address in a browser, add the panel to your home screen and enable notifications in settings |

All devices connect to the same panel on your Windows PC: project files and task execution remain there. Keep the computer awake and Codex Local running, including in the tray. Set up the domain, certificate and external routing separately; the panel does not provision them automatically. Regular web access over a local IP works without a domain; PWA installation and push on other devices require HTTPS and browser support.

Usage estimates rely on the counters Codex provides and can include other tasks running in parallel. Codex Resets predictions come from a third-party announcement service and do not guarantee a reset. Requests that specifically require confirmation in Codex open in its desktop app.

## Data and access

The installer contains no other user's accounts, conversations, project files or connection settings. Panel data is created on your PC under `%LOCALAPPDATA%\CodexLocal`; Codex manages its own authentication. The panel contacts GitHub for updates and Codex Resets for public reset announcements. Model requests are processed by the services your Codex connects to.

Web access is protected by the panel's local account. To connect a phone, open **Settings → Connection**. PWA push notifications require configured HTTPS access. Keep your panel password and authentication files private.

## Feedback

[Open an issue](https://github.com/DenisG1302/codex-local/issues/new) with the app version, expected behavior and reproduction steps. Remove personal information from screenshots. Do not attach tokens, session directories or complete logs containing private conversations.

Third-party component license notices are included with the installation. Public availability of the installer does not make the application source code public.
