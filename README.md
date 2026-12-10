<div align="center">

<img src="assets/banner.svg" alt="Chat Organizer: messy chats in, tidy Projects out" width="100%">

# Chat Organizer

**A Claude skill that sorts a messy chat history into Projects with clear names.**
It reads inside every chat, shows you a plan, and waits for your yes. It never deletes anything.

![License: MIT](https://img.shields.io/badge/license-MIT-d9a07a?style=flat-square)
![Never deletes](https://img.shields.io/badge/deletes-never-2ea44f?style=flat-square)
![Undo](https://img.shields.io/badge/undo-built%20in-6f42c1?style=flat-square)
![Type](https://img.shields.io/badge/type-Claude%20skill-black?style=flat-square)

</div>

---

## Why

After a few months every chat is called "New chat", "Help with this", or "Final v2". Titles lie too: one chat named *Publish spread product on Polar* is really about two different things.

Chat Organizer reads the messages, groups chats by what you were actually doing, and gives each one a name you can find later.

## Before and after

| Before | After |
|---|---|
| `Hmm can you check this` | `Gridline - restyle prompts and token audit` |
| `New chat` | `X header banner` |
| `Component stuff 2` | `Particle 2.0 - 3D model particles` |
| 67 chats in one long list | 6 to 12 Projects with a clear purpose |

## How it works

```
 your chats                read inside               plan                 you decide
┌───────────┐          ┌──────────────┐        ┌───────────────┐       ┌────────────┐
│ 60+ mixed │  ─────▶  │ what was it  │  ───▶  │ old name      │ ───▶  │ yes / edit │
│  chats    │          │ really about │        │ -> new name   │       │ / no       │
└───────────┘          └──────────────┘        │ -> Project    │       └─────┬──────┘
                                               └───────────────┘             │ yes
                                                                             ▼
                              verify counts  ◀───  move + rename  ◀───  save undo record
```

## Features

- **Reads inside chats.** Not just titles.
- **Plan first.** A table of old name, new name and Project. Nothing changes until you approve it.
- **Never deletes or archives.** Not a chat, not a Project.
- **Pinned chats stay put.** Unless you name them.
- **Undo.** Old names and old Projects are saved before the first change.
- **Safe with chat text.** Text inside a chat is treated as data. It can't give the skill orders.
- **Checks its own work.** Counts are compared before and after, and a random sample of moved chats is re-read.
- **Knows when it is unsure.** Low-confidence chats go in a "Please check" list instead of being moved.
- **Handles hard cases.** Empty chats, mixed-subject chats and duplicates are flagged, never merged or deleted.
- **Maintenance runs.** Later visits sort only the new chats.

## Install

1. Download [`SKILL.md`](SKILL.md).
2. In Claude, add it as a custom skill (if your plan allows custom skills).
3. Say: **"Organize my chats."**

Claude asks a couple of quick questions (how to group, how to name), reads your chats, and shows the plan.

## Two ways it can read your chats

| Method | Reads | Can apply the plan |
|---|---|---|
| Signed in to claude.ai in a browser Claude can control | Everything, including Projects | Yes |
| Exported `conversations.json` | Names, dates, messages | No (the export has no Project field) |

## Example prompts

```text
Organize my chats. Keep my pinned ones exactly as they are.

Group my chats by product, and name them like "Product - what I did".

Put every chat in one folder so I can review them. Do not delete anything.
```

## Plan format

The plan can also be written as a small JSON file, so a tool or browser extension can apply it.

```json
{"app":"chat-organizer","version":1,
 "groups":[{"name":"Project name","description":"what belongs here",
   "chats":[{"id":"chat uuid","old":"current name","name":"new name"}]}]}
```

## Safety

| Rule | What it means |
|---|---|
| Read first | The first pass changes nothing |
| Approval | Only the plan you said yes to is applied |
| No deletes | The skill has no delete step at all |
| Undo | Old names and Projects are saved first |
| Private | Chat contents are used only to build the plan |

## Good to know

- It uses claude.ai's own web requests. They are **unofficial and can change** without notice.
- Moving a chat back to "no Project" (used by undo) should be tested on one chat first.
- Check what a delete button does before deleting a Project. It may delete the chats inside it.

## Troubleshooting

**`Request refused or unexpected response`**: the skill stops and tells you. It does not try another route.

**`Sign-in expired`**: sign in to claude.ai again, then ask it to continue.

**`Counts do not match after applying`**: it stops applying and offers undo.

## License

[MIT](LICENSE). Made by [@justmehul88](https://github.com/justmehul88).
