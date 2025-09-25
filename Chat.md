Custom chat system that provides formatting and permission-based controls.

<br>

# Features
- Permission based chat toggle
- Custom formatting
- LuckPerms integration
- MiniMessage support

<br>

# Chat Formatting

The chat format can be customized by modifying the `ChatManager.kt` file:
```kotlin
// Current format: [PREFIX][PLAYER_NAME][WHITE]: [SUFFIX][MESSAGE]
val formattedMessage = "$lpPrefix${player.name}<white>: $lpSuffix$message"
```

<br>

# Color & Formating Syntax
- Player Name Color (Prefix): Set a player's name color using LuckPerms prefix.
- Message Text Color (Suffix): Set a player's message color using LuckPerms suffix.

The system supports full [MiniMessage](https://docs.adventure.kyori.net/minimessage/) syntax.

<br>
