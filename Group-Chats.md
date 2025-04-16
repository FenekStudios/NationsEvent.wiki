The plugin has two types of group chats:
- `Group Chats` : Set in the plugin code directly and can not be modified while the server is running and are permission based.
- `Player Group Chats` : Dynamic group chats, players can create them using commands and invite other players.

<br>

# Group Chats

Custom group chats creation based on permissions.

The group chat are edited and created in the `GroupChats.kt` enum class:

```kotlin
// Exemple group chat (Staff chat)
STAFF_CHAT (
        "§4[SC] §c%player%: %message%",  // Formating
        "nationsevent.staffchat.send",  // Permission send
        "nationsevent.staffchat.view",  // Permission view
        setOf("staffchat", "sc")  // Commands
    )
```

<br>

![image](https://github.com/user-attachments/assets/21299d5a-3586-4197-a08a-427dba5cc04f)

<br>

- **Formatting:** Use `%player%` for were the player name show and `%message%` for were the message should show.
- **Permission Send:** This is the perm needed to send a message in that GC.
- **Permission View:** This is the perm needed to view messages in that GC. _(Send/Staff perm can also view)_
- **Commands:** This is a list of commands that can be used to message in the GC. _(Exemple: `/staffchat <message>`)_

<br>

# Player Group Chats

Feature can be toggled in the config.

## Features
- Player group chats are dynamic and can be created by players in game.
- Player group chat are saved across server restarts in `player_group_chats.yml`.
- Staff can manage player group chats. `❌ NOT AVAILIBLE YET`
- Staff can spy on player group chats. `❌ NOT AVAILIBLE YET`
- Player group chats messages are logged in log files. `❌ NOT AVAILIBLE YET`

## Commands
- `/groupchat [create/delete/invite/join/kick/leave/list/setowner/chat]` : Manage and interact with group chat
- `/groupchat <message>` : Send a message in group chat
- `/admingroupchat` : `❌ NOT AVAILIBLE YET`

<br>

