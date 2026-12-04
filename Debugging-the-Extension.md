# Debugging the extension

## Where the logs are

| Part | How to open its console | What you'll see |
|---|---|---|
| Service worker (`background.js`) | `chrome://extensions` → AutoLang card → **service worker** | `[AutoLang] <pageId> [...]` for changes, `[AutoLang] sync failed for <pageId>: <message>` for errors |
| Content script (`content.js`) | DevTools on the Notion tab → Console, then pick the extension in the context dropdown (top-left, "top") | Errors from the observer or the dynamic import |
| Popup | Right-click the AutoLang icon → **Inspect popup** | Errors while drawing the popup |

The **Network** tab of the service worker's DevTools shows each `POST /pages/:pageId/sync` with its response body. That's the fastest way to see the [[Sync Statuses]].

## Checklist when nothing happens

1. **Is only one copy running?** If you have the Chrome Web Store version and an unpacked copy, turn one off.
2. **Which backend is it calling?** Check `API_URL` in `extension/src/config.js`. Using `localhost:3000` needs the local backend running, and you have to connect again after every restart.
3. **Did you reload after editing?** Click the reload icon on the card, then reload the Notion tab. Tabs that were already open get the content script injected on install or reload (`onInstalled`), but an orphaned old copy stops quietly.
4. **Is the change noticed?** In the Notion tab's console (extension context), run:
   ```js
   document.querySelectorAll('.notion-code-block').length
   ```
   If this is `0` on a page with code blocks, Notion changed its markup. Update `CODE_BLOCK_SELECTOR` in `src/notionPage.js`.
5. **Is the page id right?** `pageIdFromUrl` needs a 32-hex-character id at the end of the path or in `?p=`. Custom domains or new URL shapes can break it, and there's a unit test for each shape in `tests/notionPage.test.js`.
6. **Is the badge showing `!`?** Hover the icon for the reason, and see [[Troubleshooting]].

## Looking at stored state

In the service worker console:

```js
await chrome.storage.session.get(null)   // { status: { connection, lastSync }, authTabId }
```

## Previewing the popup without loading the extension

```powershell
npm run preview:popup --prefix extension
```

Then open <http://localhost:5180/dev/popup-preview.html> to see every popup state at once.

## Tests

```powershell
npm test --prefix extension
```

When you fix a bug, add a failing test first and list it in `backend/tests.md`.
