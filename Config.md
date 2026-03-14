# Config Reference

All bot behaviour is controlled by `config.json` in the bot root. This page documents every field.

---

## Top-level sections

```json
{
  "moderation": { ... },
  "leveling":   { ... },
  "sticky":     { ... },
  "ticket":     { ... },
  "analytics":  { ... },
  "intro":      { ... },
  "fun":        { ... },
  "fireboard":  { ... },
  "logging":    { ... }
}
```

---

## `moderation`

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Master toggle for the moderation cog. |
| `mute_role` | int | Role ID that is applied by `/mute`. |
| `booster_role_id` | int | Role ID for server boosters (used in lock-channel checks). |
| `mod_log_channel_id` | int | Channel where moderation embeds are posted. |
| `modlog_channel` | int | Legacy alias for `mod_log_channel_id` (keep both). |
| `lockdown_channels_exclude` | int[] | Channel IDs skipped by `/lockdown start`. |
| `lockdown_categories_exclude` | int[] | Category IDs skipped by `/lockdown start`. |
| `warn_message` | string | DM sent on `/warn`. Use `{reason}`. |
| `kick_message` | string | DM sent on `/kick`. Use `{reason}`. |
| `ban_message` | string | DM sent on `/ban`. Use `{duration}` and `{reason}`. |
| `mute_message` | string | DM sent on `/mute`. Use `{duration}` and `{reason}`. |
| `unmute_message` | string | DM sent on `/unmute`. Use `{reason}`. |
| `clean_message` | string | Ephemeral reply after `/clean`. |
| `commands` | object | Per-command enable/role/permission overrides (see below). |

### `commands` object (moderation)

Each key is a command name. Each value has:

```json
{
  "enabled": true,
  "required_roles": ["@everyone"],
  "permissions": ["ban_members"]
}
```

`required_roles` is a list of role IDs (as strings) or `"@everyone"` to allow all.  
`permissions` is a list of Discord permission names (e.g. `"ban_members"`, `"manage_channels"`).

---

## `leveling`

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Master toggle. |
| `level_up.enabled` | bool | Whether to announce level-ups. |
| `level_up.message` | string | Message template. Use `{user}` and `{level}`. |
| `level_up.channel_id` | int | Channel for level-up announcements. Set to `null` to use the message's channel. |
| `xp_gain.enabled` | bool | Whether messages earn XP. |
| `xp_gain.min_xp` | int | Minimum XP per message. |
| `xp_gain.max_xp` | int | Maximum XP per message. |
| `level_roles` | object | Map of `"level_number": role_id`. That role is assigned when a member reaches that level. |
| `commands` | object | Per-command overrides (same structure as moderation). |

---

## `sticky`

| Field | Type | Description |
|---|---|---|
| `commands` | object | Per-command overrides for `stick` and `unstick`. |

---

## `ticket`

| Field | Type | Description |
|---|---|---|
| `category_id` | int | Category where ticket channels are created. |
| `panel_channel_id` | int | Channel where `/ticket_button` posts the panel embed. |
| `staff_roles` | int[] | Roles that can see all tickets and force-close them. |
| `ticket_embed_title` | string | Title of the embed inside each ticket channel. |
| `ticket_embed_desc` | string | Description of the ticket embed. |
| `transcript_log_channel_id` | int | Channel to log ticket transcripts (not yet implemented). |
| `panel_embed_title` | string | Title of the panel embed. |
| `panel_embed_description` | string | Description of the panel embed. |
| `panel_button_label` | string | Label on the "open ticket" button. |
| `already_open_message` | string | Ephemeral reply when a user already has an open ticket. |
| `commands` | object | Per-command overrides. |

---

## `analytics`

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Master toggle. |
| `commands` | object | Per-command overrides for `/activity` and `/xpstats`. |

---

## `intro`

| Field | Type | Description |
|---|---|---|
| `enabled` | bool | Master toggle. |
| `channel_id` | int | Channel where completed introductions are posted. |
| `excel_file_path` | string | Absolute path to the `.xlsx` responses file. |
| `age_roles` | object | Map of age-bracket string to role ID. Keys: `"13-15"`, `"16-17"`, `"18-20"`, `"21-30"`, `"31-40"`, `"40+"`. |
| `commands` | object | Per-command overrides. |

---

## `fun`

| Field | Type | Description |
|---|---|---|
| `fireboard_channel` | int | Legacy field — use the top-level `fireboard` section instead. |
| `fireboard_threshold` | int | Legacy field. |
| `commands` | object | Per-command overrides. |

---

## `fireboard`

| Field | Type | Description |
|---|---|---|
| `channel_id` | string | Channel ID where fire-reacted messages are reposted. |
| `required_reacts` | int | Number of 🔥 reactions needed to trigger a repost. |
| `reactions` | object | Map of emoji string to threshold, e.g. `{"🔥": 5}`. |

---

## `logging`

Each field is a channel ID (as a string) where that event type is logged. Set a field to `null` or omit it to disable logging for that event.

| Field | Event |
|---|---|
| `message_delete_channel` | Message deleted |
| `message_edit_channel` | Message edited |
| `bulk_delete_channel` | Bulk message delete |
| `image_delete_channel` | Message with attachment deleted |
| `member_join_channel` | Member joined |
| `member_leave_channel` | Member left / was kicked |
| `member_role_add_channel` | Role added to member |
| `member_role_remove_channel` | Role removed from member |
| `member_ban_channel` | Member banned |
| `member_unban_channel` | Member unbanned |
| `role_create_channel` | Role created |
| `role_delete_channel` | Role deleted |
| `role_update_channel` | Role updated |
| `channel_create_channel` | Channel created |
| `channel_update_channel` | Channel updated |
| `channel_delete_channel` | Channel deleted |
| `emoji_create_channel` | Emoji added |
| `emoji_delete_channel` | Emoji removed |
| `voice_join_channel` | Member joined voice |
| `voice_leave_channel` | Member left voice |
