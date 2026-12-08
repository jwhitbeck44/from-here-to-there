# From Here to There (API version)

A planning-coach web tool for ENTP 3000 (UCCS). The page (`docs/`, served by GitHub Pages) calls a small Cloudflare Worker relay (`worker/`), which holds the Anthropic API key and runs the tool's steps on Claude.

- `prompts.js` is the one source for the instructions Claude receives. `node build.mjs` turns it into `worker/src/prompts.gen.js` and builds `docs/index.html` from `index.src.html` and `config.json`.
- The Worker only runs the named steps in `worker/src/index.js`, fills the prompts itself, enforces daily limits and an end date, and keeps counters only. There is no passcode. It does not log or store what students type.
- No secrets live in this repo. The API key and admin token are Worker secrets.
- Tests: `test/mocktest.mjs` (mocks the relay), `test/screens.mjs` (screenshots at 390 and 1280 wide into `_local/`, using the same mock), `test/live-flow.mjs` and `test/post-deploy.ps1` (live, cost money).
- Route filter tags live in `prompts.js` (`TAGS`). `build.mjs` copies the ids and labels into the page, so Claude and the chips use the same list.

## Keep it open longer

The relay answers through the date in `OPEN_THROUGH` (Mountain Time). After that day the page says the tool was open through that date and to email Jim. Students can still copy a prompt into any chatbot.

1. Open `worker/wrangler.jsonc` and change `"OPEN_THROUGH": "2026-12-31"` to the new last day, for example `"2027-01-31"`. Use `""` for no end date.
2. In PowerShell, in the `worker` folder: `npx wrangler deploy`

Only the relay needs the redeploy. The page reads the date from the relay, so nothing needs a push to GitHub. Change the date in the file, not in the Cloudflare dashboard, because the next deploy overwrites a dashboard change. The same two steps change a daily limit (`PER_CODE_DAILY` is calls per connection per day, `GLOBAL_DAILY` is calls per day for everyone).

`set-tools-end-date.ps1` in the ENTP 3000 folder does both steps for this tool and Check Engine in one command.

Do not use `deploy.ps1` for this. It dates from the passcode version and tries to set a passcode secret.
