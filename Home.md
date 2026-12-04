# Notion AutoLang wiki

Notes for working on AutoLang: how a sync travels from Notion to the backend and back, where to look when it doesn't, and write-ups of bugs we've chased.

The [README](https://github.com/durva7px/Notion-Autolang#readme) covers installing and running AutoLang from source. This wiki picks up where it stops.

## Start here

- [[How AutoLang Works]]: the path of one sync, from a keystroke in Notion to the language changing
- [[Troubleshooting]]: symptom → likely cause → fix
- [[Debugging the Extension]]: service worker logs, the content script, the badge
- [[Debugging the Backend]]: running locally, reading a sync response, Lambda and CloudWatch
- [[Sync Statuses]]: what each `status` in a sync response means

## Bug write-ups

Each investigation gets its own page, named `Bug: <short title>`, using the [[Bug Write-up Template]].

- _None yet._
