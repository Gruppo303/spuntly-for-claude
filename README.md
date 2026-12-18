# Spuntly for Claude

Use your [Spuntly](https://spuntly.com) notes from Claude. Spuntly is a notes, reminders and to-do app for Windows, with sync between your computers.

With this plugin you can:

- **Get reminded**: "Remind me to call the plumber tomorrow at 9." Claude saves a note with a reminder, and Spuntly rings on your Windows desktop at that time, even when the chat is closed.
- **Save the outcome of a chat**: "Save this in my notes." Claude writes the decisions and the next step in one Spuntly note, after showing it to you.
- **Search and update your notes**: "What did I write about the Rossi project?", "Which notes are due this week?", "Mark the plumber note as done."

## What is inside

- `.mcp.json`: the Spuntly connector, `https://spuntly.com/mcp` (remote MCP server, OAuth sign-in).
- `skills/remind-me`: turns "remind me…" into a note with a reminder.
- `skills/save-to-spuntly`: saves the decisions and next steps of a piece of work.

## How to use it

1. You need a free Spuntly account: create it in the Spuntly app for Windows ([download](https://spuntly.com/scarica)).
2. Install the plugin in Claude. In Claude Code you can also install it from this repository:

   ```
   /plugin install spuntly --marketplace Gruppo303/spuntly-for-claude
   ```
3. The first time Claude uses Spuntly, a Spuntly page opens: sign in and choose what Claude may do (**Read**, **Read and write**, or **Only jobs**), then press **Allow**.
4. Ask in your own words. Full guide: [spuntly.com/connect-your-ai](https://spuntly.com/connect-your-ai).

## Your data

- Claude gets a time-limited permission, never your password. Password-protected notes are never visible to it.
- What Claude reads or writes in Spuntly goes to Anthropic, the company that runs Claude, which handles it under the terms and settings of your own Claude account.
- On the Spuntly server we keep only the technical data of the connection: the AI's name, the permission you chose, the dates of connection and last use. Codes and tokens are stored only as a SHA-256 fingerprint; the text of the AI's requests and answers is not recorded.
- You can disconnect at any time in the Spuntly app: **Settings → Integrations → Disconnect**.
- Privacy policy: [spuntly.com/privacy](https://spuntly.com/privacy#collega-ai).

## Help

Write to aiuto@spuntly.com (English is fine).
