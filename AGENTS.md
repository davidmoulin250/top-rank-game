# Top 10 Showdown — rules for coding agents

Top 10 Showdown (repo `top-rank-game`) is a two-player party game: each round
shows a category ("Most populous countries"), and each player types as many
of its top 10 as they can before the timer runs out. Higher ranks score more.
Players share one screen, or play an online room joined with a 4-character
code. It is plain HTML, CSS and JavaScript with no build step and no
dependencies, served by nginx; online rooms sync through Supabase Realtime
broadcast channels, and nothing is stored server-side.

Design rules live in [DESIGN.md](DESIGN.md). Read it before touching anything
a user sees.

## Map

| Path | What it is |
|---|---|
| `index.html` | Every screen of the game, one `<section class="screen">` each; scripts load at the end in order |
| `app.js` | Game state, screens, timer, answer matching and scoring; saves the game to `localStorage` |
| `net.js` | Online rooms: Supabase broadcast channel per room code, hello/heartbeat presence |
| `config.js` | Supabase URL and anon key per environment, chosen by hostname |
| `categories.js` | `window.CATEGORIES`: about 1,100 categories; the order of `items` is the ranking, and `aliases` are accepted spellings |
| `styles.css` | All styling (see DESIGN.md) |
| `favicon.svg` | The trophy icon |
| `Dockerfile`, `nginx.conf` | The production image: `nginx:alpine` serving the files above |
| `.github/workflows/build-and-push.yml` | CI: checks, then the image `ghcr.io/davidmoulin250/top-rank-game` |

## Commands

```bash
python3 -m http.server 8080                 # play locally at http://localhost:8080 (uses the dev Supabase project)
for f in *.js; do node --check "$f"; done   # syntax check; categories.js is 16k hand-edited lines
```

There is no test suite, linter or build. Before saying a change is done, the
syntax check passes, and any UI change has been played through locally in a
browser at desktop and phone width (`/flow:verify-design`), including an
online room if `net.js` or the round flow changed (open the room link in a
second window).

## Product rules

- **No accounts and no stored data.** Rooms live only in a Supabase broadcast
  channel; a game in progress lives only in the player's `localStorage`.
- **The order of `items` is the ranking.** Index 0 is #1, and scoring
  (`scoreFor`) depends on it. Add accepted spellings to `aliases`, never by
  reordering.
- **Both players must run the same protocol.** A change to the messages in
  `net.js` bumps `PROTOCOL_VERSION` in `config.js`.

## Code rules

- Match the code around you: vanilla JS inside an IIFE, `$`/`$$` helpers,
  `escapeHtml` on anything a player typed or a category supplies before it
  goes into `innerHTML`. Comments explain why, not what.
- Delete dead code; git is the archive.
- No framework, bundler or npm dependency without a reason the browser can't
  cover. The Supabase client loads from jsDelivr at a pinned version.
- A new file that ships needs a `COPY` line in the `Dockerfile`, which lists
  files one by one.

## Workflow

Every change follows the shared loop from the `flow` plugin
([davidmoulin250/claude-workflow](https://github.com/davidmoulin250/claude-workflow)).
`.claude/settings.json` enables it here, so a session in this repo offers to
install it. The process lives there; this repo holds the facts below.

1. **Design**, when there is one, in Claude Design.
2. **`/flow:implement-design`** builds the handoff to DESIGN.md, then
   **`/flow:verify-design`** compares it side by side with the handoff,
   locally, before anything ships.
3. **`/flow:ship`** commits with the change's checklist at the end of the
   message and pushes to `main` (Ship mode below). CI runs the checks on the
   push, and builds an image tagged `sha-<commit>` only if they pass.
4. **`/flow:deploy`**, only when asked: release pinned to the commit, then
   **`/flow:smoke-check`**.
5. **Learn.** A design-system change runs `/flow:sync-design-system`. A
   lesson that cost time goes into "Traps" below, in the same commit or the
   next one.

## Tickets and automation

Work found by an agent, or queued for one, goes through GitHub issues with
the labels and lifecycle in [docs/runbooks/tickets.md](docs/runbooks/tickets.md):
an agent files a `proposal` (`/flow:scan`), David marks it `ready`, an agent
implements it (`/flow:implement-ticket`), and a critical change waits as a
`needs-review` pull request that David merges. An agent never marks its own
proposal `ready`. Any open issue labelled `pause-agents` stops every
automation.

## Reporting back

When a session finishes a piece of work, its last message is a short report
David can read in under a minute, from his side of the screen rather than
the code's, under four headings, a few lines each, skipping any that are
empty: **Outcome** (what changed for someone playing, or what was found),
**State** (uncommitted, committed `<sha>`, pushed, CI green or red, deployed;
the branch, PR or issue), **Left** (what isn't done, and who it waits on),
**Caveats** (what wasn't verified: one browser only, no phone, no second
player online). If something needs David's call, end with that one question.

## Workflow facts

- **Design rules:** [DESIGN.md](DESIGN.md). **Design-system artifact:** none yet.
- **Design source:** none yet. Handoffs, when there are some, arrive as
  exported zips from Claude Design.
- **Local demo data:** none needed. `python3 -m http.server 8080` and open
  http://localhost:8080; `config.js` points localhost at the dev Supabase
  project, so online rooms work without touching production. For a room,
  create it in one window and open its `?room=<CODE>` link in another.
- **Themes:** one, dark. There is no toggle and no theme storage key.
- **Pages to check:** one URL, many screens: the mode picker; same-screen
  setup, category, handoff, turn, round results and game over; online entry,
  lobby, turn, waiting and results; and `/?room=<CODE>`. Check at 760px and
  above, and below 600px, where the grids stack.
- **Ship mode:** `direct`. David is the only one working here, so changes go
  straight to `main`, and CI's `checks` job still gates the image build.
  Switch to `pr` when someone joins.
- **Deploy runbook:** [docs/runbooks/deploy.md](docs/runbooks/deploy.md).
- **Production:** https://top-rank-game.davidmoulin.com/ (no health endpoint;
  the page itself is the check).
- **GitHub:** `davidmoulin250/top-rank-game`, default branch `main`. Agents
  reach it with `gh api` (REST) only.
- **Tickets:** [docs/runbooks/tickets.md](docs/runbooks/tickets.md): labels,
  lifecycle, what counts as critical, who may merge what.
- **Scan topics:** `.claude/scan-topics/` — `bugs` (`bug`), `ux` (`ux`). Each
  runs as `/flow:scan <topic>`.
- **Areas:** `area:web` (`index.html`, `app.js`, `net.js`, `config.js`,
  `categories.js`, `styles.css`, `favicon.svg`), `area:docs` (`docs/`,
  `DESIGN.md`, `*.md`), `area:ci` (`.github/`, `Dockerfile`, `nginx.conf`,
  `.dockerignore`). Worked first: none, oldest first.
- **CI that must pass:** `checks` (the syntax check of every `*.js`). It runs
  on every pull request except one that changes only Markdown or `.claude/`
  (`paths-ignore`), which runs no CI: treat that as green.
- **Hygiene:** the shared "davidmoulin.com hygiene" routine works here one
  night a week (tickets.md, "Nightly hygiene"). There is no test runner, and
  adding one is a new dependency, so on a `tests` night it does `comments`
  instead, and every hygiene pull request changes code and waits as
  `needs-review` (Tier 0 here is docs only). It never deletes a whole file,
  which would mean editing the `Dockerfile`. Never touched: `categories.js`
  (hand-edited content, not code).
- **Agents never run:** `/flow:deploy`, `docker build` or `docker push`, the
  workflow by hand, anything in davidmoulin-infra, or anything that writes to
  the Supabase projects.
- **Docs agents keep true** (docs-drift, one a week in this order):
  0. `AGENTS.md`
  1. `docs/runbooks/tickets.md` and `.github/ISSUE_TEMPLATE/change.yml`
  2. `docs/runbooks/deploy.md`
  3. `DESIGN.md`
  4. `.claude/scan-topics/*.md`
- **Routines:** this repo shares rotating routines with five others
  (aperometro, memoryreel, roost, trip-planner-pal, yearly-goal-tracker):
  see "Scanners", "Implementer", "Docs drift" and "Nightly hygiene" in
  the tickets runbook.
- **Notion:** David's shared "David Moulin's Space" workspace, used by all
  the davidmoulin.com projects; reached through the Composio CLI with
  `--account notion-davidmoulin`. Its page there is "Top 10 Showdown" (`435541e9-d5d3-8116-97e3-dabfcfa9d9a4`), under the
  "davidmoulin.com" page (`435541e9-d5d3-8000-bda1-e97ac9503caa`), beside the
  shared "Weekly recaps" (`435541e9-d5d3-8180-96c3-f21551c4f2ed`; Project = Top 10 Showdown)
  and "Ideas and feedback" (`435541e9-d5d3-8104-bd93-f2faeb0ac85a`) databases.
  Strategy, research and weekly recaps only: code facts stay here, work items
  in GitHub Issues. No user data goes to Notion or any other third-party
  connector.
- **Slack:** the shared "davidmoulin.com" workspace, through Composio
  `--account slack-davidmoulin`, shared by the six projects: #needs-you (only what
  waits on David), #agents (what the agents did), #prod (a site's status
  changed), #releases (what shipped), #weekly (the Sunday recap), #ideas
  (ideas not yet tied to a project), #digest (the morning digest across every
  project). Messages there start with the project's name. Laptop tasks post
  them (`slack-relay` every two hours, `davidmoulin-weekly-recap` on Sundays);
  cloud routines don't post to Slack.

## Commits

Conventional commits scoped by what a user would recognise (`feat(rooms):`,
`data(categories):`), with a subject that says what changed for the player.
The body says why and ends with the change's checklist (`Checked:`, see
`/flow:ship`). Changes are pushed to `main`; never build or push images by
hand. CI builds them after the push, and if it goes red, fix it forward.

## Traps that have already cost time

- **The `Dockerfile` copies files by name.** A new script or asset that isn't
  added there works locally and 404s in production.
- **Supabase is chosen by hostname** (`config.js`): only `localhost`,
  `127.0.0.1`, `*.local` and `file://` use the dev project. Everything else,
  staging (`top-rank-game.staging.davidmoulin.com`) included, uses prod.
- **JS and CSS are cached for 5 minutes and the script tags have no version.**
  Right after a deploy a player can get new HTML with old scripts, and two
  players in a room can briefly run different code. Bump `PROTOCOL_VERSION`
  when the room messages change.
- **Not every category has 10 items.** A few have 3 to 8; the game scores by
  `items.length`, so this works, but don't assume 10.
- **CI skips pushes that touch only Markdown or `.claude/`** (`paths-ignore`),
  so a docs-only commit runs no checks and makes no image. That's intended.
- **The host is the source of truth online.** Only the host picks categories
  and starts each round; a guest who joins mid-game asks for a `snapshot` of
  the totals and history, not of the round in progress.
- **`.gitignore` ignores everything in `.claude/` except what it lists**
  (`settings.json`, `scan-topics/`). A new shared file there needs its own
  `!` line, or it is never committed and cloud routines never see it.
