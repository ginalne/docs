---
    status: release
    title: "Label, Platform, dan Genre"
    description: "Kegunaan Label, Platform, dan Genre pada Pro serta cara membuat dan mengubahnya."
    pageDecoration:
      tree:
        priority: 80
---

# Label, Platform, dan Genre

>**note** Label menaungi Pro, sedangkan Platform dan Genre membantu orang memahami serta menemukannya.

| Istilah | Menjawab pertanyaan | Contoh |
| --- | --- | --- |
| [[#Label]] | Siapa yang membuatnya? | Nama studio atau komunitas. |
| [[#Platform]] | Di mana karya ini digunakan? | Windows, Android, atau web. |
| [[#Genre]] | Termasuk kelompok apa? | Edukasi, musik, atau bisnis. |

## Label

Label adalah nama lembaga, tim, atau kelompok yang menaungi beberapa Pro. [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] dan [[Docs/Developer/Penjualan/Membuat Item|Item]] juga dimiliki oleh Label, sehingga Anda membutuhkannya untuk mulai berjualan.

### Membuat Label

Syaratnya [[Docs/Akun/Data Pribadi dan Verifikasi Telepon#Memverifikasi Nomor Telepon|nomor telepon yang terverifikasi]].

1. Buka menu akun ➜ [[^field|Developer]] ➜ [[^field|Label]].
2. Klik [[^button|Create New Label]].
3. Isi formulirnya, lalu klik [[^button|Create]].

| Isian | Aturan |
| --- | --- |
| [[^field|Label Name]] | Paling banyak 24 karakter. |
| [[^field|Logo]] | Gambar SVG. |
| [[^field|Tag]] | Paling banyak 16 karakter dan belum dipakai Label lain. |
| [[^field|Description]] | Paling banyak 255 karakter. |
| [[^field|Country/State]] | Asal lembaga atau tim. |

Anda menjadi pemimpin Label yang Anda buat. Label juga dapat dibuat di [[Docs/Developer/Membuat Pro#Langkah 1: Label|langkah pertama pembuatan Pro]].

### Mengubah Label

1. Buka [[^field|Label]], lalu klik [[^button|Edit]] pada Label Anda.
2. Ubah yang diperlukan.
3. Klik [[^button|Update]].

Nama yang baru langsung berlaku di semua Pro, Subscription, dan Item yang bernaung di bawahnya. Harga, isi, dan pelanggannya tidak berubah.

### Hak Label pada Pro

| Pro | Yang dapat membuka pengaturannya |
| --- | --- |
| Memiliki Label | Pemimpin Label. |
| Tanpa Label | Pengelola dengan peran [[^value|Admin Master]]. |

Lihat [[Docs/Developer/Mengundang Admin dan Mengatur Akses]] untuk mengajak orang lain.

>**note** Pilih Label sejak awal
> Label ditentukan saat Pro dibuat dan tidak dapat diganti di halaman Configuration. Kegiatan pada Pro juga hanya dicatat di [[Docs/Developer/Penjualan/Notifikasi Developer]] bila Pro memiliki Label.

## Platform

Platform menunjukkan tempat karya Anda digunakan. Ikonnya tampil di halaman Pro dan kartu Pro di beranda.

Pilih Platform saat [[Docs/Developer/Membuat Pro#Langkah 3 dan 4: Platform dan Genre|membuat Pro]], atau ubah lewat [[Docs/Developer/Mengatur Halaman Pro]].

### Membuat Platform

1. Buka [[^field|Platform]] dan cari terlebih dahulu. Platform yang Anda butuhkan mungkin sudah tersedia saat memilihnya di Pro.
2. Klik [[^button|Create New Platform]].
3. Pilih [[^field|Label]], lalu isi [[^field|Name]] dan [[^field|Icon]].
4. Baca lalu centang persetujuannya.
5. Klik [[^button|Create]].

## Genre

Genre mengelompokkan karya yang sejenis. Genre tampil di halaman Pro dan kartu Pro di beranda. Satu Pro dapat memiliki beberapa Genre.

### Membuat Genre

1. Buka [[^field|Genre]], lalu klik [[^button|Create New Genre]].
2. Pilih [[^field|Label]], lalu isi [[^field|Name]], [[^field|Description]], dan [[^field|Icon]].
3. Baca lalu centang persetujuannya.
4. Klik [[^button|Create]].

Nama Platform dan Genre paling banyak 16 karakter dan tidak boleh sama dengan yang sudah ada. Ikonnya berupa gambar SVG.

>**warning** Periksa sebelum membuat
> Platform dan Genre yang Anda buat dapat dipilih oleh semua developer, dan belum dapat diubah atau dihapus lewat aplikasi.

## Praktik Terbaik

- **Gunakan satu Label untuk satu tim.** Semua Pro, Subscription, dan Item milik tim menjadi mudah dikelola.
- **Pakai yang sudah ada.** Genre yang sama membuat Pro Anda berada dalam satu kelompok dengan karya sejenis.
- **Pilih Genre seperlunya.** Beberapa Genre yang tepat lebih membantu daripada banyak Genre yang terlalu umum.

## Lihat Juga

- [[Docs/Developer/Membuat Pro]]
- [[Docs/Developer/Mengatur Halaman Pro]]

<!--
  * [TODO] Konfirmasi siapa yang boleh membuat Platform dan Genre. Saat ini setiap pemimpin Label dapat membuatnya dan hasilnya dapat dipilih semua orang.
  * [TODO] Aplikasi belum menyediakan cara menambah anggota Label. Tulis caranya setelah tersedia, dan tentukan haknya.
  * [TODO] Logo hanya tersimpan bila Label dibuat di langkah pertama pembuatan Pro. Dari halaman Label, logo yang diunggah tidak disimpan, baik saat membuat maupun mengubah. Perbaiki, atau hapus isiannya dari formulir dan halaman ini.
  * [TODO] Contoh Platform dan Genre di tabel pertama hanyalah penamaan umum. Sesuaikan dengan yang tersedia.
  * [TODO] Tambahkan gambar daftar Label.
-->


