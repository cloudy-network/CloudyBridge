**English** | [Bahasa Indonesia](../id/configuration.md)

[Back to README](../../README.md)

# Configuration

Settings live in `scripts/config.js` inside the behavior pack. After editing it, run `/reload` on the server (or
restart it).

The file is the **default**. The add-on also keeps a copy in the world that you can change from WhatsApp or the game
with the `config` command. That copy is only used while `internal` is `true` (see
[the in-game config](#changing-settings-from-whatsapp-or-the-game)).

## Options

```js
export default {
  server: "",       // Server ID from the admin group initialization
  auth: "",         // The key you set with /mc auth (at least 16 characters)
  timezone: 7,      // UTC offset used in messages and notices, for example 0, -7, 5.5
  whitelist: [],    // Gamertags allowed to use in-game commands and the menu, for example ["Steve", "Alex"]

  antibot: true,    // A player with the tag "bot" is kicked

  slashCommands: true, // In-game slash commands of the add-on
  prefix: "!",      // Prefix of chat commands, for example !ban
  language: "id",   // Default language of the server: "id" or "en"
  gt: "§r§b",       // Colour or text in front of in-game replies

  link: "https://chat.whatsapp.com/xxxx", // Group link shown to players who are not registered

  joinTimeout: 60,    // Seconds an unregistered player may play before being removed (allowlist on)
  bannedTimeout: 10,  // Seconds before a banned player is kicked

  theEndOpen: "23.59 31/12/2027", // When The End opens: HH.mm DD/MM/YYYY
  theEndNotification: "",         // Message while The End is closed. Empty follows the language
  netherOpen: "",                 // When the Nether opens, same format. Empty = always open
  netherNotification: "",         // Message while the Nether is closed. Empty follows the language
  spawn: "default",               // Where players go when The End or Nether is closed: "X Y Z" or "default" (0 64 0)

  playerId: true,   // Write the player ID in the console log on join and leave
  coorJoin: true,   // Write the coordinates in the console log on join
  coorLeave: true,  // Write the coordinates in the console log on leave
};
```

### Required

| Option   | Meaning                                                                                  |
| -------- | ---------------------------------------------------------------------------------------- |
| `server` | The server ID you got from `/mc init admin`.                                             |
| `auth`   | The key you set with `/mc auth`. Must be the same on both sides, at least 16 characters. |

### Players and access

| Option          | Default | Meaning                                                                       |
| --------------- | ------- | ----------------------------------------------------------------------------- |
| `whitelist`     | `[]`    | Gamertags that can use the in-game menu and commands without being operators. |
| `antibot`       | `true`  | Kicks players that carry the tag `bot`.                                       |
| `joinTimeout`   | `60`    | Trial time for unregistered players when the allowlist is on.                 |
| `bannedTimeout` | `10`    | Delay before a banned player is removed.                                      |
| `link`          |         | Group link added to the join message for unregistered players.                |

### Chat and language

| Option     | Default | Meaning                                                                                                                                                                          |
| ---------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prefix`   | `!`     | Typing `!ban Steve` in chat runs the command `ban`. Messages that start with the prefix but are not for you are left alone, so other add-ons with the same prefix can read them. |
| `language` | `id`    | Language of the server. Each player can choose their own with `lang`.                                                                                                            |
| `gt`       | `§r§b`  | Text and colour in front of in-game replies.                                                                                                                                     |
| `timezone` | `7`     | Hours from UTC, used for times shown in kick screens and replies.                                                                                                                |

### The End and the Nether

Each of the two dimensions can stay closed until a set time. A player who enters a closed dimension through a portal is
moved back next to the portal and gets a notice. A player who joins while standing in one is sent to `spawn`.

| Option               | Meaning                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| `theEndOpen`         | The End is closed until this time. Format `HH.mm DD/MM/YYYY`.                                          |
| `theEndNotification` | What a player sees while it is closed. Empty uses the default text of the language.                    |
| `netherOpen`         | The Nether is closed until this time, in the same format. Empty (the default) means it is always open. |
| `netherNotification` | What a player sees while the Nether is closed. Empty uses the default text of the language.            |
| `spawn`              | Where players are sent when they are in a closed dimension. `default` is `0 64 0`.                     |

The times are in the `timezone` of the server. Everyone sees them at the top of the in-game menu. The Nether line only
appears once `netherOpen` is set.

### Logging

| Option                  | Meaning                                                                                 |
| ----------------------- | --------------------------------------------------------------------------------------- |
| `playerId`              | Add the player's ID to the console line written when a player joins or leaves.          |
| `coorJoin`, `coorLeave` | Add the player's coordinates to the console line written when a player joins or leaves. |

The data the add-on keeps about a player (last position, inventory, ender chest, equipment) is saved when the player
leaves, whatever these options say.

### Hiding slash commands

`slashCommands` is `true` by default. Set it to `false` in `scripts/config.js` and **restart the server** (`/reload` is
not enough) to stop every `/cloudy:*` command from being registered, including `/cloudy:menu` and `/cloudy:lang`.
Chat commands with the prefix, `!menu` and the cat item keep working. This switch can only be changed in the file, not
with the `config` command.

## Changing settings from WhatsApp or the game

```text
/mc config                      show every setting
/mc config <key>                show one setting
/mc config <key> <value>        change it
/mc config internal true        use the copy stored in the world instead of config.js
```

- Toggles (`internal`, `playerId`, `coorJoin`, `coorLeave`, `antibot`) take `true` or `false`.
- `whitelist` takes `add <gamertag>` or `remove <gamertag>`.
- `spawn` takes `X Y Z` or `default`. `timezone` takes a number from -12 to 14.
- `theEndOpen` and `netherOpen` take the date format above, or `default` to remove the time (open at once).
- `join`, `banned`, `theEndNotification` and `netherNotification` are messages. Colour codes use the section sign (§).

`server` and `auth` are never shown or changed by `config`.

To clear the stored copy: `/mc reset config`.

## The messages players see

| Situation                           | Message                                                  |
| ----------------------------------- | -------------------------------------------------------- |
| Unregistered player after the trial | The join message with your `link`                        |
| Banned player                       | A ban notice with the reason and, if timed, when it ends |
| Kicked player                       | A kick notice with the reason                            |
| Muted player who writes             | A mute notice with the reason and when it ends           |

All of them are written in the language of the player. Texts can be overridden with `config join`, `config banned`,
`config theEndNotification` and `config netherNotification`.
