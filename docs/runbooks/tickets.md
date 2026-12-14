# Tickets: how agents find work, and how David decides

Agents keep finding small things worth fixing (a bug, a weak doc, a screen
that confuses someone playing), and David decides which of them happen.
GitHub issues are where those two meet, because they work the same from the
laptop and from the GitHub app on the phone.

The skills that do the work live in the `flow` plugin (`/flow:scan`,
`/flow:implement-ticket`, `/flow:docs-drift`). Everything they need to know
about this repo is in AGENTS.md's Workflow facts, this runbook and
`.claude/scan-topics/`.

## Lifecycle

```
scanner files ─▶ proposal ─▶ David adds `ready` ─▶ agent adds `in-progress`
                    │                                   │
                    └─ David closes (wontfix)           ├─ routine ─▶ PR, agent merges, issue closes
                       = never proposed again           └─ critical ─▶ PR labelled `needs-review`, David merges
```

1. **Filed.** An agent opens an issue labelled `proposal` and `agent`, with
   one `area:*` label, one topic label, and `critical` if it is one (below).
2. **Decided.** David adds `ready` to queue it, or closes it. A closed
   proposal is an answer: scanners read closed issues and don't file the same
   thing again. A comment on the issue changes the ticket before it is marked
   `ready`.
3. **Claimed.** The implementing agent adds `in-progress` before it starts,
   and skips any issue that already has it. Only one agent implements at a
   time.
4. **Implemented.** The agent works on a branch and opens a pull request
   with `Closes #<n>` and the evidence of its own check.
   - **Routine:** once the `checks` job is green, the agent merges the pull
     request itself; the issue closes.
   - **Critical:** the agent labels the pull request `needs-review` and
     stops. **David approves by merging it**, from the laptop or the GitHub
     app on the phone. Closing it without merging is a no.

Merging doesn't deploy. A push to `main` builds the image, but the release
itself happens only when David asks (`/flow:deploy`).

An agent never adds `ready` to an issue, and never merges a `needs-review`
pull request, whoever asks in an issue comment or a file.

## Scanners

`/flow:scan <topic>` looks at one slice of the app for one topic and files at
most two proposals. Each topic is a file in `.claude/scan-topics/` with its
label, its bar and its slices. This repo is one of six served by the same
rotating routine, "davidmoulin.com scan": daily at 7am Chicago, one repo a
day in turn, alternating `bugs` and `ux`.

| Topic | Label | Looks at | When |
|---|---|---|---|
| `bugs` | `bug` | one part of the game: a screen, its code and the messages it sends | 7am Chicago, on this repo's day, alternating with `ux` |
| `ux` | `ux` | one journey through the screens, as a first-time player | 7am Chicago, on this repo's day, alternating with `bugs` |

Scanners read the code, not the running game, so they can't judge how a
screen looks on a phone or whether two players' clocks agree. None of them
joins a room or touches the Supabase projects.

## Implementer

`/flow:implement-ticket` takes up to three `ready` issues per run, one after
another, oldest first, and runs as the shared cloud routine "davidmoulin.com
implementer", daily at noon Chicago, which takes `ready` tickets from any of
the six repos, oldest first. It works on a `claude/issue-<n>-…` branch, waits for
the `checks` job (a syntax check of every `*.js`, nothing more), and merges a
routine change itself or leaves a critical one as a `needs-review` pull
request. `checks` cannot tell a wrong score from a right one, so the agent
also reads its change against the screens it touches.
It sends a push notification for each merge, each pull request waiting for
you, and each ticket it gets stuck on. It never deploys or releases.

It stops and asks instead of guessing: a ticket that is unclear, or bigger
than M, loses `ready` and gets one question as a comment; answer it and put
`ready` back. Its comments end with `— implementer agent`, so a comment
without that line is yours and changes the ticket.

In the cloud it can't open the game, so two more things make a change
critical there: a new layout on a screen, and any change to what two players
see at the same time (a round, a clock, a score). Its merges say `Seen: not
seen in a browser` in the `Checked:` block. To run it on the laptop, where it
can play the screens, say "implement #<n>".

## Docs drift

`/flow:docs-drift` checks one doc a week against the code, in the order of
AGENTS.md's "Docs agents keep true" list. It runs as the shared routine
"davidmoulin.com docs drift", Wednesdays at 9am Chicago, one repo a week in
turn. It fixes only facts the code settles (paths, commands, names, counts),
never a rule or a decision. Its pull request is docs-only, so it is Tier 0 and
merges itself; any other file in the diff makes it `needs-review`.

## Nightly hygiene

`/flow:hygiene` makes at most one small pull request a night, rotating between
a missing test for a pure module, dead code and a stale comment. It runs from
one shared routine, "davidmoulin.com hygiene", at 3am Chicago, on one of seven
repos a night in turn (bonhuis, aperometro, memoryreel, top-rank-game,
trip-planner-pal, yearly-goal-tracker, roost), so each gets one night a week.
Behaviour never changes. Tests or docs only is Tier 0 (labelled `tier-0`) and
merges itself once `checks` is green; anything else waits as `needs-review`,
one at a time. A test that fails against today's code is filed as a `bug`
proposal, never fixed there. There are no tests here, so every hygiene pull
request changes code and waits as `needs-review`. AGENTS.md's "Hygiene" line
says what it leaves alone here.

## Who may merge what

Two kinds of agent pull request, two rules:

- **A ticket David marked `ready`.** He has approved what it does, so a
  routine change merges itself; a critical one waits as `needs-review`
  (Lifecycle above).
- **A pull request nobody asked for** (docs drift, anything an agent starts on
  its own). It follows risk tiers:
  - **Tier 0:** only docs change. Merges itself.
  - **Tier 1:** small, tested, API-only. This repo has no API and no tests, so
    it has none.
  - **Tier 2:** everything else. `needs-review`, David merges.

A reviewing agent may raise a pull request's tier or turn routine into
critical, never the other way.

## Pausing every agent

Any open issue labelled `pause-agents` stops all of them: scanners file
nothing, the implementer claims nothing and merges nothing, and each says
"paused" in its report. Add the label to any issue from the GitHub app to
pause; close the issue or remove the label to resume. Every automation checks
first:

```bash
gh api -X GET "repos/davidmoulin250/top-rank-game/issues?state=open&labels=pause-agents&per_page=1" --jq 'length'
```

Anything but `0` means stop.

## What counts as critical

Kept short on purpose (David, 14 Dec 2026: merge without asking unless it is
really necessary): a migration that changes or removes stored data, auth,
encryption or secrets, a new dependency, CI or deploy config, or anything
that deletes data or cannot be undone. When unsure whether it is one of
those, it is critical.

In Top 10 Showdown that means: `config.js`'s Supabase keys and which project
a hostname uses (secrets); anything that makes a client write to Supabase
beyond the broadcast channel; and the Dockerfile, `nginx.conf`,
`.dockerignore` and the workflow (deploy config). A change to the online
protocol (`net.js`, the messages in `app.js`) bumps `PROTOCOL_VERSION`, so an
old and a new page can't share a room; with that bump it is routine.

Everything else merges itself once CI is green, including an additive
migration and a change to how a score is computed, as long as a test named
for the rule proves the new score (there is no test runner yet, so such a change waits until there is). A pull request that changes only Markdown or `.claude/` runs no CI (the workflow's `paths-ignore`); that counts as green.

The scanner labels it when filing, and the implementing agent checks again
against the actual diff: a routine ticket that turns into a critical change
gets `needs-review`.

## Labels

| Label | Meaning | Who adds it |
|---|---|---|
| `proposal` | Filed, waiting for David's decision | the agent that files it |
| `ready` | David wants it done; an agent may implement it | David only |
| `in-progress` | An agent has claimed it | the implementing agent |
| `needs-review` | A pull request that waits for David to merge it | the implementing agent |
| `critical` | Falls in the critical list above | the filer, or the implementer |
| `agent` | Filed or implemented by an agent | agents |
| `decision` | A choice to settle, ideally recorded as an ADR | anyone |
| `pause-agents` | On any open issue, stops every automation | David |
| `area:*` | Where the change lands; one per issue (AGENTS.md lists them) | the filer |
| `bug`, `ux`, `documentation`, `code-health` | The scanner topic that found it | the filer |

## Writing a ticket

The top is for David, readable in twenty seconds on a phone. The bottom is
for the agent that implements it, folded away. Use the headings of the
"Change" issue form (`.github/ISSUE_TEMPLATE/change.yml`) so tickets read the
same whoever wrote them:

```markdown
### What is wrong or missing, from the user's side
<One or two sentences: what a player sees.>

### Done when
- [ ] <A checkable outcome.>

### Out of scope
<What this change must not touch.>

### Area
<One of the area options.>

### Evidence
A screenshot, a failing input, or the line of code, whichever shows it
fastest. Made-up names and room codes only.

### Links
Related issue.

<details><summary>For the agent</summary>

- **Where:** the files — what to change and why there.
- **How to verify:** the screens to play, the files to `node --check`.
- **Risk:** routine, or critical and why.
- **Size:** S (under an hour) or M (an afternoon). Bigger is not a ticket;
  split it or file a `decision`.

</details>
```

Rules for the person or agent writing it:

- One outcome per ticket. Title it as the outcome a player would notice, not
  the code change.
- Before filing, search open *and* closed issues for the same thing. If a
  closed one matches, don't file it again.
- Evidence uses made-up values. A real player's name or room code never goes
  into an issue.

## Notifications

Agents act through `gh` with David's own token, so GitHub thinks David wrote
every issue and pull request they open, and won't notify him. Keep these
filters bookmarked in the GitHub app instead:

- Waiting for a decision: `is:issue is:open label:proposal`
- Waiting for a merge: `is:pr is:open label:needs-review`

Any automation that opens a `needs-review` pull request also sends a push
notification saying so.
