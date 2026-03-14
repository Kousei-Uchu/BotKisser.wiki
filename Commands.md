# Command Reference

All commands are Discord slash commands. Arguments in `<angle brackets>` are required; arguments in `[square brackets]` are optional.

---

## Moderation

| Command | Arguments | Description |
|---|---|---|
| `/ban` | `<member>` `[duration]` `[reason]` | Ban a member. Duration examples: `1h`, `30m`, `2d`, `1w`. |
| `/unban` | `<user_id>` `[reason]` | Unban a user by their Discord ID. |
| `/softban` | `<member>` `[reason]` | Ban then immediately unban, deleting the last 7 days of messages. |
| `/kick` | `<member>` `[reason]` | Kick a member. Sends them a DM. |
| `/mute` | `<member>` `[duration]` `[reason]` | Assign the mute role. Duration optional. |
| `/unmute` | `<member>` `[reason]` | Remove the mute role. |
| `/deafen` | `<member>` | Server-deafen a member in voice. |
| `/undeafen` | `<member>` | Remove server-deafen. |
| `/temprole` | `<member>` `<role>` `<duration>` | Assign a role that is automatically removed after the duration. |
| `/warn` | `<member>` `[reason]` | Add a warning to a member's record. |
| `/warnings` | `<member>` | List all warnings for a member. |
| `/delwarn` | `<member>` `<index>` | Delete warning #index (1-based) from a member's record. |
| `/note` | `<member>` `<text>` | Add a staff-only note to a member. |
| `/notes` | `<member>` | View all notes for a member. |
| `/editnote` | `<member>` `<index>` `<text>` | Replace the content of note #index. |
| `/delnote` | `<member>` `<index>` | Delete note #index. |
| `/clearnotes` | `<member>` | Delete all notes for a member. |
| `/case` | `<case_id>` | View full details of a moderation case. |
| `/modlogs` | `<member>` `[page]` | View paginated mod log history for a member. |
| `/reason` | `<case_id>` `<reason>` | Update the reason on an existing case. |
| `/duration` | `<case_id>` `<limit>` | Change the duration of a timed action (ban/mute). |
| `/modstats` | `<member>` | See how many of each action a moderator has taken. |
| `/moderations` | `<member>` `[page]` | List active (still-running) timed actions for a member. |
| `/members` | `<roles>` | List all members who have one of the mentioned roles. |
| `/lock` | `[channel]` `[duration]` `[message]` | Lock a channel. Optionally sends a message and auto-unlocks. |
| `/unlock` | `[channel]` `[message]` | Unlock a previously locked channel. |
| `/lockdown start` | `[message]` | Lock all non-excluded text channels. |
| `/lockdown end` | `[message]` | Unlock all channels locked by lockdown. |
| `/clean` | `[amount]` | Delete the bot's own messages (default 10). |
| `/ignored` | — | Show users, roles, and channels excluded from auto-mod. |
| `/announce` | `<content>` `[channel]` | Post a formatted message. Use `\n` for line breaks. |
| `/crisis` | `<member>` | Restrict a member to the crisis channel. |
| `/crisis_end` | `<member>` | Remove the crisis restriction. |
| `/fireboard` | `<link>` | Show reaction stats for a message by link. |

---

## Leveling

| Command | Arguments | Description |
|---|---|---|
| `/level` | `[member]` | Show a member's current level and XP. Defaults to yourself. |
| `/leaderboard` | — | Show the top 10 members by level on this server. |
| `/setlevel` | `<member>` `<level>` | Set a member's level directly (resets XP to 0). |
| `/addxp` | `<member>` `<amount>` | Add XP to a member. |
| `/removexp` | `<member>` `<amount>` | Remove XP from a member. |
| `/grantlevel` | `<member>` `<amount>` | Add levels to a member (resets XP to 0). |
| `/revokelevel` | `<member>` `<amount>` | Remove levels from a member (resets XP to 0). |

---

## Tickets

| Command | Arguments | Description |
|---|---|---|
| `/ticket` | — | Open a support ticket. |
| `/ticket_button` | — | Post the ticket panel embed in the panel channel (staff only). |
| `/ticket_forceclose` | — | Force-close the current ticket channel (staff only). |

The **Close** button in each ticket channel is available to the ticket owner.

---

## Sticky messages

| Command | Arguments | Description |
|---|---|---|
| `/stick` | `<content>` | Stick a message to the current channel. It will be re-posted after every new message. |
| `/unstick` | — | Remove the sticky message from the current channel. |

---

## Purge

| Command | Arguments | Description |
|---|---|---|
| `/purge after` | `<message_id_or_link>` | Delete all messages sent after a specific message. |
| `/purge between` | `<message_1>` `<message_2>` | Delete all messages between two messages. |
| `/purge count` | `<number>` | Delete the last N messages (max 100). |

---

## Fun

| Command | Description |
|---|---|
| `/roll` | Roll a dice (default 1d6, or specify e.g. `2d20`). |
| `/flip` | Flip a coin. |
| `/rps` | Play rock-paper-scissors. |
| `/dadjoke` | Get a random dad joke. |
| `/cat` | Post a random cat image. |
| `/dog` | Post a random dog image. |

---

## Introductions

| Command | Description |
|---|---|
| `/intro` | Manually posts the specified user's intro (admin). |
| `/refresh_intros` | Refreshes the Excel Workbook storing the intro data (admin). |

---

## Duration format

All `duration` arguments accept the following units:

| Unit | Meaning |
|---|---|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `w` | Weeks |

Examples: `30m`, `2h`, `1d`, `1w`, `90m`