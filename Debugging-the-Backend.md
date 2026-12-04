# Debugging the backend

## Run it locally

```powershell
npm run dev --prefix backend
```

This runs `node --watch server.js` on <http://localhost:3000> and restarts on every save. **Every restart forgets sessions and block states**, so connect again from the popup afterwards.

Check it's up: <http://localhost:3000/health> should return `{ "status": "ok" }`.

## Reading errors

The backend logs to the console (locally) or CloudWatch (Lambda):

| Log line | From | Usually means |
|---|---|---|
| `Failed to sync page: <message>` | `routes/pages.js` | Notion API error. The HTTP status is passed through, e.g. `404` when the page isn't shared with the integration. |
| `Notion OAuth failed: <status> <code>` | `routes/auth.js` | Wrong client id/secret, or a redirect URI that doesn't match the integration's. |
| `OAuth callback error: <message>` | `routes/auth.js` | Network or session problem during sign-in. |

Response codes from `POST /pages/:pageId/sync`:

- `401 Connect your Notion workspace first.`: no session, or it expired (7 days without use) or the local backend restarted
- `400 Invalid page id`: the extension sent something that isn't a page id, so check `pageIdFromUrl`
- `404` / `403` from Notion: the page isn't shared with the integration. Connect again and tick that page.
- `200` with results: see [[Sync Statuses]]

## Calling the API without the extension

The session cookie is `autolang.sid` (`backend/routes/auth.js`). Open <http://localhost:3000/health> in the same Chrome profile, then DevTools → Application → Cookies → `localhost:3000`, copy its value, and run:

```powershell
curl.exe -X POST http://localhost:3000/pages/<page-id>/sync -H "Cookie: autolang.sid=<value>"
```

To test detection alone (the playground's endpoint, 60 requests a minute per visitor):

```powershell
curl.exe -X POST http://localhost:3000/detect -H "Content-Type: application/json" -d '{\"code\":\"def f(x):\n    return x\"}'
```

## Deployed backend (AWS Lambda)

- Region `ap-southeast-2`. Logs are in the function's **CloudWatch** log group.
- `GET <api-url>/health` checks it's alive.
- Sessions are in DynamoDB `autolang-sessions`, and block states in `autolang-block-states` (key `blockId`). To reset a block stuck on `manual`, delete its item.
- Redeploy with `npm run package:lambda --prefix backend`, then upload `backend/dist/autolang-backend.zip` in the console.

## Tests

```powershell
npm test --prefix backend
```

`tests/fake-notion.js` and `tests/fake-dynamodb.js` let you reproduce most bugs without real services. Write the failing test there first, and add it to `backend/tests.md`.
