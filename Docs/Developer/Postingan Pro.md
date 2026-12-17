---
    status: release
    title: "Postingan Pro"
    description: "Cara menerbitkan kabar atas nama Pro dan membatasinya untuk pelanggan tertentu."
    pageDecoration:
      tree:
        priority: 40
---

# Postingan Pro

>**note** Postingan atas nama Pro dikirim sebagai pemberitahuan kepada pelanggannya. Cara menyusun isinya dijelaskan di [[Docs/Komunitas/Postingan]].

## Membuat Postingan

Anda perlu memiliki [[Docs/Developer/Mengundang Admin dan Mengatur Akses#Peran yang Tersedia|peran pada Pro]] atau menjadi anggota Label-nya.

1. Buka halaman Pro Anda, lalu klik [[^button|New Post]].
2. Atur [[^field|Pro Post Configuration]]:

| Pengaturan | Bila dicentang |
| --- | --- |
| [[^field|Send Post as Admin]] | Postingan tampil dengan nama dan logo Pro, dan pelanggan menerima pemberitahuan. |
| [[^field|Non-Basic Subs Only]] | Postingan hanya dapat dibaca pelanggan. |
| [[^field|Spesific Subs Only]] | Postingan hanya dapat dibaca pelanggan Subscription yang Anda pilih. |

3. Tambahkan tulisan, gambar, atau video.
4. Klik [[^button|Send]].

Tanpa [[^field|Send Post as Admin]], postingan tampil dengan nama Anda sendiri dan pelanggan tidak menerima pemberitahuan.

## Membatasi untuk Pelanggan Tertentu

1. Centang [[^field|Non-Basic Subs Only]].
2. Centang [[^field|Spesific Subs Only]], lalu pilih Subscription-nya.

| Tujuan | Pengaturan |
| --- | --- |
| Kabar untuk semua orang | Jangan mencentang keduanya. |
| Kabar untuk pelanggan | [[^field|Non-Basic Subs Only]] saja. |
| Keuntungan bagi pelanggan berbayar | Keduanya, dengan Subscription berbayar Anda. |

Pengelola Pro selalu dapat membaca semua postingan. Orang yang tidak berhak tidak melihat postingan tersebut sama sekali.

>**warning** Pembatasan dipilih saat menerbitkan
> Anda dapat mengubah isi postingan setelah terbit, tetapi tidak dapat mengubah siapa yang boleh membacanya. Hapus lalu terbitkan ulang bila pengaturannya keliru.

## Membalas Komentar

Komentar pada postingan Pro muncul di [[Docs/Developer/Penjualan/Notifikasi Developer]].

1. Klik pemberitahuannya untuk membuka postingan.
2. Tulis di [[^field|Write your replies]] di bawah komentar.
3. Klik [[^button|Reply]].

Balasan tampil dengan nama akun Anda, bukan nama Pro.

## Menghapus Postingan

Semua pengelola dapat menghapus postingan di halaman Pro, termasuk yang ditulis pengelola lain. Langkahnya ada di [[Docs/Komunitas/Postingan#Menghapus Postingan]].

## Praktik Terbaik

- **Tulis keterangan yang jelas.** Keterangan pertama ikut tampil di pemberitahuan pelanggan.
- **Gabungkan kabar kecil** menjadi satu postingan agar pelanggan tidak menerima terlalu banyak pemberitahuan.
- **Beri kabar rutin kepada semua orang**, lalu sisakan isi khusus untuk pelanggan.

## Lihat Juga

- [[Docs/Komunitas/Postingan]]
- [[Docs/Developer/Penjualan/Membuat Subscription]]
- [[Legal/Developer|Developer & Pro Guidelines]]

<!--
  * [TODO] Non-Basic Subs Only tanpa Subscription tertentu saat ini juga terbaca oleh pelanggan Basic, dan pemberitahuannya dikirim ke semua pelanggan. Tentukan mana yang benar, lalu perbaiki di server atau ganti nama pengaturannya.
  * [TODO] Tambahkan gambar jendela New Post dengan Pro Post Configuration.
-->


