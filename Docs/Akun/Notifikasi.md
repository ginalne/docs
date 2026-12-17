---
    status: release
    title: "Notifikasi"
    description: "Cara membaca pemberitahuan di Ginalne, menjawab undangan, dan mengaktifkan push notification di browser."
    pageDecoration:
      tree:
        priority: 60
---

# Notifikasi

>**note** Pemberitahuan mengabarkan postingan baru, undangan, dan kegiatan pada akun Anda. Kegiatan pada Pro milik Anda dijelaskan terpisah di [[Docs/Developer/Penjualan/Notifikasi Developer]].

## Jenis Pemberitahuan

| Jenis | Muncul ketika |
| --- | --- |
| Pengikut | Seseorang mulai mengikuti Anda, atau Anda berdua sudah saling mengikuti. |
| Postingan Pro | Pro yang Anda ikuti menerbitkan kabar baru. |
| Postingan di profil | Seseorang menulis di profil Anda. |
| Suka dan tidak suka | Seseorang menilai postingan, komentar, atau balasan Anda. |
| Komentar dan balasan | Seseorang menanggapi postingan atau komentar Anda. |
| Undangan | Anda diajak mengelola sebuah Pro. Lihat [[#Menerima Undangan dari Pemberitahuan]]. |

Anda tidak menerima kabar dari sebuah Pro? Pastikan Anda sudah [[Docs/Pro/Berlangganan Pro|berlangganan]].

## Membaca Pemberitahuan

1. Klik ikon lonceng di bilah navigasi. Di ponsel, ikonnya berada di bilah atas.
2. Klik sebuah pemberitahuan untuk membuka halaman yang dimaksud.
3. Gulir ke bawah untuk memuat pemberitahuan yang lebih lama.

Angka pada lonceng menunjukkan jumlah yang belum dibaca. Pemberitahuan yang belum dibaca memiliki garis berwarna di sisi kiri dan ditandai sudah dibaca setelah Anda mengkliknya.

## Menerima Undangan dari Pemberitahuan

Undangan untuk mengelola Pro memiliki dua tombol:

| Tombol | Fungsi |
| --- | --- |
| [[^button|Accept]] | Menerima peran yang ditawarkan. |
| [[^button|Decline]] | Menolak undangan. |

Undangan berlaku 7 hari dan juga dikirim ke email Anda. Setelah kedaluwarsa, minta pengundang untuk mengirimnya lagi.

>**warning** Kenali pengundangnya
> Menerima undangan berarti Anda ikut mengelola Pro tersebut. Tolak bila Anda tidak mengenal Pro atau orang yang mengundang.

## Mengaktifkan di Browser

*Push notification* tetap muncul di perangkat meskipun Ginalne tidak sedang dibuka. Saat ini pengaturannya berada di Developer studio, sehingga tersedia bagi Anda yang memiliki Label atau mengelola Pro.

1. Buka menu akun ➜ [[^field|Developer]] ➜ [[^field|Notifications]].
2. Klik [[^button|Get push notifications on this browser]].
3. Izinkan ketika browser bertanya.

>**note** Hanya satu browser
> Pemberitahuan dikirim ke browser yang terakhir diaktifkan. Keluar dari akun akan menghentikannya.

Klik [[^button|Turn off]] di halaman yang sama untuk berhenti menerimanya. Pemberitahuan di ikon lonceng tetap berjalan.

### Jika Browser Memblokir

Tulisan "Notifications are blocked for this site" muncul bila izinnya pernah ditolak. Untuk memulihkannya:

1. Klik ikon di sebelah kiri alamat situs pada browser Anda.
2. Buka pengaturan izin situs.
3. Ubah izin notifikasi menjadi diizinkan.
4. Muat ulang halaman, lalu aktifkan kembali.

## Lihat Juga

- [[Docs/Pro/Berlangganan Pro]]
- [[Docs/Komunitas/Postingan]]
- [[Docs/Developer/Penjualan/Notifikasi Developer]]

<!--
  * [TODO] Push baru terkirim setelah kunci Firebase dipasang di server. Pasang sebelum rilis, atau hapus bagian [[#Mengaktifkan di Browser]].
  * [TODO] Saklar push hanya ada di Developer studio, sehingga pengguna biasa tidak dapat mengaktifkannya. Pertimbangkan menambahkannya di panel lonceng atau halaman Account, lalu sederhanakan langkahnya.
  * [TODO] Tambahkan gambar panel pemberitahuan dengan satu undangan.
-->


