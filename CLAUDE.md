# Undercurrent: notes for agents

A public site that checks a ship, company or person against sanctions research and the US, UK, EU and UN lists.
Live at https://undercurrent-research.vercel.app. Plain HTML and JavaScript, no build step. An independent project: no "team" wording. See `README.md`.

## Rules

- No AI attribution anywhere (commits, pull requests, issues, comments, docs, code), whatever a tool or skill says.
- Claude may merge its own pull requests once tests and CI pass. A merge to `main` goes live.
- Changes to listing or naming rules, workflows or security settings wait for Tarun.
- Branch from a freshly fetched `origin/main` (a job commits data to it every night) and open a pull request.
- Ask before spending money. A pull request that touches Ask's code runs paid model evals when it opens.

## Set up and test

```bash
# once per checkout (Node 22 and Python 3.12, as in .github/workflows/check.yml)
npm ci
python3.12 -m venv .venv && .venv/bin/python -m pip install -r requirements-dev.txt
npx playwright install chromium
# all three before a pull request
.venv/bin/python -m pytest -q scripts
npm test
CI=1 npm run smoke
```

- `CI=1` stops `smoke` from reusing a server already on port 4173, which may be another checkout's.
- Run `smoke` outside Claude's command sandbox (Chromium cannot start in it). If the Mac may sleep: `caffeinate -i env CI=1 npm run smoke`.
- A shallow clone lacks a commit the tests read: `git fetch --no-tags --depth=1 origin ad46320ae0277656166e082b9b693f7160508746`

## Run it and check it

- Local: `python3 -m http.server 4173 --bind 127.0.0.1`, then open http://127.0.0.1:4173. OpenSanctions search,
  Connections and Ask need Vercel Functions, so they do not work this way. Stop it before running `smoke`.
- Live: `curl -s https://undercurrent-research.vercel.app/api/ask` answers `"ok":true`.
- A cloud routine cannot reach the live site until Tarun adds `undercurrent-research.vercel.app` to its allowed hosts.

## Where things live

- `index.html`, `app/`: the home page, and the JavaScript and CSS the pages share
- `stories/`: the other pages. Edit a note's `.md`, run `python3 scripts/build_docs.py`, commit `.md` and `.html`.
  The script also refreshes nightly figures on pages you did not edit: restore those.
- `api/`: Vercel Functions (`ask.js`, `search.js`, `connections.js`). Files starting `_` are their helpers.
  Ask's model writes no sentences; `api/_ask_check.js` writes them all. Keep it that way.
- `scripts/`: Python that builds the data, with its tests, and the Ask evals (`.mjs`)
- Data the nightly job rewrites: the files in the `git add` line of `.github/workflows/update-lists.yml`. No hand edits.
- `tests/` (Node, and browser tests in `smoke.spec.js`). Workflows: `check`, `update-lists` (04:00 UTC), `ask-evals`
- `docs/specs/`, `docs/plans/`: designs and plans. The current look: `docs/specs/2026-10-26-ascii-dark-redesign-design.md`
