# Clipstack Privacy Policy

**Last updated:** 2026-05-04

Clipstack is a Chrome extension that keeps a local clipboard history. This document explains exactly what data the extension touches and what it does (and does not) do with it.

## Summary

- Clipstack stores your clipboard history **locally on your device only**.
- Clipstack makes **no network requests**. It has no backend server.
- Clipstack contains **no analytics, telemetry, tracking, advertising, or third-party SDKs**.
- Your clips never leave your browser.

## What data Clipstack handles

When you copy or cut text on a web page, Clipstack records:

1. **The copied text** — exactly the text you selected.
2. **The source hostname** — the domain of the page you copied from (e.g. `github.com`). Full URLs, paths, and query strings are not stored.
3. **A timestamp** — when the copy occurred, used to display "just now / 5 min / 2 hr" labels and to order the list.
4. **A pinned flag** — whether you have pinned the clip.
5. **User settings** — your chosen maximum-history size (10 / 20 / 50 / 100) and a one-time flag indicating you have seen the welcome toast.

Clipstack does **not** read or store: passwords from password managers, form values you did not copy, page content you did not select, browsing history, cookies, files, or anything outside an explicit copy/cut event.

## Where the data lives

All data is stored using the browser's `chrome.storage.local` API. This storage is on your device and is not synced to any Google or Anthropic account by Clipstack. The data is readable only by the Clipstack extension and by you (via Chrome's developer tools).

When the history exceeds your configured maximum, the oldest **non-pinned** clip is deleted automatically.

## What Clipstack does not do

- It does not transmit clipboard data over the network.
- It does not contact any server, CDN, or third party.
- It does not include analytics, crash reporting, advertising IDs, or fingerprinting.
- It does not sell, share, or monetize your data in any form.
- It does not read clipboard contents from other applications — only text you actively copy or cut while viewing a web page in Chrome.

## Permissions, and why each is needed

- **`storage`** — to save your clipboard history and settings locally.
- **`clipboardWrite`** — to paste a selected clip back to your clipboard when you click or press Enter on it.
- **`<all_urls>` content script** — required so Clipstack can listen for `copy` and `cut` events on the pages you use. The content script does not read page content; it only reads the text you actively selected at the moment you copied.

## Your control over your data

- Open the extension and click the ☆/★ icon to pin or unpin clips.
- Open Chrome → Extensions → Clipstack → Options to change the history size.
- To erase all stored data, either:
  - Right-click the Clipstack icon → "Remove from Chrome", or
  - Visit `chrome://extensions`, click "Details" on Clipstack, and use "Extension options" / clear storage, or
  - Use Chrome's "Clear browsing data" with site data cleared for extensions.

Uninstalling Clipstack removes all of its local data.

## Children

Clipstack does not knowingly collect data from children. Because the extension collects no data off-device, this is true by design.

## Changes to this policy

If the data practices ever change, this document will be updated and the "Last updated" date at the top will change. Material changes will also be noted in the extension's release notes.

## Contact

Questions about this policy or about Clipstack's data handling: knyshbohdan44@gmail.com
