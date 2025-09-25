# Rank Permissions

| Permission | Rank |
|------------|------|
| `nationsevent.admin` | Admin |
| `nationsevent.production` | Production |
| `nationsevent.staff` | Staff |
| `nationsevent.spectator` | Spectator |

<br>

# Feature Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `nationsevent.use-chat` | Allows player to use chat system | `true` |
| `nationsevent.death-ban.bypass` | Bypass death ban restrictions | `false` |
| `nationsevent.freeze-all.bypass` | Bypass server-wide freeze | `false` |

<br>

# Command Permissions
All Commands of the plugin use the same standardize permission node patern. 

**Format**: `nationsevent.command.<command_name>`

**Example**: `nationsevent.command.sessiontime`

<br>

# LuckPerms Groups
For the plugin to function correctly, it needs to have those LuckPerms groups with the correct case sensitive names.

And need to give those groups the appropriate "rank permission" that can be found above.

`admin`, `prod`, `staff`, `default` (for participants)

<br>