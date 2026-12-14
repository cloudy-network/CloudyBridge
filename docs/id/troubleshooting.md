[English](../en/troubleshooting.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Pemecahan masalah

## Pesan di console

| Pesan                                             | Arti                                                                                                   |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `</> Connected`                                   | Add-on tersambung dengan benar.                                                                        |
| `</> Disconnected`                                | Koneksi terputus, akan otomatis reconnect.                                                             |
| `</> Invalid Server / Auth Code`                  | `server` atau `auth` di `config.js` tidak sama dengan grup admin. Periksa keduanya dan restart server. |
| `</> Weak auth code ...`                          | Kunci kamu kurang dari 16 karakter. Atur yang lebih panjang dengan `/mc auth` dan di `config.js`.      |
| `</> Update Available, Check Out ...`             | Ada rilis yang lebih baru.                                                                             |
| `</> Migrated N players, old data kept as backup` | Data versi lama dipindahkan sekali.                                                                    |

## Tidak tersambung

1. `permissions.json` harus mengizinkan `@minecraft/server-net` (lihat [Memulai](getting-started.md#6-pasang-di-server)).
2. `server` adalah id dari `/mc init admin`, tanpa `@g.us`.
3. `auth` di `config.js` sama dengan kunci yang kamu atur dengan `/mc auth`. Jalankan `/mc auth` tanpa kunci di grup admin untuk melihat yang tersimpan.
4. Eksperimen Beta APIs aktif, dan pack ada di `world_behavior_packs.json`.
5. Server bisa mengakses internet.

## Bot menjawab "Request Timeout"

Bot menunggu 60 detik dan add-on tidak menjawab. Server mungkin mati, tidak tersambung (lihat di atas), atau world belum
selesai dimuat.

## Bot menjawab ini untuk admin

Command server hanya untuk super admin dan nomor yang di-promote dengan `/mc promote @member`. `export`, `import`, dan
`auth` hanya bekerja di grup admin.

## Command jalan di WhatsApp tetapi tidak di game

Command di game untuk operator, pemain bertag `admin`, dan gamertag di `whitelist`. Pemain biasa hanya mendapat
`stats`, `lang`, dan menu. Pakai `/op <nama>` atau `/tag <nama> add admin`.

## Layar inventory tampak polos

Resource pack belum terpasang atau client memakai salinan lama. Pasang `CloudyBridge_RP.mcpack`, daftarkan di
`world_resource_packs.json`, dan naikkan versinya saat memperbarui.

## Pemain offline menampilkan data lama

Untuk pemain yang offline, add-on menampilkan data yang disimpan saat mereka terakhir keluar dari server. Itu memang
begitu; catatan di bagian bawah jawaban menjelaskannya.

## Export atau import tidak bekerja

- Pakai di **grup admin**, bukan forum.
- Relay (`mc-api`) harus menerima body besar: jaga di versi terbaru.
- File import harus yang dibuat oleh `/mc export`.

## Memperbarui

1. Salin folder world.
2. Unduh rilis baru dan ganti folder pack. Pertahankan `scripts/config.js` kamu.
3. Jalankan `/reload` (slash command dan item baru butuh restart server).
4. Kalau resource pack berubah, naikkan versinya di `world_resource_packs.json`.

Data format lama dipindahkan otomatis pada start pertama.
