**English** | [Bahasa Indonesia](../id/features.md)

[Back to README](../../README.md)

# Features

## Registration and the allowlist

Players register their own gamertag from WhatsApp: `/mc reg <gamertag>`. The add-on keeps one **record** per person,
tied to their WhatsApp number, with their gamertag, alternative gamertags, earlier gamertags, ban and mute state,
language and clan.

- With `allowlist true`, anyone who is not registered (and was not added by hand) is removed after the trial time
  `joinTimeout`, with a message that points to your group link. Banned players are always removed.
- Everything else keeps running whatever the allowlist says: every player that joins is recorded, their inventory is
  saved when they leave, and chests are tracked.
- A gamertag must start with a letter and can have at most 20 characters. A gamertag already registered to another number,
  or banned, is refused.

### Changing gamertag

When someone registers a new gamertag, the old one is not lost. It becomes a **dummy** record with the numbers that used
it, keeps its saved data, and shows in `player`. If someone uses it again, the data comes back. If the
old gamertag is online at that moment, it is kicked with a message to rejoin with the new one.

### Dummies

A dummy is a gamertag without a number. It is either added by hand (`allowlist add "Name"`), which reserves the
gamertag, or simply seen on the server, which anyone may claim by registering it.

## Moderation

- **Ban**: by gamertag, ID or number. With a duration (`1d2h3m4s`) it ends by itself. The player sees the reason and, if
  timed, when it ends, in their own language.
- **Mute**: the player cannot chat for the given time. A muted player sees a notice with the reason and the end time.
  `unmute` without a target lists who is muted.
- **Kick**: removes a player with an optional reason.

## Looking into players

`player`, `inventory`, `ender`, `equip`, `coor`, `tags` and `props` accept a gamertag, an ID, a number or a WhatsApp tag.

- Online players are read live.
- Offline players show what was saved when they last left (inventory, ender chest, equipment, coordinates, tags,
  properties), with a note at the bottom of the answer.
- Inventory, ender chest and equipment show real items with enchantments, custom names and durability, and in-game the
  menu opens them as slot screens (needs the resource pack).
- Slot numbers always have two digits: `01`, `02`, ... `36`.

## Clans

Members create and join clans from WhatsApp. A clan is a name; who belongs to it is stored on each player's record.

- `clan add`, `clan join`, `clan leave`, `clan list`, `clan list <part of a name>` are open to registered members.
- `clan remove` is for the creator of the clan or an admin. Members are left without a clan, and the clan name is freed.
- Joining another clan moves you: your gamertag and number move with you.
- `clan list` in WhatsApp is sent as a card with your group picture. `clan list white` finds `WhiteCloud` and
  `White Cloud` alike; when exactly one clan matches, only its members are listed and the card description shows
  `Name [members]`.
- The clan appears on the `player` card.

## War

A war event divides players into teams and runs a timed hardcore round. See [War commands](commands.md#war).

1. Create at least two teams (`war reg red`, `war reg blue`).
2. Give each team a spawn point, a name colour and a chat colour.
3. Optionally set the dimension, the number of respawns (`maxspawn`), the hardcore start time and the messages.
4. `war start` divides everyone over the teams and starts. Players who join later are added with `war update`.
5. During the war, each player sees the number of living players per team and their own remaining respawns above
   the hotbar, refreshed every two seconds.
6. In hardcore, a team wins when no member of the other teams is alive (dead or banned). The war stops at once and the
   winner is saved in `war config`.
7. When it ends (a winner, `war stop` or `war reset`), players return to survival with no team tag. Players who were
   offline are restored when they come back.

While the allowlist is on, only registered players take part.

## Chests

The add-on tracks chests: the type, who created it and when, who owns it, who opened it last. It also covers large
chests and the copper chest family.

- `chest db` gives the report for the whole server.
- `chest player <gamertag>` lists one player's chests.
- `chest info` and `chest inventory` look at a chest by dimension and coordinates.

## Menu

Type `!menu` (the prefix you set), `/cloudy:menu`, or use the **cat item** (`/give @s cloudy:menu`).

- **Everyone** gets **Notes** (up to a limit, private to the gamertag), **My Language**, and **About**.
- **Admins** also get **Players** (pick a player to inspect or moderate, give or remove the `admin` tag), **Allowlist**,
  **Chests**, **War**, **Server** (online list, statistics, broadcast, reset) and **Settings**.
- At the top of the menu everyone sees whether The End is open (and the Nether, once `netherOpen` is set), and when it opens while it is closed. Admins also see
  the number of players online, the allowlist state and the war state.
- The menu runs the same commands as chat and WhatsApp, so the rules and answers are the same.

## Languages

English and Indonesian. Each person chooses their own with `lang`, or in the menu. If they have not chosen, the language
of their phone number prefix applies (62 is Indonesian), and otherwise the `language` of the server. Notices a player
reads (ban, kick, mute, join) use that player's language. New languages can be added by copying a file in `scripts/lang`.

## Update notifications

When the server starts, the add-on reads `version.json` of this repository. If a newer release exists, the console
shows:

```text
</> Update Available, Check Out https://github.com/cloudy-network/CloudyBridge/releases
```

If the server cannot reach the internet, nothing is shown. The check happens once per start.

## Data and storage

All data is kept inside the world, in dynamic properties:

| Data                       | What                                                              |
| -------------------------- | ----------------------------------------------------------------- |
| Records                    | One per person: gamertags, ban and mute, language, clan, war team |
| Snapshots                  | One per gamertag: position, inventory, ender chest, equipment     |
| History                    | Which numbers used a gamertag                                     |
| Notes                      | Private notes per gamertag                                        |
| Chests                     | One per tracked chest                                             |
| Clans, war, events, config | One each                                                          |

Data of older versions is moved to this format once, automatically; the old data stays as a backup until
`reset backup`. A world copy is still the real backup: copy the world folder before you update or reset.

## Export and import

`/mc export` copies all add-on data into one JSON file. The bot sends the file to **your private chat**, never to the
group, because it holds every player's number. `/mc import` puts the data of such a file back.

- `/mc import`: only adds what is missing. Data already in the world is kept.
- `/mc import overwrite`: replaces data that already exists.
- Send the file with the caption `/mc import`, or reply to the file with `/mc import`.
- Only the keys that belong to the add-on, in the right shape, are accepted. The result lists how many were imported,
  kept, ignored and failed.
- Both commands work in the **admin group only**, and only for the super admin and promoted numbers. Delete the file
  from the group after use.
- The relay accepts big answers only from registered servers (up to 20 MB), so keep `mc-api` up to date.
- It is a copy of the add-on data, not of the world. Chunks, builds and vanilla data are not included.

## Security

- The key between the add-on and the relay must be 16 characters or longer; weak keys are refused and warned about.
- Admin rights are checked when an action runs, not only when a menu opens.
- A message that starts with the prefix but is not allowed for the sender is **not** blocked and gets no warning, so
  other add-ons that use the same prefix can still read it.
- The relay only answers registered servers, compares keys in constant time, and limits repeated wrong keys.
