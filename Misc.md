# Misc
 
Module id: `misc`. Pointless fun for moderators to mess with people. Every command answers privately, so nobody can tell who used it.
 
Turn on **Misc** in `/setup`. The commands are for administrators until you give the **Misc (pranks)** feature to a role in [Permissions](Permissions).
 
| Command | Description |
| --- | --- |
| `/say channel message [reply_to]` | Sends a message as the bot into any channel. Write `\n` for a new line. `reply_to` is a message ID to reply to. |
| `/bother user emoji [minutes]` | The bot reacts with that emoji to every message the member sends, for 30 minutes by default (1 to 1440). |
| `/unbother user` | Stops bothering a member early. |
| `/fakeban user [reason]` | Announces a fake ban with an absurd reason and sentence, ending in "Just kidding. Probably." |
 
## Notes
 
- `/say` can mention users and roles but never `@everyone` or `@here`. Nothing is logged, so the bot's message is all anyone sees.
- `/bother` takes a normal emoji or a custom one from a server the bot is in. Starting it again for the same member replaces the emoji and restarts the timer. It survives bot restarts. It stops by itself if Discord doesn't recognise the emoji.
- The bot needs **Add Reactions** and **Read Message History** in the channels where it reacts, and **Send Messages** in the channels where it posts.