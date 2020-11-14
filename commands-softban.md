## Softban

This feature allows server moderators to "prune-kick" users. Upon using this command, the target user will be banned with all their messages from the past 7 days deleted, and then unbanned right after.

📜 Names: `softban`, `sban`.
<br/>
🔒 Permissions: `commands.softban`

## Usage

Below is example usage for all sub-commands available.

### Softban a User

To softban a user, simply use the softban command. A reason is optional but recommended. The user will be direct messaged that they got a strike, as well as the cumulative strike count and the reason for this strike. This direct message does not specify which moderator issued the strike (for moderator-privacy reasons), however, the moderator name is presented on the audit-log.

**Syntax**:
```bash
L!softban <member> [reason]
```

**Examples**:
```bash
L!softban @lindsey
L!softban @lindsey Not sending images
L!softban 119482224713269248
```