# Export Format & Schema Reference

This reference documents how to export archives from supported messaging platforms and AI assistants, what files each export contains, and how FileFusion formats them locally on your device.

---

## 1. Messaging Exports → Formatted PDF

### WhatsApp (iOS & Android) — [filefusion.app/whatsapp-chat-to-pdf](https://filefusion.app/whatsapp-chat-to-pdf)
- **How to export:**
  - **iPhone:** Open the chat → tap the contact or group name at the top → **Export Chat** → **Attach Media** (or **Without Media**).
  - **Android:** Open the chat → tap `⋮` → **More** → **Export chat** → **Include media**.
- **Archive contents:**
  - iOS `.zip` contains `_chat.txt` plus numbered media files (`00000012-PHOTO-2026-...jpg`).
  - Android `.zip` contains `WhatsApp Chat with <Name>.txt` plus `IMG-YYYYMMDD-WAXXXX.jpg` / `.webp` attachments.
- **How FileFusion handles it:**
  - Auto-detects 12-hour (`AM/PM`) and 24-hour date formats across regional locales.
  - Matches attached photos, GIFs, and stickers inline inside chronological chat bubbles without unzipping first.
  - Optional **Include archive summary** adds a page-1 summary card with the source filename, **SHA-256 file checksum**, date range, and per-participant message counts.

### Telegram Desktop — [filefusion.app/telegram-chat-to-pdf](https://filefusion.app/telegram-chat-to-pdf)
- **How to export:** Open the conversation in **Telegram Desktop** (Windows, macOS, or Linux) → `⋮` → **Export chat history** → check **Photos** if needed → Format: **Machine-readable JSON** (`result.json`).
- **Archive contents:** Export folder containing `result.json` and a `photos/` subfolder. Compress the folder into a `.zip` file to include inline photos, or select `result.json` directly for text-only transcripts.
- **How FileFusion handles it:** Preserves rich text entities (links, bold/italic, code), reply references (`reply_to_message_id`), sender names, and inline images from `photos/`.

### Slack — [filefusion.app/slack-export-to-pdf](https://filefusion.app/slack-export-to-pdf)
- **How to export:** Slack Desktop / Web → **Workspace Settings** → **Import/Export Data** → **Export** → download the `.zip` archive.
- **Archive contents:** Top-level `users.json` and `channels.json`, plus one subfolder per channel containing daily `YYYY-MM-DD.json` files.
- **How FileFusion handles it:** Resolves raw Slack member IDs (`<@U012AB3CD>`) to real display names using `users.json` and merges daily `YYYY-MM-DD.json` files in chronological order into 1 searchable PDF.

---

## 2. Documents & Folders → Markdown for AI & NotebookLM

### Files to Markdown — [filefusion.app/files-to-markdown](https://filefusion.app/files-to-markdown)
### Combine Files for NotebookLM — [filefusion.app/combine-files-for-notebooklm](https://filefusion.app/combine-files-for-notebooklm)

- **Supported inputs:**
  - **PDF (`.pdf`):** Extracts selectable text page by page and promotes larger typographic titles to Markdown headings (`#`, `##`). Image-only scanned PDFs display a clear OCR notice.
  - **Microsoft Word (`.docx`):** Preserves heading hierarchy, lists, bold/italic formatting, links, and tables.
  - **Excel & CSV (`.xlsx`, `.xls`, `.csv`):** Converts every worksheet into a labeled GitHub-Flavored Markdown table.
  - **HTML, Markdown, Text & Code (`.html`, `.md`, `.txt`, `.json`, `.py`, `.ts`, `.sql`, `.log`, etc.):** Wraps source and configuration files in syntax-labeled fenced code blocks with relative file paths preserved on folder or `.zip` drop.
- **Google NotebookLM source & word limits:**
  - NotebookLM caps each notebook at **50 sources** on the standard tier (`100–600` sources on paid tiers) and **500,000 words** per source.
  - Combining related files into structured Markdown keeps notebooks well under the source cap while preserving clear document boundaries and a table of contents.
  - Whenever a combined bundle exceeds **450,000 words**, FileFusion automatically splits downloads into numbered `.md` parts (`part-1.md`, `part-2.md`, ...) safely inside NotebookLM's per-source limit.

---

## 3. AI Chat Archives → Markdown, Obsidian/Notion ZIP, or PDF

### All Supported Platforms — [filefusion.app/ai-chat-export](https://filefusion.app/ai-chat-export)

| Platform | Dedicated Route | Export Location | File / Schema Detected |
| :--- | :--- | :--- | :--- |
| **ChatGPT (OpenAI)** | [chatgpt-export-to-markdown](https://filefusion.app/chatgpt-export-to-markdown) | *Settings → Data controls → Export data* | `.zip` or `conversations.json` (`mapping` graph reconstructed from `current_node` so discarded regenerations are excluded) |
| **Claude (Anthropic)** | [claude-export-to-markdown](https://filefusion.app/claude-export-to-markdown) | *Settings → Privacy → Export Data* | `.zip` or `conversations.json` (`chat_messages` array with `text`, `thinking`, and `tool_use` content blocks) |
| **Google Gemini** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Google Takeout → My Activity → Gemini Apps* | `.zip`, `MyActivity.json`, or `MyActivity.html` |
| **xAI Grok** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Account Data Export* | `.zip` or `prod-grok-backend.json` (including nested `$date` timestamps) |
| **DeepSeek** | [ai-chat-export](https://filefusion.app/ai-chat-export) | *Settings → Data controls → Export data* | `.zip` or `conversations.json` (including `DeepSeek-R1` `THINK` and `RESPONSE` fragments) |

- **Available outputs:**
  - **Formatted PDF** (single conversation or selected threads)
  - **1 Combined Markdown (`.md`)** (with automatic `>450,000`-word multi-part split for NotebookLM)
  - **Separate Markdown Files (`.zip`)** (one clean `.md` file per conversation with YAML/header metadata for **Obsidian** and **Notion** import)
  - **1-Click Local Handoff to Mask Data** (redact names, emails, or keys before sharing a transcript)
