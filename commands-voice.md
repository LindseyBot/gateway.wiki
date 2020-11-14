## Voice

This feature allows server moderators to move members between voice channels in bulk, as well as split members between two voice channels.

📜 Names: `voice`.
<br/>
🔒 Permissions: `commands.voice`

## Usage

Below is example usage for all sub-commands available.

### Move a member to a voice channel

To move a member to a specific voice channel, just inform the member and the target channel.

**Syntax**:
```bash
L!voice move <member> <channel>
```

**Examples**:
```bash
L!voice move @lindsey music-02
```

### Move all members from one voice channel to another

To move all member to a specific voice channel, just inform the source channel and the target channel.

**Syntax**:
```bash
L!voice move <channel> <channel>
```

**Examples**:
```bash
L!voice move music-02 music-01
```

### Split members between two voice channels

To split members between two voice channels, inform the source channel where all members are and the target channel.

**Syntax**:
```bash
L!voice split <channel> <channel>
```

**Examples**:
```bash
L!voice split attack defense
```