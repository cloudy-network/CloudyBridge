**English** | [Bahasa Indonesia](README.id.md)

# CloudyBridge ![visitors](https://visitor-badge.laobi.icu/badge?page_id=cloudy-network.CloudyBridge&left_text=Viewed&radius=0)

CloudyBridge is a Minecraft Bedrock add-on that connects your dedicated server to the **Cloudy** WhatsApp bot.
Your WhatsApp group becomes the control room of the server: register players, ban, mute, look into inventories,
run wars, manage clans, and run any server command, from your phone or from inside the game.

> [!IMPORTANT]
> The add-on needs the **Beta APIs** experiment enabled on your world, and the `@minecraft/server-net` module allowed
> on the server. Both are covered step by step in [Getting started](docs/en/getting-started.md).

## What you get

| Area                    | What it does                                                                                                            |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **WhatsApp control**    | Every add-on command runs from the admin group with `/mc <command>`. Answers come back formatted.                       |
| **Player registration** | Members register their gamertag with `/mc reg`. With the allowlist on, only registered players stay.                    |
| **Moderation**          | `ban`, `unban`, `mute`, `unmute`, `kick`, with durations, reasons and automatic expiry.                                 |
| **Player inspection**   | Profile, inventory, ender chest, equipment, coordinates, tags and properties. Offline players show what they left with. |
| **Clans**               | Members create, join and leave clans; admins and creators remove them.                                                  |
| **War events**          | Teams, spawns, respawn limits, hardcore timer, winners, losers.                                                         |
| **Chest tracking**      | Who created, opened and owns each chest, with a server-wide report.                                                     |
| **In-game menu**        | A form menu (`!menu`, `/cloudy:menu`, or the cat item) for admins, plus notes and language for everyone.                |
| **Slash commands**      | `/cloudy:<name>` commands for almost everything, with the `!` prefix as a fallback.                                     |
| **Two languages**       | English and Indonesian, chosen per person.                                                                              |
| **Data safety**         | Everything is stored in the world; old formats migrate by themselves; `export` and `import` copy the data.              |
| **Update notice**       | The server console tells you when a newer release exists.                                                               |

## Using slash commands

In the game chat, type `/cloudy:` and pick a command from the suggestions. No cheats are needed.

```text
/cloudy:menu                             open the menu
/cloudy:ban "Zoexaka YT" 1d too strong   ban for one day (quote a GT with spaces)
/cloudy:inventory @s                     check your inventory
```

Every player can use `menu`, `lang` and `stats`; the rest are for admins. See the
[full slash command list](docs/en/commands.md#slash-commands).

## Documentation

| Page                                          | Contents                                                                        |
| --------------------------------------------- | ------------------------------------------------------------------------------- |
| [Getting started](docs/en/getting-started.md) | Premium access, groups, auth code, installing the add-on, first start           |
| [Configuration](docs/en/configuration.md)     | Every option of `config.js` and the in-game `config` command                    |
| [Commands](docs/en/commands.md)               | Every command: WhatsApp, in-game chat, slash, who may use it                    |
| [Features](docs/en/features.md)               | Registration, moderation, inspection, clans, war, chests, menu, languages, data |
| [Troubleshooting](docs/en/troubleshooting.md) | Common problems, security notes, updating                                       |

Dokumentasi bahasa Indonesia ada di [README.id.md](README.id.md) dan folder [docs/id](docs/id).

## Requirements

- Minecraft Bedrock dedicated server, version 1.21.90 or newer.
- A WhatsApp number registered for Cloudy premium access.
- Two WhatsApp groups: an **admin group** and a **forum group**.

## License

See [LICENSE](LICENSE).
