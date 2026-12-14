[English](../en/getting-started.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Memulai

Halaman ini membawa kamu dari nol sampai server terhubung.

## 1. Daftar akses premium

Silakan daftar dan beli minimal paket premium di [Web Cloudy API](https://cloudy.nzroot.com/#/plan).

## 2. Buat dua grup

kamu butuh dua grup WhatsApp, dengan nama bebas:

- **Grup admin**: tempat kamu dan admin server mengendalikan server. Command server hanya untuk super admin dan nomor
  yang di-promote dengan `/mc promote`. `/mc auth`, `/mc export`, dan `/mc import` hanya bisa di sini.
- **Grup forum**: tempat member mengobrol dan memakai command yang terbuka untuk semua member (`/mc reg`, `/mc clan`,
  `/mc stats`, `/mc lang`, `/mc cloudy`). Admin grup juga bisa memakai `/mc list` dan `/mc player` di sini.

Undang bot ke keduanya dengan `/join <link grup>`.

<img src="https://github.com/user-attachments/assets/11a7a46d-4ca2-4817-97cd-3e82e6f351e7" width="250px">

## 3. Inisialisasi grup

Selalu grup admin lebih dulu.

1. Di grup admin: `/mc init admin`. Bot menjawab dengan **server ID** kamu. kamu membutuhkannya untuk config.
2. Di grup forum: `/mc init forum`.

<img src="https://github.com/user-attachments/assets/25fef158-6103-4545-9649-40c1e5dc6459" width="250px"> <img src="https://github.com/user-attachments/assets/64320ae2-d19d-4fc0-9aa1-bbe9024a9cd6" width="250px">

Orang yang menjalankan `init admin` menjadi **super admin**. Ia bisa mengangkat nomor lain dengan
`/mc promote @member` dan mencabutnya dengan `/mc demote @member`.

## 4. Atur kode auth

Di grup admin:

```text
/mc auth <kunci acak minimal 16 karakter>
```

Kunci ini adalah kata sandi antara add-on dan relay. Siapa pun yang mengetahuinya bisa menjalankan command apa pun di
server kamu, jadi pakai nilai acak yang panjang (misalnya hasil `openssl rand -hex 24`) dan rahasiakan. Kunci yang
kurang dari 16 karakter ditolak, dan add-on memberi peringatan di console kalau kuncinya terlalu pendek.

<img src="https://github.com/user-attachments/assets/c939f5c4-89af-49ad-9b0c-6d1fa7ff4690" width="250px">

## 5. Unduh add-on

Buka halaman [Releases](https://github.com/cloudy-network/CloudyBridge/releases). Setiap rilis dinamai sesuai tanggalnya
(misalnya `2026/12/12`) dan berisi:

| File                     | Isi                                                               |
| ------------------------ | ----------------------------------------------------------------- |
| `CloudyBridge.mcaddon`   | Kedua pack dalam satu file (behavior pack dan resource pack)      |
| `CloudyBridge_BP.mcpack` | Hanya behavior pack                                               |
| `CloudyBridge_RP.mcpack` | Hanya resource pack (layar inventory, ender chest, dan equipment) |
| `CloudyBridge_BP.zip`    | Behavior pack dalam folder `CloudyBridge`, untuk dedicated server |
| `CloudyBridge_RP.zip`    | Resource pack dalam folder `CloudyBridge`, untuk dedicated server |

Untuk dedicated server, pakai kedua file `.zip`.

## 6. Pasang di server

### Behavior pack

1. Ekstrak `CloudyBridge_BP.zip` di dalam folder `behavior_packs` server. Hasilnya folder `behavior_packs/CloudyBridge`.
2. Buka `scripts/config.js` di dalamnya dan isi minimal `server` (server ID dari langkah 3) dan `auth` (kunci dari
   langkah 4). Semua opsi ada di [Konfigurasi](configuration.md).
3. Di folder world (`worlds/<NamaWorld>/`) buat atau buka `world_behavior_packs.json` lalu tambahkan pack. Pakai `uuid`
   dan `version` dari header `manifest.json` pack:

   ```json
   [
     {
       "pack_id": "807735f8-8cbb-4915-a33a-d771d68abc02",
       "version": [0, 0, 0]
     }
   ]
   ```

4. Izinkan modul jaringan. Di `config/default/permissions.json` server, tambahkan `@minecraft/server-net` ke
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

5. Aktifkan eksperimen **Beta APIs** di world (di game: edit world, lalu Experiments, lalu Beta APIs). Add-on memakai
   versi beta `@minecraft/server`.

### Resource pack (opsional, disarankan)

Resource pack menggambar layar inventory, ender chest, dan equipment sebagai slot sungguhan. Tanpanya semua tetap
berfungsi; layar itu memakai form biasa.

1. Ekstrak `CloudyBridge_RP.zip` di dalam `resource_packs`. Hasilnya folder `resource_packs/CloudyBridge`.
2. Tambahkan ke `world_resource_packs.json` world kamu, dengan `uuid` dan `version` dari `manifest.json`-nya.
3. Client mengunduhnya saat bergabung. Saat memperbarui pack, naikkan versinya di `manifest.json` dan
   `world_resource_packs.json`, kalau tidak pemain tetap memakai salinan lama.

### Operator

Pemain yang **operator** (`/op`), pemain bertag `admin`, atau yang tercantum di `whitelist` pada config bisa memakai
menu dan command di game. Lihat [Command](commands.md#akses).

## 7. Jalankan server

Jalankan Minecraft. Di console kamu akan melihat:

```text
</> Connected
```

Kalau yang muncul `</> Invalid Server / Auth Code`, berarti `server` atau `auth` di `config.js` tidak sama dengan yang
kamu atur di grup admin. Lihat [Pemecahan masalah](troubleshooting.md).

## 8. Langkah pertama

Di grup admin:

| Lakukan                              | Untuk                                                              |
| ------------------------------------ | ------------------------------------------------------------------ |
| `/mc list`                           | Cek koneksi: menampilkan siapa yang online                         |
| `/mc allowlist true`                 | Hanya pemain terdaftar yang bisa bermain di server                 |
| `/mc server <ip atau domain>:<port>` | Simpan alamat server, agar `/mc status` bisa menampilkan statusnya |
| `/mc status`                         | Status server tanpa parameter                                      |

Di grup forum, minta member mendaftar:

```text
/mc reg <gamertag>
```

<img src="https://github.com/user-attachments/assets/b1a5b430-14f4-49fb-9041-488821b12654" width="250px">

Setelah terdaftar, mereka bisa bergabung dan bermain. Saat allowlist aktif, pemain yang belum terdaftar mendapat masa
percobaan (`joinTimeout`, 60 detik secara bawaan), lalu dikeluarkan dengan pesan yang mengarahkan ke link grup kamu.

## Java Edition

Bagian di atas menjelaskan add-on Bedrock. Java Edition punya plugin sendiri (`CloudyBridge.jar`) dari rilis
sebelumnya: taruh di `plugins`, jalankan server sekali, lalu isi `server` dan `auth` di
`plugins/CloudyBridge/config.yml` dengan nilai yang sama seperti di atas.
