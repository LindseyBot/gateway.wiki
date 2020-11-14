## Reaction Roles

This feature allows server admins to create role automation based on message reactions. So when a user reacts to a specific message, with a specific reaction, a role is either added or removed.

📜 **Names**: `reactionroles`, `reactionrole`, `rroles`.
<br/>
🔒 **Permissions**: `commands.reactionroles`

## Usage

Below is example usage for all sub-commands available.

### Create a Reaction Role

To create a reaction role, you need to specify the name of this reaction (for removing/listing later) and the target role that will be
manipulated. After this, the bot will ask you to react to any message in the server with the appropriate reaction. Once that is detected, a
success message will appear where you typed the command indicating that the reaction role is ready to be used.

**Syntax**:
```bash
L!rroles create <name> <role>
```

**Example**:
```bash
L!rroles create dj DJ
```

### List configured reaction roles

To list all configured reaction roles, all you need to do is call the list command. A paginated menu should appear.

**Syntax**:
```bash
L!rroles list
```

**Example**:
```bash
L!rroles list
```

### Remove a reaction role

To remove a reaction role, call the remove command with the reaction role name (found on the list command).

**Syntax**:
```bash
L!rroles remove <name>
```

**Example**:
```bash
L!rroles remove dj
```
