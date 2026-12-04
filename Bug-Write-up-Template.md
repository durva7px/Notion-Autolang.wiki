# Bug write-up template

Copy this into a new page named `Bug: <short title>` (for example `Bug: Side peek syncs the wrong page`), then link it from [[Home]].

```markdown
# Bug: <short title>

**Status:** investigating | fixed in <commit/PR link> | won't fix
**Part:** extension | backend | website
**Found:** YYYY-MM-DD

## Symptom
What the user sees. Include the badge/popup text and any `[AutoLang] …` log line.

## Reproduce
1. …
2. …
Expected: …
Actual: …

## Investigation
What you checked, in order, and what each check showed, including dead ends.
Logs, sync responses and screenshots go here.

## Root cause
One or two sentences: the actual reason, pointing at the file and line.

## Fix
What changed and why. Link the failing test that was written first
and its entry in backend/tests.md.

## Lessons
Anything worth adding to [[Troubleshooting]] or the debugging guides.
```
