# RTL Adaptive — architecture and rules

Load this only when working on the Chrome extension.

## Missing files (not yet committed)
Repo holds only the UI shell. Needed to function: `manifest.json`, `popup.js`, `content.js`.
- `manifest.json` — permissions, content scripts, popup declaration.
- `popup.js` — renders block list; pick/toggle/rename/delete/export/import.
- `content.js` — element picker, RTL engine, toast display.

## Load / reload
No build. `chrome://extensions` → Developer mode → Load unpacked → this folder.
After any change click ↺ on the extension card.

## Popup (`popup.html` + `popup.css` + `popup.js`)
- Fixed 340px wide.
- Blocks live in `chrome.storage.sync`, keyed by hostname.
- "Pick a block" → `chrome.tabs.sendMessage` to the content script.
- Export/Import: storage → JSON, filtered by selected domains (modal already in `popup.html`).

## Content script (`content.js` + `content.css`)
- Injected on every page, listens for popup messages.
- Picker: `.rtla-hover` outline on `mouseover`; click → unique CSS selector → popup → storage.
- Applies stored selectors on page load/update.
- Toasts: `.rtla-toast` / `.rtla-toast--visible`.

## Transformation rules (preserve exactly; user-facing wording is in README.md)
- `<input>`, `<textarea>`, `contenteditable` — never touched.
- Hebrew text nodes → `direction: rtl` + physically swap arrows `←`↔`→`.
- English runs inside Hebrew → `<span dir="ltr">`.
- Numbers/symbols-only nodes → unchanged.
- Containment: a selector matching an ancestor of a stored block deletes the child block from storage.

## Design tokens (`popup.css` :root)
```
--bg:#f7f2ea --surface:#fffbf4 --surface2:#f0e9de --border:#e3d9c9
--text:#2b2724 --muted:#7a6f61 --accent:#c95e35 --accent-soft:#f3d8cb --danger:#b33a2a
```
Fonts: DM Sans (UI), DM Mono (selectors, hosts) via Google Fonts in `popup.css`.
