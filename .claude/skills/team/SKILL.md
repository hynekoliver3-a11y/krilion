---
name: team
description: Show the digital products team, what each agent is working on, and what is waiting for the owner's OK. Use when the owner asks who is on the team, for status, or what to do next.
---

Read `business/board.md`, `business/profile.md` and the descriptions in `.claude/agents/*.md`. Reply with, in this order:

1. **Waiting for your OK:** each `needs OK` row and its exact action. Skip if none.
2. **Team:** a table of agent, what they do in under 8 words, and their current or last task.
3. **Blocked:** task and reason. Skip if none.
4. **Do next:** one recommended `/assign` command, ready to copy, chosen from the board and profile. With an empty board, recommend scout.

If the profile has blank fields that would change the next task, name at most two. Don't start any work.
