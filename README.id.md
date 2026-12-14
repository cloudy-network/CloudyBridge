[English](README.md) | **Bahasa Indonesia**

# CloudyBridge ![visitors](https://visitor-badge.laobi.icu/badge?page_id=cloudy-network.CloudyBridge&left_text=Viewed&radius=0)

CloudyBridge adalah add-on Minecraft Bedrock yang menghubungkan dedicated server kamu dengan bot WhatsApp **Cloudy**.
Grup WhatsApp menjadi ruang kendali server: daftarkan pemain, ban, mute, lihat inventory, jalankan war, kelola clan,
dan jalankan command server apa pun, dari ponsel atau dari dalam game.

> [!IMPORTANT]
> Add-on membutuhkan eksperimen **Beta APIs** aktif di world kamu, dan modul `@minecraft/server-net` diizinkan di
> server. Keduanya dijelaskan langkah demi langkah di [Memulai](docs/id/getting-started.md).

## Yang kamu dapatkan

| Bagian                   | Fungsi                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| **Kendali WhatsApp**     | Semua command add-on dijalankan dari grup admin dengan `/mc <command>`. Jawabannya sudah dirapikan.                |
| **Registrasi pemain**    | Member mendaftarkan gamertag dengan `/mc reg`. Saat allowlist aktif, hanya yang terdaftar yang bertahan.           |
| **Moderasi**             | `ban`, `unban`, `mute`, `unmute`, `kick`, dengan durasi, alasan, dan berakhir otomatis.                            |
| **Cek pemain**           | Profil, inventory, ender chest, equipment, koordinat, tag, dan properti. Pemain offline menampilkan data terakhir. |
| **Clan**                 | Member membuat, bergabung, dan keluar dari clan; admin dan pembuat bisa menghapus.                                 |
| **Event war**            | Team, spawn, batas respawn, timer hardcore, pemenang, dan yang kalah.                                              |
| **Pelacakan chest**      | Siapa pembuat, pemilik, dan yang membuka tiap chest, dengan laporan seluruh server.                                |
| **Menu di game**         | Menu form (`!menu`, `/cloudy:menu`, atau item kucing) untuk admin, plus catatan dan bahasa untuk semua.            |
| **Slash command**        | Command `/cloudy:<nama>` untuk hampir semuanya, dengan prefix `!` sebagai cadangan.                                |
| **Dua bahasa**           | Indonesia dan Inggris, dipilih per orang.                                                                          |
| **Keamanan data**        | Semua disimpan di world; format lama dipindahkan otomatis; `export` dan `import` menyalin data.                    |
| **Pemberitahuan update** | Console server memberi tahu kalau ada rilis yang lebih baru.                                                       |

## Memakai slash command

Di chat game, ketik `/cloudy:` lalu pilih command dari saran yang muncul. Tidak membutuhkan cheat.

```text
/cloudy:menu                                 buka menu
/cloudy:ban "Zoexaka YT" 1d terlalu kuat     ban satu hari (beri kutip pada GT berspasi)
/cloudy:inventory @s                         cek inventory kamu
```

Semua pemain bisa memakai `menu`, `lang`, dan `stats`; sisanya khusus admin. Lihat
[daftar lengkap slash command](docs/id/commands.md#slash-command).

## Dokumentasi

| Halaman                                         | Isi                                                                    |
| ----------------------------------------------- | ---------------------------------------------------------------------- |
| [Memulai](docs/id/getting-started.md)           | Akses premium, grup, kode auth, memasang add-on, start pertama         |
| [Konfigurasi](docs/id/configuration.md)         | Semua opsi `config.js` dan command `config` di game                    |
| [Command](docs/id/commands.md)                  | Semua command: WhatsApp, chat game, slash, siapa yang boleh            |
| [Fitur](docs/id/features.md)                    | Registrasi, moderasi, cek pemain, clan, war, chest, menu, bahasa, data |
| [Pemecahan masalah](docs/id/troubleshooting.md) | Masalah umum, catatan keamanan, memperbarui                            |

English documentation is in [README.md](README.md) and [docs/en](docs/en).

## Kebutuhan

- Minecraft Bedrock dedicated server versi 1.21.90 atau lebih baru.
- Nomor WhatsApp yang terdaftar untuk akses premium Cloudy.
- Dua grup WhatsApp: **grup admin** dan **grup forum**.

## Lisensi

Lihat [LICENSE](LICENSE).
