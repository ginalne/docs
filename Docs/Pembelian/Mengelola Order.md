---
    status: release
    title: "Mengelola Order"
    description: "Cara melihat status order, mencari order lama, melanjutkan pembayaran, dan membatalkan order di Ginalne."
    pageDecoration:
      tree:
        priority: 80
---

# Mengelola Order

>**note** Order adalah pesanan yang sudah dibuat. Order yang belum lunas ada di tab [[^field|Payment]], sedangkan yang sudah selesai ada di tab [[^field|Done]].

## Membaca Status Order

| Status | Arti | Yang dapat Anda lakukan |
| --- | --- | --- |
| [[^value|Not paid yet]] | Belum ada pembayaran. | Bayar atau batalkan order. |
| [[^value|Payment in progress]] | Pembayaran dimulai dan dananya belum masuk. | Lanjutkan, periksa ulang, atau batalkan pembayarannya. |
| [[^value|Partly paid]] | Sebagian sudah dibayar. | Lunasi sisanya. |
| [[^value|Payment failed]] | Pembayaran terakhir gagal. | Coba lagi dengan metode yang sama atau yang lain. |

## Mencari Order

1. Buka menu akun ➜ [[^field|Checkout]], lalu pilih [[^field|Payment]] atau [[^field|Done]].
2. Ketik nomor order atau nama Item di kolom [[^field|Order number, subscription or item...]]
3. Persempit hasilnya dengan saringan.

| Saringan | Pilihan |
| --- | --- |
| [[^field|Payment status]] | Status order. Hanya ada di tab [[^field|Payment]]. |
| [[^field|Type]] | Subscription atau Item. |
| [[^field|Ordered]] | Waktu pemesanan, sampai 12 bulan terakhir. |
| [[^field|Sort by]] | Terbaru, terlama, harga tertinggi, atau harga terendah. |

Klik [[^button|Clear]] untuk menghapus semua saringan.

## Melanjutkan Pembayaran

Buka order di tab [[^field|Payment]], lalu ikuti langkah di [[Docs/Pembelian/Keranjang dan Pembayaran#Membayar]]. Order yang belum dibayar tidak kedaluwarsa, sehingga Anda dapat kembali kapan saja.

## Membatalkan Order

1. Buka order di tab [[^field|Payment]].
2. Klik [[^button|Cancel order]].
3. Baca penjelasannya, lalu klik [[^button|Cancel order]] sekali lagi untuk mengonfirmasi.

>**warning** Pembatalan tidak dapat diurungkan
> Anda tidak dikenai biaya, tetapi isi order tidak kembali ke keranjang. Anda dapat memesannya lagi selama masih dijual.

Tombol ini tidak tersedia dalam dua keadaan:

- **Masih ada pembayaran yang berjalan.** Klik [[^button|Cancel payment]] lebih dahulu, baru batalkan order.
- **Sebagian sudah dibayar.** Order tidak dapat dibatalkan dari halaman ini. Lunasi sisanya, atau [[Docs/Bantuan/Penyelesaian Masalah#Menghubungi Kami|hubungi kami]] bila Anda tidak ingin melanjutkan.

## Order yang Selesai

Buka order di tab [[^field|Done]] untuk melihat rincian pembayaran. Jika order berisi Item, klik [[^button|Open inventory]] untuk mulai memakainya.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Mengapa saya tidak dapat membeli lagi padahal belum membayar?**
> Order yang belum dibayar ikut dihitung dalam batas pembelian per akun. [[#Membatalkan Order|Batalkan order]] tersebut bila tidak jadi dibayar.
> **Saya sudah membayar, tetapi status belum berubah. Apa yang harus saya lakukan?**
> Tunggu beberapa menit, lalu klik [[^button|Check again]]. Jika tetap belum berubah, lihat [[Docs/Bantuan/Penyelesaian Masalah#Pembelian]].
> **Ke mana order yang saya batalkan?**
> Order tersebut tidak lagi tampil di daftar, tetapi halamannya masih dapat dibuka lewat alamat yang sama.

## Lihat Juga

- [[Docs/Pembelian/Keranjang dan Pembayaran]]
- [[Legal/Refund|Refund & Dispute Policy]]

<!--
  * [TODO] Konfirmasi bahwa pembatalan order yang sudah dibayar sebagian ditangani lewat kontak bantuan, lalu tentukan cara dananya dikembalikan.
  * [TODO] Tambahkan gambar kartu order beserta statusnya.
-->
