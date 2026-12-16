---
    status: release
    title: "Keranjang dan Pembayaran"
    description: "Cara memakai keranjang, meninjau pesanan, memilih metode pembayaran, dan membayar sebagian di Ginalne."
    pageDecoration:
      tree:
        priority: 90
---

# Keranjang dan Pembayaran

>**note** Halaman Checkout memiliki tiga tab: [[^field|Cart]] untuk keranjang, [[^field|Payment]] untuk order yang belum lunas, dan [[^field|Done]] untuk order yang selesai.

## Mengelola Keranjang

Pilihan yang pernah Anda buka di ringkasan pesanan dan belum dipesan tersimpan di [[^field|Cart]].

1. Buka menu akun ➜ [[^field|Checkout]] ➜ [[^field|Cart]].
2. Atur [[^field|Quantity]] bila barisnya dapat dibeli lebih dari satu.
3. Centang baris yang ingin dipesan, atau centang [[^field|Select all]].
4. Klik [[^button|Go to summary]].

Harga di keranjang belum termasuk pajak. Anda dapat mencari, menyaring berdasarkan jenis, dan mengurutkan berdasarkan waktu atau harga.

## Meninjau Pesanan

Halaman [[^field|Order summary]] menampilkan pesanan Anda sebelum dibuat, dikelompokkan menurut penjualnya.

| Bagian | Arti |
| --- | --- |
| [[^field|Subtotal]] | Jumlah harga sebelum pajak. |
| [[^field|VAT (11%)]] | Pajak Pertambahan Nilai. |
| [[^field|Total]] | Jumlah yang harus dibayar, belum termasuk biaya metode pembayaran. |

Klik [[^button|Place order]] untuk membuat order. Bila totalnya nol, tombolnya menjadi [[^button|Get it free]] dan pesanan langsung selesai.

## Membayar

1. Setelah order dibuat, Anda sampai di halaman [[^field|Order payment]]. Order lama dapat dibuka lewat tab [[^field|Payment]].
2. Pilih metode pembayaran.
3. Di dialog [[^field|Review payment]], isi [[^field|First Name]], [[^field|Last Name]], dan [[^field|Email]].
4. Periksa [[^field|Amount]], [[^field|Fee]], dan [[^field|Total]].
5. Klik [[^button|Pay]], lalu selesaikan pembayaran di halaman penyedia pembayaran.

| Kelompok metode | Contoh |
| --- | --- |
| [[^field|Bank transfer (virtual account)]] | Transfer ke nomor virtual account bank. |
| [[^field|QRIS]] | Memindai kode QR dari aplikasi bank atau dompet digital. |
| [[^field|E-wallet or app]] | Membayar lewat aplikasi dompet digital. |
| [[^field|Card]] | Kartu kredit atau debit. |
| [[^field|At a store]] | Membayar tunai di gerai. |
| [[^field|Pay later]] | Membayar kemudian lewat penyedia cicilan. |

Pilihan yang tampil dapat berbeda-beda karena mengikuti ketersediaan penyedia pembayaran.

>**success** Pembayaran diterima
> Order berpindah ke tab [[^field|Done]], dan Item Anda masuk ke [[Docs/Inventory/Apa itu Inventory|Inventory]].

### Membayar Sebagian

Ubah [[^field|Amount]] di dialog [[^field|Review payment]] bila Anda ingin membagi pembayaran. Setelah pembayaran pertama masuk, order berstatus [[^value|Partly paid]] dan sisanya dapat dibayar dengan metode lain.

>**warning** Order baru selesai setelah lunas
> Item belum masuk ke Inventory selama masih ada sisa, dan order yang sudah dibayar sebagian tidak dapat dibatalkan dari halaman ini.

### Pembayaran Belum Masuk

Sebagian metode membutuhkan beberapa menit. Di halaman [[^field|Order payment]]:

| Tombol | Fungsi |
| --- | --- |
| [[^button|Check again]] | Memeriksa ulang apakah pembayaran sudah diterima. |
| [[^button|Continue payment]] | Membuka kembali halaman pembayaran. |
| [[^button|Cancel payment]] | Membatalkan pembayaran ini agar Anda dapat memilih metode lain. |

## Lihat Juga

- [[Docs/Pembelian/Cara Kerja Pembelian]]
- [[Docs/Pembelian/Mengelola Order]]
- [[Docs/Inventory/Menggunakan Item]]

<!--
  * [TODO] Uji pembayaran sampai selesai di halaman penyedia pembayaran, lalu kembali ke Ginalne.
  * [TODO] Tambahkan gambar ringkasan pesanan dan dialog Review payment.
-->
