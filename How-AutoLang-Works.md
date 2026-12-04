# How AutoLang works

One sync, step by step. When something breaks, find the first step that didn't happen.

```
Notion tab                     Service worker                    Backend                       Notion API
──────────                     ──────────────                    ───────                       ──────────
content.js sees a code-block   syncScheduler waits 2 s of
change (MutationObserver)  ──► quiet, one sync per page    ──►  POST /pages/:pageId/sync  ──►  read blocks,
  "code-changed" + URL         at a time                         (session cookie)              update language
                               syncClient sends the request ◄──  { pageId, results: [...] }
                               status.js updates badge/popup
```

## 1. The content script notices a change

`extension/src/content.js` runs in every Notion tab. A `MutationObserver` watches the page, and `isCodeBlockChange` (`src/notionPage.js`) decides whether a change touched an element matching `.notion-code-block`. If so, it sends `{ type: 'code-changed', url }` to the service worker. It also sends one when the page first opens.

> Notion's markup isn't a public API. If Notion renames `.notion-code-block`, nothing gets noticed. `notionPage.js` is the only file that knows Notion's markup.

## 2. The service worker waits for a pause

`src/background.js` takes the page id from the URL (`pageIdFromUrl`; a side peek `?p=` wins over the page behind it) and hands it to `syncScheduler`:

- each change restarts a 2-second timer (`SYNC_DELAY_MS` in `src/config.js`)
- only one sync runs per page at a time; changes during a sync queue exactly one more

## 3. The backend syncs the page

`syncClient` calls `POST {API_URL}/pages/:pageId/sync` with the session cookie. `backend/routes/pages.js`:

1. returns `401` if the session has no Notion token
2. returns `400` if the page id isn't a valid id
3. checks that the page is readable (`pages.retrieve`), so a page not shared with the integration fails here
4. runs `syncPage` (`backend/services/processor.js`) on every code block

For each block, `syncPage` hashes the code text, compares it with what it saw last time (the block-state store), detects the language and decides. The outcomes are listed in [[Sync Statuses]].

## 4. The extension shows the result

`status.js` keeps `{ connection, lastSync }` in `chrome.storage.session` (the service worker can be stopped between events). The badge shows `!` in magenta when you need to connect or the backend can't be reached, and in amber when the last sync failed. Hover the icon to see the reason.

## Where state lives

| What | Local backend | Deployed backend |
|---|---|---|
| Sessions (Notion token) | memory: lost on restart | DynamoDB `autolang-sessions`, 7-day rolling TTL |
| Block states (hash, language, manual flag) | memory: lost on restart | DynamoDB `autolang-block-states` |
| Popup/badge view | `chrome.storage.session` | same |
