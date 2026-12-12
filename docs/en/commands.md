**English** | [Bahasa Indonesia](../id/commands.md)

[Back to README](../../README.md)

# Commands

Every command of the add-on can be used in three ways:

| Where | How | Example |
|---|---|---|
| WhatsApp | `/mc <command>` in the admin or forum group | `/mc ban Steve cheating` |
| In-game slash | `/cloudy:<command>` | `/cloudy:ban Steve 1d cheating` |
| In-game chat | the prefix (default `!`) and the command | `!ban Steve cheating` |

The chat form is the fallback for the slash form. A slash command exists for almost every command; the exceptions are
listed in [Slash commands](#slash-commands).

Names with spaces go in quotes: `/mc ban "Zoexaka YT" too strong`. A target can be a gamertag, a player ID, a phone
number, or an `@tag` of a member in WhatsApp.

## Who may use what

| Who | WhatsApp | In-game |
|---|---|---|
| **Any member** of a registered group | `reg`, `clan` (`add`, `join`, `leave`, `list`), `stats`, `lang`, `cloudy` | `stats`, `lang`, the menu (notes, own language, about) |
| **WhatsApp group admins** | the above, plus `list` and `player` | |
| **Super admin and promoted numbers** (`/mc promote`) | everything below, and any raw Minecraft command | |
| **Operators, players with the tag `admin`, gamertags in `whitelist`** | | every command of the add-on and the full menu |
| **Operators only** | | raw Minecraft commands typed with the prefix, for example `!gamemode creative Steve` |

Rights are checked when the action runs, not only when a menu opens.

## Players

| Command | Description |
|---|---|
| `reg <gamertag>` | Register your own gamertag to your WhatsApp number. Registering another one replaces the old one, and the old one keeps its data. If the old gamertag is online it is kicked with a message to rejoin with the new one. Only from WhatsApp: in-game anybody could type any number. |
| `list` | Who is online, grouped by dimension, with platform, game mode and operator marks. |
| `player <gamertag / ID / number>` | The player card: gamertags, clan, last online, registration time, ban or mute state, war team. |
| `stats` | TPS, days played, in-game time, weather and entities per dimension. |
| `lang <en/id>` | Your own language. Without an argument it shows the current one. |
| `cloudy` | The release version of the add-on. |
| `database` | Everything that is registered: players, banned, dummies and counts. |

## Moderation

| Command | Description |
|---|---|
| `ban <target> [duration] [reason]` | Ban a gamertag, ID or number. A duration like `1d2h3m4s` makes the ban end by itself. |
| `unban <target> [reason]` | Lift a ban. |
| `mute <target> <duration> [reason]` | The player can no longer write in chat for that time. Duration units: `d`, `h`, `m`, `s`. |
| `unmute [target]` | Lift a mute. Without a target it lists who is muted. |
| `kick <target> [reason]` | Remove a player now. |
| `allowlist <true/false>` | Turn the allowlist on or off. While on, only registered players stay. |
| `allowlist add "<gamertag>" [number]` | Add a gamertag by hand. Without a number it is kept as a dummy. Players should normally use `reg` instead. |
| `allowlist remove <gamertag/number>` | Remove a gamertag from the allowlist. |

Banned players are always removed, whatever the allowlist says.

## Looking into a player

The target is a gamertag, ID, number or `@tag`. An online player is read live; an offline player shows the data saved
when they left, with a note at the bottom.

| Command | Description |
|---|---|
| `inventory <target>` | Inventory with two-digit slot numbers (`01` to `36`). |
| `ender <target>` | Ender chest contents. |
| `equip <target>` | Armor, main hand and off hand, with enchantments and custom names. |
| `coor <target>` | Dimension and coordinates. |
| `tags <target>` | The player's tags. |
| `props <target>` | Game mode, level, health, hunger, location, spawn, effects and scores. |

## Clans

| Command | Description |
|---|---|
| `clan add <name>` | Create a clan. Names are 2 to 20 characters: letters, numbers, spaces, `-` or `_`. |
| `clan join <name>` | Join a clan. If you are in another one you move, with your gamertag and number. |
| `clan leave` | Leave your clan. |
| `clan remove <name>` | Delete a clan. Only its creator or an admin. Members are left without a clan. |
| `clan list` | All clans, with the number of members and the member list. |
| `clan list <part of a name>` | The search ignores case, spaces, `-` and `_`: `clan list whit` finds `WhiteCloud` and `White Cloud`. |

The clan shows on the `player` card. In-game, clan commands are for admins.

## War

`war` runs team events. Set the teams up, then start.

| Command | Description |
|---|---|
| `war config` | Show every war setting and each team. |
| `war reg <team>` / `war unreg <team>` | Create or delete a team. |
| `war <team> spawn <x> <y> <z>` | The team's spawn point. |
| `war <team> title <colour>` / `war <team> text <colour>` | The team's name colour and chat colour, as a colour code such as `§c`. |
| `war roll <player> <team>` | Move one player to a team by hand. |
| `war maxspawn <number>` | How many times a player may respawn in hardcore. `0` makes them a spectator after dying. |
| `war dimension <overworld/nether/the_end>` | Where the war happens. |
| `war hardcore <HH.mm DD/MM/YYYY>` | When hardcore starts. |
| `war notif <text>` / `war notif default` | The message players get when war starts. |
| `war text <1/2/3> <text>` | The three hardcore countdown messages. |
| `war loser title/text <colour>` | The name and chat colour of losing players. |
| `war loser add/remove <player>` / `war loser list` | Mark or unmark a loser, or list them. |
| `war list` | Teams and their members. |
| `war team` | Member count per team. |
| `war start` | Divide everyone over the teams and start. Needs at least two complete teams. |
| `war update` | Assign players who joined after the start. |
| `war stop` | End the war. Players return to survival with no team. |
| `war reset` | Forget the whole war configuration. |

## Chests

| Command | Description |
|---|---|
| `chest db` | Report: how many chests, per type and per player. |
| `chest player <gamertag>` | The chests one player owns. |
| `chest info <dimension> <x> <y> <z>` | Type, creator, owner, last opened, who opened it. |
| `chest inventory <dimension> <x> <y> <z>` | What is inside. |

## Server

| Command | Description |
|---|---|
| `say <text>` | Send a message to the Minecraft chat from WhatsApp. |
| `config [key] [value]` | Show or change settings. See [Configuration](configuration.md). |
| `reset <config/player/dummy/chest/backup>` | Delete stored data. It cannot be undone, so export first. |
| `export` | Copy all add-on data to a JSON file. Admin group only. See [Export and import](features.md#export-and-import). |
| `import [overwrite]` | Put the data of an export file back. Admin group only. |

Any other text after `/mc` is run as a Minecraft command on the server, for example
`/mc execute in overworld run tp Steve 0 80 0`. This is for the super admin and promoted numbers.

## Commands of the bot itself

These manage the connection and are not add-on commands.

| Command | Description |
|---|---|
| `/mc init admin`, `/mc init forum`, `/mc init reset` | Register the admin group, the forum group, or undo both. |
| `/mc auth <key>` | Set the key shared with the add-on. Admin group only. |
| `/mc promote @member`, `/mc demote @member` | Give or take the right to run server commands. |
| `/mc admin` | Show the super admin and the promoted numbers. |
| `/mc server [host:port]` | Show or save the server address. |
| `/mc status` | Online status of the saved server. |
| `/mc addon` | A card with the latest release, the documentation and the download link of this repository. |

## Slash commands

These exist as `/cloudy:<name>`:

`ban`, `unban`, `mute`, `unmute`, `database`, `player`, `clan`, `chest`, `war`, `config`, `reset`, `stats`,
`tags`, `props`, `equip`, `inventory`, `coor`, `ender`, `menu`, `lang`.

These do **not** have one: `reg` (registration is WhatsApp only), `say`, `list`, `cloudy`, `export`, `import`, `kick` and `allowlist`. The last two would
clash with the vanilla commands of the same name and make the console warn; use `!kick` and `!allowlist` in chat, or
WhatsApp. Slash commands need no cheats.

## Examples

```
/mc ban "Zoexaka YT" You're too overpowered        (WhatsApp, name with a space)
!ban Hyruua You're too overpowered                 (in-game chat)
/cloudy:mute Steve 30m spam                        (slash command)
/mc mute @Member 1h                                (WhatsApp, tag a member)
/mc clan list white                                (search clans)
/mc equip Steve                                    (armor and tools)
/mc war config                                     (war settings)
```
