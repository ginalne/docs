---
    status: release
    title: "Halaman Pro"
    description: "Penjelasan setiap bagian halaman Pro: judul, tombol berlangganan, Shop, daftar item, postingan, rating, dan percakapan langsung."
    pageDecoration:
      tree:
        priority: 80
---

# Halaman Pro

>**note** Halaman ini menjelaskan tampilan Pro untuk pengunjung. Untuk mengubah isinya sebagai developer, lihat [[Docs/Developer/Mengonfigurasi Pro]].

Halaman Pro dibuka lewat `www.ginalne.com/` diikuti tag Pro tersebut. Siapa pun dapat membukanya, tetapi berlangganan, membeli, dan memberi rating membutuhkan akun.

## Bagian Halaman

| Bagian | Isi |
| --- | --- |
| Judul | Logo, nama, dan keterangan singkat Pro. |
| Tombol utama | Berlangganan atau mengatur langganan Anda. Lihat [[#Tombol Utama]]. |
| [[^button|Shop]] | Subscription dan Item yang dijual. Tampil bila Pro menjual sesuatu. |
| Jumlah pelanggan | Banyaknya orang yang berlangganan. |
| [[^field|Pro Progress]] | Kemajuan karya dalam persen, bila ditampilkan developer. |
| Rating | Nilai rata-rata dan jumlah pemberi nilai, bila rating diaktifkan. |
| Deskripsi dan [[^field|Genre]] | Penjelasan karya serta kelompoknya. |
| Konten samping | Informasi tambahan dari pengelola, misalnya versi terbaru atau jadwal. |
| [[^field|Items]] | Item yang dijual terpisah dari Subscription. |
| [[Docs/Komunitas/Postingan|Postingan]] | Kabar dari pengelola Pro, beserta komentar pembacanya. |
| Percakapan langsung | Tempat mengobrol dengan pengunjung Pro lainnya. Anda perlu masuk untuk menulis. Hanya pesan terbaru yang tampil. |

## Tombol Utama

Tulisan pada tombol mengikuti keadaan Anda.

| Tombol | Artinya |
| --- | --- |
| [[^button|Login to Subs]] | Anda belum masuk. |
| [[^button|Subscribe Now!]] | Anda belum berlangganan. |
| [[^button|Change Subscription]] | Anda sudah berlangganan dan masih ada pilihan yang lebih tinggi. |
| [[^button|Unsubscribe!]] | Anda sudah berlangganan dan tidak ada pilihan yang lebih tinggi. |
| [[^button|Go to Edit Mode]] | Anda adalah pengelola Pro ini. |

Selengkapnya lihat [[Docs/Pro/Berlangganan Pro]].

## Shop

1. Klik [[^button|Shop]].
2. Pilih dari daftar [[^field|Subscriptions]] atau [[^field|Items]].
3. Klik [[^button|Buy]], atau [[^button|Get it free]] bila tidak berbayar.

Anda lalu dibawa ke [[Docs/Pembelian/Keranjang dan Pembayaran#Meninjau Pesanan|halaman ringkasan pesanan]].

>**note** Sudah pernah memesan?
> Sebagian item dibatasi jumlahnya untuk setiap akun. Jika batasnya sudah tercapai, tombolnya diganti dengan tautan ke pesanan atau Inventory Anda.

## Rating

Buka rating dengan mengklik nilai pada halaman Pro. Anda dapat membaca penilaian orang lain, lalu klik [[^button|Rate this Pro!]] untuk memberi nilai 1 sampai 10 beserta alasannya.

## Lihat Juga

- [[Docs/Pro/Apa itu Pro]]
- [[Docs/Pro/Memberi Rating]]
- [[Docs/Komunitas/Postingan]]

<!--
  * [TODO] Tambahkan gambar halaman Pro dengan nomor penanda untuk setiap baris pada tabel Bagian Halaman.
  * [TODO] Menurut berkas firestore.rules, aturan akses percakapan langsung berakhir pada 29 November 2026. Periksa aturan yang terpasang di Firebase, perbarui bila perlu, lalu uji mengirim pesan.
  * [TODO] Mengirim rating masih gagal di server. Setelah diperbaiki, terbitkan [[Docs/Pro/Memberi Rating]] dan ringkas bagian [[#Rating]].
-->
