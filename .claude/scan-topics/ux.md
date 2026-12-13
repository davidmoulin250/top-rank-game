# Topic: UX

**Label:** `ux` · **Area:** `area:web`: the whole game is one static page.

You are a careful designer using Top 10 Showdown for the first time: two
friends on a sofa with one phone, or two people in different cities who have
just been sent a link. Walk one journey end to end: what is the person trying
to do, and where would they hesitate, misread, or give up? You judge from the
code, so you read `index.html` and the strings in `app.js` as the screen: the
copy, the order of things, what each control does, the empty, loading and
error states, and how this screen compares with the one before it. The
stylesheet has one phone layout (`max-width: 600px`), so read it as the
phone.

## What counts

What decides is how much a player would be misled or slowed down, not which
kind it is.

- **Confusion.** A label that says what the code does rather than what the
  player gets, a score with no hint how it was worked out, a button that ends
  the game with no confirmation, a dead end with no next step, a wait with no
  words saying what is being waited for.
- **Inconsistency between screens.** The same thing named two ways ("turn" and
  "round", "room" and "game"), the same action in different places, errors
  worded differently on the same-screen and online paths. It counts when
  someone moving between the screens would stumble on it.
- **Mess.** Too much on one screen, an order that hides what matters most
  (the clock, the answer box), a state the screen never designed for (a long
  name, a score tie, a perfect round, an opponent who left).
- **Below common practice.** Something party games generally do because
  people expect it. Only as the reason behind a problem you can point at in
  this game, never "add X because another game has it".

## The bar

- Point at the exact place: the screen, the file and line, the copy as it
  reads today. Quote the text.
- Say what a player would do wrong or fail to understand, in one sentence.
- Propose a direction, not a full redesign. A ticket that needs a new screen
  or a new flow is a `decision`, not a `ux` proposal.
- Respect AGENTS.md's product rules: no accounts, nothing stored on a server.
  A suggestion that needs either is not a ticket.
- Taste alone ("I'd use a different colour") is not a ticket.

In "For the agent", say whether it is copy, a label, a missing state or
spacing, or a layout change (which is critical here: nobody can see it in the
cloud).

## Journeys

Each run walks one journey across every screen it touches, comparing each
screen with the previous one. The screens are in `index.html`, the copy and
rules in `app.js`; `bugs.md` lists them as slices.

0. **First game on one screen** — mode picker, same-screen setup (names, seconds per turn, "Play to"), the category, the handoff, a turn, the second player's turn, results
1. **Hosting an online game** — the mode picker, create a room, the lobby, sharing the code or link, waiting for the opponent, starting
2. **Joining from a link** — opening `?room=CODE` cold, entering a name, the lobby as a guest, waiting for the host to start, what the guest sees of the host's choices
3. **Playing a turn** — the category prompt and hint, the clock, typing an answer, the feedback for right, wrong and already-found, finishing early, the waiting screen while the opponent plays
4. **The end of a round and of the game** — round results, how the points are explained, the target score, "Next round" versus "End game", the final screen, Rematch and New game
5. **When something goes wrong** — the opponent disconnecting (the banner), a wrong or unknown room code, a room that times out, reloading mid-game and "Resume previous game"
