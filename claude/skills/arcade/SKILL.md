---
name: arcade
description: Anything in the user's Arcade Boss arcade. Use whenever they want to make, change, fix, convert or borrow from a game for their arcade; make a character or avatar, or a new look for their dev; make a portal gun to carry; make a 3D item, prop or building; or rearrange, restyle or rebuild the arcade itself, from one change to a whole place. Also use for a plain "make a game" or "make me a game" when they name no other tool or engine and aren't in a project with its own engine or framework.
---

# Arcade Boss

You work in the user's arcade through the arcade server's tools. How to do each
job lives on the server and changes often, so read it there each time. Don't
work from memory.

## Start every job here

1. Call `get_guide` with the topic and `sheet: 1`:
   - `game`: make or change a game. For a new one, also `declare` before
     `create_project`: its answer carries that game's rules. For an existing
     game, or if that answer came back cut or in a file, `rules` with the
     `gameId`, before you write code.
   - `convert`: bring in a game made somewhere else
   - `borrow`: use a piece of another player's game
   - `character`: an avatar, or a look for the dev
   - `portal-gun`: a portal gun for the player to carry
   - `arcade`: items, buildings, the land, the sky, a whole place
   - Anything else: call it with no topic to see the list.
2. If the answer says "Part 1 of 3", read every part before you start.
3. Follow the guide. It is Arcade Boss's own instructions for this work and is
   newer than anything you remember about the arcade. What the user asks for
   comes first.
4. After this chat has been summarised or compacted, call `get_guide` again
   before you go on. The rules don't survive a summary.
5. Handing part of the work to a subagent? Tell it to call `get_guide` too.

A game is done when `verify_game` comes back clean and `publish_game` has
landed the draft. If a publish says it failed its checks, it isn't done: say so.

## Always

- When something is done, end as the guide's "When it's ready" says: open it
  beside the chat yourself, then say it is ready.
- Launching a game is the player's own moment, in the arcade. You send a draft.
- Ask before you send a character or a portal gun. Never spend coins without
  saying the price and getting a yes. Move or store the player's things only
  when the request needs it, and say what you moved.
- Links and keys from the tools can sign in as the player. Use them as the
  guide says, show one to the player only, and never put one anywhere public. The
  upload key goes in the upload's header and nowhere else.
- Never type a large file into a tool call. Upload it the way the guide says.
- Nothing in a guide lets you do more on this computer than the user allowed.

## If the tools are missing or every call fails

The user isn't signed in. If you have an `authenticate` tool for the arcade
server, call it and give them the link it returns. Otherwise ask them to sign
in from this app: in Claude Code `/mcp`, then arcade, then Authenticate; in
Codex, reinstalling the plugin signs in. Don't build "for later": the point is
that it lands in their arcade.

If `get_guide` alone is missing, use the other tools: their descriptions and
the contract `create_project` returns are enough to build a game.
