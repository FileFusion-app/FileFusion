# FileFusion

Browser-based workspaces and sidebar extensions for formatting exported chats as PDF, combining documents into Markdown, masking sensitive text before prompting AI tools, and converting AI chat exports. All file parsing and conversion runs locally in the user's browser without server uploads.

- **Website:** [filefusion.app](https://filefusion.app)
- **Windows app:** [Microsoft Store](https://apps.microsoft.com/detail/9NF52D5GXRBC)
- **Local processing verification:** [docs/ZERO_UPLOAD_VERIFICATION.md](./docs/ZERO_UPLOAD_VERIFICATION.md) · [filefusion.app/security](https://filefusion.app/security)
- **Export format reference:** [docs/EXPORT_FORMAT_REFERENCE.md](./docs/EXPORT_FORMAT_REFERENCE.md)
- **Release notes:** [CHANGELOG.md](./CHANGELOG.md)

## About this repository

This repository hosts the public documentation, supported format reference, local-processing verification guide, release notes, and public issue tracker for [FileFusion](https://filefusion.app), its official Windows app, and its official browser extensions.

## Workspaces

| Workspace | URL | Supported inputs | Outputs |
| :--- | :--- | :--- | :--- |
| **Chat to PDF** | [filefusion.app/chat-to-pdf](https://filefusion.app/chat-to-pdf) | WhatsApp, Telegram Desktop, Slack, Google Chat Takeout, and Discord `.zip`, `.txt`, and `.json` exports | Chronological chat-bubble PDF (photos, replies, color emojis, optional page 1 `SHA-256` archive summary) and `Insights as PNG` chat statistics |
| **WhatsApp to PDF** | [filefusion.app/whatsapp-chat-to-pdf](https://filefusion.app/whatsapp-chat-to-pdf) | iPhone (`_chat.txt`) and Android WhatsApp `.zip` (with media) or `.txt` transcripts | Downloadable and printable PDF with photos inside chat bubbles, plus WhatsApp chat statistics (`Insights as PNG`) |
| **Telegram to PDF** | [filefusion.app/telegram-chat-to-pdf](https://filefusion.app/telegram-chat-to-pdf) | Telegram Desktop `result.json` and zipped export folders containing `photos/` | Downloadable and printable PDF with photos and replies, plus Telegram chat statistics (`Insights as PNG`) |
| **Slack to PDF** | [filefusion.app/slack-export-to-pdf](https://filefusion.app/slack-export-to-pdf) | Slack workspace and channel `.zip` archives (`users.json` and daily `YYYY-MM-DD.json` files) | Chronological PDF with resolved member names, plus Slack channel activity (`Insights as PNG`) |
| **Files to Markdown** | [filefusion.app/files-to-markdown](https://filefusion.app/files-to-markdown) | `PDF`, Word (`.docx`), Excel (`.xlsx`, `.xls`, `.csv`), `.vtt` and `.srt` transcripts, `HTML`, text, code files, folders, and `.zip` archives | Combined `.md` file with cleaned transcripts, word and token counts, file reordering, and automatic 450,000-word multi-part splits |
| **Combine files for NotebookLM** | [filefusion.app/combine-files-for-notebooklm](https://filefusion.app/combine-files-for-notebooklm) | Multiple PDFs, Word documents, spreadsheets, `.vtt` and `.srt` meeting transcripts, code folders, and `.zip` archives | Structured `.md` sources with table of contents and automatic 450,000-word splits for Google NotebookLM limits |
| **Mask data** | [filefusion.app/ai-data-masker](https://filefusion.app/ai-data-masker) | Pasted text or `PDF`, `.docx`, `.xlsx`, `.csv`, `.md`, `.log`, and `.env` files | Reversible numbered placeholders (`[PERSON_1]`, `[EMAIL_1]`, `[API_KEY_1]`, `[CUSTOM_1]`) with reply restoration and `.txt`/`.md` download |
| **AI chat export** | [filefusion.app/ai-chat-export](https://filefusion.app/ai-chat-export) | ChatGPT, Claude, Google Gemini Takeout, xAI Grok, and DeepSeek `.zip`, `.json`, and `.html` exports | Formatted PDF, combined `.md`, or `.zip` of separate `.md` files for Obsidian and Notion |
| **ChatGPT to Markdown** | [filefusion.app/chatgpt-export-to-markdown](https://filefusion.app/chatgpt-export-to-markdown) | OpenAI ChatGPT `.zip` archives and `conversations.json` backups | Clean `.md`, per-thread `.zip`, or PDF |
| **Claude to Markdown** | [filefusion.app/claude-export-to-markdown](https://filefusion.app/claude-export-to-markdown) | Anthropic Claude `.zip` archives and `conversations.json` backups | Clean `.md` (with optional extended thinking blocks), per-thread `.zip`, or PDF |

## Windows app and browser extensions

Install the official Windows 10 and Windows 11 desktop app from the [Microsoft Store](https://apps.microsoft.com/detail/9NF52D5GXRBC) for offline desktop access across all 4 workspaces.

Official sidebar extensions run locally alongside your AI chat and access the active tab only when you click an extension action, with no background page reading.

| Extension | Chrome | Microsoft Edge | Firefox |
| :--- | :--- | :--- | :--- |
| **FileFusion: Mask Sensitive Data** | [Chrome Web Store](https://chromewebstore.google.com/detail/filefusion-mask-sensitive/mfcdpcjgbkcmnaffkdiebgndppodjfma) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/filefusion-mask-sensitiv/oflhbndpkgbkccpcmfelcgnohmlkikmd) | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/filefusion-mask-sensitive-data/) |
| **FileFusion: Combine Files to Markdown** | [Chrome Web Store](https://chromewebstore.google.com/detail/filefusion-combine-files/obafanddnomjioijggcccglhhcknciom) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/filefusion-combine-files/haamenkdjeblldkbkndgjbpfeiimomgp) | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/filefusion-files-to-markdown/) |

## Verify local processing

FileFusion has no backend upload endpoints or server-side document workers. To verify local-only execution:

1. Open any workspace on [filefusion.app](https://filefusion.app).
2. Open Developer Tools (`F12`) and switch to the **Network** panel.
3. Clear the network log or disconnect from the internet (offline mode is supported via the static service worker).
4. Select a `.zip`, `.pdf`, `.docx`, `.xlsx`, `result.json`, or `conversations.json` file, run a conversion, and confirm zero outbound upload requests occur.

See [docs/ZERO_UPLOAD_VERIFICATION.md](./docs/ZERO_UPLOAD_VERIFICATION.md) for the full browser storage, service worker, and extension permission audit steps.

## Documentation and support

- [Export Format Reference](./docs/EXPORT_FORMAT_REFERENCE.md): Export instructions and supported file formats across messaging apps, documents, transcripts, and AI chat backups.
- [Zero-Upload Verification Guide](./docs/ZERO_UPLOAD_VERIFICATION.md): Steps to audit network traffic, offline PWA behavior, browser storage lifecycle, and extension permissions.
- [Changelog](./CHANGELOG.md): Versioned release history across web workspaces and browser extensions.
- [Contributing](./CONTRIBUTING.md): How to report export format edge cases with redacted sample snippets or submit documentation updates.
- [Security Policy](./SECURITY.md): Private vulnerability disclosure instructions (`contact@filefusion.app`).
- [License](./LICENSE): Documentation license (`CC BY 4.0`) and software copyright notice.

---

Copyright (c) 2026 [RohiTech Labs](https://rohitechlabs.com)
