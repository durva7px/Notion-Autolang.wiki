# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Magenta `!`, "can't reach the backend" | Local backend not running, or `API_URL` points somewhere unreachable | Start the backend, or check `extension/src/config.js` and `host_permissions` in `manifest.json` |
| Magenta `!`, "connect your Notion workspace" | No session: never connected, 7 days without use, or the local backend restarted | Popup → **Connect Notion** |
| Amber `!`, "last sync failed (…)" | The backend or Notion returned an error | Read the message, then the backend log. See [[Debugging the Backend]]. |
| No badge, but the language never changes | The result is `low_confidence` or `manual`, or the change wasn't noticed | Service worker console. See [[Sync Statuses]] and [[Debugging the Extension]]. |
| Works on one page, not another | That page isn't shared with the integration (Notion returns `404`) | Connect again and tick the page |
| Worked, then stopped after editing the extension | Old content script orphaned | Reload the extension, then the Notion tab |
| A block I set by hand is ignored forever | That's intended: it's marked `manual` | Reset it as described in [[Sync Statuses]] |
| Nothing is noticed on any page | Notion changed its markup (`.notion-code-block`) | Update `src/notionPage.js` |
| Two syncs fighting / double changes | Store copy and unpacked copy both enabled | Turn one off |
| Sign-in tab shows an error | OAuth client id/secret or redirect URI mismatch | Check `backend/.env` against the Notion integration settings |

Not listed? Chase it down, then add a row here and a `Bug: …` page using the [[Bug Write-up Template]].
