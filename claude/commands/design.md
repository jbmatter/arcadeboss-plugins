---
name: design
description: Rearrange, restyle or build out your arcade — one item, one change, or a whole place from one sentence
---

Change the user's arcade itself, not a game. What they want (may be empty): $ARGUMENTS

Follow the arcade skill (`arcade:arcade`), section "Changing and building the
arcade itself". Nothing said? Call `look_arcade` with its picture, tell them in
two lines what is there, and offer three ideas that would suit it.

A whole place ("a colony on Mars") is done in one go: the plan in a few lines,
then the land, then every item, checked by its picture before it is sent, then
one last look. Where this session has subagents, write the items side by side.

At the end open `get_arcade`'s `signedInUrl` in the built-in browser, when there
is one, so they stand in it. Never paste that URL into chat.

If `look_arcade` is missing, their arcade isn't on a plot of land yet: say so in
one line.
