# Zero-Upload Verification Guide

FileFusion ([https://filefusion.app](https://filefusion.app)) processes every chat archive, document, spreadsheet, and masked prompt locally inside your web browser. No selected file or pasted text is transmitted to FileFusion servers or third-party APIs.

This guide explains three ways to verify local-only execution yourself in under two minutes.

---

## Method 1: Inspect Browser Network Traffic (`F12`)

1. Navigate to any workspace on [https://filefusion.app](https://filefusion.app) (for example, [Chat to PDF](https://filefusion.app/chat-to-pdf), [Files to Markdown](https://filefusion.app/files-to-markdown), [Mask data](https://filefusion.app/ai-data-masker), or [AI chat export](https://filefusion.app/ai-chat-export)).
2. Open Developer Tools:
   - **Windows / Linux:** `F12` or `Ctrl + Shift + I`
   - **macOS:** `Cmd + Option + I`
3. Select the **Network** tab and click the **Clear network log** icon (`🚫`).
4. Open a `.zip`, `.pdf`, `.docx`, `.xlsx`, `result.json`, or `conversations.json` file—or paste text into **Mask data**—and click **Download** or **Copy**.
5. Inspect the **Network** waterfall:
   - Outbound `POST` / `PUT` / `Fetch/XHR` file uploads: **`0`**
   - Third-party CDN script fetches during file parsing: **`0`** (all PDF, Word, Excel, and ZIP parsers are bundled locally with the static site).
   - Download URLs begin with `blob:https://filefusion.app/...`, confirming the output file was assembled inside local browser memory.

---

## Method 2: Offline / Airplane Mode Test

FileFusion installs a static offline service worker (`sw.js`) on first load so workspaces continue running with no internet connection:

1. Load [https://filefusion.app](https://filefusion.app) once in Chrome, Edge, Safari, or Firefox.
2. Disconnect Wi-Fi, unplug Ethernet, or switch DevTools → **Network** → **Throttling** to **Offline**.
3. Navigate between workspaces, drop chat `.zip` archives or Office documents, mask sensitive identifiers, and download formatted PDFs or Markdown files completely offline.

---

## Method 3: Browser Storage and Extension Audit

### Web Application Storage Lifecycle

| Storage API | Default State | What Is Stored | When Cleared |
| :--- | :--- | :--- | :--- |
| **In-memory tab state** | Active while open | Loaded file text, parsed messages, and placeholder lookup table | Immediately on **Reset**, reload, or closing the tab |
| **`sessionStorage`** | Temporary handoff only | Local text handoff when clicking **Mask sensitive data** from *Files to Markdown* or *AI chat export* | Deleted immediately as soon as *Mask data* reads it (`consumeLocalHandoff`) |
| **`localStorage`** | **Off by default** | Optional user-saved custom terms list (`ff_saved_custom_terms`) **only** if you explicitly check *Save custom terms in this browser* + UI theme preference | Unchecking *Save custom terms in this browser* immediately deletes the saved list |
| **Cookies** | None | FileFusion sets zero tracking or advertising cookies | Not used |

### Browser Sidebar Extensions (Chrome, Microsoft Edge, and Firefox)

1. Open `chrome://extensions`, `edge://extensions`, or `about:addons` and inspect **FileFusion: Mask Sensitive Data** or **FileFusion: Combine Files to Markdown**.
2. Verify permissions:
   - Uses `sidePanel`, `activeTab`, `scripting`, `contextMenus`, and `storage` (local extension storage only).
   - Zero `host_permissions` (`<all_urls>` is **not** requested)—the extension cannot read web pages in the background and accesses the active tab only when you explicitly trigger an action.
   - Manifest V3 Content Security Policy (`script-src 'self'; object-src 'none'`) blocks remote code execution.
