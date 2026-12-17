---
    status: release
    title: "Membaca Statistik"
    description: "Arti angka dan grafik pada halaman Overview milik Pro, Subscription, dan Item."
    pageDecoration:
      tree:
        priority: 70
---

# Membaca Statistik

>**note** Statistik tersedia di halaman Overview dan mencakup 30 hari terakhir, kecuali rating yang ditampilkan per bulan.

Buka menu akun ➜ [[^field|Developer]], pilih [[^field|Pro]], [[^field|Subscription]], atau [[^field|Item]], klik salah satu, lalu buka [[^field|Overview]].

## Statistik Pro

| Angka | Arti |
| --- | --- |
| [[^field|Posts]] | Banyaknya postingan di halaman Pro. |
| [[^field|Subscribers]] | Banyaknya pelanggan saat ini. |
| [[^field|Active users]] | Banyaknya pengguna yang sedang aktif. |
| [[^field|Subscriptions]] | Banyaknya Subscription yang ditawarkan Pro ini. |
| [[^field|Admins]] | Banyaknya orang yang memiliki peran. |

| Grafik | Yang dihitung |
| --- | --- |
| [[^field|Active users per day]] | Orang yang menyukai, membagikan, menyimpan, atau mengomentari postingan. Satu orang dihitung sekali sehari. |
| [[^field|Activities per day]] | Jumlah semua suka, tidak suka, komentar, balasan, dan bagikan. |
| [[^field|Likes and dislikes per day]] | Penilaian pada postingan. |
| [[^field|Comments per day]] | Komentar pada postingan, tanpa balasannya. |
| [[^field|Shares and saves per day]] | Postingan yang dibagikan dan disimpan. |
| [[^field|Rating per month]] | Rata-rata rating pada akhir setiap bulan, selama 12 bulan terakhir. |

>**note** Angka hari ini belum muncul
> Grafik harian Pro dihitung setelah harinya selesai. Kegiatan hari ini tampil besok.

## Statistik Subscription

| Angka | Arti |
| --- | --- |
| [[^field|Subscribers]] | Banyaknya pelanggan Subscription ini. |
| [[^field|Pros included]] | Banyaknya Pro yang tercakup. |
| [[^field|Items included]] | Banyaknya jenis Item di dalamnya. |

| Grafik | Yang dihitung |
| --- | --- |
| [[^field|Subscribers]] | Jumlah pelanggan pada akhir setiap hari. |
| [[^field|Subscribed and unsubscribed per day]] | Orang yang mulai dan berhenti berlangganan. |
| [[^field|Buyers per day]] | Orang yang membayar. Tampil bila Subscription memiliki harga. |

Pelanggan Basic tidak termasuk di sini. Jumlahnya ikut dihitung di [[#Statistik Pro]].

## Statistik Item

| Angka | Arti |
| --- | --- |
| [[^field|Price]] | Harga jual, sebelum pajak. |
| [[^field|Active for]] | Lama masa aktif setelah dipakai. |
| [[^field|Abilities]] | Banyaknya kemampuan Item. |

Grafik [[^field|Buyers per day]] memiliki dua garis: [[^field|Buyers]] untuk jumlah orang, dan [[^field|Units]] untuk jumlah Item yang dibeli. Pembelian lewat Subscription ikut dihitung.

## Menarik Kesimpulan dari Grafik

| Yang terlihat | Kemungkinan artinya | Yang dapat dicoba |
| --- | --- | --- |
| Pelanggan bertambah, kegiatan tetap | Orang tertarik, tetapi belum ada yang dibahas. | Terbitkan kabar dan ajukan pertanyaan. |
| Kegiatan naik di hari tertentu | Postingan pada hari itu menarik perhatian. | Buat isi serupa. |
| Banyak disimpan, sedikit disukai | Isinya berguna sebagai rujukan. | Buat panduan atau ringkasan lanjutan. |
| Banyak yang berhenti setelah sebuah postingan | Isinya tidak sesuai harapan pelanggan. | Baca komentarnya dan beri penjelasan. |
| [[^field|Units]] jauh di atas [[^field|Buyers]] | Pembeli membeli untuk beberapa tim. | Tawarkan paket dengan batas pengguna lebih besar. |
| Rating turun perlahan | Penilaian terbaru lebih rendah dari sebelumnya. | Baca alasannya di halaman rating. |

Bandingkan beberapa minggu sekaligus. Perubahan satu hari belum tentu menunjukkan pola.

## Batasan dan Catatan

- Halaman Overview milik Pro hanya dapat dibuka oleh [[Docs/Developer/Mengundang Admin dan Mengatur Akses#Siapa yang Dapat Membuka Pengaturan|pengelola tertentu]].
- Suka, simpanan, atau komentar yang dibatalkan sebelum hari dihitung tidak ikut masuk grafik.
- Statistik tidak menampilkan siapa yang melakukan kegiatan. Lihat [[Docs/Developer/Penjualan/Notifikasi Developer]].

## Lihat Juga

- [[Docs/Developer/Penjualan/Cara Kerja Penjualan]]
- [[Docs/Developer/Penjualan/Notifikasi Developer]]

<!--
  * [TODO] Belum ditemukan bagian server yang memperbarui angka Active users (dan Active now di beranda). Konfirmasi dari mana angkanya berasal.
  * [TODO] Pencatatan mulai dan berhenti berlangganan baru berjalan setelah server diperbarui, sehingga pelanggan yang berhenti sebelum itu tidak masuk grafik.
  * [TODO] Tambahkan gambar Overview Pro dan Subscription.
-->


