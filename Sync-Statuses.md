# Sync statuses

`POST /pages/:pageId/sync` returns `{ pageId, results }`, with one result per code block on the page. The service worker logs every result that isn't `unchanged` as `[AutoLang] <pageId> [...]`.

| `status` | Meaning | Changes on the next sync? |
|---|---|---|
| `updated` | The language was set in Notion. | Only if the code is edited again. |
| `already_correct` | The block already had the detected language. | Only if the code is edited. |
| `unchanged` | Same code text as last time (same hash), so nothing was done. | Only if the code is edited. |
| `low_confidence` | Detection found nothing, or its `confidence` was below `CONFIDENCE_THRESHOLD` (default `0.4`). The block was left alone. | Yes, once more code is written. |
| `manual` | The block's language differs from the one AutoLang last saw, so the user picked it by hand. **AutoLang never touches this block again.** | No. |
| `failed` | Notion refused the update (see `error`). Nothing was saved. | Yes, it's retried. |

## Gotchas

- **`manual` is permanent.** Any language change that AutoLang didn't make counts as the user's choice, including one made in another tab while a sync was in flight. To reset a block locally, restart the backend (block states are in memory). On the deployed backend, delete the block's item in `autolang-block-states`.
- **Only the code text is hashed**, so AutoLang's own language change doesn't count as an edit and can't trigger a loop.
- **Short snippets are often `low_confidence`.** That's expected: the threshold hasn't been tuned. To compare detectors on real snippets, run `npm run compare-detectors --prefix backend`.
