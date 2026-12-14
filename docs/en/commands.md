**English** | [Bahasa Indonesia](../id/commands.md)

[Back to README](../../README.md)

# Commands

Every command of the add-on can be used in three ways:

| Where         | How                                         | Example                         |
| ------------- | ------------------------------------------- | ------------------------------- |
| WhatsApp      | `/mc <command>` in the admin or forum group | `/mc ban Steve cheating`        |
| In-game slash | `/cloudy:<command>`                         | `/cloudy:ban Steve 1d cheating` |
| In-game chat  | the prefix (default `!`) and the command    | `!ban Steve cheating`           |

The chat form is the fallback for the slash form. A slash command exists for almost every command; see [Slash commands](#slash-commands)
for the list and how to use them.

Names with spaces go in quotes: `/mc ban "Zoexaka YT" too strong`. A target can be a gamertag, a player ID, a phone
number, or an `@tag` of a member in WhatsApp.

## Access

| Who                                                                   | WhatsApp                                                                  | In-game                                                |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Any member** of a registered group                                  | `reg`, `clan` (`add`, `join`, `leave`, `list`), `stats`, `lang`, `cloudy` | `stats`, `lang`, the menu (notes, own language, about) |
| **WhatsApp group admins**                                             | the above, plus `list` and `player`                                       |                                                        |
| **Super admin and promoted numbers** (`/mc promote`)                  | everything below, and any raw Minecraft command                           |                                                        |
| **Operators, players with the tag `admin`, gamertags in `whitelist`** |                                                                           | every command of the add-on and the full menu          |

Rights are checked when the action runs, not only when a menu opens.

## Players

| Command                           | Description                                                                                                                                                                                                                                                                        |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reg <gamertag>`                  | Register your own gamertag to your WhatsApp number. Registering another one replaces the old one, and the old one keeps its data. If the old gamertag is online it is kicked with a message to rejoin with the new one. Only from WhatsApp: in-game anybody could type any number. |
| `list`                            | Who is online, grouped by dimension, with platform, game mode and player status.                                                                                                                                                                                                   |
| `player <gamertag / ID / number>` | The player card: gamertags, clan, last online, registration time, ban or mute state, war team.                                                                                                                                                                                     |
| `stats`                           | TPS, days played, in-game time, weather, entities per dimension, and the counts of players, banned, dummies and unregistered members.                                                                                                                                              |
| `lang <en/id>`                    | Your own language. Without an argument it shows the current one.                                                                                                                                                                                                                   |
| `cloudy`                          | The release version of the add-on.                                                                                                                                                                                                                                                 |

## Moderation

| Command                               | Description                                                                                                |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ban <target> [duration] [reason]`    | Ban a gamertag, ID or number. A duration like `1d2h3m4s` makes the ban end by itself.                      |
| `unban <target> [reason]`             | Lift a ban.                                                                                                |
| `mute <target> <duration> [reason]`   | The player can no longer write in chat for that time. Duration units: `d`, `h`, `m`, `s`.                  |
| `unmute [target]`                     | Lift a mute. Without a target it lists who is muted.                                                       |
| `kick <target> [reason]`              | Remove a player now.                                                                                       |
| `allowlist <true/false>`              | Turn the allowlist on or off. While on, only registered players stay.                                      |
| `allowlist add "<gamertag>" [number]` | Add a gamertag by hand. Without a number it is kept as a dummy. Players should normally use `reg` instead. |
| `allowlist remove <gamertag/number>`  | Remove a gamertag from the allowlist.                                                                      |

Banned players are always removed, whatever the allowlist says.

## Looking into a player

The target is a gamertag, ID, number or `@tag`. An online player is read live; an offline player shows the data saved
when they left, with a note at the bottom.

| Command                                                    | Description                                                            |
| ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| `inventory <target>`                                       | Inventory with two-digit slot numbers (`01` to `36`).                  |
| `ender <target>`                                           | Ender chest contents.                                                  |
| `check inventory <slot> [inner ...] <gamertag>`            | One inventory slot (1-36) of a player, in detail.                      |
| `check ender <slot> [inner ...] <gamertag>`                | One ender chest slot (1-27) of a player, in detail.                    |
| `check storage <dimension> <x> <y> <z> <slot> [inner ...]` | One slot of any container in the world, in detail.                     |
| `equip <target>`                                           | Armor, main hand and off hand, with enchantments and custom names.     |
| `coor <target>`                                            | Dimension and coordinates.                                             |
| `tags <target>`                                            | The player's tags.                                                     |
| `props <target>`                                           | Game mode, level, health, hunger, location, spawn, effects and scores. |

### Checking a single slot

`check` shows the enchantments of an enchanted item, the contents of a bundle or shulker box, and otherwise the name
and count.

- Slots count from 1, and the gamertag is required.
- `inner` is a slot inside the bundle or shulker box found in the previous slot, at any depth. For example,
  `check inventory 31 2 3 Steve`.
- `check storage` works with chests, trapped chests, barrels, shulker boxes, hoppers, droppers, dispensers, crafters,
  furnaces and similar blocks. It reads live data while the area is loaded. Otherwise, only chests, barrels and shulker
  boxes can be shown, as they were last saved in the chest database.

## Clans

| Command                      | Description                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| `clan add <name>`            | Create a clan. Names are 2 to 20 characters: letters, numbers and spaces.                  |
| `clan join <name>`           | Join a clan. If you are in another one you move, with your gamertag and number.            |
| `clan leave`                 | Leave your clan.                                                                           |
| `clan remove <name>`         | Delete a clan. Only its creator or an admin. Members are left without a clan.              |
| `clan list`                  | All clans, with the number of members and the member list.                                 |
| `clan list <part of a name>` | The search ignores case and spaces: `clan list whit` finds `WhiteCloud` and `White Cloud`. |

The clan shows on the `player` card. In-game, clan commands are for admins.

## War

`war` runs team events. Set the teams up, then start.

| Command                                                  | Description                                                                              |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `war config`                                             | Show every war setting and each team.                                                    |
| `war reg <team>` / `war unreg <team>`                    | Create or delete a team.                                                                 |
| `war <team> spawn <x> <y> <z>`                           | The team's spawn point.                                                                  |
| `war <team> title <colour>` / `war <team> text <colour>` | The team's name colour and chat colour, as a colour code such as `§c`.                   |
| `war roll <player> <team>`                               | Move one player to a team by hand.                                                       |
| `war maxspawn <number>`                                  | How many times a player may respawn in hardcore. `0` makes them a spectator after dying. |
| `war dimension <overworld/nether/the_end>`               | Where the war happens.                                                                   |
| `war hardcore <HH.mm DD/MM/YYYY>`                        | When hardcore starts.                                                                    |
| `war notif <text>` / `war notif default`                 | The message players get when war starts.                                                 |
| `war text <1/2/3> <text>`                                | The three hardcore countdown messages.                                                   |
| `war loser title/text <colour>`                          | The name and chat colour of losing players.                                              |
| `war loser add/remove <player>` / `war loser list`       | Feature for the list of losers.                                                          |
| `war list`                                               | Teams and their members.                                                                 |
| `war team`                                               | Member count per team.                                                                   |
| `war start`                                              | Divide everyone over the teams and start. Needs at least two complete teams.             |
| `war update`                                             | Assign players who joined after the start.                                               |
| `war stop`                                               | End the war. Players return to survival with no team.                                    |
| `war reset`                                              | Forget the whole war configuration.                                                      |

## Chests

| Command                                   | Description                                       |
| ----------------------------------------- | ------------------------------------------------- |
| `chest db`                                | Report: how many chests, per type and per player. |
| `chest player <gamertag>`                 | The chests one player owns.                       |
| `chest info <dimension> <x> <y> <z>`      | Type, creator, owner, last opened, who opened it. |
| `chest inventory <dimension> <x> <y> <z>` | What is inside.                                   |

## Server

| Command                                    | Description                                                                                                    |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `say <text>`                               | Send a message to the Minecraft chat from WhatsApp.                                                            |
| `config [key] [value]`                     | Show or change settings. See [Configuration](configuration.md).                                                |
| `reset <config/player/dummy/chest/backup>` | Delete stored data. It cannot be undone, so export first.                                                      |
| `export`                                   | Copy all add-on data to a JSON file. Admin group only. See [Export and import](features.md#export-and-import). |
| `import [overwrite]`                       | Put the data of an export file back. Admin group only.                                                         |

Any other text after `/mc` is run as a Minecraft command on the server, for example
`/mc execute in overworld run tp Steve 0 80 0`. This is for the super admin and promoted numbers.

## Commands of the bot itself

These manage the connection and are not add-on commands.

| Command                                              | Description                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `/mc init admin`, `/mc init forum`, `/mc init reset` | Register the admin group, the forum group, or undo both.                                    |
| `/mc auth <key>`                                     | Set the key shared with the add-on. Admin group only.                                       |
| `/mc promote @member`, `/mc demote @member`          | Give or take the right to run server commands.                                              |
| `/mc admin`                                          | Show the super admin and the promoted numbers.                                              |
| `/mc server [host:port]`                             | Show or save the server address.                                                            |
| `/mc status`                                         | Online status of the saved server.                                                          |
| `/mc addon`                                          | A card with the latest release, the documentation and the download link of this repository. |

## Slash commands

Slash commands are typed in the in-game chat as `/cloudy:<name>`. The game suggests the command and its parameters
while you type, and no cheats are needed. They run the same commands as chat and WhatsApp.

### Who may use them

- **Every player**: `/cloudy:menu`, `/cloudy:lang` and `/cloudy:stats`.
- **Admins** (operators, players with the tag `admin`, gamertags in `whitelist`): all of them.

### How to type them

- Parameters are written in order. `<required>` must be filled in, `[optional]` may be left out.
- Put quotes around any value that contains spaces, including names, reasons, messages, coordinates and dates:
  `/cloudy:ban "Zoexaka YT" 1d "too strong"`.
- A player can be replaced with a target selector (`@s`, `@p`, `@a`, `@r`, `@a[tag=vip]`, and so on). If the game
  rejects the `@`, quote it: `"@s"`. When a selector matches several players, the command runs for each of them.
  `ban`, `kick` and `mute` skip you unless you use `@s`.

### List

| Slash command                                                                   | Example                                       |
| ------------------------------------------------------------------------------- | --------------------------------------------- |
| `/cloudy:menu`                                                                  | `/cloudy:menu`                                |
| `/cloudy:lang` (opens the language form)                                        | `/cloudy:lang`                                |
| `/cloudy:stats`                                                                 | `/cloudy:stats`                               |
| `/cloudy:player <query>`                                                        | `/cloudy:player Steve`                        |
| `/cloudy:ban <target> [duration] [reason]`                                      | `/cloudy:ban Steve 1d cheating`               |
| `/cloudy:unban <target> [reason]`                                               | `/cloudy:unban Steve`                         |
| `/cloudy:mute <target> <duration> [reason]`                                     | `/cloudy:mute Steve 30m spam`                 |
| `/cloudy:unmute [target]`                                                       | `/cloudy:unmute Steve`                        |
| `/cloudy:inventory <target>`                                                    | `/cloudy:inventory @p`                        |
| `/cloudy:ender <target>`                                                        | `/cloudy:ender Steve`                         |
| `/cloudy:equip <target>`                                                        | `/cloudy:equip Steve`                         |
| `/cloudy:coor <target>`                                                         | `/cloudy:coor Steve`                          |
| `/cloudy:tags <target>`                                                         | `/cloudy:tags Steve`                          |
| `/cloudy:props <target>`                                                        | `/cloudy:props Steve`                         |
| `/cloudy:check <slot> <target> [inner] [inner2] [inner3]`                       | `/cloudy:check 31 Steve 2`                    |
| `/cloudy:checkender <slot> <target> [inner] [inner2] [inner3]`                  | `/cloudy:checkender 1 Steve`                  |
| `/cloudy:checkstorage <dimension> <x> <y> <z> <slot> [inner] [inner2] [inner3]` | `/cloudy:checkstorage overworld 100 64 -20 1` |
| `/cloudy:clan <add/join/leave/remove/list> [name]`                              | `/cloudy:clan add "White Cloud"`              |
| `/cloudy:chest <inventory/info/db/player> [dimension_or_player] [x] [y] [z]`    | `/cloudy:chest info overworld 100 64 -20`     |
| `/cloudy:war <action> [value1] [value2] [value3]`                               | `/cloudy:war reg red`                         |
| `/cloudy:config [key] [value] [extra]`                                          | `/cloudy:config whitelist add Steve`          |
| `/cloudy:reset <config/player/dummy/chest/backup>`                              | `/cloudy:reset chest`                         |

The slash form of `check` goes up to three inner slots. Use the chat form (`!check`) to go deeper.

### War with slash commands

The first parameter is an action picked from the suggestions. To change a team, use `set`, followed by the team name:

```text
/cloudy:war set red spawn "0 80 0"          (same as !war red spawn 0 80 0)
/cloudy:war set red title "§c"              (team name colour)
/cloudy:war hardcore "20.00 31/12/2027"     (hardcore start time)
/cloudy:war text 1 "Hardcore starts soon"   (countdown message)
```

### Commands without a slash form

| Command                                     | Use instead                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| `kick`, `allowlist`                         | `!kick`, `!allowlist`, or WhatsApp. Their names clash with vanilla commands. |
| `say`, `list`, `cloudy`, `export`, `import` | WhatsApp                                                                     |
| `reg`                                       | WhatsApp only                                                                |

To hide every `/cloudy:*` command, set [`slashCommands: false`](configuration.md#hiding-slash-commands).

## Examples

```text
/mc ban "Zoexaka YT" You're too overpowered        (WhatsApp, name with a space)
!ban Hyruua You're too overpowered                 (in-game chat)
/cloudy:mute Steve 30m spam                        (slash command)
/mc mute @Member 1h                                (WhatsApp, tag a member)
/mc clan list white                                (search clans)
/mc equip Steve                                    (armor and tools)
/mc war config                                     (war settings)
```
