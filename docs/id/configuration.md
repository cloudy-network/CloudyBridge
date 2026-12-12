[English](../en/configuration.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Konfigurasi

Pengaturan ada di `scripts/config.js` di dalam behavior pack. Setelah mengeditnya, jalankan `/reload` di server (atau
restart).

File ini adalah nilai **bawaan**. Add-on juga menyimpan salinan di world yang bisa diubah dari WhatsApp atau game
dengan command `config`. Salinan itu hanya dipakai selama `internal` bernilai `true` (lihat
[config di game](#mengubah-pengaturan-dari-whatsapp-atau-game)).

## Opsi

```js
export default {
  server: "",       // Server ID dari inisialisasi grup admin
  auth: "",         // Kunci yang Anda atur dengan /mc auth (minimal 16 karakter)
  timezone: 8,      // Selisih UTC untuk waktu di pesan dan pemberitahuan, misalnya 0, -8, 5.5
  whitelist: [],    // Gamertag yang boleh memakai command dan menu di game, misalnya ["Steve", "Alex"]

  antibot: true,    // Pemain dengan tag "bot" dikeluarkan

  prefix: "!",      // Prefix command chat, misalnya !ban
  language: "id",   // Bahasa bawaan server: "id" atau "en"
  gt: "§r§b",       // Warna atau teks di depan balasan di game

  link: "https://chat.whatsapp.com/xxxx", // Link grup yang ditampilkan ke pemain yang belum terdaftar

  joinTimeout: 60,    // Detik pemain yang belum terdaftar boleh bermain sebelum dikeluarkan (allowlist aktif)
  bannedTimeout: 10,  // Detik sebelum pemain yang dibanned dikeluarkan

  theEndOpen: "23.59 31/12/2027", // Kapan The End dibuka: HH.mm DD/MM/YYYY
  theEndNotification: "",         // Pesan saat The End tertutup. Kosong mengikuti bahasa
  spawn: "default",               // Ke mana pemain dikirim saat The End tertutup: "X Y Z" atau "default" (0 64 0)

  playerId: true,   // Tulis ID pemain di log console saat masuk dan keluar
  coorJoin: true,   // Tulis koordinat di log console saat masuk
  coorLeave: true,  // Tulis koordinat di log console saat keluar
};
```

### Wajib

| Opsi | Arti |
|---|---|
| `server` | Server ID dari `/mc init admin`. |
| `auth` | Kunci yang Anda atur dengan `/mc auth`. Harus sama di kedua sisi, minimal 16 karakter. |

### Pemain dan akses

| Opsi | Bawaan | Arti |
|---|---|---|
| `whitelist` | `[]` | Gamertag yang boleh memakai menu dan command di game tanpa menjadi operator. |
| `antibot` | `true` | Mengeluarkan pemain yang memiliki tag `bot`. |
| `joinTimeout` | `60` | Waktu percobaan pemain yang belum terdaftar saat allowlist aktif. |
| `bannedTimeout` | `10` | Jeda sebelum pemain yang dibanned dikeluarkan. |
| `link` | | Link grup yang ditambahkan ke pesan masuk untuk pemain yang belum terdaftar. |

### Chat dan bahasa

| Opsi | Bawaan | Arti |
|---|---|---|
| `prefix` | `!` | Mengetik `!ban Steve` di chat menjalankan command `ban`. Pesan yang berawalan prefix tetapi bukan untuk Anda dibiarkan, sehingga add-on lain dengan prefix yang sama tetap bisa membacanya. |
| `language` | `id` | Bahasa server. Tiap pemain bisa memilih bahasanya sendiri dengan `lang`. |
| `gt` | `§r§b` | Teks dan warna di depan balasan di game. |
| `timezone` | `8` | Selisih jam dari UTC, dipakai untuk waktu di layar kick dan balasan. |

### The End

| Opsi | Arti |
|---|---|
| `theEndOpen` | The End tertutup sampai waktu ini. Format `HH.mm DD/MM/YYYY`. |
| `theEndNotification` | Yang dilihat pemain saat tertutup. Kosong memakai teks bawaan bahasa. |
| `spawn` | Ke mana pemain dikirim kalau berada di The End saat tertutup. `default` adalah `0 64 0`. |

### Log

| Opsi | Arti |
|---|---|
| `playerId` | Menambahkan ID pemain ke baris console yang ditulis saat pemain masuk atau keluar. |
| `coorJoin`, `coorLeave` | Menambahkan koordinat pemain ke baris console yang ditulis saat pemain masuk atau keluar. |

Data yang disimpan add-on tentang pemain (posisi terakhir, inventory, ender chest, equipment) tersimpan saat pemain
keluar, apa pun nilai opsi ini.

## Mengubah pengaturan dari WhatsApp atau game

```
/mc config                      tampilkan semua pengaturan
/mc config <kunci>              tampilkan satu pengaturan
/mc config <kunci> <nilai>      ubah
/mc config internal true        pakai salinan yang disimpan di world, bukan config.js
```

- Toggle (`internal`, `playerId`, `coorJoin`, `coorLeave`, `antibot`) menerima `true` atau `false`.
- `whitelist` menerima `add <gamertag>` atau `remove <gamertag>`.
- `spawn` menerima `X Y Z` atau `default`. `timezone` menerima angka dari -12 sampai 14. `theEndOpen` menerima format
  tanggal di atas.
- `join`, `banned`, dan `theEndNotification` adalah pesan. Kode warna memakai tanda section.

`server` dan `auth` tidak pernah ditampilkan atau diubah oleh `config`.

Untuk menghapus salinan yang tersimpan: `/mc reset config`.

## Pesan yang dilihat pemain

| Situasi | Pesan |
|---|---|
| Pemain belum terdaftar setelah masa percobaan | Pesan masuk dengan `link` Anda |
| Pemain dibanned | Pemberitahuan ban dengan alasan dan, kalau berjangka, kapan berakhir |
| Pemain dikick | Pemberitahuan kick dengan alasan |
| Pemain yang dimute menulis | Pemberitahuan mute dengan alasan dan kapan berakhir |

Semuanya ditulis dalam bahasa pemain itu. Teksnya bisa diganti dengan `config join`, `config banned`, dan
`config theEndNotification`.
