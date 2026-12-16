---
    status: release
    title: "Cara Kerja Pembelian"
    description: "Alur pembelian di Ginalne, dari memilih Subscription atau Item, membayar, sampai memakainya dari Inventory."
    pageDecoration:
      tree:
        priority: 100
---

# Cara Kerja Pembelian

>**note** Halaman ini memberi gambaran umum. Langkah rincinya ada di [[Docs/Pembelian/Keranjang dan Pembayaran]] dan [[Docs/Pembelian/Mengelola Order]].

Pembelian di Ginalne selalu dimulai dari sebuah [[Docs/Pro/Apa itu Pro|Pro]] dan berakhir di [[Docs/Inventory/Apa itu Inventory|Inventory]]. Yang Anda beli tidak langsung berjalan, sehingga Anda bebas menentukan kapan mulai memakainya.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Pro/Berlangganan Pro|Subscription]] | Pilihan berlangganan. Dapat berisi satu atau beberapa Item. |
| [[Docs/Inventory/Menggunakan Item|Item]] | Hal yang dibeli lalu dipakai dari Inventory. |
| [[Docs/Pembelian/Keranjang dan Pembayaran#Mengelola Keranjang|Cart]] | Keranjang tempat pilihan Anda menunggu sebelum dipesan. |
| [[Docs/Pembelian/Mengelola Order|Order]] | Pesanan yang sudah dibuat, baik sudah dibayar maupun belum. |

## Cara Kerja

```mermaid
flowchart TB
  PRO["Halaman Pro"] -->|"&nbsp;Buy&nbsp;"| SUM["Order summary"]
  CART["Cart"] -->|"&nbsp;Go to summary&nbsp;"| SUM
  SUM -->|"&nbsp;Place order&nbsp;"| PAY["Order menunggu pembayaran"]
  SUM -.->|"&nbsp;tanpa biaya&nbsp;"| DONE["Order selesai"]
  PAY -->|"&nbsp;lunas&nbsp;"| DONE
  DONE -->|"&nbsp;Item masuk ke&nbsp;"| INV["Inventory"]
  DONE -->|"&nbsp;Subscription aktif di&nbsp;"| PRO2["Pro yang tercakup"]
```

1. **Pilih.** Klik [[^button|Buy]] di Shop atau daftar Item sebuah Pro.
2. **Tinjau.** Periksa jumlah, pajak, dan total di ringkasan pesanan.
3. **Pesan.** Klik [[^button|Place order]]. Order Anda tersimpan meskipun belum dibayar.
4. **Bayar.** Pilih metode pembayaran. Anda boleh membayar sebagian lalu melunasi sisanya dengan metode lain.
5. **Pakai.** Setelah lunas, Item masuk ke Inventory dalam keadaan belum dipakai.

Pesanan tanpa biaya langsung selesai tanpa melewati halaman pembayaran.

## Harga dan Pajak

- Harga di halaman Pro dan di keranjang belum termasuk pajak.
- VAT (PPN) sebesar 11% ditambahkan di ringkasan pesanan.
- Sebagian metode pembayaran mengenakan biaya tambahan. Biayanya tampil sebelum Anda membayar.

>**note** Item di dalam Subscription
> Item yang menjadi isi Subscription sudah tercakup dalam harganya dan ditandai [[^field|Included in the subscription]]. Anda tidak membayarnya dua kali.

## Contoh Penggunaan

**Membeli paket aplikasi untuk tim kecil**

Seorang pemilik usaha ingin memakai sebuah aplikasi bersama dua rekannya selama satu tahun.

| Langkah | Yang dilakukan | Hasil |
| --- | --- | --- |
| Memilih | Membuka Pro aplikasi tersebut dan memilih [[Docs/Pro/Berlangganan Pro|Subscription]] tahunan | Harga dan isi paket terlihat sebelum membeli. |
| Membayar | Memilih virtual account di [[Docs/Pembelian/Keranjang dan Pembayaran#Membayar|halaman pembayaran]] | Bukti pembayaran dikirim lewat email. |
| Memulai | Menekan [[^button|Use]] di [[Docs/Inventory/Menggunakan Item|Inventory]] ketika tim sudah siap | Masa aktif satu tahun baru dihitung sejak hari itu. |
| Mengajak tim | Menambahkan dua rekan lewat [[Docs/Inventory/Mengatur Pro dan Pengguna Item|pengaturan pengguna]] | Semua anggota dapat masuk dengan akunnya masing-masing. |

Waktu yang sudah dibayar tidak terbuang selama tim masih bersiap.

## Praktik Terbaik

- **Baca isi Subscription** sebelum memesan, terutama Item yang disertakan dan Pro yang tercakup.
- **Pesan sekaligus** dari [[Docs/Pembelian/Keranjang dan Pembayaran#Mengelola Keranjang|keranjang]] bila Anda membeli beberapa hal.
- **Batalkan order yang tidak jadi dibayar**, karena order tersebut tetap dihitung dalam batas pembelian per akun.

## Batasan dan Catatan

- Pembelian membutuhkan akun dan usia minimal 18 tahun, atau usia dewasa menurut hukum setempat.
- Sebagian Item dan Subscription gratis dibatasi jumlahnya untuk setiap akun.
- Order yang belum dibayar tidak kedaluwarsa dengan sendirinya. Lihat [[Docs/Pembelian/Mengelola Order#Membatalkan Order]].
- Ketentuan pengembalian dana ada di [[Legal/Refund|Refund & Dispute Policy]].

## TL:DR

- Mulai dari halaman [[Docs/Pro/Halaman Pro|Pro]], lalu klik [[^button|Buy]].
- [[^button|Place order]] membuat order yang dapat dibayar kapan saja.
- VAT 11% ditambahkan di ringkasan pesanan.
- [[Docs/Inventory/Menggunakan Item|Item]] yang sudah lunas menunggu di [[Docs/Inventory/Apa itu Inventory|Inventory]] sampai Anda klik [[^button|Use]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Apakah masa aktif dihitung sejak saya membayar?**
> Tidak. Masa aktif [[Docs/Inventory/Menggunakan Item|Item]] dihitung sejak Anda klik [[^button|Use]].
> **Bolehkah saya membeli dari beberapa Pro sekaligus?**
> Boleh. Pilih beberapa baris di [[Docs/Pembelian/Keranjang dan Pembayaran#Mengelola Keranjang|keranjang]], lalu pesan bersamaan.
> **Di mana saya melihat bukti pembayaran?**
> Ginalne mengirimnya lewat email. Rinciannya juga ada di tab [[^field|Done]] pada halaman Checkout.

<!--
  * [TODO] Refund dan saldo Ginalne disebut di dokumen legal, tetapi belum ada di aplikasi. Halaman [[Docs/Pembelian/Refund]] masih berstatus draft sampai prosesnya ditentukan.
  * [TODO] Pastikan email bukti pembayaran sudah diterima pembeli setelah perbaikan templat di server diterapkan.
-->
