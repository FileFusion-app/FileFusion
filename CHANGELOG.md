# Changelog

All notable updates to [FileFusion](https://filefusion.app) and its browser extensions are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-12-03

### Added
- Auto-detection for **Google Chat Takeout** (`.zip` archives with `messages.json`, `group_info.json`, and attached photos, plus standalone `messages.json`) inside `/chat-to-pdf` with full `Chat as PDF` and `Insights` support.
- Auto-detection for **Discord** exports (standard channel/DM `.json` exports and official Discord Data Package `.zip` / `messages.json` archives) inside `/chat-to-pdf` with chronological sorting, reply quotes, reactions, and `Insights` support.
- Automatic **`.vtt` and `.srt` transcript cleaning** inside `/files-to-markdown`, `/combine-files-for-notebooklm`, and `/ai-data-masker`, stripping cue numbers, timestamps, styling tags, and repeated rolling caption lines from Zoom, Microsoft Teams, Google Meet, and YouTube captions while keeping speaker names intact.

### Changed
- Converted below-the-fold card scroll animations to transform-only GPU motion and hero mini-tabs to GPU `opacity`-only transitions, achieving `100 / 100 / 100 / 100` PageSpeed Insights scores across Mobile and Desktop.

## [2.1.0] - 2026-12-02

### Added
- `Insights` tab across `/chat-to-pdf`, `/whatsapp-chat-to-pdf`, `/telegram-chat-to-pdf`, and `/slack-export-to-pdf` showing message totals, words on average, active days, longest streak, most active day, peak time, `People` breakdown (1-to-1 split comparison and Top-10 group grid with expandable list), hourly and weekday charts, `First to message`, `Longest message`, `Top emojis`, top 5 words across Unicode scripts, and `Media and links` totals.
- `Hide names` option and `Insights as PNG` export in the `Download` menu alongside `Chat as PDF`.

### Changed
- WhatsApp parser now detects `MM/DD/YY` and `DD/MM/YY` date order across the full file, strips iPhone directional control marks (`\u200e`), and classifies `.heic` and `.heif` attachments as photos.
- Telegram and Slack parsers now normalize message dates to local calendar days, convert Slack `:shortcode:` emoji tokens, and wrap long conversation titles across multiple lines in PDF and PNG exports.

## [2.0.0] - 2026-11-29

### Added
- `AI chat export` workspace (`/ai-chat-export`, `/chatgpt-export-to-markdown`, `/claude-export-to-markdown`) for viewing, searching, and converting ChatGPT, Claude, Google Gemini Takeout, xAI Grok, and DeepSeek exports into formatted PDF, combined Markdown, or a `.zip` of separate `.md` files for Obsidian and Notion.
- Dedicated `Combine files for NotebookLM` workflow (`/combine-files-for-notebooklm`) with a top document index and automatic 450,000-word multi-part `.md` splits.
- Optional page 1 `Archive summary` card in `Chat to PDF` displaying the source file name, `SHA-256` file checksum, date range, and participant message counts, with unified Download and Print output.
- Folder drag-and-drop, file reordering, word and AI token estimates, and multi-part `.md` splits in `Files to Markdown`.
- Document import (`PDF`, `DOCX`, `XLSX`, `CSV`, `.env`, `.log`), `.txt`/`.md` download, and opt-in browser storage for custom terms in `Mask data`.
- Official `v1.0.2` browser sidebar extensions (`FileFusion: Mask Sensitive Data` and `FileFusion: Combine Files to Markdown`) published on the Chrome Web Store, Microsoft Edge Add-ons, and Mozilla Firefox Add-ons.
