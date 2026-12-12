[English](../en/commands.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Command

Setiap command add-on bisa dipakai dengan tiga cara:

| Di mana | Cara | Contoh |
|---|---|---|
| WhatsApp | `/mc <command>` di grup admin atau forum | `/mc ban Steve curang` |
| Slash di game | `/cloudy:<command>` | `/cloudy:ban Steve 1d curang` |
| Chat di game | prefix (bawaan `!`) lalu command | `!ban Steve curang` |

Bentuk chat adalah cadangan untuk bentuk slash. Slash command ada untuk hampir semua command; pengecualiannya ada di
[Slash command](#slash-command).

Nama yang mengandung spasi diberi tanda kutip: `/mc ban "Zoexaka YT" terlalu kuat`. Target bisa berupa gamertag, ID
pemain, nomor HP, atau `@tag` member di WhatsApp.

## Siapa boleh apa

| Siapa | WhatsApp | Di game |
|---|---|---|
| **Member mana pun** di grup terdaftar | `reg`, `clan` (`add`, `join`, `leave`, `list`), `stats`, `lang`, `cloudy` | `stats`, `lang`, menu (catatan, bahasa sendiri, tentang) |
| **Admin grup WhatsApp** | yang di atas, ditambah `list` dan `player` | |
| **Super admin dan nomor yang di-promote** (`/mc promote`) | semua di bawah, dan command Minecraft mentah apa pun | |
| **Operator, pemain bertag `admin`, gamertag di `whitelist`** | | semua command add-on dan menu lengkap |
| **Hanya operator** | | command Minecraft mentah yang diketik dengan prefix, misalnya `!gamemode creative Steve` |

Hak diperiksa saat aksi dijalankan, bukan hanya saat menu dibuka.

## Pemain

| Command | Keterangan |
|---|---|
| `reg <gamertag>` | Daftarkan gamertag Anda ke nomor WhatsApp Anda. Mendaftar yang lain menggantikan yang lama, dan yang lama tetap menyimpan datanya. Kalau gamertag lama sedang online, ia dikick dengan pesan untuk masuk lagi memakai yang baru. Hanya dari WhatsApp: di game siapa pun bisa mengetik nomor apa saja. |
| `list` | Siapa yang online, dikelompokkan per dimensi, dengan platform, game mode, dan tanda operator. |
| `player <gamertag / ID / nomor>` | Kartu pemain: gamertag, clan, terakhir online, waktu registrasi, status ban atau mute, team war. |
| `stats` | TPS, hari bermain, waktu di game, cuaca, dan entitas per dimensi. |
| `lang <en/id>` | Bahasa Anda sendiri. Tanpa argumen menampilkan yang sekarang. |
| `cloudy` | Versi rilis add-on. |
| `database` | Semua yang terdaftar: pemain, yang dibanned, dummy, dan jumlahnya. |

## Moderasi

| Command | Keterangan |
|---|---|
| `ban <target> [durasi] [alasan]` | Ban gamertag, ID, atau nomor. Durasi seperti `1d2h3m4s` membuat ban berakhir sendiri. |
| `unban <target> [alasan]` | Cabut ban. |
| `mute <target> <durasi> [alasan]` | Pemain tidak bisa menulis di chat selama waktu itu. Satuan durasi: `d`, `h`, `m`, `s`. |
| `unmute [target]` | Cabut mute. Tanpa target menampilkan siapa yang dimute. |
| `kick <target> [alasan]` | Keluarkan pemain sekarang. |
| `allowlist <true/false>` | Nyalakan atau matikan allowlist. Saat aktif, hanya pemain terdaftar yang bertahan. |
| `allowlist add "<gamertag>" [nomor]` | Tambah gamertag secara manual. Tanpa nomor disimpan sebagai dummy. Biasanya pemain memakai `reg`. |
| `allowlist remove <gamertag/nomor>` | Hapus gamertag dari allowlist. |

Pemain yang dibanned selalu dikeluarkan, apa pun status allowlist.

## Memeriksa pemain

Target adalah gamertag, ID, nomor, atau `@tag`. Pemain online dibaca langsung; pemain offline menampilkan data yang
disimpan saat mereka keluar, dengan catatan di bagian bawah.

| Command | Keterangan |
|---|---|
| `inventory <target>` | Inventory dengan nomor slot dua digit (`01` sampai `36`). |
| `ender <target>` | Isi ender chest. |
| `equip <target>` | Armor, tangan utama, dan tangan kiri, dengan enchantment dan nama kustom. |
| `coor <target>` | Dimensi dan koordinat. |
| `tags <target>` | Tag pemain. |
| `props <target>` | Game mode, level, darah, lapar, lokasi, spawn, efek, dan skor. |

## Clan

| Command | Keterangan |
|---|---|
| `clan add <nama>` | Buat clan. Nama 2 sampai 20 karakter: huruf, angka, spasi, `-`, atau `_`. |
| `clan join <nama>` | Bergabung ke clan. Kalau Anda ada di clan lain, Anda pindah, beserta gamertag dan nomor. |
| `clan leave` | Keluar dari clan. |
| `clan remove <nama>` | Hapus clan. Hanya pembuatnya atau admin. Anggota menjadi tanpa clan. |
| `clan list` | Semua clan, dengan jumlah anggota dan daftar anggotanya. |
| `clan list <sebagian nama>` | Pencarian tidak membedakan huruf besar-kecil, spasi, `-`, dan `_`: `clan list whit` menemukan `WhiteCloud` dan `White Cloud`. |

Clan tampil di kartu `player`. Di game, command clan untuk admin.

## War

`war` menjalankan event antar team. Siapkan team, lalu mulai.

| Command | Keterangan |
|---|---|
| `war config` | Tampilkan semua pengaturan war dan tiap team. |
| `war reg <team>` / `war unreg <team>` | Buat atau hapus team. |
| `war <team> spawn <x> <y> <z>` | Titik spawn team. |
| `war <team> title <warna>` / `war <team> text <warna>` | Warna nama dan warna chat team, berupa kode warna seperti `§c`. |
| `war roll <pemain> <team>` | Pindahkan satu pemain ke team secara manual. |
| `war maxspawn <angka>` | Berapa kali pemain boleh respawn di hardcore. `0` membuat mereka spectator setelah mati. |
| `war dimension <overworld/nether/the_end>` | Di mana war berlangsung. |
| `war hardcore <HH.mm DD/MM/YYYY>` | Kapan hardcore dimulai. |
| `war notif <teks>` / `war notif default` | Pesan yang diterima pemain saat war dimulai. |
| `war text <1/2/3> <teks>` | Tiga pesan hitung mundur hardcore. |
| `war loser title/text <warna>` | Warna nama dan warna chat pemain yang kalah. |
| `war loser add/remove <pemain>` / `war loser list` | Tandai atau cabut tanda kalah, atau tampilkan daftarnya. |
| `war list` | Team dan anggotanya. |
| `war team` | Jumlah anggota per team. |
| `war start` | Bagi semua orang ke team dan mulai. Butuh minimal dua team yang lengkap. |
| `war update` | Masukkan pemain yang bergabung setelah war dimulai. |
| `war stop` | Akhiri war. Pemain kembali ke survival tanpa team. |
| `war reset` | Lupakan seluruh konfigurasi war. |

## Chest

| Command | Keterangan |
|---|---|
| `chest db` | Laporan: jumlah chest, per jenis dan per pemain. |
| `chest player <gamertag>` | Chest milik satu pemain. |
| `chest info <dimensi> <x> <y> <z>` | Jenis, pembuat, pemilik, terakhir dibuka, siapa yang membuka. |
| `chest inventory <dimensi> <x> <y> <z>` | Isinya. |

## Server

| Command | Keterangan |
|---|---|
| `say <teks>` | Kirim pesan ke chat Minecraft dari WhatsApp. |
| `config [kunci] [nilai]` | Tampilkan atau ubah pengaturan. Lihat [Konfigurasi](configuration.md). |
| `reset <config/player/dummy/chest/backup>` | Hapus data tersimpan. Tidak bisa dibatalkan, jadi export dulu. |
| `export` | Salin semua data add-on ke file JSON. Hanya di grup admin. Lihat [Export dan import](features.md#export-dan-import). |
| `import [overwrite]` | Kembalikan data dari file export. Hanya di grup admin. |

Teks lain setelah `/mc` dijalankan sebagai command Minecraft di server, misalnya
`/mc execute in overworld run tp Steve 0 80 0`. Ini untuk super admin dan nomor yang di-promote.

## Command bot itu sendiri

Ini mengelola koneksi dan bukan command add-on.

| Command | Keterangan |
|---|---|
| `/mc init admin`, `/mc init forum`, `/mc init reset` | Daftarkan grup admin, grup forum, atau batalkan keduanya. |
| `/mc auth <kunci>` | Atur kunci yang dipakai bersama add-on. Hanya di grup admin. |
| `/mc promote @member`, `/mc demote @member` | Beri atau cabut hak menjalankan command server. |
| `/mc admin` | Tampilkan super admin dan nomor yang di-promote. |
| `/mc server [host:port]` | Tampilkan atau simpan alamat server. |
| `/mc status` | Status online server yang tersimpan. |
| `/mc addon` | Kartu berisi rilis terbaru, dokumentasi, dan link unduhan repositori ini. |

## Slash command

Yang tersedia sebagai `/cloudy:<nama>`:

`ban`, `unban`, `mute`, `unmute`, `database`, `player`, `clan`, `chest`, `war`, `config`, `reset`, `stats`,
`tags`, `props`, `equip`, `inventory`, `coor`, `ender`, `menu`, `lang`.

Yang **tidak** punya: `reg` (registrasi hanya lewat WhatsApp), `say`, `list`, `cloudy`, `export`, `import`, `kick`, dan `allowlist`. Dua yang terakhir akan
bentrok dengan command bawaan Minecraft yang bernama sama dan membuat console memberi peringatan; pakai `!kick` dan
`!allowlist` di chat, atau lewat WhatsApp. Slash command tidak membutuhkan cheat.

## Contoh

```
/mc ban "Zoexaka YT" Kamu terlalu overpower        (WhatsApp, nama dengan spasi)
!ban Hyruua Kamu terlalu overpower                 (chat di game)
/cloudy:mute Steve 30m spam                        (slash command)
/mc mute @Member 1h                                (WhatsApp, tag member)
/mc clan list white                                (cari clan)
/mc equip Steve                                    (armor dan senjata)
/mc war config                                     (pengaturan war)
```
