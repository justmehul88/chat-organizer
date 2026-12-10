# chat-organizer

A skill that organizes a messy claude.ai chat history into Projects with clear names.

- Reads inside every chat, not just titles
- Shows a plan (old name -> new name -> Project) and waits for approval
- Never deletes or archives anything
- Leaves pinned chats alone
- Keeps an undo record

Add `SKILL.md` as a skill in Claude, then ask: "Organize my chats."

Note: it uses claude.ai's own web requests, which are unofficial and can change.
