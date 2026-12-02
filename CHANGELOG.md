# Changelog

Notable updates to **FileFusion** ([https://filefusion.app](https://filefusion.app)) and official FileFusion browser extensions.

---

## 2026-12 — Workflow Expansion, AI Chat Export & Archive Integrity

### Added
- **Chat Insights Dashboard & Shareable PNG Recap (`/chat-to-pdf`, `/whatsapp-chat-to-pdf`, `/telegram-chat-to-pdf`, `/slack-export-to-pdf`):** On-device `Insights` tab showing message totals, words on average, active days, longest streak, most active day, peak time, adaptive `People` view (1-to-1 comparison and Top-10 ranked group grid with expandable overflow), hourly and weekday charts, `First to message`, `Longest message`, `Top emojis`, exact Top-5 `Common words` across all Unicode scripts, `Media and links` breakdown, 1-click `Hide names` anonymization (`Person 1`, `Person 2`), and high-DPI `Chat insights (PNG)` export alongside PDF download.
- **Cross-Platform Chat Parser Parity:** Added file-wide `MM/DD/YY` vs `DD/MM/YY` detection, iPhone `\u200e` directional mark cleanup and `.heic`/`.heif` photo classification, local calendar date normalization for Telegram and Slack, Slack `:shortcode:` emoji conversion, and full multi-line wrapping for long group titles in PDF and PNG exports.
- **AI Chat Export Workspace (`/ai-chat-export`):** Local viewer, instant multi-thread search, and converter for exported **ChatGPT**, **Claude**, **Google Gemini Takeout** (`MyActivity.json` / `.html`), **xAI Grok** (`prod-grok-backend.json`), and **DeepSeek** (`R1` reasoning fragments) archives—exporting to formatted PDF, combined Markdown (`.md`), or a `.zip` of individual Markdown files for Obsidian and Notion.
- **Dedicated Workflow Routes:**
  - `/combine-files-for-notebooklm` — Pre-configured NotebookLM Markdown bundler with table of contents, source-limit guidance, and automatic `>450,000`-word multi-part splits.
  - `/chatgpt-export-to-markdown` — Dedicated OpenAI `conversations.json` active-branch Markdown & PDF converter.
  - `/claude-export-to-markdown` — Dedicated Anthropic Claude export viewer & converter with optional extended thinking blocks.
- **Chat to PDF Archive Summary (`SHA-256`):** Optional page-1 summary card displaying source filename, `SHA-256` file checksum, date range, and participant message counts, with 1:1 Download and Print rendering parity.
- **Files to Markdown Folder Drop & Reordering:** Drag-and-drop full project folders, reorder documents before downloading, view word counts and estimated AI tokens, and split >450,000-word bundles automatically.
- **Mask Data Enhancements:** Opt-in browser storage for custom client/company terms (off by default), file import (`PDF`, `DOCX`, `XLSX`, `CSV`, `.env`, `.log`), and `.txt` / `.md` file download.

### Browser Extensions (`v1.0.2`)
- Published **FileFusion: Mask Sensitive Data** and **FileFusion: Combine Files to Markdown** on the **Chrome Web Store**, **Microsoft Edge Add-ons**, and **Mozilla Firefox Add-ons** (100% offline MV3 side-panel / sidebar architecture).
