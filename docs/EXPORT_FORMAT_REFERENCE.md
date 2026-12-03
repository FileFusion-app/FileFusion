# Export Format and Schema Reference

This reference documents how to export archives from supported messaging platforms and AI assistants, what files each export contains, and how [FileFusion](https://filefusion.app) formats them locally in your browser.

---

## 1. Messaging Exports to PDF and Chat Statistics

### WhatsApp (iOS and Android): [filefusion.app/whatsapp-chat-to-pdf](https://filefusion.app/whatsapp-chat-to-pdf)
- **How to export:**
  - **iPhone:** Open the chat → tap the contact or group name at the top → **Export Chat** → **Attach Media** (or **Without Media**).
  - **Android:** Open the chat → tap `⋮` → **More** → **Export chat** → **Include media**.
- **Archive contents:**
  - iOS `.zip` contains `_chat.txt` plus numbered media files (`00000012-PHOTO-2026-...jpg`, `.heic`, `.heif`).
  - Android `.zip` contains `WhatsApp Chat with <Name>.txt` plus `IMG-YYYYMMDD-WAXXXX.jpg` and `.webp` attachments.
- **How FileFusion handles it:**
  - Automatically detects `MM/DD/YY`, `DD/MM/YY`, 12-hour (`AM/PM`), and 24-hour date formats across locales.
  - Matches attached photos, GIFs, stickers, and video previews to their messages inside chronological chat bubbles without unzipping first.
  - Optional **Include archive summary** adds a page 1 summary card with the source file name, **SHA-256 file checksum**, date range, and per-participant message counts.
  - Built-in **Insights** tab computes messages per person, daily streaks, peak hours, top emojis, most used words, and media totals, with a **Hide names** option and **Insights as PNG** download.

### Telegram Desktop: [filefusion.app/telegram-chat-to-pdf](https://filefusion.app/telegram-chat-to-pdf)
- **How to export:** Open the conversation in **Telegram Desktop** (Windows, macOS, or Linux) → `⋮` → **Export chat history** → check **Photos** if needed → Format: **Machine-readable JSON** (`result.json`).
- **Archive contents:** Export folder containing `result.json` and a `photos/` subfolder. Compress the folder into a `.zip` file to include photos, or select `result.json` directly for text-only transcripts.
- **How FileFusion handles it:** Preserves rich text entities (links, bold, italic, code), reply references (`reply_to_message_id`), sender names, and photos from `photos/` inside chat bubbles, and computes Telegram chat statistics in the **Insights** tab.

### Slack: [filefusion.app/slack-export-to-pdf](https://filefusion.app/slack-export-to-pdf)
- **How to export:** Slack Desktop or Web → **Workspace Settings** → **Import/Export Data** → **Export** → download the `.zip` archive.
- **Archive contents:** Top-level `users.json` and `channels.json`, plus one subfolder per channel containing daily `YYYY-MM-DD.json` files.
- **How FileFusion handles it:** Resolves raw Slack member IDs (`<@U012AB3CD>`) to display names using `users.json`, converts Slack `:shortcode:` emoji tokens, merges daily `YYYY-MM-DD.json` files in chronological order into 1 searchable PDF, and computes channel activity in the **Insights** tab.

### Google Chat Takeout: [filefusion.app/chat-to-pdf](https://filefusion.app/chat-to-pdf)
- **How to export:** Open [takeout.google.com](https://takeout.google.com) → click **Deselect all** → select **Google Chat** → download the `.zip` archive.
- **Archive contents:** `Google Chat/Groups/<Space or DM>/messages.json`, `group_info.json`, and sibling media attachments referenced by `export_name`.
- **How FileFusion handles it:** Auto-detects Google Takeout `.zip` archives and standalone `messages.json` files, normalizes both ISO 8601 and legacy Takeout UTC timestamps, keeps sender names, `quoted_message_metadata` replies, and attached photos in place, and computes chat statistics in the **Insights** tab.

### Discord: [filefusion.app/chat-to-pdf](https://filefusion.app/chat-to-pdf)
- **How to export:** Request your official **Discord Data Package** under *User Settings → Privacy and Safety → Request all of my Data*, or export channel JSON logs directly.
- **Archive contents:** Official Data Package `.zip` archives contain `account/user.json`, `messages/index.json`, and per-channel `channel.json` + `messages.json` (`ID`, `Timestamp`, `Contents`, `Attachments`). Standard channel `.json` exports contain `{ guild, channel, messages }` objects with authors, replies, reactions, and attachments.
- **How FileFusion handles it:** Auto-detects both schemas, sorts messages into chronological order, resolves mentions and custom emoji tags, preserves replies, reactions, and attached images, and computes chat statistics in the **Insights** tab.

---

## 2. Documents and Folders to Markdown for AI and NotebookLM

### Files to Markdown: [filefusion.app/files-to-markdown](https://filefusion.app/files-to-markdown)
### Combine files for NotebookLM: [filefusion.app/combine-files-for-notebooklm](https://filefusion.app/combine-files-for-notebooklm)

- **Supported inputs:**
  - **PDF (`.pdf`):** Extracts selectable text page by page and promotes larger typographic titles to Markdown headings (`#`, `##`). Image-only scanned PDFs display a notice.
  - **Microsoft Word (`.docx`):** Preserves heading hierarchy, lists, bold and italic formatting, links, and tables.
  - **Excel and CSV (`.xlsx`, `.xls`, `.csv`, `.tsv`):** Converts every worksheet into a labeled GitHub-Flavored Markdown table.
  - **Meeting and Video Transcripts (`.vtt`, `.srt`):** Removes `WEBVTT` headers, cue numbers, millisecond timestamps, styling tags, and repeated rolling caption lines from Zoom, Microsoft Teams, Google Meet, and YouTube transcripts while keeping speaker names intact in clean Markdown paragraphs.
  - **HTML, Markdown, Text, and Code (`.html`, `.md`, `.txt`, `.json`, `.yaml`, `.xml`, `.py`, `.ts`, `.js`, `.sql`, `.log`, `.env`):** Wraps source and configuration files in syntax-labeled fenced code blocks with relative file paths preserved on folder or `.zip` drop.
- **Google NotebookLM source and word limits:**
  - NotebookLM caps each notebook at **50 sources** on the standard tier (`100` to `600` sources on paid tiers) and **500,000 words** per source.
  - Combining related files into structured Markdown keeps notebooks within the source cap while preserving clear document boundaries and a top table of contents.
  - Whenever a combined bundle exceeds **450,000 words**, FileFusion automatically splits downloads into numbered `.md` parts (`part-1.md`, `part-2.md`, ...) inside NotebookLM's per-source limit.

---

## 3. AI Chat Archives to Markdown, Obsidian or Notion ZIP, and PDF

### All Supported Platforms: [filefusion.app/ai-chat-export](https://filefusion.app/ai-chat-export)

| Platform | Dedicated route | Export location | File and schema detected |
| :--- | :--- | :--- | :--- |
| **ChatGPT (OpenAI)** | [chatgpt-export-to-markdown](https://filefusion.app/chatgpt-export-to-markdown) | *Settings → Data controls → Export data* | `.zip` or `conversations.json` (`mapping` graph reconstructed from `current_node` so discarded regenerations are excluded) |
| **Claude (Anthropic)** | [claude-export-to-markdown](https://filefusion.app/claude-export-to-markdown) | *Settings → Privacy → Export Data* | `.zip` or `conversations.json` (`chat_messages` array with `text`, `thinking`, and `tool_use` content blocks) |
| **Google Gemini** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Google Takeout → My Activity → Gemini Apps* | `.zip`, `MyActivity.json`, or `MyActivity.html` |
| **xAI Grok** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Account Data Export* | `.zip` or `prod-grok-backend.json` (including nested `$date` timestamps) |
| **DeepSeek** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Settings → Data controls → Export data* | `.zip` or `conversations.json` (including `DeepSeek-R1` `THINK` and `RESPONSE` fragments) |

- **Available outputs:**
  - **Formatted PDF** (single conversation or selected threads)
  - **1 Combined Markdown (`.md`)** (with automatic `>450,000`-word multi-part split for NotebookLM)
  - **Separate Markdown Files (`.zip`)** (1 clean `.md` file per conversation with metadata headers for **Obsidian** and **Notion** import)
  - **Local handoff to Mask data** (replace names, emails, or API keys before sharing a transcript)
