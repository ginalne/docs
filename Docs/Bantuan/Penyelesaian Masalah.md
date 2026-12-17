---
    status: release
    title: "Penyelesaian Masalah"
    description: "Langkah mengatasi kendala umum di Ginalne: email tidak masuk, pembayaran tertunda, Item tidak dapat dipakai, dan Pro tidak tampil."
    pageDecoration:
      tree:
        priority: 90
---

# Penyelesaian Masalah

>**note** Cari kendala Anda di bawah. Jika langkahnya tidak membantu, lihat [[#Menghubungi Kami]].

## Akun

| Kendala | Yang dapat dilakukan |
| --- | --- |
| Email konfirmasi tidak masuk | Periksa folder spam, lalu kirim ulang. Lihat [[Docs/Akun/Membuat Akun#Mengonfirmasi Email]]. |
| Tulisan "Link is not valid!" | Tautannya sudah dipakai atau kedaluwarsa. Minta tautan baru. |
| Lupa password | Ikuti [[Docs/Akun/Masuk dan Reset Password#Reset Password]]. |
| Akun Google atau Facebook tidak terhubung | Masuk dengan akun Ginalne Anda terlebih dahulu. Lihat [[Docs/Akun/Membuat Akun#Memakai Google atau Facebook]]. |
| Kode SMS tidak masuk | Periksa negara dan nomornya, lalu klik [[^button|Send again]]. |
| Pemberitahuan tidak muncul di browser | Izinkan pemberitahuan di pengaturan browser. Lihat [[Docs/Akun/Notifikasi#Jika Browser Memblokir]]. |
| Nomor telepon ditolak | Nomor tersebut mungkin sudah dipakai akun lain. Gunakan nomor yang berbeda. |

## Pembelian

| Kendala | Yang dapat dilakukan |
| --- | --- |
| Sudah membayar, status belum berubah | Tunggu beberapa menit, lalu klik [[^button|Check again]] di halaman order. |
| [[^value|Payment failed]] | Buka order di tab [[^field|Payment]] dan pilih metode lain. |
| [[^button|Cancel order]] tidak tersedia | Masih ada pembayaran yang berjalan atau sudah ada dana masuk. Lihat [[Docs/Pembelian/Mengelola Order#Membatalkan Order]]. |
| Batas pembelian sudah tercapai | Batalkan order lama yang belum dibayar, atau pakai Item yang sudah Anda miliki. |

Jangan membayar dua kali untuk order yang sama ketika statusnya masih [[^value|Payment in progress]].

## Inventory

| Kendala | Yang dapat dilakukan |
| --- | --- |
| Item tidak ada di Inventory | Pastikan order sudah berada di tab [[^field|Done]]. |
| Aplikasi belum dapat dibuka | Tunggu satu sampai dua menit. Jika masih [[^field|Waiting to sync]], laporkan kepada kami. |
| Rekan belum mendapat akses | Periksa apakah namanya masih bertanda [[^field|Invited]], lalu klik [[^button|Resend]]. |
| Tautan undangan tidak dapat dibuka | Undangan sudah dipakai, dibatalkan, atau kedaluwarsa. Lihat [[Docs/Inventory/Menerima Undangan Item#Undangan Tidak Dapat Dibuka]]. |
| Tidak dapat menambah Pro atau orang | Batas Item sudah tercapai. Lihat [[Docs/Inventory/Mengatur Pro dan Pengguna Item#Batas Pro dan Pengguna]]. |
| [[^button|Renew]] tidak tersedia | Lihat [[Docs/Inventory/Memperpanjang Item#Saat Item Tidak Dapat Diperpanjang]]. |

## Developer

| Kendala | Yang dapat dilakukan |
| --- | --- |
| Diminta memverifikasi nomor telepon | Ikuti [[Docs/Akun/Data Pribadi dan Verifikasi Telepon#Memverifikasi Nomor Telepon]]. |
| Tag tidak dapat dipakai | Tag sudah dimiliki Pro lain atau tidak sesuai [[Docs/Developer/Membuat Pro#Aturan Isian|aturan isian]]. |
| Pro tidak tampil di beranda | Pastikan [[^field|Public]] dicentang di [[Docs/Developer/Mengonfigurasi Pro#Keterlihatan dan Partisipasi|Configuration]]. |
| Subscription tidak tampil di halaman Pro | Pastikan bersifat publik dan sudah dihubungkan. Lihat [[Docs/Developer/Penjualan/Cara Kerja Penjualan#Syarat agar Dapat Dibeli]]. |
| Perubahan tidak tersimpan | Klik [[^button|Update]] setelah mengubah pengaturan, atau [[^button|Save Pro]] di [[Docs/Developer/Mengatur Halaman Pro|edit mode]]. |
| Halaman Configuration tidak dapat dibuka | Peran Anda mungkin tidak mencakupnya. Lihat [[Docs/Developer/Mengundang Admin dan Mengatur Akses#Siapa yang Dapat Membuka Pengaturan]]. |

## Halaman Tidak Termuat

1. Muat ulang halaman.
2. Periksa koneksi internet Anda.
3. Keluar lalu masuk kembali bila halamannya membutuhkan akun.
4. Coba browser lain atau perbarui browser Anda.

## Menghubungi Kami

| Jalur | Alamat |
| --- | --- |
| Formulir laporan | [Report](https://www.ginalne.com/clfb) di bilah navigasi. Lihat [[Docs/Bantuan/Memberi Masukan]]. |
| Email | [admin@ginalne.com](mailto:admin@ginalne.com) |
| WhatsApp | +62 851-7431-4159 |

Sertakan username Anda, nomor order bila ada, waktu kejadian, dan tangkapan layar. Jangan mengirim password atau kode SMS kepada siapa pun, termasuk yang mengaku dari Ginalne.

<!--
  * [TODO] Konfirmasi bahwa email dan nomor WhatsApp di atas adalah jalur bantuan resmi. Keduanya diambil dari bagian Contact Service di beranda, sedangkan dokumen legal tidak mencantumkan alamat.
  * [TODO] Tulis jam layanan dan perkiraan waktu balasan.
-->
