# Sticky
 
Module id: `sticky`. Keeps a message as the newest message in a channel, for rules, info or announcements. When people talk, the bot posts a fresh copy and deletes the old one, so there is only ever one copy.
 
Turn on **Sticky** in `/setup`. The commands are for administrators until you give the **Sticky messages** feature to a role in [Permissions](Permissions).
 
| Command | Description |
| --- | --- |
| `/sticky set message [channel] [embed] [title] [quiet_seconds] [max_messages]` | Creates or replaces the sticky in a channel (this one by default) and posts it right away |
| `/sticky remove [channel]` | Stops the sticky and deletes its message |
| `/sticky list` | Shows every sticky in the server |
 
## When it reposts
 
It never posts after every message, which would be noisy and hit Discord's rate limits. It reposts when either of these happens after someone has talked:
 
- The channel has been quiet for `quiet_seconds` (3 to 3600, default 10). Every new message restarts this wait, so it doesn't interrupt a conversation.
- `max_messages` messages (1 to 100, default 10) have piled up, so a busy channel still gets its sticky back.
 
It never posts twice in a channel within 3 seconds. Messages from other bots count too, but the bot's own sticky does not.
 
## Details
 
- One sticky per channel, up to 50 per server. Running `/sticky set` again replaces it.
- Write `\n` in the message for a new line. Text can be up to 2000 characters.
- With `embed` on, the text becomes an embed, with an optional `title`.
- Mentions in a sticky are shown but never ping anyone.
- Stickies survive bot restarts. If a sticky's channel is deleted, the sticky is removed.
- The bot needs View Channel and Send Messages in the channel, and Embed Links for embeds.