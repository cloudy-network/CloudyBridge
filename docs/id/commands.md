[English](../en/commands.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Command

Setiap command add-on bisa dipakai dengan tiga cara:

| Di mana       | Cara                                     | Contoh                        |
| ------------- | ---------------------------------------- | ----------------------------- |
| WhatsApp      | `/mc <command>` di grup admin atau forum | `/mc ban Steve curang`        |
| Slash di game | `/cloudy:<command>`                      | `/cloudy:ban Steve 1d curang` |
| Chat di game  | prefix (bawaan `!`) lalu command         | `!ban Steve curang`           |

Bentuk chat adalah cadangan untuk bentuk slash. Slash command ada untuk hampir semua command; lihat
[Slash command](#slash-command) untuk daftar dan cara pakainya.

Nama yang mengandung spasi diberi kutip: `/mc ban "Zoexaka YT" terlalu kuat`. Target bisa berupa gamertag, ID
pemain, nomor HP, atau `@tag` member di WhatsApp.

## Akses

| Siapa                                                        | WhatsApp                                                                  | Di game                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Member mana pun** di grup terdaftar                        | `reg`, `clan` (`add`, `join`, `leave`, `list`), `stats`, `lang`, `cloudy` | `stats`, `lang`, menu (catatan, bahasa sendiri, tentang) |
| **Admin grup WhatsApp**                                      | yang di atas, ditambah `list` dan `player`                                |                                                          |
| **Super admin dan nomor yang di-promote** (`/mc promote`)    | semua di bawah, dan command Minecraft mentah apa pun                      |                                                          |
| **Operator, pemain bertag `admin`, gamertag di `whitelist`** |                                                                           | semua command add-on dan menu lengkap                    |

Hak diperiksa saat aksi dijalankan, bukan hanya saat menu dibuka.

## Pemain

| Command                          | Keterangan                                                                                                                                                                                                                                                                                            |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `reg <gamertag>`                 | Daftarkan gamertag kamu ke nomor WhatsApp kamu. Mendaftar yang lain menggantikan yang lama, dan yang lama tetap menyimpan datanya. Kalau gamertag lama sedang online, ia dikick dengan pesan untuk masuk lagi memakai yang baru. Hanya dari WhatsApp: di game siapa pun bisa mengetik nomor apa saja. |
| `list`                           | Siapa yang online, dikelompokkan per dimensi, dengan platform, game mode, dan status pemain.                                                                                                                                                                                                          |
| `player <gamertag / ID / nomor>` | Kartu pemain: gamertag, clan, terakhir online, waktu registrasi, status ban atau mute, team war.                                                                                                                                                                                                      |
| `stats`                          | TPS, hari bermain, waktu di game, cuaca, entitas per dimensi, serta jumlah pemain, banned, dummy, dan member yang belum terdaftar.                                                                                                                                                                    |
| `lang <en/id>`                   | Bahasa kamu sendiri. Tanpa argumen menampilkan yang sekarang.                                                                                                                                                                                                                                         |
| `cloudy`                         | Versi rilis add-on.                                                                                                                                                                                                                                                                                   |

## Moderasi

| Command                              | Keterangan                                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `ban <target> [durasi] [alasan]`     | Ban gamertag, ID, atau nomor. Durasi seperti `1d2h3m4s` membuat ban berakhir sendiri.             |
| `unban <target> [alasan]`            | Cabut ban.                                                                                        |
| `mute <target> <durasi> [alasan]`    | Pemain tidak bisa menulis di chat selama waktu itu. Satuan durasi: `d`, `h`, `m`, `s`.            |
| `unmute [target]`                    | Cabut mute. Tanpa target menampilkan siapa yang dimute.                                           |
| `kick <target> [alasan]`             | Keluarkan pemain sekarang.                                                                        |
| `allowlist <true/false>`             | Nyalakan atau matikan allowlist. Saat aktif, hanya pemain terdaftar yang bertahan.                |
| `allowlist add "<gamertag>" [nomor]` | Tambah gamertag secara manual. Tanpa nomor disimpan sebagai dummy. Biasanya pemain memakai `reg`. |
| `allowlist remove <gamertag/nomor>`  | Hapus gamertag dari allowlist.                                                                    |

Pemain yang dibanned selalu dikeluarkan, apa pun status allowlist.

## Memeriksa pemain

Target adalah gamertag, ID, nomor, atau `@tag`. Pemain online dibaca langsung; pemain offline menampilkan data yang
disimpan saat mereka keluar, dengan catatan di bagian bawah.

| Command                                                    | Keterangan                                                                |
| ---------------------------------------------------------- | ------------------------------------------------------------------------- |
| `inventory <target>`                                       | Inventory dengan nomor slot dua digit (`01` sampai `36`).                 |
| `ender <target>`                                           | Isi ender chest.                                                          |
| `check inventory <slot> [inner ...] <gamertag>`            | Detail satu slot inventory (1-36) milik seorang pemain.                   |
| `check ender <slot> [inner ...] <gamertag>`                | Detail satu slot ender chest (1-27) milik seorang pemain.                 |
| `check storage <dimension> <x> <y> <z> <slot> [inner ...]` | Detail satu slot container apa pun di dunia.                              |
| `equip <target>`                                           | Armor, tangan utama, dan tangan kiri, dengan enchantment dan nama kustom. |
| `coor <target>`                                            | Dimensi dan koordinat.                                                    |
| `tags <target>`                                            | Tag pemain.                                                               |
| `props <target>`                                           | Game mode, level, darah, lapar, lokasi, spawn, efek, dan skor.            |

### Memeriksa satu slot

`check` menampilkan enchantment pada item berenchant, isi bundle atau shulker box, selain itu nama dan jumlahnya.

- Slot dihitung dari 1, dan gamertag wajib diisi.
- `inner` adalah slot di dalam bundle atau shulker box pada slot sebelumnya, dengan kedalaman bebas. Contohnya
  `check inventory 31 2 3 Steve`.
- `check storage` berlaku untuk chest, trapped chest, barrel, shulker box, hopper, dropper, dispenser, crafter, furnace
  dan sejenisnya. Data dibaca langsung selagi area termuat. Kalau tidak, hanya chest, barrel, dan shulker box yang bisa
  ditampilkan, sesuai data terakhir di database chest.

## Clan

| Command                     | Keterangan                                                                                                      |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `clan add <nama>`           | Buat clan. Nama 2 sampai 20 karakter: huruf, angka, spasi.                                                      |
| `clan join <nama>`          | Bergabung ke clan. Kalau kamu ada di clan lain, kamu pindah, beserta gamertag dan nomor.                        |
| `clan leave`                | Keluar dari clan.                                                                                               |
| `clan remove <nama>`        | Hapus clan. Hanya pembuatnya atau admin. Anggota menjadi tanpa clan.                                            |
| `clan list`                 | Semua clan, dengan jumlah anggota dan daftar anggotanya.                                                        |
| `clan list <sebagian nama>` | Pencarian tidak membedakan huruf besar-kecil, spasi: `clan list whit` menemukan `WhiteCloud` dan `White Cloud`. |

Clan tampil di kartu `player`. Di game, command clan untuk admin.

## War

`war` menjalankan event antar team. Siapkan team, lalu mulai.

| Command                                                | Keterangan                                                                               |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `war config`                                           | Tampilkan semua pengaturan war dan tiap team.                                            |
| `war reg <team>` / `war unreg <team>`                  | Buat atau hapus team.                                                                    |
| `war <team> spawn <x> <y> <z>`                         | Titik spawn team.                                                                        |
| `war <team> title <warna>` / `war <team> text <warna>` | Warna nama dan warna chat team, berupa kode warna seperti `§c`.                          |
| `war roll <pemain> <team>`                             | Pindahkan satu pemain ke team secara manual.                                             |
| `war maxspawn <angka>`                                 | Berapa kali pemain boleh respawn di hardcore. `0` membuat mereka spectator setelah mati. |
| `war dimension <overworld/nether/the_end>`             | Di mana war berlangsung.                                                                 |
| `war hardcore <HH.mm DD/MM/YYYY>`                      | Kapan hardcore dimulai.                                                                  |
| `war notif <teks>` / `war notif default`               | Pesan yang diterima pemain saat war dimulai.                                             |
| `war text <1/2/3> <teks>`                              | Tiga pesan hitung mundur hardcore.                                                       |
| `war loser title/text <warna>`                         | Warna nama dan warna chat pemain yang kalah.                                             |
| `war loser add/remove <pemain>` / `war loser list`     | Fitur untuk daftar pecundang.                                                            |
| `war list`                                             | Team dan anggotanya.                                                                     |
| `war team`                                             | Jumlah anggota per team.                                                                 |
| `war start`                                            | Bagi semua orang ke team dan mulai. Butuh minimal dua team yang lengkap.                 |
| `war update`                                           | Masukkan pemain yang bergabung setelah war dimulai.                                      |
| `war stop`                                             | Akhiri war. Pemain kembali ke survival tanpa team.                                       |
| `war reset`                                            | Lupakan seluruh konfigurasi war.                                                         |

## Chest

| Command                                 | Keterangan                                                    |
| --------------------------------------- | ------------------------------------------------------------- |
| `chest db`                              | Laporan: jumlah chest, per jenis dan per pemain.              |
| `chest player <gamertag>`               | Chest milik satu pemain.                                      |
| `chest info <dimensi> <x> <y> <z>`      | Jenis, pembuat, pemilik, terakhir dibuka, siapa yang membuka. |
| `chest inventory <dimensi> <x> <y> <z>` | Isinya.                                                       |

## Server

| Command                                    | Keterangan                                                                                                           |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `say <teks>`                               | Kirim pesan ke chat Minecraft dari WhatsApp.                                                                         |
| `config [kunci] [nilai]`                   | Tampilkan atau ubah pengaturan. Lihat [Konfigurasi](configuration.md).                                               |
| `reset <config/player/dummy/chest/backup>` | Hapus data tersimpan. Tidak bisa dibatalkan, jadi export dulu.                                                       |
| `export`                                   | Salin semua data add-on ke file JSON. Hanya di grup admin. Lihat [Export dan import](features.md#export-dan-import). |
| `import [overwrite]`                       | Kembalikan data dari file export. Hanya di grup admin.                                                               |

Teks lain setelah `/mc` dijalankan sebagai command Minecraft di server, misalnya
`/mc execute in overworld run tp Steve 0 80 0`. Ini untuk super admin dan nomor yang di-promote.

## Command bot itu sendiri

Ini mengelola koneksi dan bukan command add-on.

| Command                                              | Keterangan                                                                |
| ---------------------------------------------------- | ------------------------------------------------------------------------- |
| `/mc init admin`, `/mc init forum`, `/mc init reset` | Daftarkan grup admin, grup forum, atau batalkan keduanya.                 |
| `/mc auth <kunci>`                                   | Atur kunci yang dipakai bersama add-on. Hanya di grup admin.              |
| `/mc promote @member`, `/mc demote @member`          | Beri atau cabut hak menjalankan command server.                           |
| `/mc admin`                                          | Tampilkan super admin dan nomor yang di-promote.                          |
| `/mc server [host:port]`                             | Tampilkan atau simpan alamat server.                                      |
| `/mc status`                                         | Status online server yang tersimpan.                                      |
| `/mc addon`                                          | Kartu berisi rilis terbaru, dokumentasi, dan link unduhan repositori ini. |

## Slash command

Slash command diketik di chat game sebagai `/cloudy:<nama>`. Game menampilkan saran command beserta parameternya saat
kamu mengetik, dan tidak membutuhkan cheat. Command yang dijalankan sama dengan lewat chat dan WhatsApp.

### Siapa yang boleh

- **Semua pemain**: `/cloudy:menu`, `/cloudy:lang`, dan `/cloudy:stats`.
- **Admin** (operator, pemain bertag `admin`, gamertag di `whitelist`): semuanya.

### Cara mengetik

- Parameter ditulis berurutan. `<wajib>` harus diisi, `[opsional]` boleh dikosongkan.
- Beri kutip pada nilai yang mengandung spasi, termasuk nama, alasan, pesan, koordinat, dan tanggal:
  `/cloudy:ban "Zoexaka YT" 1d "terlalu kuat"`.
- Nama pemain bisa diganti target selector (`@s`, `@p`, `@a`, `@r`, `@a[tag=vip]`, dan lainnya). Kalau game menolak
  `@`, beri kutip: `"@s"`. Kalau selector cocok dengan beberapa pemain, command dijalankan untuk masing-masing.
  `ban`, `kick`, dan `mute` melewati kamu, kecuali memakai `@s`.

### Daftar

| Slash command                                                                   | Contoh                                        |
| ------------------------------------------------------------------------------- | --------------------------------------------- |
| `/cloudy:menu`                                                                  | `/cloudy:menu`                                |
| `/cloudy:lang` (membuka form bahasa)                                            | `/cloudy:lang`                                |
| `/cloudy:stats`                                                                 | `/cloudy:stats`                               |
| `/cloudy:player <query>`                                                        | `/cloudy:player Steve`                        |
| `/cloudy:ban <target> [durasi] [alasan]`                                        | `/cloudy:ban Steve 1d curang`                 |
| `/cloudy:unban <target> [alasan]`                                               | `/cloudy:unban Steve`                         |
| `/cloudy:mute <target> <durasi> [alasan]`                                       | `/cloudy:mute Steve 30m spam`                 |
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
| `/cloudy:clan <add/join/leave/remove/list> [nama]`                              | `/cloudy:clan add "White Cloud"`              |
| `/cloudy:chest <inventory/info/db/player> [dimensi_atau_pemain] [x] [y] [z]`    | `/cloudy:chest info overworld 100 64 -20`     |
| `/cloudy:war <aksi> [nilai1] [nilai2] [nilai3]`                                 | `/cloudy:war reg red`                         |
| `/cloudy:config [kunci] [nilai] [tambahan]`                                     | `/cloudy:config whitelist add Steve`          |
| `/cloudy:reset <config/player/dummy/chest/backup>`                              | `/cloudy:reset chest`                         |

Bentuk slash dari `check` hanya sampai tiga slot dalam. Pakai bentuk chat (`!check`) untuk lebih dalam.

### War lewat slash command

Parameter pertama adalah aksi yang dipilih dari saran. Untuk mengubah team, pakai `set` diikuti nama team:

```text
/cloudy:war set red spawn "0 80 0"          (sama dengan !war red spawn 0 80 0)
/cloudy:war set red title "§c"              (warna nama team)
/cloudy:war hardcore "20.00 31/12/2027"     (waktu mulai hardcore)
/cloudy:war text 1 "Hardcore segera mulai"  (pesan hitung mundur)
```

### Command tanpa bentuk slash

| Command                                     | Gantinya                                                                               |
| ------------------------------------------- | -------------------------------------------------------------------------------------- |
| `kick`, `allowlist`                         | `!kick`, `!allowlist`, atau WhatsApp. Namanya bentrok dengan command bawaan Minecraft. |
| `say`, `list`, `cloudy`, `export`, `import` | WhatsApp                                                                               |
| `reg`                                       | Hanya WhatsApp                                                                         |

Untuk menyembunyikan semua command `/cloudy:*`, isi [`slashCommands: false`](configuration.md#menyembunyikan-slash-command).

## Contoh

```text
/mc ban "Zoexaka YT" Kamu terlalu overpower        (WhatsApp, nama dengan spasi)
!ban Hyruua Kamu terlalu overpower                 (chat di game)
/cloudy:mute Steve 30m spam                        (slash command)
/mc mute @Member 1h                                (WhatsApp, tag member)
/mc clan list white                                (cari clan)
/mc equip Steve                                    (armor dan senjata)
/mc war config                                     (pengaturan war)
```
