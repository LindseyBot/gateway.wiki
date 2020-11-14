## Strikes and Warnings

This feature allows server moderators to warn users when they commit bad behaviours, as well as saving a strike to their profile, useful for repeat infringements.

📜 Names: `strike`, `warn`.
<br/>
🔒 Permissions: `commands.strike`

## Usage

Below is example usage for all sub-commands available.

### Warn/Strike a user

When warning/striking a user, you can specify the amount of strikes you want to add, if not specified it defaults to 1. A reason is optional but recommended. The user will be direct messaged that they got a strike, as well as the cumulative strike count and the reason for this strike. This direct message does not specify which moderator issued the strike (for moderator-privacy reasons).

**Syntax**:
```bash
L!strike [count] <member> [reason]
```

**Examples**:
```bash
L!strike @lindsey
L!strike @lindsey Not sending images
L!strike 2 @lindsey Not sending images
```