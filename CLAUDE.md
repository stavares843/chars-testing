# CLAUDE.md

Unicode text test cases (37), usable by hand from a test page or automatically through a Claude Code plugin.

## Layout
- `chars-testing.html`: the test page. It loads its cases with `fetch("skills/unicode-text-test/cases.json")`.
- `skills/unicode-text-test/cases.json`: the cases. Each has `group` (`scripts`, `rtl`, `emoji`, `length` or `invisible`), `title`, `text` and `expect`.
- `skills/unicode-text-test/SKILL.md`: the plugin skill. `commands/text-test.md`: the `/text-test` command.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`: plugin `unicode-text-test`, marketplace `chars-testing`.
- `docs/text-test.gif`: the plugin animation shown in the README.

## Test and deploy
- There is no build, no package manager and no CI workflow.
- GitHub Pages serves the repo root of `main`, so a push to `main` updates https://stavares843.github.io/chars-testing/chars-testing.html.
- The page uses `fetch`, so check it through a local HTTP server, not by opening the file directly.

## Rules
- The page and the plugin read the same `cases.json`. Do not split it into two copies and do not move it without updating the `fetch` path in the page.
- The README states the case count (37) and lists every case by group. Update it when cases change.
- Keep `cases.json` valid JSON.
- Do not remove the README animation (`docs/text-test.gif`) without asking.
