[English](../en/features.md) | **Bahasa Indonesia**

[Kembali ke README](../../README.id.md)

# Fitur

## Registrasi dan allowlist

Pemain mendaftarkan gamertag sendiri dari WhatsApp: `/mc reg <gamertag>`. Add-on menyimpan satu **catatan** per orang,
terikat ke nomor WhatsApp mereka, berisi gamertag, gamertag alternatif, gamertag sebelumnya, status ban dan mute,
bahasa, dan clan.

- Dengan `allowlist true`, siapa pun yang belum terdaftar (dan tidak ditambahkan manual) dikeluarkan setelah waktu
  percobaan `joinTimeout`, dengan pesan yang mengarah ke link grup kamu. Pemain yang dibanned selalu dikeluarkan.
- Hal lain tetap berjalan apa pun status allowlist: setiap pemain yang masuk dicatat, inventory-nya disimpan saat
  mereka keluar, dan chest dilacak.
- Gamertag harus diawali huruf dan maksimal 20 karakter. Gamertag yang sudah terdaftar di nomor lain, atau dibanned,
  ditolak.

### Mengganti gamertag

Saat seseorang mendaftarkan gamertag baru, yang lama tidak hilang. Ia menjadi catatan **dummy** dengan nomor-nomor yang
pernah memakainya, tetap menyimpan datanya, dan terlihat di `player`. Kalau ada yang memakainya lagi,
datanya kembali. Kalau gamertag lama sedang online saat itu, ia dikick dengan pesan untuk masuk lagi memakai yang baru.

### Dummy

Dummy adalah gamertag tanpa nomor. Bisa ditambahkan manual (`allowlist add "Nama"`), yang memesan gamertag itu, atau
sekadar pernah terlihat di server, yang boleh diambil siapa pun dengan mendaftarkannya.

## Moderasi

- **Ban**: berdasarkan gamertag, ID, atau nomor. Dengan durasi (`1d2h3m4s`) berakhir sendiri. Pemain melihat alasan dan,
  kalau berjangka, kapan berakhir, dalam bahasanya sendiri.
- **Mute**: pemain tidak bisa chat selama waktu yang ditentukan. Pemain yang dimute melihat pemberitahuan dengan alasan
  dan waktu berakhir. `unmute` tanpa target menampilkan siapa yang dimute.
- **Kick**: mengeluarkan pemain dengan alasan opsional.

## Memeriksa pemain

`player`, `inventory`, `ender`, `equip`, `coor`, `tags`, dan `props` menerima gamertag, ID, nomor, atau tag WhatsApp.

- Pemain online dibaca langsung.
- Pemain offline menampilkan data yang disimpan saat terakhir keluar (inventory, ender chest, equipment, koordinat, tag,
  properti), dengan catatan di bagian bawah jawaban.
- Inventory, ender chest, dan equipment menampilkan item sungguhan dengan enchantment, nama kustom, dan durability, dan
  di game menu membukanya sebagai layar slot (butuh resource pack).
- Nomor slot selalu dua digit: `01`, `02`, ... `36`.

## Clan

Member membuat dan bergabung ke clan dari WhatsApp. Clan adalah sebuah nama; siapa yang menjadi anggotanya disimpan di
catatan tiap pemain.

- `clan add`, `clan join`, `clan leave`, `clan list`, `clan list <sebagian nama>` terbuka untuk member terdaftar.
- `clan remove` untuk pembuat clan atau admin. Anggota menjadi tanpa clan, dan nama clan bebas dipakai lagi.
- Bergabung ke clan lain berarti pindah: gamertag dan nomor kamu ikut pindah.
- `clan list` di WhatsApp dikirim sebagai kartu dengan foto grup kamu. `clan list white` menemukan `WhiteCloud` dan
  `White Cloud` sekaligus; kalau tepat satu clan yang cocok, hanya anggotanya yang ditampilkan dan deskripsi kartu
  berisi `Nama [jumlah anggota]`.
- Clan tampil di kartu `player`.

## War

Event war membagi pemain ke team dan menjalankan ronde hardcore berwaktu. Lihat [Command war](commands.md#war).

1. Buat minimal dua team (`war reg merah`, `war reg biru`).
2. Beri tiap team titik spawn, warna nama, dan warna chat.
3. Opsional atur dimensi, jumlah respawn (`maxspawn`), waktu mulai hardcore, dan pesannya.
4. `war start` membagi semua orang ke team dan memulai. Pemain yang masuk belakangan ditambahkan dengan `war update`.
5. Selama war, di atas hotbar tiap pemain terlihat jumlah pemain yang hidup per team dan sisa respawn miliknya,
   diperbarui tiap dua detik.
6. Di hardcore, sebuah team menang kalau tidak ada lagi anggota team lain yang hidup (mati atau dibanned). War langsung
   berhenti dan pemenangnya tersimpan di `war config`.
7. Setelah selesai (ada pemenang, `war stop`, atau `war reset`), pemain kembali ke survival tanpa tag team. Pemain yang
   sedang offline dikembalikan saat mereka kembali.

Saat allowlist aktif, hanya pemain terdaftar yang ikut.

## Chest

Add-on melacak chest: jenisnya, siapa yang membuat dan kapan, siapa pemiliknya, dan siapa yang terakhir membukanya.
Chest besar dan keluarga copper chest juga tercakup.

- `chest db` memberi laporan untuk seluruh server.
- `chest player <gamertag>` menampilkan chest milik satu pemain.
- `chest info` dan `chest inventory` melihat sebuah chest berdasarkan dimensi dan koordinat.

## Menu

Ketik `!menu` (sesuai prefix kamu), `/cloudy:menu`, atau pakai **item kucing** (`/give @s cloudy:menu`).

- **Semua orang** mendapat **Catatan** (ada batasnya, pribadi untuk gamertag itu), **Bahasa Saya**, dan **Tentang**.
- **Admin** juga mendapat **Pemain** (pilih pemain untuk diperiksa atau dimoderasi, beri atau cabut tag `admin`),
  **Allowlist**, **Chest**, **War**, **Server** (daftar online, statistik, siaran, reset), dan **Pengaturan**.
- Di bagian atas menu, semua orang melihat apakah The End sudah dibuka (dan Nether, setelah `netherOpen` diisi), dan kapan dibukanya selama masih tertutup.
  Admin juga melihat jumlah pemain online, status allowlist, dan status war.
- Menu menjalankan command yang sama dengan chat dan WhatsApp, jadi aturan dan jawabannya sama.

## Bahasa

Indonesia dan Inggris. Tiap orang memilih bahasanya sendiri dengan `lang`, atau di menu. Kalau belum memilih, dipakai
bahasa dari awalan nomor teleponnya (62 adalah Indonesia), dan kalau tidak ada, `language` server. Pemberitahuan yang
dibaca pemain (ban, kick, mute, masuk) memakai bahasa pemain itu. Bahasa baru bisa ditambahkan dengan menyalin satu
file di `scripts/lang`.

## Pemberitahuan update

Saat server dimulai, add-on membaca `version.json` di repositori ini. Kalau ada rilis yang lebih baru, console
menampilkan:

```text
</> Update Available, Check Out https://github.com/cloudy-network/CloudyBridge/releases
```

Kalau server tidak terhubung ke internet, tidak ada yang ditampilkan. Pemeriksaan hanya sekali setiap start.

## Data dan penyimpanan

Semua data disimpan di dalam world, sebagai dynamic property:

| Data                     | Isi                                                            |
| ------------------------ | -------------------------------------------------------------- |
| Catatan                  | Satu per orang: gamertag, ban dan mute, bahasa, clan, team war |
| Snapshot                 | Satu per gamertag: posisi, inventory, ender chest, equipment   |
| Riwayat                  | Nomor mana yang pernah memakai sebuah gamertag                 |
| Catatan pribadi          | Catatan pribadi per gamertag                                   |
| Chest                    | Satu per chest yang dilacak                                    |
| Clan, war, event, config | Satu untuk masing-masing                                       |

Data versi lama dipindahkan ke format ini sekali, otomatis; data lama tetap ada sebagai cadangan sampai
`reset backup`. Salinan world tetap menjadi cadangan yang sebenarnya: salin folder world sebelum memperbarui atau
mereset.

## Export dan import

`/mc export` menyalin semua data add-on ke satu file JSON. Bot mengirim file itu ke **chat pribadi kamu**, tidak pernah
ke grup, karena isinya nomor semua pemain. `/mc import` mengembalikan data dari file seperti itu.

- `/mc import`: hanya menambahkan yang belum ada. Data yang sudah ada di world dipertahankan.
- `/mc import overwrite`: menimpa data yang sudah ada.
- Kirim file dengan caption `/mc import`, atau balas file itu dengan `/mc import`.
- Hanya kunci milik add-on dengan bentuk yang benar yang diterima. Hasilnya menampilkan berapa yang diimpor,
  dipertahankan, diabaikan, dan gagal.
- Keduanya hanya bekerja di **grup admin**, dan hanya untuk super admin dan nomor yang di-promote. Hapus file dari grup
  setelah dipakai.
- Relay menerima jawaban besar hanya dari server yang terdaftar (sampai 20 MB), jadi jaga `mc-api` tetap versi terbaru.
- Ini salinan data add-on, bukan world. Chunk, bangunan, dan data bawaan Minecraft tidak ikut.

## Keamanan

- Kunci antara add-on minimal 16 karakter; kunci yang lemah ditolak dan diberi peringatan.
- Hak admin diperiksa saat aksi dijalankan, bukan hanya saat menu dibuka.
- Pesan yang berawalan prefix tetapi tidak boleh dijalankan pengirimnya **tidak** diblokir dan tanpa peringatan,
  sehingga add-on lain yang memakai prefix yang sama tetap bisa membacanya.
- Relay hanya menjawab server yang terdaftar, membandingkan kunci dalam waktu konstan, dan membatasi kunci salah yang
  berulang.
