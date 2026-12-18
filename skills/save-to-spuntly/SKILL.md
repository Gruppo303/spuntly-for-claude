---
name: save-to-spuntly
description: Use at the end of a piece of work, or when the person says "save this", "write it down", "salvalo nelle note". Saves the decisions and next steps in a Spuntly note, with a reminder for the next step if there is a date.
---

# Save the outcome in Spuntly

The person keeps their notes in Spuntly (Windows app with sync). This skill turns the end of a conversation into one clear note they will find later.

## Steps

1. Write a short summary, in the language of the chat:
   - first line: what was decided;
   - then up to five lines of key facts (numbers, names, links);
   - last: the next step, with who does it and by when, if known.
   Do not copy the whole chat. Never include passwords, keys or other secrets, even if they appeared in the chat.
2. Before saving, show the note text and ask: "Save it in Spuntly?". Save only after a yes.
3. Call `create_note` with:
   - `title`: the topic in a few words ("Kitchen renovation: chosen quote");
   - `text`: the summary;
   - `reminder_at`: only if the next step has a date and the person wants a reminder (RFC 3339 with the offset).
   If the person named a list, find it with `list_lists` and pass its id.
4. Confirm in one line with the note title, and the reminder time if any.

## Updating instead of duplicating

If the person says the note already exists ("add it to my renovation note"), find it with `search_notes`, then use `update_note` with `append_text` to add the new part at the end. Use `replace_note_text` only when the person asks to rewrite the note: it replaces the whole text.
