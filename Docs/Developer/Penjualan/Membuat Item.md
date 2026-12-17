---
    status: release
    title: "Membuat Item"
    description: "Cara membuat Item di Ginalne: harga, batas per akun, masa aktif, serta batas Pro dan penggunanya."
    pageDecoration:
      tree:
        priority: 90
---

# Membuat Item

>**note** Item adalah hal yang dipakai pembeli dari Inventory. Cara menjualnya dijelaskan di [[Docs/Developer/Penjualan/Cara Kerja Penjualan]].

## Syarat

- Minimal satu Label. Lihat [[Docs/Developer/Membuat Pro#Langkah 1: Label]].
- Gambar untuk Item.

## Membuat Item Baru

1. Buka [[^field|Developer]] ➜ [[^field|Item]], lalu klik [[^button|Create New Item]].
2. Pilih [[^field|Label]], lalu isi [[^field|Name]], [[^field|Image]], dan [[^field|Description]].
3. Atur harga dan batasnya. Lihat [[#Harga dan Batas]].
4. Pilih Pro yang menjual Item ini di bagian [[^field|Pros]].
5. Tambahkan kemampuan Item. Lihat [[#Kemampuan Item]].
6. Baca lalu centang persetujuannya.
7. Klik [[^button|Create]].

>**success** Item berhasil dibuat
> Jika sudah terhubung ke Pro, Item langsung tampil di [[Docs/Pro/Halaman Pro#Shop|Shop]]. Item yang akan dimasukkan ke Subscription tidak perlu dihubungkan ke Pro.

## Harga dan Batas

| Pengaturan | Keterangan |
| --- | --- |
| [[^field|Have Price]] | Centang bila Item berbayar. |
| [[^field|Current Price]] | Harga yang dibayar pembeli, sebelum pajak. |
| [[^field|Discount Price]] | Besar potongan. Harga coret adalah jumlah [[^field|Current Price]] dan potongan ini. |
| [[^field|Limit per account]] | Centang untuk membatasi jumlah pembelian setiap akun. |
| [[^field|Most one account can order]] | Jumlah paling banyak yang boleh dipesan satu akun. |

Contoh: harga normal 100.000 rupiah dijual 80.000 rupiah. Isi [[^field|Current Price]] dengan 80.000 dan [[^field|Discount Price]] dengan 20.000.

>**warning** Item gratis membutuhkan batas
> Item tanpa harga hanya dapat dihubungkan ke Pro bila memiliki [[^field|Limit per account]]. Tanpa harga dan batas, Item hanya dapat dijual sebagai isi Subscription.

## Kemampuan Item

Kemampuan membuat Item dapat dipakai setelah dibeli. Saat ini tersedia satu jenis, yaitu `Pro & User`.

1. Di bagian [[^field|Item Ability]], pilih `Pro & User`.
2. Klik [[^button|+ Add Ability]].
3. Isi batasnya:

| Pengaturan | Keterangan |
| --- | --- |
| [[^field|Max Pro]] | Banyaknya Pro yang boleh memakai Item. |
| [[^field|Max User]] | Banyaknya orang berbeda di seluruh Pro. |
| [[^field|Max User per Pro]] | Banyaknya orang di dalam satu Pro. |
| [[^field|Sync URL]] dan [[^field|Sync Auth]] | Sambungan ke aplikasi yang menerima akses. Lihat [[Docs/Developer/Integrasi/Sinkronisasi Item]]. |

### Masa Aktif

Centang [[^field|Have Active Timespan on first use]], lalu isi [[^field|Active Timespan]] dalam detik. Tanpa pengaturan ini, Item berlaku selamanya.

| Lama | Nilai dalam detik |
| --- | --- |
| 7 hari | `604800` |
| 30 hari | `2592000` |
| 365 hari | `31536000` |

## Mengubah Item

1. Buka [[^field|Item]] ➜ pilih Item ➜ [[^field|Configuration]].
2. Ubah yang diperlukan.
3. Klik [[^button|Update]].

>**warning** Perubahan kemampuan berlaku bagi pembeli lama
> Batas dan kemampuan yang diubah juga berlaku pada Item yang sudah dibeli. Menghapus kemampuan akan menghapus pengaturan Pro dan pengguna milik pembeli. Untuk penawaran yang berbeda, buat Item baru.

Perubahan [[^field|Active Timespan]] tidak menggeser tanggal berakhir Item yang sedang berjalan. Nilai yang baru dipakai ketika pembeli menekan [[^button|Use]] atau [[^button|Renew]] sesudahnya, termasuk untuk Item yang dibeli sebelum perubahan.

## Lihat Juga

- [[Docs/Developer/Penjualan/Membuat Subscription]]
- [[Docs/Inventory/Mengatur Pro dan Pengguna Item#Batas Pro dan Pengguna]]

<!--
  * [TODO] Active Timespan diisi dalam detik. Pertimbangkan pilihan hari atau bulan di formulir, lalu sederhanakan tabel Masa Aktif.
  * [TODO] Tambahkan gambar formulir Item.
-->
