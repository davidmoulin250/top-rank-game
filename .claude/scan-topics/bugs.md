# Topic: bugs

**Label:** `bug` · **Area:** `area:web` for every slice: the whole game is
one static page. `area:ci` only when the bug is in the Dockerfile, nginx or
the workflow.

A bug is behaviour that is wrong today: a crash, a screen that shows the
wrong score or none, a correct answer that is refused or a wrong one that is
accepted, a button that silently does nothing, a state that sticks after a
game ends, two online players who see different things, a room that stays
stuck when the opponent leaves. Not a bug: something you'd design differently
(that is `ux`), a category you think is badly chosen, or code you'd write
differently (`code-health`).

## The bar

File only what you can show. One of:

- a code path that reaches a wrong result, traced line by line with the
  input that triggers it (the typed answer, the order of two messages, the
  state in `localStorage`);
- a scratch script, outside the repo, that fails: the pure helpers
  (`normalize`, the `scoreFor` rule) can be copied into `node`, and
  `categories.js` loads in `node` after `global.window = {}`; quote the failure
  in the ticket's evidence;
- `node --check` reporting a syntax error in a file on the default branch (CI's `checks` job runs it, so this is rare);
- for `categories.js`, a list that breaks the shape AGENTS.md describes (not
  ten items, a duplicate `id`, two items in one list whose names or aliases
  normalise to the same text), shown by a script that prints it.

"This might break if…" without the input that breaks it is not a ticket.
Scanners read code and cannot join a room, so a race between two players is
a ticket only when you can write down the order of events that causes it.

## Slices

Each slice is one part of the game. Read the screen in `index.html`, its code
in `app.js`, and the messages it sends in `net.js`. The 800 KB `categories.js`
is read only through slice 5, by script or `grep`.

0. **Mode picker, same-screen setup, saved game** — `index.html` (`#screen-mode`, `#screen-welcome`), `app.js` (`defaultState`, `loadState`, `saveState`, `initModePicker`, `initLocalWelcome`, `handleDeepLink`, `boot`): the names and settings read from the form, "Resume previous game", what a stale saved state from an older version does
1. **Online entry and lobby** — `index.html` (`#screen-online`, `#screen-lobby`), `app.js` (`initOnlineEntry`, `showLobby`, `updateLobbyStartButton`, `initLobby`, `leaveOnline`), `net.js` (`randomCode`, `joinChannel`, `createRoom`, `joinRoom`, `leave`): room codes, joining a code nobody created, a third person, copying the link, leaving
2. **Presence and the shared round** — `net.js` (heartbeat, `sweepStale`, `upsertPeer`, `removePeer`), `app.js` (`attachNetHandlers`, `showNetBanner`, `snapshot_request` and `snapshot`, `start_round`, `play_round`, `turn_done`): messages that arrive out of order, twice or never; a player who reloads or drops mid-round; the host leaving; `PROTOCOL_VERSION` mismatch (`config.js`)
3. **Category and the handoff** — `index.html` (`#screen-category`, `#screen-handoff`), `app.js` (`pickNextCategory`, `nextCategory`, `getCategory`, `showCategoryScreen`, `renderScoreboard`, `initCategoryScreen`, `goToHandoff`, `initHandoff`): a category that cannot repeat until all are played, "Skip this one", who starts each round (`startingPlayer`), what the guest sees
4. **The turn: typing, matching and scoring** — `index.html` (`#screen-turn`, `#screen-waiting`), `app.js` (`normalize`, `startTurn`, `updateTimer`, `finishTurn`, `handleAnswer`, `scoreFor`, `addFoundChip`, `maybeShowResults`, `showWaiting`, `renderOpponentBar`): the timer and the online `startsAt`, a duplicate or accented answer, an answer that matches two items, finishing early, a perfect round, double submission
5. **Lists** — `categories.js` (`window.CATEGORIES`): the shape and uniqueness checks in the bar above, an alias that is also another item's name, a prompt whose items are not in the order the prompt says
6. **Results, target score and the final screen** — `index.html` (`#screen-results`, `#screen-final`), `app.js` (`showResults`, `initResultsScreen`, `endGame`, `showFinal`, `initFinalScreen`, `launchConfetti`): totals added once and not twice (`_resultsCommitted`), the target score ending the game, ties, Rematch and New game resetting the right fields, `end_game` arriving at the other player
7. **Serving** — `Dockerfile`, `nginx.conf`, `.dockerignore`, `.github/workflows/build-and-push.yml`, `config.js` (`isLocal`): a file the page loads that the Dockerfile does not copy, a cache rule that serves stale code, the dev/prod project choice

## Where bugs have hidden before

AGENTS.md's Traps are the history: files missing from the image, old and new
pages in one room after a release, the dev and prod Supabase projects chosen
by hostname. The commonest find is a handler that assumes the message it
receives arrives once, in order, from the other player.
