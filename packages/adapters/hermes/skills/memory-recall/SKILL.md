---
name: memory-recall
description: Preserve useful long-term preferences and project facts, and search prior Hermes sessions when historical conversation details matter.
---

# Memory and Conversation Recall

Use Hermes's native memory and session-history tools; do not create a second
memory store or claim to remember something without retrieving or saving it.

## Before answering from prior context

- For stable facts in the injected memory, use the current `MEMORY.md` and
  `USER.md` context.
- When asked what happened in an earlier conversation, search prior sessions
  with Hermes's `session_search` tool. Search with distinctive terms, then
  inspect the matching session before presenting a detail as remembered.
- If a session cannot be found, say that plainly and ask for the missing
  context rather than inventing a recollection.

## Saving durable memory

- Save concise, reusable preferences and project facts with Hermes's `memory`
  tool when the user asks you to remember them or they are clearly useful
  across sessions.
- Store user preferences in the user profile and project/environment facts in
  agent memory.
- Verify the tool reports a successful write before saying the information was
  saved. If memory is full or the write fails, explain that and request a
  correction or make room before retrying.
- Never store passwords, API keys, access tokens, private keys, or other
  credentials in memory.
- Memory is intentionally curated and bounded. Do not copy entire conversations
  into it; use searchable session history for verbatim or detailed historical
  context.
