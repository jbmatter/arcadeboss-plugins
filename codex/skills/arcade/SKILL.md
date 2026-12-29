---
name: arcade
description: Build or revise an arcade game for the user's Arcade Boss arcade — a single self-contained HTML file that runs in the arcade's sandboxed cabinet iframe. Use whenever the user wants to make a game, fix a game, or iterate on a game for their arcade. Also makes characters: use it when the user wants an avatar to wear in the arcade, or a new look for their dev. Also changes the arcade itself: use it when the user wants to rearrange, restyle or decorate their arcade, wants the arcade building itself to be something else (a giant guitar, a spaceship), wants a 3D item, prop or building for it, or describes a whole place they want it to be.
---

# Building a game for the arcade

You are building a real arcade game that will stand in the user's 3D arcade,
where visitors walk up to a cabinet and play it. The arcade's verifier is the
gate: a game ships only when it boots clean in a real browser.

## Where you are

This skill runs in two places, and the difference is the shell:

- **Codex** (CLI, IDE, cloud): you have a filesystem and a shell. Write the
  game to disk, playtest locally, and STAGE it with curl (below) — the URL
  and the Bearer are the `staging` block a tool reply carries. Tool names may carry
  the server's prefix (`arcade__publish_game` or similar).
- **ChatGPT** (hosted chat): there is NO shell and no disk. Pass `files`
  INLINE to `verify_game` / `publish_game` / `look_game` — it is the
  only way — so keep the game lean (one index.html, well under ~80KB,
  drawn with code, no data URIs). `publish_game`, `create_project` and
  `get_arcade` render their own cabinet card in the chat; you never
  describe or build one.

## Workflow

The arcade MCP server's tools (`get_arcade`, `list_games`,
`get_game_source`, `verify_game`, `create_project`, `publish_game` —
whatever prefix this session gives them) are how games reach the arcade.
The loop:

1. **Get a real brief first.** Before writing any code, know what the player
   DOES moment to moment — the core verb, what makes it hard, what makes it
   fun in the first minute. If the user's ask is one vague sentence, ask ONE
   sharp question (an either/or between two real directions beats an open
   question). Don't interrogate; one round, two at most, then build.
   (`create_project` refuses a thin brief anyway — write one that says
   what the player does.)
2. **New game**: `create_project` with the title and brief, every
   declaration below already decided (the brief says who is on screen and
   what they do: the arcade decides the IK kit from it) — it returns the gameId and the authoritative
   house contract. **Revision**: `list_games`
   to find it, then `get_game_source` — it returns the files, the game's
   own contract, and a `baseVersion` you MUST pass back when publishing.
3. **Write the whole game as ONE self-contained index.html** following every
   rule under House rules below (and the contract the tools return — for an
   existing game that contract is authoritative, e.g. its multiplayer or
   orientation declarations). The rules are strict because each one is a
   defect class the arcade has actually shipped. One file is right for
   almost every game; a game genuinely too big for one may be a PROJECT —
   index.html plus its own relative modules (`<script type="module"
   src="./main.js">`), staged file by file, ASSETS/TUNING/`__PROBE` set
   on `window` — and `get_game_source` hands an existing project the
   project rules in its contract.
4. **Iterate against `verify_game`** after every draft — it runs the
   arcade's real verifier (contract lint, then a boot in a real browser,
   desktop and phone) and returns defects to fix. Keep going until `ok`.
   It may ALSO return `findings` — measured defects in a game that boots
   (two faces z-fighting on one plane in an ASSETS builder, steering that
   moves the player LEFT under D or under a right push of the stick, a HUD
   label cut off past the phone's edge, two HUD elements overlapping, a
   panel painted over the middle of the playfield during play, a touch
   control smaller than a thumb), each naming the element, the viewport it
   was measured at, and the fix. They do not move `ok`, and they are
   exact: fix them before you publish, or tell the user why you didn't.
   Never weaken the game to dodge a defect you don't understand — say so
   instead. A clean verify proves the game BOOTS; it does not prove it's
   good — play a full round through its own DEBUG/__PROBE hooks when you
   can, and sanity-check the tuning math (can the win actually happen?).
   For a MULTIPLAYER game, playtest the staged files at
   `stagedBenchUrl` (Playtesting below) before you publish at all — the
   match itself is the one thing only the real shell can show you (an
   ASYNC game is the exception: see Playtesting).
5. **Then, with the game done: write your cabinet's demo, verify it, send
   it** — a separate step after the game, never part of building it (The
   cabinet's demo, below).
6. **`publish_game` once, when verify is clean** — it writes the game into
   the arcade as a draft on the workbench and verifies again in the same
   call. Include a one-line `changelog`, the demo as `attract` and, for
   revisions, the `baseVersion` from step 2.
7. **End with the playtest link** (`libraryUrl`) the publish result
   returns — the arcade opened straight into this draft's playtest, signed
   in by a one-time key (any browser, no sign-in step; show it to the player
   only). Playtesting and shipping to the arcade floor happen IN the arcade
   — that moment belongs to the player, not to this chat.

**Never type a big file into a tool call — STAGE it.** A tool argument is
freshly generated text (a model has no copy-paste), so inlining a 100KB
game into `verify_game`/`publish_game` costs thousands of expensive
output tokens PER CALL — measured on a real build, the publish relay cost
more than writing the game did. Upload each file raw from disk instead,
with the `staging` block that `create_project` and `get_game_source`
return for THAT game: its `url` ends in the gameId — the game's own slot,
so another session building another game in the same arcade can never swap
your files — and its `bearer` is a key that opens this upload and nothing
else, good for three hours (call `get_arcade` again for a fresh one, and
never put it anywhere but this header). Use each game's own url as given:
never build it by hand or save it as a habit for every game, and never
stage to the bare `/mcp/stage` — that is the arcade's SHARED slot, which
every session writes to:

    curl -sf -X PUT --data-binary @index.html \
      -H "Authorization: Bearer <staging.bearer>" \
      -H "Content-Type: application/octet-stream" \
      "<staging.url>?path=index.html"

then call the tools with `files: "staged"` and that game's `gameId` —
zero model tokens for the content. Re-upload a file after every local
edit; the slot lives 30 minutes (refreshed on every use), and verify-then-publish off ONE upload
guarantees the published bytes are the verified bytes, no transcription
or diff ritual needed. If the stage endpoint 404s (an older server), fall
back to inlining the files. A file the PLAYER brought — an image, sound or
model — stages the same way, as its raw bytes, and is never inlined or
retyped: `get_game_source` lists one as `{ binary, bytes, sha256 }`,
every publish KEEPS the ones you don't resend, and `drop` removes one (an
arcade that hasn't switched asset files on answers the upload with 415 —
draw it in code instead).

**Token discipline — the transcript is append-only and you pay rent on
it.** Everything a tool returns is re-read on every later step, so waste
compounds for the whole session. NEVER trade correctness for tokens —
when in doubt, look, read, screenshot — but cut the reflexive waste
(every item below was measured on a real build):
- Don't re-read your own game wholesale. Read the region you're about to
  work on (offset/limit, or grep for the function); prefer `Edit` over
  Bash-side rewrites of the file so the harness's file tracking stays
  warm — after a Bash mutation it will demand a fresh Read before the
  next edit, so make that one targeted, not the whole file.
- Screenshots are for JUDGING HOW IT LOOKS — keep taking those; that is
  how real visual defects get caught. But answer STATE questions
  (score, phase, positions, "did it start?") with `__PROBE`/text reads,
  not a picture.
- Long command output goes to a FILE; print a summary (counts, the
  failing case, head/tail) — never cat a whole game into the transcript.
- Publish ONCE per ask. A multiplayer bug that only the real shell can
  show you used to be the one legitimate exception — it is not one any
  more: stage the files and open `stagedBenchUrl` (see Playtesting),
  which is the same shell and the same lobby with no version minted and
  no verify boot spent. Fix, restage, reload the tab. Republish once,
  when it is actually fixed, and say what changed in the changelog.

**Multiplayer and persistence are DECLARED at `create_project`, never
improvised.** Online play: pass `multiplayer` — `{ recipe: "turns" |
"realtime" | "combat" | "coop" | "arena", min, max }` plus `optional`/`dropIn`
flags where they fit. **Seats (`max`):** 4–8 for `realtime`, `combat`
or `coop` — 4 is the sweet spot and 8 the ceiling, because every seat's
state goes to every other seat and a lobby's traffic grows with the square
of its seats — and up to 16 only for `turns` or another slow game (a
board, card or drawing game); a crowd all moving at once is an `arena`
(16–24). (`arena` is the .io-style always-on room: no lobby,
the arcade's own house hosts it, and the game is two halves of callbacks
handed to the shim in ONE call — `party.arena({ … })`, or the
`bodies` section of ONE `party.host({ … })`, whichever the contract's
recipe shows — the shim runs the loops, the
roster, the inputs and the per-peer views, interpolates everyone else and
predicts the player's own body through the game's ONE `move(body, input,
dt)`, so movement is instant at any ping, and judges every shot through
the game's ONE `hit(from, shot, world)` — run on the shooter's screen the
instant the page fires (`party.arena.fire` or `party.bodies.fire`, as
the recipe names it) and again on the host with the same
inputs, so a hit on screen is a hit, and picks things up through its ONE
`touch(body, item)` the same way — a coin is gone the frame you reach it;
on the bench you play it as a peer,
exactly as every player will) — and saves or player-published levels: pass
`storage` (`{ save: true }` and/or `{ publish: ["level"] }`). The
contract the tool returns then carries the exact party-shim recipe or
storage protocol to follow — the arcade shell runs the lobby and owns all
persistence; the game only speaks the protocol. **WHERE the match's
authority lives is the contract's to say, never habit** — its recipe has
one of three shapes, and the arcade decides which a new game gets. When the
recipe opens with a `<script data-host>` skeleton, keep that shape and
the party tag it names: the authority goes in that ONE inline
block right under the party tag, with nothing in it that touches the
document (the arcade can host it on a server with no page) and nothing
remembered outside what the recipe names as the host's memory
(`ctx.now`, `ctx.rand()` and deadlines in the state — never a timer,
`Date.now()` or `Math.random()` in a host callback). On
`/libs/party-7.js` that block is an arena's world and its whole
`party.arena({ … })` call, or a lobby game's rules, clock and scores in
ONE `party.host({ … })` call, where every player's move is a
`party.act`. On `/libs/party-8.js` it is ONE
`party.host({ …, bodies: { … } })` call for a realtime, combat, co-op or
arena game: the match state `s` holds what must survive a host change,
and the `bodies` section holds every player's body and everything else
that moves — the host moves players through the game's ONE `move`,
judges hits through its ONE `hit`, and a lobby match ends through `ctx.end`; a
page sends its player's input, draws the view the host sends it and asks
for decisions with `party.act`; it never moves a player or decides a
hit, a body is never stored in `s`, and `bodies.viewFor` /
`bodies.lead` only read. In every host-block game the page never reads
`party.isHost` or calls `party.setPartyState`, and the renderer, the
input and everything else go in the script after the block.
`verify_game` then answers a `HOST BLOCK:`, `LOBBY HOST:`,
`HOST BODIES:` or `ARENA ROOM:` finding when the block would not
survive being hosted without a page or breaks one of those rules — fix it,
though the game still works
(its rooms are just hosted by a player's tab) — and its `hostRuntime`
says which. When the recipe shows NO such block, the match lives in page
code exactly as that recipe says (`party.onStart` /
`party.setPartyState` for a lobby game, one plain script for an arena).
A REVISION keeps the shape and the party tag the game was built with,
unless the player asks to change how its multiplayer itself works — the
recipe `get_game_source` returns says when to move it. **Friends playing one
match over hours or days** ("chess with my friends over a few days", "take
my turn later", back and forth) is `turns` with `async: true`, never a
live `turns` game: the arcade stores the match, tells each player it's
their move and owns the match list, invites and Rematch, and the game is
MENU-FIRST — "Play a friend" posts `{ type: "open-match" }`, and a "Play
live" entry posts `{ type: "open-lobby" }` only when the design wants
everyone at once. **Racing friends' best runs** on a solo score game (a
racer, a runner, a time trial) is `storage: { publish: ["ghost"] }`, with
no multiplayer field; a two-player ghost RIVALRY taken in turns is an async
match with the ghost in the move instead. **A multiplayer game also says
whether it suits a party Game Night**: pass `gameNight: { fit, roundMinutes,
why }` to `create_project` and again on every `publish_game` — your honest
read of the game as built (one short round with a clear winner, ~10 minutes
or less?), never a reason to change the design. **A system can be ADDED to
an existing project** — never tell the player they need a new project for
saves, online play or achievements: pass the same `multiplayer` /
`storage` / `achievements` field to `get_game_source` (it returns the
contract WITH the change, so you code against the real protocol), then the
same value to `verify_game` and `publish_game`. It rides the new version
and its changelog; the shipped cabinet keeps its old declaration until the
player ships that version. A storage field you leave out keeps its value,
and an achievement id the lineage already used must keep its meaning. The
verifier's lint holds shim and declaration together in both directions. Never hand-roll networking or storage APIs —
the verifier refuses them, declared or not. Local two-player sharing one
keyboard/screen needs no declaration at all. Every game plays in portrait
AND landscape unless declared otherwise; landscape-only games (the player
asked, or the design can't fit a tall screen) declare
`orientation: "landscape"`. Orientation can change on a revision too —
pass `orientation` to `publish_game` ONLY when the player
asked for the change, rework every screen for it, and tell them it changed;
otherwise omit it and the version keeps the project's. Every new game is 3D by default: declare `render: "3d"` (three.js)
unless the player asked for a 2D game, and only then `render: "2d"` (canvas). ⚠️ A multiplayer MATCH can only be exercised
remotely — `verify_game`'s harness plays the shell's role — so local
playtesting of a multiplayer game covers everything except the match
itself, per Playtesting below.

**Player avatars are the PLAYER'S call — ask, never decide.** In a 3D game
where the player has a body (third-person, or first-person, where they see
their own arms ONLY — never their own body, not even looking down — and other
players see their body), the arcade can show each
player as their own avatar — the outfit and hat they earned — instead of
the game's own characters. Ask it once in the interview, as its own question
after your design question: "Should players be able to play as their own
avatars?" — with a multiple-choice tool where the harness has one (Claude
Code's `AskUserQuestion` — header "Avatars", options "Yes" / "No"),
otherwise as that one line. Never for a 2D game or one with no person on
screen at all (the player is a car, a ship, a cursor); on an `arena` only
when they ask for it or the concept leans on it. Before `create_project`,
read the contract back in one line — "3D · landscape · players appear as
their own avatar" — then pass `avatar: true` beside `render: "3d"` (the
arcade refuses it on anything else). The contract that comes back carries
the PLAYER AVATARS rules — the same text as the house rule below. An
EXISTING 3D game can add them on a revision when the player asks ("let me
play as my avatar"): pass `avatar: true` to `get_game_source` (a preview
whose contract carries the rules), then the same to `verify_game` and
`publish_game` — no new project needed, and the high scores, matches and
history stay. The avatar must then move exactly like the game's own hero.
To SEE a real avatar in your own local playtest, never build a stand-in
body: fetch the sample `https://arcadeboss.com/api/avatar-sample/lit` (or
`/unlit`, and `/arms-lit` / `/arms-unlit` for a first-person game's
arms; your connected arcade's origin if it isn't arcadeboss.com) — a
real export, `{rig, headTop, height, radius, model}` — and post it into
your page as the shell would: `{ type: "avatar", id: "me", name: "ACE",
...sample }` (first person: add `arms: armsSample.model, eye:
armsSample.eye`). `verify_game` and `look_game` send the same body.

**People who walk, climb or hold a gun get the IK kit, and the arcade
decides it from your brief — where the arcade offers it.** When
`create_project` has an `ik` field (it appears only in an arcade where
the kit is switched on — without it, animate your characters as usual),
LEAVE `ik` OUT and write the title and brief so they SAY who is on screen
and what they do: "soldiers on foot with rifles", "first-person with a
shotgun in hand, teammates seen as bodies", "you drive a kart". The arcade
reads those words. A humanoid body the player watches walk, run, crouch,
climb or hold a weapon — a third-person hero, enemies, other players,
teammates seen as bodies — or a first-person game with a gun or a melee
weapon in hand (the arms on the gun are the kit's) puts the game ON the kit:
a shooter in either view, a third-person adventure, a brawler, so its people
hold a gun with a straight wrist and walk without their feet sliding, on
clips made for them. Vehicles, animals and creatures, robots without arms
and legs, abstract shapes, board and card games leave it OFF. READ
`ikKit` in the result before you write a line: it says ON or OFF and the
brief's own words that decided it. Two cases are yours to answer. When the
brief settles neither, the arcade refuses the project and asks: answer
`ik: true` or `ik: false` by that same test. When you can see the words
will mislead (the "guns" are turrets on a tank, the "soldiers" are cardboard
targets), pass your own answer in the FIRST call with `ikWhy`, one
sentence on who is on screen — a game on the kit keeps it, so a wrong ON
means a new project. It is never an interview question, and the player never
hears the word. On the kit, the contract that comes back carries the
IK KIT rules — the same text as the house rule below — and every later
version of the game keeps it: never hand-write arm IK, a walk cycle or a gun
hold in a kit game, and give that block to any subagent or helper that
builds its characters, arms or guns. **A game that missed the kit takes it
on a revision, never a new project**: pass `ik: true` to
`get_game_source` (the contract it returns carries the rules), rebuild its
people on the kit, then pass the same to `verify_game` and
`publish_game`. `verify_game` says when: a finding that starts
`IK KIT:` means the code poses a body by hand in a game that is not on the
kit, or that a kit game's page never loads or calls it.

**Real shared physics is the sim kit — where the arcade offers it.** When
`create_project`'s `multiplayer` field has a `sim` flag (it appears only
in an arcade where the kit is switched on — without it, take the party recipe
as usual and never write `party.sim`), pass `sim: true` beside
`recipe: "realtime"`, `"combat"` or `"coop"` and `render: "3d"` for a
NEW online game that is ABOUT bodies really colliding, the same for everyone:
cars ramming a ball and each other (car soccer, a demolition derby), players
shoving or knocking each other off a platform, a ball or puck everyone fights
over, walls and towers of bricks everyone knocks down. Not for a game whose
players only see each other move, race side by side or shoot (the party
recipes do that), never in 2D, never for `turns` or an `arena`, 8 seats at
most, and without `bodies`, `optional` or `dropIn` — nobody joins a match
in progress. It is your call, not an interview question, and the player never
hears the word. The contract that comes back then carries the SIM KIT's rules
INSTEAD of a party recipe — `/libs/party-9.js` and ONE `party.sim({ … })`
call in the page's one `<script data-host>` block, with a worked example —
and for that game it replaces everything above about hosts: there is no host,
no `party.host`, `party.act` or `party.setMyState`; every player's page
runs the same world and the arcade only puts their inputs in order. So the
rules in that block must be DETERMINISTIC, exactly as the contract spells out.
`verify_game` and `publish_game` answer a `SIM RULES:` finding for each
line that breaks that, and `publish_game`'s `sim` field says whether the
version is refereed: `online: true` means its lobbies play online;
`online: false` means the draft landed but every player in its lobby plays
ALONE — fix what it names and publish again before telling the player it
plays online. A game keeps the kit for life, and a revision cannot add it to
a game built without it (the arcade ignores the flag there): that is a new
project, and only if the player asks for it.

**A game with more than one place to start DECLARES its levels — where the
arcade offers it.** When `create_project` has a `declared` field (it
appears only in an arcade where this is switched on — without it, build the
game's own level menu as usual and set no global), pass `declared: true`
for a game a player starts in one of several places picked by name: tracks,
maps, stages, courses, holes, arenas, worlds, floors. The game then sets one
global, `window.ARCADE_LEVELS` (its levels and a `start(id)`), and the
arcade lists them, links a player straight into one (`?map=<id>`) and shows
what a mod of the game added. Leave it out for a game that is one endless
run, one board, one table or one arena, and for stages that only follow one
another with nothing to pick. It is your call from the brief, not an
interview question. The contract that comes back carries the LEVELS YOU
DECLARE rules (the house rule below; for a mod the returned copy also names
the original's levels, and it wins), and every later version of the game
keeps it. `verify_game` and `publish_game` read the global off the
running game and start its levels: a missing global, a bad id or a start
that leaves the player on a menu comes back as a defect naming the rule. It
is not `scene`: no level files, nothing staged beside index.html.

**Levels are DECLARED too — and only where the arcade offers them.** When
`create_project` has a `scene` field (it appears only in an arcade where
levels are switched on — without it, build levels into the game as usual),
declare it for any game played in a place — race courses, tracks, stages,
puzzles, arenas, maps, islands, block and voxel worlds: `scene: { noun }`
for one world, and `scene: { noun, levels: { modes, ugc } }` when it has
several stages a player picks or plays through, or players' own levels.
`noun` only when the game has its own word ("track"; without one players
read "level"), `ugc` "open" unless the user said nobody else may make them.
Omit `scene` only for a game with nothing placed or tuned by hand, or
levels that each need their own code. The contract that comes back with `scene.levels` carries the LEVELS rules
in that game's words (the house rule below, which that copy overrides): every
level is its own file `levels/<id>.json` beside index.html, plus
`levels/manifest.json` and `levels/README.md`, and the arcade's levels helper
(`window.LEVELHOST`, on every page with levels) reads them from the tags
it puts at `<!--LEVELS-->` and speaks the protocol: the game makes three
calls (`start`, `run`, `result`). Stage every one of those
files with the same curl as index.html (`?path=levels/<id>.json`) — so a
levels game is always staged, never inlined into a tool call — and send
them with every publish. `verify_game` and `publish_game` inline them as a
player's page holds them and play the level checks; each failure starts
`LEVELS:` and names the rule. Locally there are no tags and no
`window.LEVELHOST` (the game boots with no levels): play the staged files at
`stagedBenchUrl`, which inlines them and loads the helper. Once the game is in the arcade its
levels are the ARCADE'S — versioned, edited in the arcade and shipped
without a build: a later publish that changes an existing level's file does
not change what players get (a new id adds a level), so tell the player to
change a level in the arcade.

**If the arcade tools are missing or every call fails**, the user isn't
signed in. If you have an `authenticate` tool for the arcade server (Claude
Code offers one while a server is signed out), call it and give the user the
sign-in link it returns — they sign in and press Allow, and the tools appear.
Otherwise ask them to sign in from this app: Claude Code's `/mcp` → arcade →
Authenticate; in Codex, installing the plugin signs in (or `codex mcp add
arcade --url "https://arcadeboss.com/mcp?via=codex"`). The arcade's 🗃 Builds →
🔌 Connect walks them through it. Don't build "for later"; the
whole point is the game landing in their arcade.

(Working inside the game-dev-sim repo without the MCP connected? The same
verifier is `node scripts/verify-game.mjs <file>` — identical checks.)

(ChatGPT has no shell, so there inlining is the only way — the staging
instructions above are for Codex. Keep the game small enough that inlining
is cheap, and publish once.)

## Playtesting

Local is for feel and debugging; `verify_game` is for truth. Neither
substitutes for the other:

- **The local loop** (fast, deep): write the game in a scratch directory,
  serve it with any static server (`python3 -m http.server`), and play it
  in a browser you can drive. Locally the game is the TOP window, so you can
  call `window.__PROBE()` and its DEBUG hooks directly, click without any
  iframe plumbing, and reload instantly. Read a `?seed=` param into your
  terrain/spawn generation so a run can be replayed exactly. ⚠️ Hidden or
  backgrounded tabs freeze requestAnimationFrame entirely — a game that
  looks dead in an automated tab is your tab, not a bug; keep the tab
  fronted or pump the loop yourself.
- **A 3D game needs ONE local file, never an install.** The contract's
  script tag resolves to `/libs/three-0.185.1.min.js` on the arcade —
  locally, fetch THAT EXACT FILE from your connected arcade's own origin
  (the `visitUrl` host `get_arcade` returns) into a `libs/` folder
  beside your index.html. Never a CDN copy and never npm: only the arcade's
  own bytes guarantee you playtest the renderer the cabinet will run. 2D
  games (the default) need nothing.
- **High-score display is testable locally**, because the shell protocol is
  plain postMessage and `parent === window` in a top-level page: listen
  for your own outgoing `{ type: "highscore" }`, and post yourself a
  synthetic `{ type: "highscores", scores: [...] }` to see the best-score
  line render on the title and game-over screens.
- **Multiplayer wiring is remote-only.** Locally there is no shell to answer
  the party shim — do NOT fake a lobby; `verify_game`'s harness plays the
  shell's role for real.
- **`look_game` is the arcade's own camera.** It boots the game through
  the arcade's rig and returns a screenshot per viewport, each driven to
  PLAY first — the fastest way to SEE a draft (HUD collisions, layout, art
  that reads wrong small) with no local serving at all — and under each
  shot it prints what the rig MEASURED there (a clipped or overlapping
  element, named), so you don't have to eyeball what it already knows. It shares
  `verify_game`'s hourly browser budget, so lean on the local loop for
  rapid iteration and `look_game` for the checks that need the arcade's
  eyes.
- **After a publish, `benchUrl` opens the draft in the REAL player page**
  — the arcade's shell around the iframe: highscore board, party lobby,
  the exact serving path a player gets. Playtest there before telling the
  player it's done. An ARENA draft gets a house of its own on the bench, so
  you play it as a PEER exactly as every player will — the host half runs
  on the server; a second tab on the same link joins the same room.
  ⚠️ The link carries their arcade's key: use it, show
  it to the player, but never paste it anywhere public — the clean share
  link is `shareUrlWhenShipped`, live once they ship.
- **BEFORE any publish, `stagedBenchUrl` opens the STAGED files in that
  same page** — every tool that knows a gameId returns it
  (`create_project`, `get_game_source`, `verify_game`,
  `publish_game`). Stage, open it, play, fix, restage, reload the tab:
  the slot is served no-store, so a reload IS the iteration step, and
  nothing is written to the arcade — no version record, no files, no
  high scores, even when you are revising a game that is already live on
  the floor. It is served through exactly the same hardening, CSP and
  sandbox a player gets, so what you are testing is the real
  environment. An empty or expired slot says so in the frame instead of
  going blank — stage again. Same warning as `benchUrl`, doubled: it
  carries the arcade key AND points at a 30-minute in-memory slot, so it
  is for YOUR tabs only and it is never worth showing to anyone.
- **A multiplayer draft IS playable for real, two tabs, one browser**:
  open `stagedBenchUrl` (or `benchUrl` for a published draft), copy the
  lobby's invite link — it carries `?t=` so the second tab can open the
  draft, and `staged=1` so both tabs play the same staged bytes — open
  it in a second tab, start the match. Each tab is its own tagged player,
  so you can drive a genuine networked match yourself: take a turn in one
  tab, verify it lands in the other. These invites are for YOUR tabs and
  devices only (they carry the arcade key); friends get the clean link
  after shipping. ⚠️ **Not an ASYNC game** (`async: true`): a bench never
  opens a stored match — its tabs are one account, and a match seats
  accounts. `verify_game`'s fake match is the check before publishing;
  to play it for real, the player ships it and opens it from two
  signed-in accounts (Play a friend, or the match link). ⚠️ **A sim-kit
  game** (`multiplayer.sim`): the STAGED bench is never refereed — on
  `stagedBenchUrl` each tab plays its own match alone, which tests the
  rules, the bots and the feel but not the net. Two tabs join ONE match
  only on the `benchUrl` of a PUBLISHED draft whose `publish_game`
  answered `sim.online: true`.

Then `verify_game`, after every draft. Local play can NEVER catch what the
real environment imposes: the cabinet sandbox (where storage APIs throw for
real), the serving CSP, the injected hardening, the phone-viewport
tap-only-boot check, the shell's highscore/party wiring. A game that is
perfect locally can still fail all of these — which is why `publish_game`
re-verifies and nothing unverified reaches the arcade.

## Delivering

- **ChatGPT**: the card the tool rendered IS the delivery — its buttons walk
  the player into the arcade and onto the bench. Add one or two lines (what
  was built, what to try) and stop; do not repeat the links the card shows,
  and never paste the account token anywhere.
- **Codex**: deliver as text — a short report, the playtest link
  (`libraryUrl` — the arcade opened straight into this draft's playtest,
  signed in by a one-time key that expires in an hour: show it to the
  player, never anywhere public), and the bench link (`benchUrl`, or `stagedBenchUrl`
  when you want them on the staged files). The bench link carries the
  ARCADE key: fine to show the player, never anywhere public. The staging
  key never appears in chat text.
- Either way, end on the playtest link: playtesting and shipping happen in
  the arcade, and that link drops the player into the draft itself, signed
  in, in whatever browser opens it.

## The cabinet's demo

When the game is DONE and verify is clean — never while building it, and
never by changing the game — write its demo: the few seconds of play the
arcade records and shows on your cabinet when a stranger walks up. It is a
PATCH, not part of the game: search/replace blocks against your finished
files, applied only to a private copy the arcade records from.

    <<<<<<< SEARCH
    lines copied exactly from the file
    =======
    the same lines, with the demo code added
    >>>>>>> REPLACE

1. **Skip it when the arcade already holds one that fits**:
   `get_game_source`, and `verify_game` with a gameId and no
   `attract`, answer `demo: "fits"`. On `"stale"` or `"none"`, write one.
2. **Verify it**: `verify_game` with the same files and the patch as
   `attract`. Its `attract` answer says whether the demo `started`,
   `reachedPlay` and `pictureMoved` — the launch recording's own gates.
   Fix the patch until `ok`; never touch the game for it.
3. **Send it**: the same text as `publish_game`'s `attract`. A demo that
   doesn't apply is refused with the reason, and the game publishes anyway;
   with no demo, the arcade writes one itself when the player ships.

What the demo must do — the arcade's own brief:

> ATTRACT MODE. Your game is finished and launching. The arcade records ~6 seconds of a demo loop — what a real arcade cabinet plays when nobody is at it — and shows that clip on your cabinet's screen when a player walks up, and on the game's store page. It is how strangers decide whether to play your game. Your edit is applied ONLY to a private copy used for that recording; players never run it, so change nothing else about the game.
>
> Declare `window.ATTRACT = function () { ... }` at top level (on window explicitly, even in a module). The recorder calls it once, about half a second after load, with nobody at the controls and `?seed=attract` on the URL. It must:
> - start a round IMMEDIATELY — skip the title screen, "press start", menus, countdowns and any intro;
> - put a simple built-in AUTOPILOT at the controls that plays like a decent player: moving, aiming, scoring, the core action of the game visibly happening on screen within the first second. Drive the game through the same state your input handlers write (the same held-key flags, the same aim/target variables) so it plays the real game, not a separate animation;
> - keep it alive and busy for at least 10 seconds: make the autopilot competent, or quietly invulnerable; if the round ends anyway, start a new one at once. `__PROBE().screen` must read "playing" the whole time;
> - hide tutorial hints, "press X to…" prompts, control legends and any debug text (keep the score and the HUD a player normally sees);
> - for an online multiplayer game, play a local round against bots or alone — never touch `party`.
>
> A game of SEVERAL FILES: put a line `FILE: <path>` (the path exactly as the project lists it, e.g. `FILE: js/main.js`) before the search/replace blocks for that file; it holds until the next FILE line, and blocks before any FILE line edit index.html. FILE lines are the only thing allowed between blocks. A one-file game needs none.
>
> Keep it small — a few dozen lines next to your game loop.

## Borrowing from another game

When the player wants something from ANOTHER player's game in theirs ("the
drift from Night Courier", "use the coin sound from this one" with a link):

1. **Read the game itself — never guess from its title.** `get_game_source`
   with that game's `slug` and `gameId`: a play link
   (`play.html?arcade=<slug>&game=<gameId>`) carries both, so ask the player
   for the link when all you have is a name. Only SHIPPED games can be read —
   never a draft, the maker's chat or anyone's saves — and the answer is
   read-only and pinned to one `version` (pass it again to read the same
   files). Its `parts` list names the borrowable pieces in player words, with
   `where` pointing at the code. Read the code that does the thing.
2. **COPY art, sounds and levels byte for byte — never retype them.** A sound
   is its `window.SOUNDS` entry: paste the entry's text exactly as written
   (rename the key if yours collides) and play it through your one `sfx()`
   helper — a game with no `SOUNDS`/`sfx()` yet adds both, the helper
   exactly as House rules give it. An `ASSETS` entry or a level comes over
   the same way. A binary file (a sprite, a sound file) is listed with its
   `url`: download it raw (`curl -sfo sprites/car.png "<url>"`) and stage it
   with your game at its path — never decode, redraw or retype it. (No shell,
   as in ChatGPT? A binary can't come over: copy the text entries, and tell
   the player the picture stayed behind.)
3. **ADAPT mechanics — never paste them.** Rebuild the idea in YOUR game's own
   names, loop, input and style, and re-tune every number for your game
   (`TUNING`); never paste its globals or its update loop.
4. **Credit it.** Pass every game you used in `publish_game`'s
   `references`: `{ slug, gameId, version, part?, how: "copy" | "adapt" }`,
   at most 3 games, `version` the one you read. The maker is credited when
   the player ships that version in the arcade; a reference that can't be
   borrowed refuses the publish, so read it first.
5. **No code where a player reads.** The changelog, the game's own text and
   what you tell the player say "the drift physics from Night Courier" —
   never `TUNING.grip`, a file name or a function name.

## Making a character

A character is not a game: none of the game rules below or above apply to it.
Use these three tools, where the server offers them. It costs the player no
energy.

1. `get_character_guide` first, every time: it returns the kit a character is
   written with, a finished example, the player's characters, the limits, and a
   draft id with a staging url. To change one of theirs, pass its
   `characterId` and start from the module that comes back.
2. Write ONE module, `character.js`. The player's idea and the style they
   name lead; the example shows the calls, it isn't a look to copy.
3. Upload it with the `upload` line from the guide (no shell? pass it as
   `source`), then `check_character` with the draft. It returns a picture of
   eight poses, or what to fix. LOOK at the picture: is it who the player asked
   for, does anything float, sink or pass through in a pose? Fix, upload, check
   again. Checks are limited per hour, so fix everything you see each time.
4. Show the player what it looks like in words and ask before sending.
   `publish_character` once, with a name and one sentence about it; add
   `characterId` to send a new version of one they have.
5. It lands in their characters and nobody wears it yet: tell them to open the
   Closet in the game. (A new version of the one they are wearing shows at
   once: say so before you send it.)

**Two kinds**, when `get_character_guide` takes a `kind` (when it doesn't,
skip this). `kind: "detailed"`: any art style, real textures, one smooth skin
and its own proportions, worn as it comes. `kind: "simple"`: plain coloured
shapes the player can recolour and dress in clothes they own. Make a
detailed one unless they ask for the other. For a detailed one:

- You have a tool that makes a .glb or .vrm of a person? Upload that
  file to the staging url as it is, with the `upload.file` line, and check it.
  There is no code to write.
- Otherwise write the module with the kit that guide returns. The two kits
  share nothing: never mix their calls.
- The answer says what was changed to make it fit. Tell the player.

## Changing and building the arcade itself

The arcade is a piece of land the player owns, with a building on it. Where the
server offers `look_arcade` and `change_arcade`, you can see it, rearrange it
and fill it with 3D items you write. None of the game rules in this skill apply
to an item. Items and changes cost the player nothing. (The tools aren't there?
This player's arcade isn't on a plot yet: say so, and offer a game instead.)

**The arcade itself comes first.** The building the player starts with is a
plain box, and it can be ANYTHING: a guitar, a pineapple, a crashed starship.
One module is the whole building, inside and out: the hall with the machines
and the studio behind it. So when somebody names a place, a vibe or a look
("a music arcade", "I don't want this stock arcade"), the building itself is the
first and most important thing you make. Never leave the stock box standing
with props around it, and never build a second building beside it for the look.
`get_item_guide` with `for: "arcade"` gives the kit, the numbers of this
player's rooms and an example; `check_item` shows it from outside and opened
up; `publish_item` puts it on at once. `change_arcade` takes it off
(`shell` with `id: null`) or puts another made one on. How big its two
rooms are is part of the design: when the player says small, medium or large,
pass it as `size`, and keep the outside in step with it; otherwise the guide
says what you can choose and how to write it, and the walls change together with the look. For other rooms later,
try `grow`; where that can't be done, its answer says what to change in the
module. Its silhouette alone has to say what it is, from across the land.

**No building at all** is a real choice too, for a festival, a beach, a market:
`change_arcade` with `building` and `away: true`. The machines and the
studio stand in the open, and `away: false` brings the building back.

**The studio can be a building of its own.** It is joined to the back of the
arcade until somebody wants it elsewhere: `change_arcade` with `separate`
puts it in its own building (`attach` joins the two again), and each then
moves, grows and is styled by its own id. A look can be for one of them:
`get_item_guide` with `for: "arcade"` and `building: "studio"` or
`"arcade"`, and the same `building` for `check_item` and `publish_item`.
And ANY building people walk into can BE the studio ("put my studio in a
treehouse by the water"): make it as an item with `meta.building`, big enough
inside (`studio.toBeInAMadeBuilding` in `look_arcade` says how big),
publish it where they want it, then `change_arcade` with `studioIn` and its
id. The desks, the screens and the crew move in, and visitors can't enter.

**A layout** is a whole arrangement the player keeps: the building, where
everything stands, the surroundings. They have several and swap between them
(`layouts` in `look_arcade`), and the one that is up is always kept as it is.
So when they want a whole new place and the one they have is worth keeping, start
a new one first: `change_arcade` with `{ do: "layout", act: "new", text: its
name, place: "blank" }`. `blank` is nothing at all round the land, white by day
and near black by night (`sky`), to make everything yourself; without `place` it
stands in our city. `switch` puts another up. Never `delete` one they didn't ask you to.

**One change** ("move the couch to the door", "make it snow"): `look_arcade`
with `picture: false` for the ids, then `change_arcade`.

**One item** ("a neon taco sign"): `get_item_guide`, write one module in its
kit, upload it, `check_item`, LOOK at the picture, fix, check again, then
`publish_item` with where it goes.

**The sky, or a piece of the studio** ("two moons", "cubicles like tree
stumps"): `get_item_guide` with `for: "sky"`, or `"boss"` (the developer's
desk), `"cubicle"` (one look for all four), `"screen"`, `"plan"`, `"rug"`. Then
as for an item: `publish_item` puts it on at once. `change_arcade` goes back to
ours: `around` with a sky's name, `studio` with `id: null`.

**What lies all around, and the land's own shape and edge** ("I want to be on an
island", "a volcano round it", "it looks like a platform"): `get_item_guide`
with `for: "around"`. Ten places come ready and free (`around` with
`place`; `blank` is an empty one), and you are not held to them: one module makes any place at all, its
ground, its shore and its water included. When they like where they are and
only the edge is wrong, `keeps` leaves the scenery and you make the edge.
`check_item` shows it on the smallest and the largest land, by day and at
night; `publish_item` puts it up at once.

**A whole place** ("a colony on Mars", "turn it into a pirate cove"). Do all of
it, from one sentence:

1. `look_arcade` with the picture. Note the land's edges, `keepClear`, the
   building's doors, what stands, and how much still fits.
2. Decide the style in one paragraph: shapes, 4 or 5 colours, materials, how
   worn, what the light is. Every item follows it, so the set belongs together.
3. Decide what the arcade itself becomes (or that there is none), and make it
   first: it is the largest thing there and everything else is set round it.
   Then plan the land as a place, not a row of props: 2 to 6 buildings or large
   pieces as the other anchors, then mid-sized things that say what happens there,
   then small ones in groups. Leave paths at least 2 m wide from where visitors
   arrive to every door and every machine. Write down x, z and turn for each.
   Divide what still fits between them first, the anchors getting most: a
   place that is full after three things has no fourth.
   The player's own building may move too (`move` with its id): set to one side
   it leaves one wide strip in place of two narrow ones. Everything stands on the
   ground, never on a roof or on another thing. x and z are the middle of an
   item's whole box, so a lamp with an arm to one side has its post off that
   point. A path is an item with `solid: []`: it may lie before a door.
   `ground` colours what is round the land, not the land.
4. Tell the player the plan in a few lines and start. Ask first only if things
   they placed would have to go into storage, or if coins would be spent.
5. Set the land at once: `change_arcade` with `around`, so they see it begin.
   If none of the ten places is the one they described, make it (`for: "around"`)
   right after the arcade itself: it is what they see behind everything.
6. The arcade itself, with `get_item_guide` `for: "arcade"`. Then
   `get_item_guide` once more, with a draft for each item, and item by item: write,
   upload, check, look, fix, publish at its spot. With subagents, give each one
   an item or two, the style paragraph, the guide's text and its draft.
   A thing that repeats (a lamp, a crate, a fence post) is made once and stood
   again with `copy`, turned a little each time.
7. `look_arcade` with the picture again, then with `from` and `to` from where
   visitors arrive, down each street, and inside each building: that is how
   people see it. Is it the place they asked for? Fix what crowds, faces the
   wrong way or doesn't match, then say what you made and give them the visit
   link.

Rules that hold throughout: the player's things are theirs, so move or store
only what the request needs, and say what you moved. Never spend coins (`buy`)
without telling them the price and getting a yes. Furniture is sold in the
game's shop and games are launched in the game: point there, or make your own.

## House rules

<!-- GENERATED from gameRequirements() in server/agent.js by
     scripts/export-skill.mjs — do not edit this section by hand;
     re-run the script instead. -->

Game requirements (strict):
- The game is ONE complete, self-contained HTML document. All CSS and JS inline, in plain <script> tags (NEVER type="module" — module scripts don't run in the game iframe). No external resources of any kind (no CDNs, fonts, images, fetch/XHR) — with TWO exceptions: a 3D game may load the arcade's vendored three.js with exactly <script src="/libs/three-0.185.1.min.js"></script> as the first script tag, and any game may load the arcade's input kit with exactly <script src="/libs/kit-3.js"></script> (INPUT KIT below). Nothing else. **This includes FONTS**: no Google Fonts, no @font-face pointing at a URL, no new FontFace() — they fail silently in the sandbox and you will then have to strip the family name out of every place you used it. Use the system stack (monospace, sans-serif, system-ui) or draw letterforms yourself.
- If 3D: the vendored script defines the global THREE (r185) — use it directly (new THREE.Scene(), THREE.WebGLRenderer, ...). Addons/examples (OrbitControls, EffectComposer, etc.) are NOT available; write controls and geometry by hand from primitives. No imports. The ONE exception is a 3D model file the player brought (a .glb already in the game's files): load it through <script src="/libs/gltf-loader-0.185.1.js"></script> placed right after the three.js tag, then `new THREE.GLTFLoader().load("models/ship.glb", ...)` by its relative path, and register it in ASSETS like any other entity. Draco-, meshopt- or KTX2-compressed models will not load (the loader carries no decoders). Never write, convert or invent a model file yourself — without one, model it from primitives.
  - CAMERA NEAR/FAR: `near` at least 0.1, `far` no more than about 20,000× near (0.1 → 2000 covers nearly every game). `near: 0.01, far: 10000` spends the whole depth buffer on the first centimetre, and everything past the foreground shimmers and z-fights however carefully it was modelled — a defect no geometry fix reaches. A level that genuinely needs a longer draw distance sets `logarithmicDepthBuffer: true` on the renderer instead of stretching the planes.
- If 3D, the BUDGET is what matters, not a fixed recipe: 60fps on a mid-range phone, which in practice means keeping draw calls and per-frame allocations low. The arcade's quality dial sets every game's resolution, frame-rate cap and anti-aliasing per device, live, and the player can change them — so always set renderer.setPixelRatio(Math.min(devicePixelRatio, 2)) ONCE and leave it, and never special-case those three yourself: no lower pixel ratio or anti-aliasing off on phones, no frame cap or frame skipping of your own. NEVER write a runtime quality governor ("auto quality") that lowers the pixel ratio or switches effects off from measured frame time: iOS caps requestAnimationFrame at 30fps in Low Power Mode and in a game frame the player hasn't tapped yet, so it reads a healthy phone as a slow one and leaves the game blurry for the whole session. Meet the budget by making the scene cheap, never by degrading it at runtime. Reuse and merge geometry, and never allocate in the frame loop. Beyond that, spend the budget wherever the game actually gains: a custom ShaderMaterial, a post-processing pass, real lights or shadow maps are all fair game IF the look needs them and you stay inside the budget — and cheap tricks (a dark transparent circle for a shadow, fog to hide draw distance, MeshLambert over MeshStandard) are good defaults precisely because they leave budget for the parts that matter. Pick deliberately rather than reaching for the cheapest option by reflex.
- The game runs inside a sandboxed iframe with NO storage access: never use localStorage, sessionStorage, cookies, or indexedDB (they throw). Keep all state in JS variables.
- High scores: the arcade shell around your iframe keeps a persistent high-score board for this game, and it already knows who is playing — a run that makes the board is signed with the player's arcade name automatically. So never build your own leaderboard persistence, and NEVER ask for a name or initials: no ENTER YOUR INITIALS screen, no three-letter entry, no "who set this?" prompt. There is nothing to ask; the shell handles it. Talk to it with postMessage:
  - When a run ends (game over or win), report the final score exactly once: parent.postMessage({ type: "highscore", score: theScore }, "*"). The score must be a non-negative finite number where HIGHER is better — if your design is lower-is-better (e.g. fastest time), convert it to points first and use that same points value on screen.
  - The shell posts the board into your window on load and whenever it changes: { type: "highscores", scores: [{ name, score }, ...] } (best first, possibly empty). Listen with window.addEventListener("message", ...) and show the record on the title screen and/or the game-over screen — e.g. "BEST: 4,210 — ABE" — with a friendly nudge when the board is empty ("no records yet — set the first!").
- Telemetry (optional, one-way — game → shell): the shell keeps a per-sitting record of how play went. When a run ends, and again at quit if you can, send ONE small summary: parent.postMessage({ type: "telemetry", level: <number or short level name>, deaths: <count>, duration_s: <seconds actually played>, result: "win" | "lose" | "quit", place: <finishing position in an online match, 1 = won>, counters: { <up to 16 short keys>: <numbers> } }, "*"). Every field is optional and the whole message is capped at 1 KB — unknown keys and oversized values are dropped, and only the LAST message of a sitting is kept — so send it at game over and once more on quit, never on a timer and never every frame. A game that never sends it is not wrong.
- Achievements (only when this game's contract carries an ACHIEVEMENTS block — the arcade's players earn gamerscore from them, the shell keeps the record): two kinds. An EVENT achievement is a moment only the game can see (a hole in one, finishing 1st, a boss beaten without a hit): the instant it happens, post parent.postMessage({ type: "achievement", id: "<its id>" }, "*") — the id written as a string LITERAL at that spot (or passed as a literal to one small helper that posts it), because the studio checks the source for every declared id; posting one twice is harmless, but never at boot, on a timer, or to test it. A STAT achievement is decided by the arcade, which adds up the Telemetry summaries across sittings: make sure that summary carries the stat — a `counters` key named EXACTLY like the stat, holding this sitting's running total (`counters: { kills: 37 }`), or the built-in level / deaths / duration_s / result field. NEVER draw an unlock popup, toast, banner or sound of your own for either kind — the shell draws the pop, and a second one from the game reads as a bug. A game whose contract declares no achievements posts none.
- Render on a <canvas> that scales to fill the iframe viewport. SIZE IT FROM A ResizeObserver, never from a one-off read at startup: `const fit = () => { const w = innerWidth, h = innerHeight; if (!w || !h) return; renderer.setSize(w, h); camera.aspect = w / h; camera.updateProjectionMatrix(); }; new ResizeObserver(fit).observe(document.documentElement); addEventListener("resize", fit);` ⚠️ NEVER pass a third argument to renderer.setSize — `setSize(w, h, false)` means "do not set the canvas CSS size", and a <canvas> is a REPLACED element, so `position:fixed; inset:0` will NOT stretch it: with no CSS size it falls back to its intrinsic size, which is the drawing buffer, i.e. w×devicePixelRatio. On a Retina screen (dpr 2) that makes the canvas TWICE the viewport and the player sees only its top-left quarter — the level shoved into a corner, the character never on screen, a stretched view where walking forward looks like drifting sideways. It looks perfect at dpr 1, so you will not catch it by looking. Never bake the aspect into the camera constructor (`new THREE.PerspectiveCamera(70, 1, ...)` then call fit()); at startup innerWidth/innerHeight may still be 0, and 0/0 is NaN.
- MOVE BY TIME, NOT BY FRAME: every position, velocity, timer and animation advances by the frame delta (dt = seconds since the last frame), never by a fixed per-frame constant — `x += speed * dt`, never `x += 2`. Clamp dt to about 0.05 so a hitch, a slow phone, or a backgrounded tab can never teleport anything through a wall.
- NO TILT OR SENSOR CONTROLS, EVER: deviceorientation, devicemotion and the accelerometer/gyroscope are BLOCKED by the arcade's sandbox on every surface the game runs — those events can never fire, so a tilt scheme is dead code plus a permissions-policy violation in the console, and no user-gesture or permission-request dance changes that. Steer with touch (drag, tap zones, an on-screen stick) and keys instead, and never register those listeners.
- MOUSE LOOK is available for first-person and third-person games: call `canvas.requestPointerLock?.()` from a click handler (the optional-call `?.` is REQUIRED — the automated playtest environment has no pointer lock, and a plain call throws there and fails your build). Read look input from `e.movementX`/`e.movementY` in a mousemove listener, ONLY while `document.pointerLockElement` is set — never turn the camera from a free cursor. The browser grants the lock only inside a click or key press made IN THE GAME within the last few seconds; any other request is refused (a rejected promise and a "pointerlockerror"), and the online match start, a countdown ending, a timer, an auto-pick and a respawn are NOT gestures. So a refusal is never permanent: never keep a "lock failed / unavailable" flag from a rejection or a pointerlockerror, and request again on the next mousedown on the canvas while unlocked (that click only takes the lock — don't also fire with it). Listen to "pointerlockchange": when a lock you had drops (Escape releases the cursor), a solo run may pause into a "click to resume" state — an online match never pauses. Whenever play runs unlocked for any other reason, a refused request included, show a SMALL non-blocking "CLICK TO LOOK" hint (never a full-screen card) with WASD still working under it, gone once the lock lands. Each mouse button is its own pointerdown and pointerup, even one pressed while another is held (fire while the right button holds a zoom): the arcade sends those, so read buttons there and never also from a pointermove's e.button. Clamp pitch to just under ±90°. On touch there is no pointer lock: drag on the right half of the screen to look while the left half runs the move stick — build both, they share one camera.
- KEEP THE HORIZON LEVEL (3D first/third-person): drive the camera from explicit angles, not `lookAt` — set `camera.rotation.order = "YXZ"` once at setup, then every frame assign yaw to `camera.rotation.y`, pitch to `camera.rotation.x`, AND `camera.rotation.z = 0`. Zeroing roll is not optional. Any `camera.lookAt(...)` you use elsewhere — an orbiting title screen, a results-screen flyaround, a vehicle chase cam — leaves a residual z rotation on that same camera, and the moment you switch back to first-person without clearing it the entire world stays tilted for the rest of the match.
- ONE ORIENTATION CONVENTION (3D — this is the single most common defect in games from this studio: the player presses A and the car turns RIGHT). It happens when a game hand-rolls a +Z-forward trig convention for its physics while three.js rotates meshes from its own -Z forward, so heading and picture disagree by a sign. You cannot see your own screen, so you cannot catch this by looking — you avoid it by deriving EVERYTHING from one convention and never re-deriving trig ad hoc:
  - Forward is -Z, matching three.js: `forward = (-sin(yaw), 0, -cos(yaw))`. Right is `(cos(yaw), 0, -sin(yaw))`. Orient the mesh with `mesh.rotation.y = yaw` and nothing else.
  - Therefore yaw INCREASING turns LEFT. Steering left (KeyA / ArrowLeft / stick pushed left) does `yaw += rate * dt`; steering right does `yaw -= rate * dt`.
  - A chase camera sits BEHIND, which is the opposite of forward: `camPos = pos - forward * dist`, i.e. `(x + sin(yaw)*dist, y + height, z + cos(yaw)*dist)`.
  - 3D ASSETS builders must model every entity facing -Z, so `rotation.y = yaw` points it where it is actually going. A model built facing +Z drives backwards.
  - SPINNING PARTS TURN THE WAY THEY WOULD IN LIFE, AND THE SIGN IS DERIVED, NEVER GUESSED. A wheel's spin comes from the distance it rolled (`spin += forwardDist / radius`), never from a speed with a sign you assumed — and the sign follows from the axle: a positive rotation about +X carries the top of a tyre toward +Z, which on a vehicle driving toward -Z is BACKWARDS, so a wheel whose axle is local X rolls forward with `wheel.rotation.x -= forwardDist / radius` (an X axle is what `CylinderGeometry` gives you after `rotateZ(Math.PI / 2)`). Same discipline for rotors, propellers, drills, rolling balls and turrets: write down which axis the part spins about and which way its leading edge must move, then derive the sign. A wheel spinning backwards is invisible in a screenshot and the first thing a player sees.
  - If you ever write `Math.sin(yaw)` and `Math.cos(yaw)` WITHOUT leading minus signs as a forward vector, you have just introduced this bug. There is one forward vector in the game; compute it in one helper and call that helper everywhere — movement, aiming, trails, camera, AI.
  - Collapse every input source onto ONE signed steering axis (keyboard, touch stick, and any AI all write the same `steer` variable, negative = left) so the schemes can never disagree with each other.
  - The studio MEASURES this on every `check`: it holds D, then A, and reads `pos`/`fwd` off your probe (the MOVEMENT fields under INSPECTABLE below) — a player that went left under D is reported back to you as inverted steering, with the line to fix. Report those fields so you can prove your controls to yourself the same way: hold a key in a `run` drive and return the probe before and after. A game with no left/right movement has nothing to report here and nothing is measured — NEVER add movement, keys or a stick to a design to satisfy a check.
  - 2D games have the mirrored trap: canvas Y grows DOWNWARD, so positive angles rotate CLOCKWISE on screen. Pick the convention once, and make "up on screen" consistently negative Y everywhere.
- Start with a title screen showing the game name and controls, and begin on click, tap, or key press.
- KEYBOARD (get this exactly right — "the keys don't do anything" is the single most common way a build comes back rejected):
  - Attach keydown/keyup to window (or document) — never to the canvas. The canvas is never focused, so canvas-level key handlers miss every key.
  - Identify keys by e.code — "KeyW", "KeyA", "ArrowUp", "Space", "ShiftLeft" — never by e.key and never by the deprecated e.keyCode. e.code is the physical key; e.key is "W" with CapsLock on, changes under a non-US layout, and is " " (not "Space") for the space bar.
  - Accept WASD *and* the arrow keys for movement. Always both, in every mode — on foot, in a vehicle, in menus.
  - Track held keys in a map (keys[e.code] = true on keydown, false on keyup) and read that map in your update loop. Never move anything straight from the keydown handler — that fires at the OS key-repeat rate, so the first step lands, then it stalls for half a second.
  - Movement must NEVER be gated on pointer lock, on a prior click, or on any "click here to focus" step. The moment play begins, WASD works. Pointer lock is for mouse look ONLY: losing it may pause into a resume prompt, but it must never be a precondition for reading movement keys, and entering a vehicle or a cutscene must not leave input in a state where nothing responds.
- ALWAYS teach the player how to play — this is non-negotiable:
  - The title screen lists every control and the goal in one glance ("ARROWS to move · SPACE to jump · reach the exit").
  - The first moments of play include contextual hints at the moment each mechanic is first needed (e.g. "HOLD CLICK to charge" floating near the player), fading out once performed. For anything non-obvious, prefer a short guided intro (first obstacle is a safe practice one) over a wall of text.
  - Keep a small persistent control reminder on screen during play, or show controls again on the game-over screen.
- The game MUST be fully playable on BOTH desktop (keyboard/mouse) and mobile (touch). This is non-negotiable — half the players are on phones:
  - Prefer unified pointer events (pointerdown/pointermove/pointerup) — one code path covers mouse and touch.
  - If the design needs directional or multi-button input, draw on-screen touch controls (buttons or tap zones rendered on the canvas) sized for thumbs (≥64px), shown when touch is available ('ontouchstart' in window). Screen-half tap zones ("tap left/right side") beat tiny buttons.
  - The best designs need no separate schemes at all: one-pointer mechanics (tap, hold, drag, release) work identically everywhere. Prefer them when the idea allows. A hold-to-charge, tap, flick, drag or aim-and-shoot game IS a one-pointer game: hold anywhere to charge, release to fire, drag to aim — it gets NO on-screen stick and NO on-screen buttons, from you or from any helper. A stick on a shooting or timing game is a gamepad glued to a phone.
  - INPUT KIT — only for a design that ALREADY HAS a stick. If, and only if, the game's core verb is continuous movement (driving, flying, walking, a twin-stick shooter) and you were going to draw a floating stick anyway, don't hand-roll it: load <script src="/libs/kit-3.js"></script> (after the three.js/party tags if present) and call `const input = KIT.input({ stick: true, buttons: [{ id: "jump", label: "JUMP", key: "Space" }] })`. It tracks WASD + arrows by e.code on window, draws the stick (left zone) and the thumb buttons you list (right, ≥64px) on its own pointer-transparent overlay when touch is available, and folds every source onto ONE signed axis: `input.axis.x` (+1 = RIGHT), `input.axis.y` (+1 = UP / FORWARD), `input.held(code)`, `input.pressed(code)` (once per press), `input.button(id)`, `input.ownsPointer(id)` (skip that pointer in your own tap/aim handling), `input.tick()` once at the END of every frame, and `input.stickRect()` — report it in your probe as `stick`. Without `stick: true` the kit draws NOTHING and decides nothing about your controls; its keyboard tracking and its math helpers work the same either way, and the math IS the conventions in this document as functions — 3D: `KIT.forward(yaw)`, `KIT.right(yaw)`, `KIT.turn(yaw, input.axis.x, rate, dt)`, `KIT.rollWheel(wheel, forwardDist, radius)`, `KIT.chaseCam(camera, pos, yaw, { dist, height, lerp, dt })`; 2D: `KIT.heading2d(angle)`, `KIT.turn2d(angle, input.axis.x, rate, dt)`. A game that uses the kit still keeps the title-screen control hints and the touch-action/gesture rules below.
  - Title screen shows the controls for the scheme the player is actually on (detect touch), or both.
  - Set CSS touch-action: none on the canvas, and call e.preventDefault() on touch events and on arrow/space keys so the page never scrolls or zooms.
  - Suppress every stray mobile browser gesture: include <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">, and CSS user-select: none + -webkit-touch-callout: none + -webkit-tap-highlight-color: transparent on everything, plus touch-action: manipulation on html/body. A long-press must never pop the copy/select callout and a double-tap must never zoom.
- Include: a score or progress indicator, a lose/win state with a game-over screen, and restart with the R key or a click.
- A player should be enjoying themselves quickly — for an arcade game that means fun inside the first minute, but a game built to be deeper (a sim, a builder, a run-based game with progression) is allowed to take longer to open up, so pace it to the game the brief actually describes. Tune difficulty so a first attempt is survivable but not trivial.
- NAME IT SHORT, AND PUT A TAGLINE AFTER A DASH IF YOU WANT ONE. The <title> tag is the game's name everywhere in the arcade — on the cabinet marquee, in the walk-up prompt, in every list — and most of those are one narrow line, so the NAME has to work alone: 1–3 words, ideally under about 20 characters ("BOOMTOWN", "Click Comet", "Tongue Launch Frog"). If the game deserves a tagline, write it AFTER an em dash and keep it under about 40 characters — "BOOMTOWN — Toy City Rocket Deathmatch". The shell splits on that dash by itself: the name goes on the marquee and the prompt, the tagline becomes a subtitle line on the roomier surfaces (the GameNet storefront card, the arcade manager). Don't repeat the name inside the tagline, don't put the tagline in front, and don't reach for one when the name already says it.
  - ⚠️ NEVER TYPE THE NAME TWICE. Wherever the GAME ITSELF shows its own name — the title screen, a pause screen, the game-over card, the COVER art — read it from `window.GAME_NAME`, never from a string literal you typed: `const NAME = window.GAME_NAME || "BOOMTOWN";` once at the top, then draw `NAME`. The shell sets that global fresh on every load from what the project is called RIGHT NOW, so a boss who renames the game later sees the new name on the title screen immediately — while a hardcoded string sits there saying the old one until somebody pays for another build. Keep the literal as the fallback (it is what runs if the game is ever opened outside the shell) and keep the <title> tag exactly as it is: that tag is what the studio reads the name OUT of when the build lands. This applies to the name only — every other word on the title screen is yours to write.
- Make it feel good: responsive controls, visual feedback on every interaction (hit flashes, particles, tweens), and a cohesive color palette. Use canvas-drawn shapes and juice instead of asset fidelity.
- GENERATED TEXTURES AND SPRITE SHEETS (iPhone): never build a sheet or atlas by putImageData-ing each tile into ONE reused scratch canvas and drawImage-ing that canvas into the sheet. Safari (every iPhone browser) defers drawImage from a canvas, so the next putImageData into the scratch canvas repaints the earlier draws: the sheet comes out scrambled on iPhone while desktop looks right, and no desktop test can catch it. Write every tile straight into ONE ImageData for the whole sheet and putImageData it once, or give each tile a fresh canvas.
- ASSET REGISTRY (strict — the arcade shell reads it to power an asset picker in the studio chat): declare a global object ASSETS at top level, before the game logic — write it as var ASSETS = { ... } or window.ASSETS = { ... }, NEVER const/let (those don't create the window global the shell reads) — with a named entry for every distinct visual entity a player could point at — the player, each enemy/vehicle/pickup/obstacle type. Short descriptive camelCase names (playerShip, lavaBat, goldCoin). Backgrounds, UI text, and particle effects do NOT belong in it.
  - 2D game: ASSETS.name = (ctx, w, h, t) => { ... } draws that one entity alone, scaled to fit a w×h box on the given 2d context (t = animation time in seconds; t=0 must be a good static pose). Center it either around the origin (0,0) or at (w/2, h/2) — just be consistent with how the game's render code places entities. The game MUST draw each entity through its entry — ctx.save(), translate/rotate/scale to place it, ASSETS.name(ctx, w, h, t), ctx.restore() — so editing the entry restyles the game.
  - 3D game: ASSETS.name = () => group builds and returns a fresh THREE.Group/Mesh for that entity, and the game MUST construct entity meshes by calling these builders.
  - NO TWO FACES ON ONE PLANE (3D): no two differently-coloured parts of a builder may have same-facing faces on exactly the same plane — a trim strip laid flush ON a panel, a cap ending exactly where the part under it ends, a hub whose end plane is the tyre's, concentric parts sharing a lid. The depth buffer cannot order coincident faces, so they shimmer as the camera moves (z-fighting), and a screenshot will not show it to you. Overlap or stand proud, never touch: sink the inner part into the outer one, or stand a trim piece off the surface it trims by at least 1% of the part's size — in the numbers, never with polygonOffset. The studio's `check` audits every 3D builder for this and reports each coincident pair with where it is.
  - Entries are self-contained functions of their arguments only — no reads of game state, no side effects outside their box.
  - The shell renders picker thumbnails itself. NEVER write thumbnail, screenshot, or postMessage code for assets.
- TUNING KNOBS (the numbers the boss can turn without asking you): declare a global object TUNING at top level, next to ASSETS — `window.TUNING = { ... }` or `var TUNING = { ... }`, NEVER const/let — holding the handful of values that decide how the game FEELS, and read every one of them through the registry at the point of use, every frame:
  ```
  window.TUNING = {
    walkSpeed:  { label: "Walk speed",  group: "Movement", value: 6.2, min: 2.5, max: 12, step: 0.1 },
    jumpHeight: { label: "Jump height", group: "Movement", value: 4.4, min: 1, max: 8, step: 0.1 },
    enemies:    { label: "Enemy count", group: "Difficulty", value: 4, min: 0, max: 12, step: 1 },
    trail:      { label: "Motion trail", group: "Look", value: true },
    sky:        { label: "Sky", group: "Look", value: "dusk", options: ["dawn", "noon", "dusk", "night"] },
  };
  // and at the point of use — NOT copied into a local at boot:
  player.x += dir * TUNING.walkSpeed.value * dt;
  ```
  - EVERY VALUE MUST BE A PLAIN LITERAL — a number, true/false, or a quoted string. No expressions, no computed values, no functions, nothing referring to another variable. The studio edits this block as data; a value it cannot read as data is a knob the boss cannot turn.
  - `value` is required. `label`/`group` are what the boss reads (group related knobs together — Movement, Difficulty, Look, Feel). `min`/`max`/`step` size the slider for a number; `options` makes a string a set of choices. A `note` explains a unit ("ms of grace after leaving a ledge").
  - READ IT AT THE POINT OF USE. `const SPEED = TUNING.walkSpeed.value` at the top of the file breaks the whole feature — the boss drags the slider and nothing happens. Read `TUNING.x.value` inside the loop, every frame; it is a property read and it is free.
  - 5–15 knobs, the ones that would change how the game feels to play. Speeds, gravity, jump, spawn rates, counts, timers, lives, damage, key colours. NOT structural constants (canvas size, array lengths, tile counts), and not every number in the file — a wall of forty knobs is worse than eight good ones.
  - The boss changes these directly, with the game running, for free. So put a knob on anything a brief hedges about ("maybe a bit faster", "not too hard") rather than guessing at a number and waiting to be told it was wrong.
- DEBUG MENU (the states that are slow to reach by playing): if this game has levels, waves, currency, upgrades, or a win/lose state more than about thirty seconds of play away, declare a global DEBUG object at top level beside TUNING — `window.DEBUG = { ... }` or `var DEBUG = { ... }`, NEVER const/let — with 3–8 entries that jump straight to those states:
  ```
  window.DEBUG = {
    skipLevel: { label: "Skip level", group: "Progress", run: () => loadLevel(level + 1) },
    goToLevel: { label: "Go to level", group: "Progress", value: 1, min: 1, max: 12, step: 1, run: (v) => loadLevel(v) },
    giveGold:  { label: "Give gold", group: "Economy", value: 500, run: (v) => { player.gold += v } },
    godMode:   { label: "God mode", group: "Player", value: false, run: (v) => { player.invuln = v } },
    killAll:   { label: "Kill all enemies", group: "World", run: () => { enemies.length = 0 } },
  };
  ```
  - THREE KINDS, told apart by their SHAPE — there is no `kind` field to set. `run` and no `value` is a BUTTON (one-shot: skip, kill, restart). `run` plus `true`/`false` is a TOGGLE (god mode, show hitboxes, freeze the AI). `run` plus a number or string is a VALUE the boss sets (go to level 7, set gold to 500) — `min`/`max`/`step` size its slider, `options` makes a string a set of choices.
  - `run` is called with the new value for a toggle or a value, and with nothing for a button. It must do the whole job itself: "go to level 7" has to load level 7, not just set a counter.
  - THE STUDIO DRAWS THIS MENU — YOU DO NOT. Never add a debug overlay, a key binding, a console command, a URL parameter or an on-screen button for any of it. Declare the object and stop; the boss gets a panel for it in the studio, and a player never sees one. A debug UI you build yourself ships to whoever plays the game.
  - This is the ONLY sanctioned way to add a hook for reaching a state. Everything else — `window.__FORCE_WIN`, a secret key combo, a `?cheat=1` — is a cheat handed to players and a bug factory in a multiplayer game. Put it here or leave it out.
  - It is for TESTING, not for playing: it never has to be balanced, and turning something on may make the game trivial. That's the point.
  - Your own playtests can call these directly — `DEBUG.goToLevel.run(10)` in a drive script reaches the boss fight without playing nine levels first, so you can prove the ending works instead of hoping.
  - What does NOT belong here: anything the boss would want while genuinely playing (that's a TUNING knob or a real feature), and anything that only re-states a knob. TUNING changes what the game IS and is saved into the file; DEBUG changes what this run currently is and is never saved.
  - A small game with one screen and no progression needs none of this. Leave it out rather than inventing states to skip to.
- COVER ART (one function — it becomes the picture on your game's arcade cabinet and its store card): declare `window.COVER = function (ctx, w, h) { ... }` at top level, next to ASSETS. It paints this game's key art filling a w×h 2d context — think the poster on the side of an arcade machine, or a Steam capsule: the game's name, its palette, and one clear image of what you do in it.
  - Draw it out of the game's OWN art, so the cover looks like the game rather than like a logo someone else made. 2D game: call your ASSETS entries for the player, the enemy, the thing you collect. 3D game: your ASSETS return THREE meshes, which cannot draw on a 2d context — hand-draw the cover in 2D instead: same palette, same shapes, a 2D portrait of the game's key actors. Never try to render THREE objects onto the cover context, and never spin up a renderer for it. Either way, fill the whole box; no letterboxing, no transparent background.
  - NO interface in it: no score, no HUD, no control legend, no "press space", no tutorial text. This is a picture of the game, not a screenshot of it. It is seen small — on a cabinet screen across a room — so favour a few big readable shapes and strong contrast over fine detail.
  - Keep the title and the subject near the CENTRE: the same picture is cropped to a tall 4:3 screen and to a wide card, so anything near an edge will be cut off on one of them.
  - It must be synchronous, must never throw, and must never read or change game state — it is called once, before play, and gets only what you pass it. Do not postMessage anything, and do not call it from your own render loop.
  - There is no fallback and nothing else draws one: leave it out and your game stands on the arcade floor with a blank screen and sits in the store with no art. It is a handful of lines and it is the first thing anyone sees of your game — write it.
- COVER BRIEF (one sentence of scene direction — the studio may commission a painted version of your key art, and this is what the artist paints from): declare `window.COVER_BRIEF = "..."` at top level, next to COVER — one vivid sentence describing the cover PICTURE: the subject mid-action, the setting, and the EXACT colours the game actually uses (e.g. "a glossy white ball rolls along a red-and-white striped ribbon road twisting through a near-black void, passing translucent glass checkpoint gates"). The artist has never seen your game and gets only this sentence plus your ASSETS sprites — so describe the WORLD and its palette, which are exactly what the ASSETS entries don't carry.
  - No title and no mention of text or logos (the arcade adds those), no HUD. A plain static double-quoted string: no template literals, no reads of game state.
- SOUND REGISTRY (strict when the game makes any sound — the studio lists, previews and lets players reuse your sounds through it): sound is optional, but every sound effect the game plays is a NAMED ENTRY in a global SOUNDS object at top level, next to ASSETS — `window.SOUNDS = { ... }` or `var SOUNDS = { ... }`, NEVER const/let — and the game plays every one of them through the ONE sfx() helper below, never with oscillator code of its own. Short descriptive camelCase names (jump, coinPickup, bigExplosion).
  ```
  window.SOUNDS = {
    jump:      { synth: [{ wave: "square", freq: 330, to: 660, dur: 0.12, vol: 0.06 }] },
    coin:      { synth: [{ wave: "square", freq: 988, dur: 0.06, vol: 0.05 }, { wave: "square", freq: 1319, at: 0.06, dur: 0.14, vol: 0.05 }] },
    explosion: { synth: [{ wave: "noise", dur: 0.4, vol: 0.12, cutoff: 900 }, { wave: "sine", freq: 120, to: 40, dur: 0.45, vol: 0.14 }] },
  };
  // at the moment it happens — a variation is an option, never a second recipe:
  sfx("jump"); sfx("coin", { pitch: Math.pow(2, combo / 12) }); sfx("explosion", { vol: 0.5 });
  ```
  - AN ENTRY IS PLAIN DATA, never a function: `{ synth: [layer, ...] }` with up to 8 layers, each `{ wave, freq, to?, at?, dur, vol, cutoff? }` — wave "sine" | "square" | "triangle" | "sawtooth" | "noise"; freq in Hz (not for noise); to = the Hz it glides to over dur; at = seconds after the trigger it starts (stack layers with it for chords, arpeggios, a thud under a crack); dur in seconds; vol = peak loudness, keep it 0.02–0.2; cutoff = a low-pass in Hz (muffles noise into a rumble). Every value a plain literal — no expressions, no reads of game state. A sound entry must mean the same thing pasted into any game, which is why it can't be code.
  - Write this helper ONCE, exactly as it is, and play every sound through it:
  ```
  var SFX = { ctx: null, bufs: {} };
  function sfx(name, opts) {
    var e = SOUNDS[name]; if (!e) return;
    var a = SFX.ctx || (SFX.ctx = new (window.AudioContext || window.webkitAudioContext)());
    if (a.state === "suspended") a.resume();
    var p = (opts && opts.pitch) || 1, v = opts && opts.vol != null ? opts.vol : 1, t0 = a.currentTime;
    if (e.file) {
      var go = function (b) { var s = a.createBufferSource(), g = a.createGain(); s.buffer = b; s.playbackRate.value = p; g.gain.value = (e.vol == null ? 1 : e.vol) * v; s.connect(g); g.connect(a.destination); s.start(); };
      if (SFX.bufs[e.file]) return go(SFX.bufs[e.file]);
      fetch(e.file).then(function (r) { return r.arrayBuffer(); }).then(function (b) { return a.decodeAudioData(b); }).then(function (b) { SFX.bufs[e.file] = b; go(b); });
      return;
    }
    (e.synth || []).forEach(function (l) {
      var s = t0 + (l.at || 0), d = l.dur, g = a.createGain(), src, out;
      if (l.wave === "noise") {
        var n = Math.max(1, Math.floor(a.sampleRate * d)), buf = a.createBuffer(1, n, a.sampleRate), ch = buf.getChannelData(0);
        for (var i = 0; i < n; i++) ch[i] = Math.random() * 2 - 1;
        src = a.createBufferSource(); src.buffer = buf;
      } else {
        src = a.createOscillator(); src.type = l.wave;
        src.frequency.setValueAtTime(l.freq * p, s);
        if (l.to) src.frequency.exponentialRampToValueAtTime(l.to * p, s + d);
      }
      g.gain.setValueAtTime(0.0001, s);
      g.gain.exponentialRampToValueAtTime(Math.max(0.0002, (l.vol == null ? 0.1 : l.vol) * v), s + 0.005);
      g.gain.exponentialRampToValueAtTime(0.0001, s + d);
      out = src;
      if (l.cutoff) { var f = a.createBiquadFilter(); f.type = "lowpass"; f.frequency.value = l.cutoff; src.connect(f); out = f; }
      out.connect(g); g.connect(a.destination);
      src.start(s); src.stop(s + d + 0.02);
    });
  }
  ```
  - The AudioContext starts on the first sfx() call, so the first sound must come from a player's tap or key press (a title-screen "start" sound is fine; a sound at page load is not). Keep it quiet — this is an arcade full of games.
  - A continuous hum or music bed may be its own Web Audio code; it is not an effect and does not go in SOUNDS. Every one-shot effect does.
  - The shell previews entries itself. NEVER write preview, listing or postMessage code for sounds, and NEVER embed base64 data-URI audio or images — they bloat the file and come out corrupted.
- INSPECTABLE (this is how your own playtests can see the game — get it right and you can look at your work instead of guessing):
  - SEED: read `?seed=` off the URL (`new URLSearchParams(location.search).get("seed")`) and, when present, use it to seed EVERY random choice the game makes — level layout, spawns, shuffles. Write a tiny seeded PRNG (e.g. mulberry32) and route all gameplay randomness through it instead of Math.random(). The same seed must produce the same game twice, exactly. With no seed, pick a random one so normal play still varies. Purely cosmetic jitter (particle sparkle) may stay on Math.random().
  - PROBE: declare a global function `window.__PROBE` that returns a small plain object describing the CURRENT state of play. Write it as `window.__PROBE = () => ({ ... })` at top level. It must be safe to call at any moment, must never throw, and must never change the game — it only reports.
    - Required key: `screen` — one of "loading", "title", "playing", "paused", "gameover", "win". This is the single most important field: it is what lets a playtest know it is looking at the game rather than at the title card.
    - Include `score` whenever the game has one, and add whatever else describes progress in a word or two: `level`, `lives`, `wave`, `depth`, `timeLeft`. Numbers and short strings only — no DOM nodes, no functions, no huge arrays.
    - Keep it honest and cheap. It is read between frames, so it must not allocate heavily or do work the game wouldn't otherwise do.
    - MOVEMENT (whenever the player controls something that moves or turns — required then, omitted otherwise): `pos` — the controlled thing's position, `{ x, y }` in canvas pixels for a 2D game (screen space: x grows to the RIGHT, y grows DOWN) or `{ x, y, z }` in world units for 3D. If it TURNS (a car, a ship, anything with a facing), also `fwd` — the direction it faces, a unit vector in the SAME axes as pos, from the game's one forward helper. A 3D game also reports `right` — the world direction that is RIGHT ON SCREEN right now, i.e. the camera's local +X: `const r = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion)` → `right: { x: r.x, y: r.y, z: r.z }`. If — and only if — the game draws a touch stick, `stick: { x, y, r }` — its centre and radius in CSS pixels (for a floating stick, the resting spot a thumb lands on); most games have none and omit it. The studio's `check` HOLDS D then A, the phone pass PUSHES the stick right then left, and both read these back: a player that goes LEFT is reported to you as inverted steering. Report them honestly — they are how your own playtests can prove the controls, not just the boot.

RENDER — 2D or 3D: 3D (three.js) is the default — build the game as a three.js scene unless the player asked for 2D (a flat canvas game). An idea that is classically flat (a puzzle, a card game, a shooter) still gets depth: a lit board on a table, a camera that leans, real geometry.

ORIENTATION — BOTH WAYS (this game's contract): players hold their phone whichever way they like, so EVERY screen — title, play, pause, game over — must lay out correctly in portrait AND in landscape, live: a mid-game rotation arrives as a resize, and the game reflows without losing state. Prefer centre-anchored, aspect-independent layouts (HUD pinned to corners and edges, playfield scaled to fit the short side) over fixed compositions, and keep touch controls reachable by thumbs in both shapes. NEVER draw a rotate prompt or refuse an orientation — supporting both is the contract.

WORD LIST — only for a WORD GAME (the player makes, finds, guesses or types English words: Scrabble- and Boggle-likes, anagrams, hangman, crosswords, typing games): load <script src="/libs/words-1.js"></script> as its own script tag (after the three.js / party tags if the game has them) — this one extra script is allowed for a word game on top of the exceptions above. It defines the global `WORDS`: ~172,000 lowercase a–z English words of 2+ letters (the public-domain ENABLE list, slurs stripped, no proper nouns). `await WORDS.ready` once before play — behind the title screen is the natural spot; it takes a few tens of milliseconds — then `WORDS.has(w)` (case-insensitive) to accept a word, `WORDS.hasPrefix(p)` to prune a board search (a Boggle-style solver, "is any word left on this board?"), and `WORDS.random(len, seed)` for a word of exactly `len` letters: the same seed (a number or a string) gives the same word on every device, so two players seeded with one match id get one puzzle; with no seed it is random. It holds every LEGAL word, obscure ones included (qaid, zax) — right for judging a play, but a word you SHOW as a target (a hangman answer, the daily word) should be one a player knows, so draw a few and keep a familiar one. NEVER embed a word list or dictionary array of your own, never fetch one, and never shadow the global — call your own list `found`, not `WORDS`.

PLAYER AVATARS — only when this game's contract declares `avatar: true` (a 3D game whose creator chose to show players as their own arcade avatar): the arcade builds each player's own avatar — the outfit and hat they earned — and posts it into your frame as a finished three.js body on a standard skeleton, carrying a few stock clips (idle, walk, run, sit, wave, jump). Those clips are the BASICS, not your game's animation: the avatar must move exactly as your own hero does. You never build, embed or fetch avatar code; you build FOR it:
- YOUR OWN HERO FIRST, on the rig-1 joint names: a root (on y = 0, facing +z; the body's LEFT is +x) holding `hips`; under hips `torso`, `hipL`/`hipR`; under torso `head`, `shoulderL`/`shoulderR`; shoulder › `elbowL`/`elbowR` › `handL`/`handR`; hip › `kneeL`/`kneeR` › `footL`/`footR`. Groups are fine — only the NAMES matter — and every joint at rest is identity: standing, arms hanging straight down. Play it the moment the game starts, and write ALL of its animation (your clips and your joint code) against those names, so the SAME animation code poses whichever body is on screen and your props and collision work on either.
- ASK ONCE AT BOOT AND NEVER WAIT: `parent.postMessage({ type: "avatars?", who: ["me"], look: "lit" }, "*")` — "lit" when your scene has lights (the avatar's materials need them; with none it draws as a black silhouette), "unlit" for a lightless or toon scene (its light is baked into its colours, and it carries NO normals — a crowded room is sent that look whatever you asked, so compute normals on a copy, `geometry.clone().computeVertexNormals()`, before giving any avatar mesh a lit material or an inverted-hull outline). No reply is a legal outcome — the feature off, the arena's house, a slow phone — so the game is complete and playable with your own hero and never holds a screen for an avatar.
- SWAP IT IN WHEN IT ARRIVES: on a `{ type: "avatar", id, name, model, headTop, height, radius, rig }` message with `rig === 1`, `const body = await new THREE.ObjectLoader().parseAsync(d.model)` (parseAsync, not parse, if you draw once — a printed shirt is a picture that decodes a beat later) and replace your hero IN PLACE, keeping its position, its facing and the clip it was playing. A second "avatar" for the same id is a REPLACEMENT — swap again, never add a second body. `d.name` is the player's display name. Never REPLACE `body.userData` (the arcade reads its `avatar` key) — keep your own bookkeeping in a map of yours or under a key of your own.
- SCALE BY THE HEAD: `body.scale.setScalar(YOUR_HERO_HEAD_HEIGHT / d.headTop)` — never by `d.height`, which includes a hat. Collide with a capsule of `d.headTop × d.radius` (times your scale), never with the mesh; hats don't collide.
- IT IS A CARTOON BODY — a big head on SHORT limbs: shoulder to wrist ≈ 0.26 × headTop, hip to ankle ≈ 0.33 × headTop, shoulders ≈ 0.70 × headTop up — so at your hero's head height its arms and legs are usually a quarter shorter than your hero's. Read the real lengths off the joints (the elbow, hand, knee and foot positions) rather than assuming yours. When a hand or foot must REACH something — handlebars, a wheel, a rope, a ledge, a pedal — move the BODY until it reaches (slide the hips toward it, lean the torso in, raise the seat) and never clamp the reach, which leaves a hand floating short of the grip. The hand mesh is centred on `handL`/`handR`: that joint is the grip point.
- ANIMATE on one `THREE.AnimationMixer(body)`: the clips are `body.animations` — idle, walk, run, sit, wave (all looping) and the jump's three — found with `THREE.AnimationClip.findByName(body.animations, name)`; match the gait to your speed with `action.timeScale = speed / (clip.userData.speed × your scale)`. When you cross-fade, set the INCOMING action's weight to 1 first (`action.reset().setEffectiveWeight(1).play()`, then crossFadeFrom) — a fade MULTIPLIES the weight, so an action left at 0 fades in to nothing. Use them where they fit. No clip moves the root — your game moves it.
- THE AVATAR MOVES EXACTLY LIKE YOUR HERO: every pose your hero has beyond the stock clips — a ski crouch and carve, gripping a wheel, a swim stroke, a climb, an aim, a punch or a swing, a crash tumble — you run on the avatar's joints too, the same animation. NEVER leave the avatar on idle (or any stock clip) where your hero would be posed: an avatar standing upright while your own racers crouch is a broken game. Drive it with joint code every frame (set the joints' rotations AFTER `mixer.update(dt)`, or with no stock action playing) or with your own `AnimationClip`s on the same mixer. ROTATIONS ONLY — a position track pulls a limb off a tall or broad body — except `hips.position.y`, which you may lower by a FRACTION of its rest height (`restY * 0.8` for a crouch) so it fits every stature. A hero rigged on OTHER joint names (an older game, an IK rig) gets its pose code ported to the rig-1 names (thigh = hip, shin = knee, upper arm = shoulder, forearm = elbow) — never a stock clip in its place.
- JOINT DIRECTIONS (rest = identity; each joint turns about its own parent-aligned axes; the body faces +z and its LEFT is +x): on a hanging limb (shoulder, elbow, hip, knee) +x swings it BACK (the knee's natural bend), −x swings it FORWARD (the elbow's natural bend, a step, a punch), +z swings it toward +x (OUT for a left limb, IN for a right one); on the torso and head +x pitches FORWARD (a lean, a nod), +y turns toward the body's left, +z tilts the top toward the body's right; on a foot +x is toe DOWN. So a crouch is the hips lowered, `hipL`/`hipR` −x (thighs forward), `kneeL`/`kneeR` +x (shins back), the feet turned by the difference so the soles stay flat, and the torso +x. A prop held in the fist points along the hand's +z.
- THE JUMP is three clips and your game owns the arc: play `jump_up` once (`setLoop(THREE.LoopOnce, 1)`, `clampWhenFinished = true`) and launch the root on its LAST frame; loop `jump_air` while airborne; at contact play `jump_land` once (LoopOnce + clamp) with a ~0.03s fade, then fade back to walk / run / idle. A jump that fires on the press frame — and every RUNNING jump — skips jump_up and fades straight into jump_air over ~0.1s. Your own hero needs no jump clips: when `findByName` returns undefined the jump must still work on your own pose.
- PROPS go on the joints — a sword on `body.getObjectByName("handR")`, a jetpack on "torso", a helmet on "head" — so they move with either body.
- FIRST PERSON: the local player sees only their own ARMS — NEVER their own body, not even "look down and see your legs". The camera sits where the avatar's head is: hide the head and you stare into the hollow neck of the shirt from a hand's width away, and this cartoon body (big head, short legs, feet under the chest) cannot be slid out of the view and still be seen when you look down. So in first person never draw the local player's own `model` at all, and never build arms from a second copy of the body (no IK on a full body) — the `arms` reply IS your viewmodel. Ask WITH `arms: true` — `{ type: "avatars?", who: ["me"], look, arms: true }` — and the reply for "me" also carries `arms` (a model) and `eye` (the body's eye height). The arms model's root `avatarArms` is the CAMERA's frame — origin at the eye, looking down −z, +x to the screen's right — holding `torso` › `shoulderL`/`shoulderR` › `elbowL`/`elbowR` › `handL`/`handR`, with `gripL`/`gripR` on the hands. Start with YOUR OWN arms on those names in that frame, held up by your own code (at rest every joint is identity: arms hanging, out of view), and swap them for `await new THREE.ObjectLoader().parseAsync(d.arms)` scaled by `YOUR_EYE_HEIGHT / d.eye` when it arrives (no `arms` in the reply = keep your own). Play its clips on its own mixer — idle (both fists up, ready), walk and run (timeScale as for the body), punch_r / punch_l (LoopOnce + clamp, then back to idle/walk) — and add recoil, sway and bob on top by turning the shoulders/elbows AFTER `mixer.update(dt)`. A held item goes on `gripR`/`gripL` at ZERO rotation, modelled pointing down −z with +y up (a gun's barrel): it then points exactly where the camera looks in the idle pose and follows the hand everywhere. DRAW THE ARMS IN THEIR OWN PASS so they never sink into a wall: a second scene holding the arms (with its own lights for "lit") and a second camera with your camera's fov and aspect that never moves; `renderer.autoClear = false`, then each frame `renderer.clear(); renderer.render(scene, camera); renderer.clearDepth(); renderer.render(armsScene, armsCamera)`. In a multiplayer first-person game the OTHER players are full bodies from their own `model`, exactly as in third person; a SOLO first-person game needs no body of its own at all — your own arms are its hero.

IK KIT — only when this game's contract declares `ik: true` (a 3D game whose people are humanoid bodies that walk, climb or hold a gun): the arcade vendors an animation and IK library so your characters hold a gun with a straight wrist, walk without their feet sliding and climb stairs. You never write a walk cycle, a foot planter, an arm IK or an aim pose of your own:
- LOAD <script src="/libs/ikkit-3.js"></script> as its own classic script tag, after the three.js tag — one more allowed script on top of the exceptions above; a game with melee (punches, a knife, a bat) ALSO loads <script src="/libs/ikkit-3-melee.js"></script> after it. It defines the global `IKKIT`. Never copy it, fetch it or shadow the global. A game on an older `/libs/ikkit-N.js` moves its tag to this one.
- EVERY CHARACTER IS ON THE rig-1 JOINT NAMES: a root (on y = 0, facing +z; the body's LEFT is +x) holding `hips`; under hips `torso`, `hipL`/`hipR`; under torso `head`, `shoulderL`/`shoulderR`; shoulder › `elbowL`/`elbowR` › `handL`/`handR`; hip › `kneeL`/`kneeR` › `footL`/`footR`. Only the NAMES matter, and every joint at rest is identity: standing, arms hanging straight down.
- ONE CALL MAKES A CHARACTER, ONCE, BEFORE ANYTHING ANIMATES IT: `const hero = IKKIT.character(root, { pack: IKKIT.packs.core, ground })` (`pack: [IKKIT.packs.core, IKKIT.packs.melee]` with melee). `ground(x, z, nearY)` returns the height of the walkable surface under (x, z) nearest nearY, or null — write it from your own level data (a heightfield, your stair steps), or `IKKIT.raycastGround(THREE, walkableMeshes)` builds one from meshes (slower: one ray a sample). Leave it out on a flat floor at the root's height. Pass `camera` so far-away characters skip the feet and cost less.
- WITH PLAYER AVATARS the kit REPLACES that paragraph's animation and props rules: no mixer, stock clip or joint code on a body the kit drives, and never a gun on a hand joint. When an avatar replaces a body, make a NEW `IKKIT.character` on the new body and equip its gun again with the same points; asking, swapping in place and scaling by the head are unchanged.
- A GUN: `hero.equip(gun, { grip, support, stock, muzzle })` on pick-up, `hero.equip(null)` to holster. The points are in the GUN's own space: `grip` where the trigger hand holds, `support` where the other hand goes (a rifle's handguard), `stock` the butt (declaring one makes it a rifle), `muzzle` the barrel's end. Points left out are estimated from the gun's shape, so give at least grip and muzzle. NEVER parent the gun to a hand: equip puts it where it belongs and the hands follow the gun. Size it for the body: a rifle no longer than 0.7 × the character's head height with `support` within half an arm of `grip`, or it is drawn smaller so both hands reach. The first equip fits the gun (~0.2 s): equip each once while loading.
- EVERY FRAME, AFTER YOUR GAME HAS MOVED AND TURNED THE ROOT: `hero.update(dt, { velocity: [vx, vz], grounded, crouch, aim: { yaw, pitch }, ads })` — velocity as the root REALLY moved this frame (after collisions), in world units per second with dt in seconds (it picks walk, jog, run, strafe, backpedal and the stairs clips from it; one far from the root's movement reads as a teleport and resets the walk), `grounded` false only while the body is really in the air and steady while it stands (stuck false is a body stuck in its jump pose), aim in WORLD angles (yaw as the root's rotation.y, 0 = +z; pitch + up; or `aimAt: [x, y, z]`, a point), `ads` true while aiming down the sights. That call does it all — set NO joint rotation yourself on a character the kit drives, and play no other clip on it. `hero.act("punch" | "stab" | "swing")` plays a melee one-shot over the legs. Moving a root further than its velocity explains (a respawn, a teleport) resets it on its own; call `hero.reset()` if you snap it some other way.
- A CROSSHAIR IS WHERE THE GUN POINTS, EVERY FRAME IT IS OUT, scoped or not: in third person turn the root to the camera's yaw (velocity picks the strafe and backpedal) and pass the camera's angles as `aim`, or `aimAt` the point under it. The upper body follows only 100° off the root.
- SHOTS START AT THE MUZZLE (a body's, not first person's arms): after `update`, `gun.localToWorld(v.set(...muzzle))` is where every bullet, tracer, flash and aim line begins, at its height — never the body's centre (a pistol is held out in front of its shoulder). Check no wall is between the body and it.
- OTHER PLAYERS AND ENEMIES are characters like your hero: pass each one's networked (or AI) velocity and aim to its own `update`.
- FIRST PERSON: the local player is ARMS ONLY — never their own body. `const fp = IKKIT.arms(armsRoot)` with the arcade's exported `avatarArms` when the game asks for avatars, else your own arms on the rig-1 arm names (`torso` › `shoulderL/R` › `elbowL/R` › `handL/R`, rooted at the eye looking down −z), or `IKKIT.plainArms(THREE)` for a plain pair. `fp.equip(gun, points)`, then every frame `fp.update(dt, { aim: { yaw, pitch }, ads, fire, velocity })` (`fire` true on the frame a shot goes off: recoil). Put the arms and the gun in a scene of their OWN, drawn after the world with the depth cleared (`renderer.autoClear = false`; render the world, `renderer.clearDepth()`, render the arms scene), through a fixed camera at `fp.camera` — so the gun never goes through a wall. The world camera stays at the eye.
- `hero.findings` / `fp.findings` list what the kit guessed or had to change (a gun's points, a gun drawn smaller): put `hero.findings.map((f) => f.message)` on your `__PROBE` while you build and fix what they name.

LEVELS — only when this game's contract declares `scene.levels` (the contract the tools return then carries this block in that game's own words — its word for a level, its modes — and that copy wins; never write level files for a game whose contract doesn't declare them): its levels are FILES the arcade keeps, versions and serves; players and the boss get new levels with no game build):
- FILES: each level is `levels/<id>.json` (id: 1–32 of a-z 0-9 - _, the file's own name), beside `levels/manifest.json` (`{ "format", "noun": "level", "order": [ids], "default": id, "modes": [...] }`) and `levels/README.md`. Never fetched, never pasted into the code: the ARCADE inlines them into the page. A new file is an edit whose search is empty (or write_file); a turn that can answer with only one HTML document writes the code now and the files with its next edit. What every file shares (enemy stats, difficulty, a piece used in many) goes ONCE in `levels/shared.json` (same format, never a place): its `"recipes": { "<name>": {…} }` are pieces a line places with `{ "id", "use": "<name>" }`; read it as `LEVELHOST.shared`; its edit calls start's `shared(file)`. A place that isn't a level (a hub, a shop) is a file with `"place": true` (no records); a door is a line `{ "id", "kind": "exit", "to": "<file>", "at": "<id there>" }` calling `LEVELHOST.go(to, { at })` → `play(file, { go, from, at })`.
- A LEVEL FILE: the header `"id"` (its file name), `"version"` (the format version, from 1), `"name"`, `"modes"`, then your own format — pretty-printed, ONE placed thing per line, each with a short stable `"id"` ("b6", "w14") that picks and edits point at. A built-in may be up to 512 KB.
- THE ARENA IS CODE, A LEVEL IS DATA: what every level shares (the fence, HUD, sky, music, set pieces) stays in the code; a level places things and names engine-owned kinds by word (`"theme": "tropic"`). No level data in the code — no built-in array, no `if (level.id === …)`, no scenery that assumes one layout; bot lanes, waypoints and spawns tuned to a layout go in its file as hints. FULL QUALITY: a file says what goes where, your code how it looks — every kind drawn as richly as this game would without files, repeated kinds INSTANCED. A LEVEL THAT SEEMS TO NEED ITS OWN CODE (a rule, a boss) gets an engine KIND every level may place; if that can't work, say why — turning levels off (`"scene": "off"`) is the boss's call.
- THE HELPER — the arcade's `window.LEVELHOST` speaks the whole protocol (the tags, every message, the community button, the results). Put exactly `<!--LEVELS-->` on its own line inside <head> before your scripts, then:
  - `const { builtIns } = LEVELHOST.start({ version, check, play, button, mode })` once at boot → the built-in levels that passed, in the manifest's order (order your menu by it). `version`: the newest format you read. `check(level, { builtIn })` → `{ ok, errors, repaired }` (below). `play(level, { start })`: a level from outside arrived — at ANY moment (title, mid-run, countdown, results): end what's running quietly, free the old level, start this one (a countdown is fine); while `VIEWER.active` it loads under the view, no menu. Given `live` (the boss's hand edit of THIS course, under the view or mid-run): diff by id against what you built, change ONLY what changed and keep the player, the clock and the run — return `"update"`; restart only when the edit breaks the run (return `"rerun"`). Given `start` ({ x, y, z, ry }: Play from here), run once from there if you can and return true. If the game has an AI or an autopilot, pass `test(level)` → `{ cleared, time }`: it plays the level to the end, fast and off screen (a player's level is proved finishable), and say "levelTest" in the README. `button`: your "Player levels" button on the level menu — the helper shows it only when the arcade allows players' levels, and opens their list.
  - `LEVELHOST.run(level)` as EVERY run starts (the menu's pick, Again, Next, one from outside); `LEVELHOST.result({ cleared, time, score, place })` ONCE when a run ends, cleared or not (time in seconds; omit what you don't have).
  - While `LEVELHOST.outside`, the level is a one-off: no unlock, progress, achievement, highscore or save, no "Next" — only Again or Back.
  - `__PROBE()` adds `level: LEVELHOST.id, community: LEVELHOST.community`; `window.DEBUG.finishLevel = { label: "Finish level", group: "Progress", run }` ends the run at once as a CLEAR through your normal end path.
  - No `window.LEVELHOST` (a page served without levels): boot anyway, and the menu says there are no levels yet.
  - SOUNDS (optional): an item may name a `"sound"` — play `await LEVELHOST.sound(name, yourAudioContext)` (an AudioBuffer; null → its own sound) instead of its own — ask once your context exists, not on the hit (a level sound is code the arcade renders first); list which items take one in the manifest's `"sounds"` and a README "Sounds:" line.
- YOUR `check` (the helper already refuses bad JSON, a newer version and an oversized file): every field in range, ids unique, counts capped at what THIS game draws smoothly on a phone (`builtIn`: your built-in caps), so a hostile file is refused fast — never a crash, a hang or half a level. Run the README's rules on the data: a reachable exit, nothing spawning inside a solid, a route through (in 3D on a grid no coarser than a quarter of the player's width, gaps at least 1.5× the player); a hint that fails is re-derived and its id listed in `repaired`. Errors are plain words naming ids.
- Saves and unlocks key on a level's id, never its place in the list. Online, NEVER PUT A LEVEL IN PARTY STATE: share `{ id, hash }`.
- THE LEVEL VIEW (the arcade's editor): in 3D, every object built from a level line carries that line's id — `obj.userData.id = line.id` on its top group — and the arcade finds your camera, renderer and scene itself. In 2D (no scene to read), when `window.VIEWER` exists call once, LAST in your boot, `VIEWER.attach({ pick, locate, bounds, render, gameView })`, answered from the LEVEL DATA: `pick(x, y, r)` → `{ id, label }` (label a few plain words, "buoy b6") plus its shape `{ x0, y0, x1, y1 }`, the smallest thing, or null; `locate(id)` → that shape; `bounds()`; `render()` draws one frame now with `ctx.setTransform(...VIEWER.matrix(devicePixelRatio))` while `VIEWER.active`; `gameView()` → the part its camera shows now, null on a menu. Never throw. An edit can land while your loop is held (paused, no frame runs): place whatever loading a level builds THEN, never on the next frame, and animate only as an offset on a child.
- levels/README.md is all the dev who edits a level later reads (never the code): write it with the first files and keep it current — # <Game> levels · "## Format (version N)" with a short real file · each kind: its fields, units, ranges · "## Rules (checked when a level loads)", numbered · "## What a level can't express" · "## What a level may reference but not bring" (every engine-owned kind by its exact word) · "## The arena" · "## Saves" · "## A level from outside" · "## Versions".
- MOVING a game's levels into files: every built-in rebuilds IDENTICALLY (each number, string and order copied exactly), the old in-code data and id branches go in the same change, old saves keyed by place keep reading through the manifest's order, and hand-tuned tables become hints its load repairs, never refuses.

LEVELS YOU DECLARE — only when this game's contract carries this block (you passed `declared: true` to create_project, or the game already declares its levels; the contract the tools return then carries it — a mod's copy also names the original's levels — and that copy wins; never set window.ARCADE_LEVELS in a game whose contract doesn't): the arcade lists this game's levels, links a player straight into one, and shows what a mod of it added. It learns all of that from ONE global your game sets. There are no level files and no library: the levels are your own code and data, as in any game.
  - At the TOP LEVEL of the game's script, on window (in a module too: `window.ARCADE_LEVELS = …`, never module-local), set:
      window.ARCADE_LEVELS = {
        one: "map", many: "maps",   // THIS game's own word for one of them and for several, lowercase: map, track, stage, hive, hole, floor…
        what: "one race route",      // what one of them is, in a few plain words
        levels: [{ id: "harbor", name: "Harbor Nights" }, { id: "sky-loop", name: "Sky Loop" }],
        start(id) { /* put the player IN that level, playing */ },
      };
    Set it before the first frame, whatever screen the game opens on.
  - `levels` lists EVERY level a player can choose, in the order the game offers them (at most 40). `id`: lowercase letters, digits and dashes, at most 40 characters, unique — and it NEVER changes once the game has shipped, because links point at it: a renamed level keeps its id. `name`: what the player reads.
  - `start(id)` works from ANY state — the title screen, the middle of another level, game over — and leaves the player IN that level, playing, with no further press: no title screen, no menu, no level picker. An id the game does not know: do nothing. It never throws. Your own level menu calls the same function, so there is ONE way into a level.
  - `window.__PROBE()` also reports `level`: the id of the level being played, null when none is.
  - A LINK CAN OPEN THE GAME ON A LEVEL. At boot, read `?map=` off the URL (`new URLSearchParams(location.search).get("map")` — the parameter is always called map, whatever your own word is). When it names one of your levels, call `start(id)` straight away IN PLACE OF the title screen: the player who opened that link is in the level, playing, with no press. When it is absent or names no level, boot as you always do.
  - Never write `added` on a level: that mark is only for a mod (someone's copy of another player's game).
  - The arcade's gate reads ARCADE_LEVELS from the running game and calls start(id) on its levels: a missing global, a bad or repeated id, a level with no name, a start that throws, one that leaves the game on its title or menu screen, or a game opened with ?map=<id> that is not in that level fails the build.
