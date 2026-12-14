**English** | [Bahasa Indonesia](../id/getting-started.md)

[Back to README](../../README.md)

# Getting started

This page takes you from nothing to a connected server.

## 1. Register for premium access

Register and buy at least a premium plan on the [Cloudy API website](https://cloudy.nzroot.com/#/plan).

## 2. Create the two groups

You need two WhatsApp groups, with any names you like:

- **Admin group**: where you and your server admins control the server. Server commands are for the super admin and
  the numbers promoted with `/mc promote`. `/mc auth`, `/mc export` and `/mc import` only work here.
- **Forum group**: where your members chat and use the commands open to every member (`/mc reg`, `/mc clan`,
  `/mc stats`, `/mc lang`, `/mc cloudy`). Group admins can also use `/mc list` and `/mc player` there.

Invite the bot to both with `/join <group link>`.

<img src="https://github.com/user-attachments/assets/11a7a46d-4ca2-4817-97cd-3e82e6f351e7" width="250px">

## 3. Initialize the groups

Always the admin group first.

1. In the admin group: `/mc init admin`. The bot answers with your **server ID**. You need it for the config.
2. In the forum group: `/mc init forum`.

<img src="https://github.com/user-attachments/assets/25fef158-6103-4545-9649-40c1e5dc6459" width="250px"> <img src="https://github.com/user-attachments/assets/64320ae2-d19d-4fc0-9aa1-bbe9024a9cd6" width="250px">

The person who runs `init admin` becomes the **super admin**. They can promote other numbers with `/mc promote @member`
and remove them with `/mc demote @member`.

## 4. Set the auth code

In the admin group:

```text
/mc auth <a random key of at least 16 characters>
```

This key is the password between the add-on and the relay. Anyone who knows it can run any command on your server, so
use a long random value (for example the output of `openssl rand -hex 24`) and keep it private. Keys shorter than 16
characters are refused, and the add-on warns in the console when its own key is too short.

<img src="https://github.com/user-attachments/assets/c939f5c4-89af-49ad-9b0c-6d1fa7ff4690" width="250px">

## 5. Download the add-on

Open the [Releases](https://github.com/cloudy-network/CloudyBridge/releases) page. Each release is named after its date
(for example `2026/12/12`) and contains:

| File                     | Contents                                                                  |
| ------------------------ | ------------------------------------------------------------------------- |
| `CloudyBridge.mcaddon`   | Both packs in one file (behavior pack and resource pack)                  |
| `CloudyBridge_BP.mcpack` | The behavior pack only                                                    |
| `CloudyBridge_RP.mcpack` | The resource pack only (the inventory, ender chest and equipment screens) |
| `CloudyBridge_BP.zip`    | The behavior pack in a `CloudyBridge` folder, for dedicated servers       |
| `CloudyBridge_RP.zip`    | The resource pack in a `CloudyBridge` folder, for dedicated servers       |

For a dedicated server, use the two `.zip` files.

## 6. Install on the server

### Behavior pack

1. Extract `CloudyBridge_BP.zip` inside your server's `behavior_packs` folder. This creates `behavior_packs/CloudyBridge`.
2. Open `scripts/config.js` inside it and set at least `server` (the server ID from step 3) and `auth` (the key from
   step 4). All options are in [Configuration](configuration.md).
3. In your world folder (`worlds/<WorldName>/`) create or open `world_behavior_packs.json` and add the pack. Use the
   `uuid` and `version` from the pack's `manifest.json` header:

   ```json
   [
     {
       "pack_id": "807735f8-8cbb-4915-a33a-d771d68abc02",
       "version": [0, 0, 0]
     }
   ]
   ```

4. Allow the networking module. In `config/default/permissions.json` of the server, add `@minecraft/server-net` to
   `allowed_modules`:

   ```json
   {
     "allowed_modules": [
       "@minecraft/server-gametest",
       "@minecraft/server",
       "@minecraft/server-ui",
       "@minecraft/server-admin",
       "@minecraft/server-editor",
       "@minecraft/server-net"
     ]
   }
   ```

5. Enable the **Beta APIs** experiment on the world (in the game: edit the world, then Experiments, then Beta APIs).
   The add-on uses the beta version of `@minecraft/server`.

### Resource pack (optional, recommended)

The resource pack draws the inventory, ender chest and equipment screens as real slots. Without it everything still
works; those screens fall back to plain forms.

1. Extract `CloudyBridge_RP.zip` inside `resource_packs`. This creates `resource_packs/CloudyBridge`.
2. Add it to `world_resource_packs.json` of your world, with the `uuid` and `version` from its `manifest.json`.
3. Clients download it when they join. When you update the pack, raise its version in both its `manifest.json` and
   `world_resource_packs.json`, or players keep the cached one.

### Operators

Players who are **operators** (`/op`) and players with the `admin` tag, or listed in `whitelist` in the config, can use
the in-game menu and commands. See [Commands](commands.md#access).

## 7. Start the server

Start Minecraft. In the console you should see:

```text
</> Connected
```

If you see `</> Invalid Server / Auth Code` instead, the `server` or `auth` in `config.js` does not match what you set
in the admin group. See [Troubleshooting](troubleshooting.md).

## 8. First steps

In the admin group:

| Do this                            | To                                                           |
| ---------------------------------- | ------------------------------------------------------------ |
| `/mc list`                         | Check the connection: shows who is online                    |
| `/mc allowlist true`               | Only registered players can play on the server               |
| `/mc server <ip or domain>:<port>` | Save the server address, so `/mc status` can show its status |
| `/mc status`                       | Server status without any parameter                          |

In the forum group, tell your members to register:

```text
/mc reg <gamertag>
```

<img src="https://github.com/user-attachments/assets/b1a5b430-14f4-49fb-9041-488821b12654" width="250px">

Once registered, they can join and play. While the allowlist is on, unregistered players get a trial period
(`joinTimeout`, 60 seconds by default) and are then removed with a message that points them to your group link.

## Java Edition

The sections above describe the Bedrock add-on. Java Edition has its own plugin (`CloudyBridge.jar`) from earlier
releases: drop it in `plugins`, start the server once, and fill in `server` and `auth` in
`plugins/CloudyBridge/config.yml` with the same values as above.
