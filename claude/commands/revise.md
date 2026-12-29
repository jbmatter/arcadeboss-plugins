---
name: revise
description: Revise an existing game in your arcade (reads the source, applies the change, verifies, publishes the next draft)
---

Revise an existing game in the user's arcade. Their request: $ARGUMENTS

Work inline in this session. Follow the arcade skill (`arcade:arcade`):
`get_guide` with topic `game`, `list_games` to resolve which game they mean (ask
if ambiguous), `get_guide` with topic `rules` and its gameId, then
`get_game_source` for the files and the `baseVersion`. Make targeted edits, never
a rewrite: keep everything the request didn't touch (the highscore wiring,
ASSETS/TUNING/DEBUG/COVER/__PROBE, the seed determinism). Publish once, hand it
over the way the guide says, and say that the live cabinet keeps serving the
shipped version until they ship the new draft in the arcade.

If the arcade tools are missing or every call fails, the user isn't signed in:
the skill says what to do, and `/arcade:connect` walks through it.
