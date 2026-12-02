# FileFusion — On-Device Chat, Document, and AI Context Workspaces

**Website:** [https://filefusion.app](https://filefusion.app)  
**Security & Verification:** [https://filefusion.app/security](https://filefusion.app/security) · [Zero-Upload Audit Guide](./docs/ZERO_UPLOAD_VERIFICATION.md)  
**Format Compatibility:** [Supported Export Schemas](./docs/EXPORT_FORMAT_REFERENCE.md)

FileFusion provides private, browser-based workspaces and sidebar extensions to format exported chats, prepare documents for AI assistants, mask sensitive data, and convert AI conversation archives—**100% locally on your device with zero file uploads**.

---

## Live Workspaces on [filefusion.app](https://filefusion.app)

| Workspace | Direct URL | Supported Inputs | Output Formats |
| :--- | :--- | :--- | :--- |
| **Chat to PDF** | [filefusion.app/chat-to-pdf](https://filefusion.app/chat-to-pdf) | WhatsApp, Telegram Desktop, and Slack `.zip`, `.txt`, and `.json` exports | Formatted chat-bubble PDF (photos, emojis, replies, SHA-256 summary) + `Insights as PNG` summary |
| **WhatsApp to PDF** | [filefusion.app/whatsapp-chat-to-pdf](https://filefusion.app/whatsapp-chat-to-pdf) | iPhone (`_chat.txt`) and Android WhatsApp `.zip` (with media) or `.txt` | Printable and downloadable chat-bubble PDF + WhatsApp chat statistics (`Insights as PNG`) |
| **Telegram to PDF** | [filefusion.app/telegram-chat-to-pdf](https://filefusion.app/telegram-chat-to-pdf) | Telegram Desktop `result.json` and zipped export folders (`photos/`) | Printable and downloadable chat-bubble PDF + Telegram chat statistics (`Insights as PNG`) |
| **Slack to PDF** | [filefusion.app/slack-export-to-pdf](https://filefusion.app/slack-export-to-pdf) | Slack workspace/channel `.zip` archives (`users.json` + daily `YYYY-MM-DD.json`) | Chronological PDF with resolved member names + Slack channel activity (`Insights as PNG`) |
| **Files to Markdown** | [filefusion.app/files-to-markdown](https://filefusion.app/files-to-markdown) | `PDF`, Word (`.docx`), Excel (`.xlsx`, `.xls`, `.csv`), `HTML`, code, dropped folders, `.zip` | Combined `.md` (uses 40%–70% fewer AI tokens; auto-splits >450,000 words) |
| **Combine Files for NotebookLM** | [filefusion.app/combine-files-for-notebooklm](https://filefusion.app/combine-files-for-notebooklm) | Multiple PDFs, Word documents, spreadsheets, code folders, and `.zip` archives | NotebookLM-ready `.md` sources with table of contents and 450,000-word part splits |
| **Mask Sensitive Data** | [filefusion.app/ai-data-masker](https://filefusion.app/ai-data-masker) | Pasted text or `PDF`, `.docx`, `.xlsx`, `.csv`, `.md`, `.log`, and `.env` files | Numbered placeholders (`[PERSON_1]`, `[EMAIL_1]`, `[API_KEY_1]`, `[CUSTOM_1]`) + 1-click AI reply restoration |
| **AI Chat Export** | [filefusion.app/ai-chat-export](https://filefusion.app/ai-chat-export) | ChatGPT, Claude, Google Gemini Takeout, xAI Grok, and DeepSeek `.zip` / `.json` / `.html` backups | Formatted PDF, 1 combined `.md`, or `.zip` of separate `.md` files (Obsidian / Notion) |
| **ChatGPT Export to Markdown** | [filefusion.app/chatgpt-export-to-markdown](https://filefusion.app/chatgpt-export-to-markdown) | OpenAI `conversations.json` or `.zip` data export | Clean `.md` (active branch only), `.zip` per conversation, or PDF |
| **Claude Export to Markdown** | [filefusion.app/claude-export-to-markdown](https://filefusion.app/claude-export-to-markdown) | Anthropic Claude `conversations.json` or `.zip` data export | Clean `.md` (with optional extended thinking blocks), `.zip` per chat, or PDF |

---

## Official Browser Sidebar Extensions

Use FileFusion directly alongside ChatGPT, Claude, Gemini, NotebookLM, Perplexity, DeepSeek, or Grok in your browser side panel—with the same 100% on-device processing and zero external network requests:

- **FileFusion: Mask Sensitive Data**
  - [Chrome Web Store](https://chromewebstore.google.com/detail/filefusion-mask-sensitive/mfcdpcjgbkcmnaffkdiebgndppodjfma)
  - [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/filefusion-mask-sensitiv/oflhbndpkgbkccpcmfelcgnohmlkikmd)
  - [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/filefusion-mask-sensitive-data/)
- **FileFusion: Combine Files to Markdown**
  - [Chrome Web Store](https://chromewebstore.google.com/detail/filefusion-combine-files/obafanddnomjioijggcccglhhcknciom)
  - [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/filefusion-combine-files/haamenkdjeblldkbkndgjbpfeiimomgp)
  - [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/filefusion-files-to-markdown/)

---

## Verify Zero File Uploads in 60 Seconds

FileFusion has no backend upload endpoints, cloud storage buckets, or server-side document workers. Anyone can verify this independently:

1. Open any workspace on [filefusion.app](https://filefusion.app).
2. Press `F12` (or right-click → **Inspect**) and open the **Network** tab.
3. Clear the network log—or **turn off Wi-Fi / enable Airplane Mode** completely.
4. Select any `.zip`, `.pdf`, `.docx`, `.xlsx`, or `conversations.json` file and generate your PDF, Markdown bundle, or masked prompt.
5. Confirm **zero outbound network requests** occur while reading, converting, masking, or downloading your files.

See the full audit walkthrough in [docs/ZERO_UPLOAD_VERIFICATION.md](./docs/ZERO_UPLOAD_VERIFICATION.md).

---

## Documentation & Community Support

- **[Zero-Upload Verification Guide](./docs/ZERO_UPLOAD_VERIFICATION.md)** — How to audit network activity, offline PWA behavior, browser storage, and extension permissions.
- **[Export Format Reference](./docs/EXPORT_FORMAT_REFERENCE.md)** — File structures and export steps for WhatsApp, Telegram Desktop, Slack, NotebookLM, ChatGPT, Claude, Google Gemini Takeout, Grok, and DeepSeek.
- **[Changelog](./CHANGELOG.md)** — Public release history across web workspaces and browser extensions.
- **[Security Policy](./SECURITY.md)** — Responsible disclosure instructions (`contact@filefusion.app`).
- **Bug Reports & Format Edge Cases** — Open a ticket in the **Issues** tab if an exported archive uses a new timestamp or schema variant. *(Never attach real private chat transcripts or confidential files to public issues—use a short synthetic snippet instead.)*

---

© FileFusion ([filefusion.app](https://filefusion.app)) · Built by [RohiTech Labs](https://rohitechlabs.com)
