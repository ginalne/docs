---
    status: release
    title: "Membuat Subscription"
    description: "Cara membuat Subscription di Ginalne: harga, potongan, Pro yang tercakup, dan Item yang disertakan."
    pageDecoration:
      tree:
        priority: 80
---

# Membuat Subscription

>**note** Subscription adalah penawaran berlangganan pada Pro. Cara kerjanya dari sisi pembeli ada di [[Docs/Pro/Berlangganan Pro]].

## Syarat

- Minimal satu Label. Lihat [[Docs/Developer/Membuat Pro#Langkah 1: Label]].
- Gambar untuk Subscription.
- [[Docs/Developer/Penjualan/Membuat Item|Item]] yang sudah dibuat, bila Subscription berisi Item.

## Membuat Subscription Baru

1. Buka [[^field|Developer]] ➜ [[^field|Subscription]], lalu klik [[^button|Create New Subs]].
2. Pilih [[^field|Label]], lalu isi [[^field|Name]], [[^field|Image]], dan [[^field|Description]].
3. Atur harganya. Lihat [[#Harga]].
4. Tentukan apakah Subscription bersifat publik. Lihat [[#Publik atau Tidak]].
5. Pilih Pro yang menawarkannya di bagian [[^field|Pros]].
6. Tambahkan Item di bagian [[^field|Subscription Bundle]], bila ada. Lihat [[#Menyertakan Item]].
7. Baca lalu centang persetujuannya.
8. Klik [[^button|Create]].

>**success** Subscription berhasil dibuat
> Jika bersifat publik dan terhubung ke Pro, Subscription langsung dapat dipilih di halaman Pro tersebut.

## Harga

| Pengaturan | Keterangan |
| --- | --- |
| [[^field|Have Price]] | Centang bila Subscription berbayar. |
| [[^field|Current Price]] | Harga yang dibayar pembeli, sebelum pajak. |
| [[^field|Discount Price]] | Besar potongan. Harga coret adalah jumlah [[^field|Current Price]] dan potongan ini. |

Jika jumlah harga Item di dalamnya lebih tinggi daripada harga Subscription, pembeli juga melihat selisih hematnya.

## Publik atau Tidak

Centang [[^field|This subscription is public and can be subscribed by anyone.]] agar Subscription tampil di beranda, halaman Pro, dan Shop. Tanpa centang ini, Subscription tidak ditawarkan kepada siapa pun.

## Menyertakan Item

1. Di bagian [[^field|Subscription Bundle]], klik [[^button|+ Add Item]].
2. Pilih Item dan isi jumlahnya.
3. Ulangi untuk Item lain. Klik [[^button|Delete]] untuk menghapus barisnya.

Item masuk ke Inventory pembeli setelah pesanannya lunas.

>**warning** Beri harga bila berisi Item
> Subscription gratis yang berisi Item hanya dapat dipesan satu kali oleh setiap akun.

## Mengubah Subscription

1. Buka [[^field|Subscription]] ➜ pilih Subscription ➜ [[^field|Configuration]].
2. Ubah yang diperlukan.
3. Klik [[^button|Update]].

Harga dan isi yang baru berlaku untuk pesanan berikutnya. Pesanan yang sudah dibuat tetap memakai harga dan isi lama, dan Item yang sudah diterima pembeli tidak berubah.

Pro yang tercakup juga dapat diatur dari halaman Pro, lihat [[Docs/Developer/Mengonfigurasi Pro#Menghubungkan Subscription]].

## Lihat Juga

- [[Docs/Developer/Penjualan/Cara Kerja Penjualan]]
- [[Docs/Developer/Penjualan/Membaca Statistik]]

<!--
  * [TODO] Formulir memiliki pilihan "Have Expired Date" dengan isian Expired Date. Nilainya disimpan, tetapi belum ada bagian aplikasi yang menghentikan penawaran pada tanggal tersebut, sehingga tidak ditulis di halaman ini. Tambahkan setelah fiturnya berjalan.
  * [TODO] Tambahkan gambar formulir Subscription.
-->
