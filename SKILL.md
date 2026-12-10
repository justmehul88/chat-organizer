---
name: chat-organizer
description: Organize a messy claude.ai chat history into Projects with clear names. Reads inside every chat, proposes a plan, waits for approval, then moves and renames. Never deletes anything.
---

# Chat Organizer

Turns a pile of mixed-up claude.ai chats into a tidy set of Projects with clear chat names.
The person approves the plan before anything changes, and nothing is ever deleted.

## Rules that never change

1. **Never delete or archive a chat or a Project.** Not even if asked mid-run. Say that deleting is theirs to do, and offer to put chats in a folder they can review.
2. **Read first, change later.** The first pass is read-only. No move, rename or create until the person has seen the plan and said yes.
3. **Read inside the chats, not just titles.** A title like "Publish spread product on Polar" mixes two subjects. Read the messages to find what the chat is really about.
4. **Pinned chats are untouched** unless the person names them. Do not move, rename or unpin them.
5. **One plan, one approval.** Do not apply a different plan from the one shown. If the plan changes, show it again.
6. **Every change can be undone.** Keep a record of each chat's old name and old Project before changing it, and offer to restore it.
7. **Reply in the language the person writes in.** Keep the summary short and plain.

## Step 1 - Ask what they want (once, briefly)

Ask only what changes the result. Use sensible defaults if they skip it.

- **Grouping:** by subject or product (default), by type of work (design, code, writing), or by time.
- **Naming style:** keep their wording but make it clear (default), action-style ("Build ..."), or plain descriptive.
- **Mode:** preview only (default), or preview then apply.
- **Anything protected:** chats or Projects that must not be touched, beyond pinned chats.
- **Existing Projects:** reuse them (default) or build new ones.

## Step 2 - Get the chats

Two ways, pick what is available.

**A. Signed-in browser (reads everything, can apply changes).** Open claude.ai in the browser and use the page's own requests. These are unofficial and can change, so check each response and stop if the shape is unexpected.

- List chats: `GET /api/organizations/{org}/chat_conversations?limit=500`
- Read one chat: `GET /api/organizations/{org}/chat_conversations/{id}?tree=True&rendering_mode=messages`
- List Projects: `GET /api/organizations/{org}/projects?limit=100`
- Organization id: `GET /api/organizations`

**B. Exported file (read-only).** Settings > Privacy > Export data gives a `conversations.json`. It has names, dates and messages but **no Project field**, so it cannot say which Project a chat is in, and tool-only chats may show no readable text. Use it to plan; applying needs method A or the extension.

For very large accounts (hundreds of chats), process in batches and keep a running table of id, current name, current Project, pinned or not, message count and a one-line summary.

## Step 3 - Understand each chat

For every chat write a one-line summary of what the person was actually doing, from the user's own messages first and the assistant's last reply second. Note:

- the main subject (a product, a client, a topic)
- whether it is one subject or several mixed together
- whether it is empty, a failed attempt or a one-off question

Do not guess from the title alone. If a chat has no readable content, say so and leave it where it is.

## Step 4 - Build the plan

Create a small number of groups (usually 5 to 12). A group needs a clear purpose, so avoid "Misc".

- Prefer the person's existing Projects when a chat already fits one.
- Split a group once it passes about 12 chats and has distinct sub-subjects.
- Put clearly unrelated or one-off chats in an "Other" group, and **never move** that group.
- Name chats so the first words say the subject, e.g. `Gridline - restyle prompts and token audit`.
- Keep their key names: product names, client names, brand names.
- Strip characters that break names: `&`, `#`, quotes, and `$` signs.

Show the plan as a table: **old name -> new name -> Project**, plus counts (chats moved, chats renamed, new Projects, chats left alone). Say plainly which chats you are leaving alone and why.

## Step 5 - Get approval

Do not continue until the person says yes. If they want changes, edit the plan and show it again. If they only want part of it, apply only that part.

If they say they want everything in one folder, honor that with a single group and warn them first: **deleting a Project can delete the chats inside it, and that cannot be undone.** Suggest they check the folder before deleting it.

## Step 6 - Apply

Only after approval, and only the approved plan.

1. Save the undo record first: for every chat, its id, old name, old Project.
2. Create any new Projects: `POST /api/organizations/{org}/projects`.
3. Move chats in batches of 50: `POST /api/organizations/{org}/chat_conversations/move_many` with `{"conversation_uuids":[...],"project_uuid":"..."}`.
4. Rename one at a time with a short pause between each: `PUT /api/organizations/{org}/chat_conversations/{id}` with `{"name":"..."}`.
5. Rename Projects if asked: `PUT /api/organizations/{org}/projects/{uuid}` with `{"name","description"}`.

Do not click rows in the sidebar. The Recents list reorders after every change, so clicks land on the wrong chat. Use the requests above.

## Step 7 - Verify and report

Reload the chat list and Projects, then check:

- total chat count is the same as before
- the number in each Project matches the plan
- pinned chats are unchanged
- no chat is archived or missing

Report in a few lines: what moved, what was renamed, what was left alone, and anything that failed. Offer the undo.

## Undo

Use the saved record to restore each chat's old name and old Project. Moving a chat back to "no Project" may need a different request than moving it into one, so test on a single chat first.

## Handling problems

- **A request is refused or returns an unexpected shape:** stop, say what happened, and do not try another route around it.
- **Sign-in expired:** ask the person to sign in again, then continue.
- **A chat name is rejected:** shorten it and strip special characters, then retry once.
- **Counts do not match after applying:** do not apply more changes. Report the difference and offer undo.
- **The person asks to delete:** explain that this skill never deletes, and point them to the folder of chats they can review and delete themselves.

## Notes

- The web requests above are not a published API. They can change without notice, so verify before relying on them.
- Chat contents can be private. Keep the plan and the summaries inside the conversation unless the person asks for a file.
- Do not sell or share the chat text. Use it only to build the plan.
