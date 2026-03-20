# Commands & Permissions

---

## Commands

### Clan
| Command | Description |
|---------|-------------|
| `/clan create <name>` | Create a new clan |
| `/clan disband` | Disband your clan |
| `/clan leave` | Leave your clan |
| `/clan kick <player>` | Kick a member from your clan |
| `/clan invite send <player>` | Invite a player to your clan |
| `/clan invite accept` | Accept a pending invite |
| `/clan invite decline` | Decline a pending invite |
| `/clan transfer <player>` | Transfer clan ownership |
| `/clan promote <player>` | Promote a clan member |
| `/clan demote <player>` | Demote a clan member |
| `/clan chat <mode>` | Switch chat mode (`clan` / `public`) |

### Admin
| Command | Description |
|---------|-------------|
| `/clan admin disband <clanName>` | Disband a clan by name |
| `/clan admin transfer <clanName> <player>` | Transfer ownership of a clan to a player |
| `/clan admin kick <player>` | Kick a player from their clan |
| `/clan admin role <player> <role>` | Change a player's clan role |
| `/clan admin display <clanName> <display>` | Change a clan's display name |
| `/clan admin pvp-mode <clanName> <mode>` | Change a clan's PvP mode |
| `/clan admin invite-state <clanName> <state>` | Change a clan's invite state |

---

## Permissions

| Permission | Description |
|------------|-------------|
| `byteclans.command.create` | Allows the player to create a clan |
| `byteclans.command.admin.disband` | Allows disbanding any clan |
| `byteclans.command.admin.transfer` | Allows transferring ownership of any clan |
| `byteclans.command.admin.kick` | Allows kicking any clan member |
| `byteclans.command.admin.role` | Allows changing any member's role |
| `byteclans.command.admin.display` | Allows changing any clan's display name |
| `byteclans.command.admin.pvp-mode` | Allows changing any clan's PvP mode |
| `byteclans.command.admin.invite-state` | Allows changing any clan's invite state |