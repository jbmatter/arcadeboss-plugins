---
name: build
description: Build a new game for your arcade (interview → contract → verify loop → publish to the workbench)
---

Build a new game for the user's arcade. Their idea (may be empty): $ARGUMENTS

Work inline in this session. Follow the arcade skill (`arcade:arcade`):
`get_guide` with topic `game`, then `declare`, before anything else. Interview
for a real brief if the idea is thin (one sharp either/or, two rounds at most),
`create_project`, build to the contract it returns, and end with the draft
published and handed over the way the guide says.

If the arcade tools are missing or every call fails, the user isn't signed in:
the skill says what to do, and `/arcade:connect` walks through it.
