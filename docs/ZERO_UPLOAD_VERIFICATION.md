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
   - Download URLs begin with `blob:https://filefusion.app/...`, confirming the output file was assembled directly on your device.

---

## Method 2: Offline / Airplane Mode Test

FileFusion installs a static offline service worker (`sw.js`) on first load so workspaces continue running with no internet connection:

1. Load [https://filefusion.app](https://filefusion.app) once in Chrome, Edge, Safari, or Firefox, or open the official [FileFusion Windows app](https://apps.microsoft.com/detail/9NF52D5GXRBC).
2. Disconnect Wi-Fi, unplug Ethernet, or switch DevTools → **Network** → **Throttling** to **Offline**.
3. Navigate between workspaces, drop chat `.zip` archives or Office documents, mask sensitive identifiers, and download formatted PDFs or Markdown files completely offline.

---

## Method 3: Browser Storage and Extension Audit

### Web Application Storage Lifecycle

| Storage API | Default State | What Is Stored | When Cleared |
| :--- | :--- | :--- | :--- |
| **In-memory tab state** | Active while open | Loaded file text, parsed messages, and placeholder lookup table | Immediately on **Reset**, reload, or closing the tab |
| **`sessionStorage`** | Temporary transfer only | Holds text momentarily when sending output from *Files to Markdown* or *AI chat export* to *Mask data* | Cleared immediately as soon as *Mask data* opens it |
| **`localStorage`** | **Off by default** | UI theme preference, plus your custom terms list **only** if you turn on *Save custom terms in this browser* | Turning off *Save custom terms in this browser* deletes the saved list immediately |
| **Cookies** | None | FileFusion sets zero tracking or advertising cookies | Not used |

### Browser Sidebar Extensions (Chrome, Microsoft Edge, and Firefox)

1. Open `chrome://extensions`, `edge://extensions`, or `about:addons` and inspect **FileFusion: Mask Sensitive Data** or **FileFusion: Combine Files to Markdown**.
2. Verify permissions:
   - **FileFusion: Mask Sensitive Data** uses only `sidePanel` (or Firefox `sidebar_action`), `contextMenus`, and `storage` (local extension storage only), with zero `activeTab`, `scripting`, or webpage host permissions.
   - **FileFusion: Combine Files to Markdown** uses `sidePanel` (or Firefox `sidebar_action`), `activeTab`, `scripting`, `contextMenus`, and `storage`, accessing the active tab only when you click **Add current tab** or choose **Add page to Markdown** from your right-click menu.
   - Zero `host_permissions` (`<all_urls>` is **not** requested)—neither extension can read web pages in the background.
   - Manifest V3 Content Security Policy (`script-src 'self'; object-src 'self';`) blocks remote code execution.
