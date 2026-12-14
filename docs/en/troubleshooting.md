**English** | [Bahasa Indonesia](../id/troubleshooting.md)

[Back to README](../../README.md)

# Troubleshooting

## The console messages

| Message                                           | Meaning                                                                                              |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `</> Connected`                                   | The add-on is connected correctly.                                                                   |
| `</> Disconnected`                                | The connection was lost. It will reconnect automatically.                                            |
| `</> Invalid Server / Auth Code`                  | `server` or `auth` in `config.js` does not match the admin group. Check both and restart the server. |
| `</> Weak auth code ...`                          | Your key has fewer than 16 characters. Set a longer one with `/mc auth` and in `config.js`.          |
| `</> Update Available, Check Out ...`             | A newer release exists.                                                                              |
| `</> Migrated N players, old data kept as backup` | Data of an older version was moved once.                                                             |

## It does not connect

1. `permissions.json` must allow `@minecraft/server-net` (see [Getting started](getting-started.md#6-install-on-the-server)).
2. `server` is the ID from `/mc init admin`, without `@g.us`.
3. `auth` in `config.js` is the same key you set with `/mc auth`. Run `/mc auth` without a key in the admin group to see the stored one.
4. The Beta APIs experiment is on, and the pack is in `world_behavior_packs.json`.
5. The server can reach the internet.

## The bot says "Request Timeout"

The bot waited 60 seconds and the add-on did not answer. The server may be off, or not connected (see above), or the
world has not finished loading.

## The bot says it is for admins

Server commands are for the super admin and numbers promoted with `/mc promote @member`. `export`, `import` and `auth`
only work in the admin group.

## A command works in WhatsApp but not in-game

In-game commands are for operators, players with the tag `admin` and gamertags in `whitelist`. Ordinary players only get
`stats`, `lang` and the menu. Use `/op <name>` or `/tag <name> add admin`.

## The inventory screens look plain

The resource pack is not installed or the client has an old copy. Install `CloudyBridge_RP.mcpack`, list it in
`world_resource_packs.json`, and raise its version when you update it.

## Offline player shows old data

For players who are offline the add-on shows what was saved when they last left the server. That is expected; the note
at the bottom of the answer says so.

## Export or import does not work

- Use it in the **admin group**, not the forum.
- The relay (`mc-api`) must accept large bodies: keep it at the current version.
- The import file must be one made by `/mc export`.

## Updating

1. Copy the world folder.
2. Download the new release and replace the pack folder. Keep your `scripts/config.js`.
3. Run `/reload` (new slash commands and items need a server restart).
4. If the resource pack changed, raise its version in `world_resource_packs.json`.

Data of older formats is migrated automatically on the first start.
