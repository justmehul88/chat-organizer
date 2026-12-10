# chat-organizer

A skill that organizes a messy claude.ai chat history into Projects with clear chat names.

- Reads inside every chat, not just titles
- Shows a plan (old name -> new name -> Project) and waits for your approval
- **Never deletes or archives anything**
- Leaves pinned chats alone
- Saves an undo record before changing anything

## Use it

1. Download `SKILL.md` from this repo.
2. In Claude, add it as a skill (Settings > Capabilities > Skills), if your plan allows it.
3. Ask: "Organize my chats."

Claude will ask a couple of quick questions, read your chats, show the plan, and apply it only after you say yes.

## Two ways it can read your chats

- **Signed in to claude.ai in a browser Claude can control:** reads everything and can apply the plan.
- **Exported `conversations.json`:** read-only planning. The export has no Project field, so applying needs the browser method.

## Good to know

- It uses claude.ai's own web requests, which are unofficial and can change without notice.
- The plan can also be written as a small JSON file (format in `SKILL.md`) for a tool or extension to apply.
- Check what a delete button does before you delete a Project. It may delete the chats inside it.

## License

MIT
