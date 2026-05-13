---
name: handoff
description: Write or update a handoff document so the next agent (or chat/cowork session) with fresh context can continue this work.
---

Write or update a handoff document so the next agent or session with fresh context can continue this work.

Steps:
1. Check if HANDOFF.md already exists in the project root
2. If it exists, read it first to understand prior context before updating
3. Create or update the document with:
   - **Goal**: What we're trying to accomplish
   - **Current Progress**: What's been done so far
   - **What Worked**: Approaches that succeeded
   - **What Didn't Work**: Approaches that failed (so they're not repeated)
   - **Next Steps**: Clear action items for continuing

Save as HANDOFF.md in the project root and tell the user the file path so they can start a fresh conversation — whether in a new Claude Code session, a chat session, or a cowork session — with just that file as context.
