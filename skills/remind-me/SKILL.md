---
name: remind-me
description: Use when the person asks to be reminded of something ("remind me", "ricordami", "ricordamelo", "don't let me forget"), or to note a to-do with a time. Saves it in Spuntly with a reminder that rings on their Windows desktop.
---

# Remind me with Spuntly

The person uses Spuntly, a notes and reminders app for Windows. A note with a reminder makes Spuntly ring on their computer at that time, even when this chat is closed.

## Steps

1. Work out **what** to remember and **when**.
   - If the time is vague ("later", "next week"), ask one short question to pin it down. Never guess an hour.
   - Use the person's time zone. If you do not know it, ask once.
2. Look for a fitting list with `list_lists` only if the person named one ("put it in Work"). Otherwise leave the list out.
3. Call `create_note`:
   - `title`: the thing to remember, short and concrete ("Call the plumber").
   - `text`: any useful detail from the chat (a number, an address, a link). Leave it out if there is none.
   - `reminder_at`: the time, in RFC 3339 with the offset (for example `2027-01-15T09:00:00+01:00`).
   - `due_at`: only if the person gave a deadline that differs from the reminder.
4. Answer in one line: what you saved and when Spuntly will ring, in the person's own words and time zone ("Done: Spuntly will remind you to call the plumber tomorrow at 9:00.").

## Good to know

- Spuntly rings on the computer where the Spuntly app is installed and signed in. If the person asks why nothing rang, suggest checking that the Spuntly app is running and signed in on that computer.
- To move or cancel a reminder, find the note with `search_notes`, then `update_note` with a new `reminder_at`, or with `done: true` when it is no longer needed.
- Password-protected notes are never visible to you: do not promise to change them.
