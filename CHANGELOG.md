# Changelog

All notable updates to [FileFusion](https://filefusion.app), its Windows app, and its browser extensions are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.3.1] - 2026-12-29

### Added
- Published the official [FileFusion Windows app on the Microsoft Store](https://apps.microsoft.com/detail/9NF52D5GXRBC) for Windows 10 and Windows 11 with offline support across `Chat to PDF`, `Files to Markdown`, `Mask data`, and `AI chat export`.

## [2.3.0] - 2026-12-06

### Added
- Expanded automatic detection in `Mask data` (`/ai-data-masker`) and `FileFusion: Mask Sensitive Data` (`v1.1.0`) to cover company and organization names, street addresses, bank account and routing identifiers, government and tax ID numbers, conversational passwords, private keys, and international names and honorifics.
- Upgraded `FileFusion: Mask Sensitive Data` (`v1.1.0`) and `FileFusion: Combine Files to Markdown` (`v1.1.0`) across Chrome, Microsoft Edge, and Firefox with `.vtt` and `.srt` transcript support, folder drag-and-drop, file reordering, multi-part `.md` splits over 450,000 words, masked or restored `.txt` and `.md` downloads, opt-in browser saving for custom terms, and right-click `Add page to Markdown`.

### Changed
- Scoped `Reset` in `Mask data` so clearing `Restore reply` leaves `Mask data` text and placeholder mappings intact.
- Reduced browser extension permissions in `v1.1.0` by removing optional host permissions from both extensions and removing `activeTab` and `scripting` from `FileFusion: Mask Sensitive Data`.

## [2.2.0] - 2026-12-03

### Added
- Google Chat Takeout support in `Chat to PDF` (`/chat-to-pdf`) for converting Takeout `.zip` archives and `messages.json` files, including attached photos and quoted replies, to PDF and `Insights`.
- Discord support in `Chat to PDF` (`/chat-to-pdf`) for converting exported channel or direct message `.json` files and official Discord Data Package `.zip` archives to chronological PDFs and `Insights`.
- Automatic `.vtt` and `.srt` transcript cleaning in `Files to Markdown` (`/files-to-markdown`, `/combine-files-for-notebooklm`, and `/ai-data-masker`) to strip cue numbers, timestamps, styling tags, and repeated caption lines from Zoom, Microsoft Teams, Google Meet, and YouTube transcripts while keeping speaker names intact.

## [2.1.0] - 2026-12-02

### Added
- `Insights` tab across `/chat-to-pdf`, `/whatsapp-chat-to-pdf`, `/telegram-chat-to-pdf`, and `/slack-export-to-pdf` showing message totals, average words per message, active days, longest streak, most active day, peak hours and weekdays, per-person breakdown, `First to message`, `Longest message`, `Top emojis`, most used words, and `Media and links` totals.
- `Hide names` option and `Insights as PNG` download in the `Download` menu alongside `Chat as PDF`.

### Fixed
- Improved `MM/DD/YY` and `DD/MM/YY` date detection, hidden iPhone formatting character cleanup, and `.heic` / `.heif` photo counting in WhatsApp exports.
- Improved local-timezone date grouping, Slack emoji display, and multi-line conversation title wrapping in PDF and PNG downloads.

## [2.0.0] - 2026-11-29

### Added
- `AI chat export` workspace (`/ai-chat-export`, `/chatgpt-export-to-markdown`, `/claude-export-to-markdown`) for viewing, searching, and converting ChatGPT, Claude, Google Gemini Takeout, xAI Grok, and DeepSeek exports into formatted PDF, combined Markdown, or a `.zip` of separate `.md` files for Obsidian and Notion.
- Dedicated `Combine files for NotebookLM` workflow (`/combine-files-for-notebooklm`) with a top document index and automatic 450,000-word multi-part `.md` splits.
- Optional page 1 `Archive summary` card in `Chat to PDF` displaying the source file name, `SHA-256` file checksum, date range, and participant message counts, with unified Download and Print output.
- Folder drag-and-drop, file reordering, word and AI token estimates, and multi-part `.md` splits in `Files to Markdown`.
- Document import (`PDF`, `DOCX`, `XLSX`, `CSV`, `.env`, `.log`), `.txt`/`.md` download, and opt-in browser storage for custom terms in `Mask data`.
- Official `v1.0.2` browser sidebar extensions (`FileFusion: Mask Sensitive Data` and `FileFusion: Combine Files to Markdown`) published on the Chrome Web Store, Microsoft Edge Add-ons, and Mozilla Firefox Add-ons.
