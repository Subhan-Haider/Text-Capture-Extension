# Typing.com Full Paragraph Collector

Automatically captures full paragraphs you type on Typing.com lessons and saves them locally for review, export, or sharing.

[![Website](https://img.shields.io/badge/Website-blizflow.online-00AEEF?style=for-the-badge)](https://blizflow.online) [![Support](https://img.shields.io/badge/Support-support%40blizflow.online-blue?style=for-the-badge)](mailto:support@blizflow.online)

[![Download — Chrome](https://img.shields.io/badge/Download%20%E2%86%92-Chrome-FF4136?style=for-the-badge&logo=google-chrome)](https://chromewebstore.google.com/detail/typingcom-full-paragraph/kbkgiaanaffiafoghlapjmekdbojmjmf?hl=en-US&utm_source=ext_sidebar) [![Download — Edge](https://img.shields.io/badge/Download%20%E2%86%92-Edge-0078D6?style=for-the-badge&logo=microsoft-edge)](https://microsoftedge.microsoft.com/addons/detail/kpgpjcpdnadnmhjdanjacjjpakcllhaf)

---

## About

Typing.com Full Paragraph Collector helps you retain the practice material you create on Typing.com by automatically capturing and saving the complete paragraphs you type during lessons. Rather than losing lesson text when a session ends, this extension stores each completed paragraph with useful metadata (timestamp, lesson URL, and title), so you can review progress, analyze errors, or build a personalized practice library over time.

Designed for students, teachers, and lifelong learners, the extension runs quietly in the background with minimal permissions and no disruption to your practice flow. Captures are kept locally by default — nothing is uploaded to external servers unless you explicitly enable a cloud or export feature — preserving your privacy while giving you flexible export options (.txt and .json) for study, sharing, or backup.

The UI is intentionally simple: open the popup to view recent captures, copy one to clipboard, download selections, or export your entire capture history. Developers and power users can customize capture behavior by editing the content script selectors or adjusting storage limits in the options page.

Whether you want to track improvement, save interesting paragraphs for later typing drills, or collect tutor materials, this tiny extension makes it effortless to keep the practice text that typers usually lose at the end of a session.

## Key features

- 📑 Automatically collects complete paragraphs typed in Typing.com lessons
- 💾 Stores captures locally in the browser (no remote upload by default)
- ⚡ Runs in the background without interfering with practice
- 🔁 Export all captures as `.json` (backup/import) or `.txt` (readable)
- 🔒 Minimal permissions — scoped to Typing.com pages where possible
- 🔍 Preview saved captures in the popup or options page
- ✉️ Contact & support: support@blizflow.online

## Quick links

- Website: https://blizflow.online  
- Chrome Web Store: https://chromewebstore.google.com/detail/typingcom-full-paragraph/kbkgiaanaffiafoghlapjmekdbojmjmf?hl=en-US&utm_source=ext_sidebar  
- Microsoft Edge Add-ons: https://microsoftedge.microsoft.com/addons/detail/kpgpjcpdnadnmhjdanjacjjpakcllhaf

---

## How it works (high-level)

1. Content script is injected into Typing.com lesson pages and watches the typing area or listens for lesson completion events.
2. When a paragraph completes (or lesson ends), the content script captures the full paragraph text and sends it to the background/service worker.
3. The background script saves the capture to `chrome.storage.local` (or `browser.storage.local`) along with metadata: timestamp, page title, lesson URL, and source.
4. The popup / options UI reads stored captures and allows copy, download, delete, and export.

## Permissions

The extension requests the minimum necessary permissions:
- storage — save captures locally
- host permissions: https://www.typing.com/* (scoped to Typing.com)
- notifications (optional) — show capture confirmation
- clipboardWrite (optional) — copy from popup on user action

Notes:
- Avoid granting `<all_urls>` if not needed. Use `host_permissions` to restrict to Typing.com.
- Clipboard writes should be performed with a user gesture (popup button) where possible for wider compatibility.

## Installation

From stores:
- Chrome: Click the "Download — Chrome" button above and add to Chrome.
- Edge: Click the "Download — Edge" button above and add to Edge.

Manual / developer install:
1. Clone the repo:
   git clone https://github.com/Subhan-Haider/Text-Capture-Extension.git
2. Open extensions:
   - Chrome: chrome://extensions
   - Edge: edge://extensions
3. Enable "Developer mode".
4. Click "Load unpacked" and select the extension folder.

---

## Usage

- Start a Typing.com lesson and type normally.
- The extension runs in the background and captures paragraph text automatically when a paragraph completes or the lesson ends.
- Open the extension popup to see recent captures, copy a capture, or export them as `.txt` or `.json`.

Export examples:
- Export as text: concatenates paragraphs with separators into a single `.txt` file.
- Export as JSON: writes saved capture objects to a `.json` file for backup/import.

---

## Storage schema

Key: `captures` — an array of capture objects
Each capture object:
- id: string (uuid)
- text: string (full paragraph)
- url: string (lesson URL)
- title: string (page title)
- timestamp: ISO string
- source: "typing.com"

Example:
```json
{
  "captures": [
    {
      "id": "uuid-1234",
      "text": "The quick brown fox jumps over the lazy dog.",
      "url": "https://www.typing.com/student/lesson/...",
      "title": "Typing Lesson – Paragraph 1",
      "timestamp": "2025-12-30T12:00:00Z",
      "source": "typing.com"
    }
  ]
}
```

---

## Developer guide & key snippets

Manifest (example, Manifest V3):
```json
{
  "manifest_version": 3,
  "name": "Typing.com Full Paragraph Collector",
  "version": "1.0.0",
  "description": "Collect and save full paragraphs you type during Typing.com lessons.",
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },
  "permissions": ["storage", "notifications"],
  "host_permissions": ["https://www.typing.com/*"],
  "background": { "service_worker": "background.js" },
  "action": { "default_popup": "popup.html" }
}
```

Minimal content script (detect selection / capture):
```js
// contentScript.js - simplified
function getLessonParagraphText() {
  // Implement logic specific to Typing.com DOM
  // Example (pseudo):
  const lessonArea = document.querySelector('.typing-viewport, .lesson-area');
  if (!lessonArea) return '';
  return lessonArea.innerText.trim();
}

function sendCapture(text) {
  if (!text) return;
  chrome.runtime.sendMessage({ type: 'SAVE_CAPTURE', payload: { text } });
}

// Example: listen for lesson end button or detect DOM changes
const observer = new MutationObserver(() => {
  const text = getLessonParagraphText();
  if (text && text.length > 20) {
    // Add detection for "completed" state in the real integration
    sendCapture(text);
  }
});
observer.observe(document.body, { childList: true, subtree: true });
```

Background (save & optional copy):
```js
// background.js (service worker)
chrome.runtime.onMessage.addListener(async (message) => {
  if (message.type === 'SAVE_CAPTURE') {
    const capture = {
      id: uuidv4(),
      text: message.payload.text,
      url: '', // fill from tabs if needed
      title: '',
      timestamp: new Date().toISOString(),
      source: 'typing.com'
    };
    const { captures = [] } = await chrome.storage.local.get('captures');
    captures.unshift(capture);
    await chrome.storage.local.set({ captures: captures.slice(0, 200) });
    // Optionally notify
    chrome.notifications && chrome.notifications.create({
      type: 'basic',
      iconUrl: 'icons/icon48.png',
      title: 'Paragraph captured',
      message: 'Saved to local captures.'
    });
  }
});

// simple UUID generator
function uuidv4() {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}
```

Download helper:
```js
function downloadPlainText(filename, content) {
  const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}
```

---

## Icons & branding

Place icons in `/icons/`:
- icon16.png (16×16)
- icon48.png (48×48)
- icon128.png (128×128)
- marketing images / screenshots in `/docs/` for store listings

If you prefer vector sources, include SVGs and convert to PNG for store requirements:
- ImageMagick example:
  convert -background transparent icons/icon128.svg -resize 128x128 icons/icon128.png

---

## Privacy & data

- Default: all captures are saved locally to the user's browser using `chrome.storage.local` (or `browser.storage.local`). Nothing is uploaded externally unless the user opts in to a sync or cloud export feature.
- If you add external integrations (optional), present clear consent and document exactly what data is sent.
- For store listings, include a privacy policy URL (e.g., https://blizflow.online/privacy).

---

## Troubleshooting

- No captures:
  - Ensure the extension has host permissions for Typing.com and content scripts are injected.
  - Some lesson views or embedded frames may require different selectors — update the content script to target the correct DOM.
- Clipboard writes fail:
  - Many browsers restrict clipboard writes in background contexts — perform clipboard actions from a popup or in response to a user gesture.
- Keyboard shortcuts conflict:
  - Go to chrome://extensions/shortcuts to reassign.

---

## Contributing

Contributions are welcome. Suggested workflow:
1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`.
3. Open a PR with a clear description and steps to test.

Please keep changes small and include tests or reproduction steps for bug fixes.

---

## Changelog

- 1.0.0 — Initial release: automatic paragraph capture, local storage, basic popup UI.
- (Add future release notes here)

---

## License

MIT — see LICENSE file.

---

## Contact & support

- Website: https://blizflow.online  
- Support email: support@blizflow.online

If you'd like, I can:
- Add screenshots and a demo GIF for the store listing,
- Generate PNG export icons (128/48/16/512) from SVG sources,
- Produce ready-to-use popup.html / popup.js and options UI,
- Create the PR to merge this README into your main branch.