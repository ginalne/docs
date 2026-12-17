---
    status: release
    title: "Mengatur Halaman Pro"
    description: "Cara mengatur judul, Genre, Platform, dan konten samping halaman Pro lewat edit mode."
    pageDecoration:
      tree:
        priority: 60
---

# Mengatur Halaman Pro

>**note** Edit mode mengubah isi halaman Pro langsung di tempatnya. Data dasar Pro dan hal yang dijual diatur di [[Docs/Developer/Mengonfigurasi Pro]].

## Membuka Edit Mode

1. Buka halaman Pro Anda.
2. Klik [[^button|Go to Edit Mode]].

Tombol ini hanya tampil bagi orang yang memiliki peran pada Pro tersebut. Lihat [[Docs/Developer/Mengundang Admin dan Mengatur Akses]].

Bilah di bagian bawah menunjukkan bahwa Anda sedang berada di edit mode:

| Tombol | Fungsi |
| --- | --- |
| [[^button|Save Pro]] | Menyimpan semua perubahan, lalu kembali ke halaman Pro. |
| [[^button|Cancel]] | Membuang semua perubahan dan kembali ke halaman Pro. |

>**warning** Perubahan tidak tersimpan otomatis
> Klik [[^button|Save Pro]] sebelum menutup halaman. Tombolnya aktif setelah ada yang berubah.

## Mengatur Judul dan Deskripsi

Klik nama, keterangan singkat, atau deskripsi, lalu ketik langsung di tempatnya. Batas panjangnya sama dengan [[Docs/Developer/Membuat Pro#Aturan Isian|aturan isian]] saat membuat Pro. Logo diganti lewat [[Docs/Developer/Mengonfigurasi Pro#Data Pro|Configuration]].

## Mengatur Genre dan Platform

1. Ketik pada [[^field|Search Genre...]] atau [[^field|Search Platform...]], lalu pilih dari hasilnya.
2. Untuk membuang, klik ikon silang di sampingnya.

| Warna | Artinya |
| --- | --- |
| Biru | Sudah tersimpan. |
| Hijau | Baru ditambahkan dan belum disimpan. |
| Abu-abu dengan garis coret | Akan dihapus saat disimpan. Klik lagi ikonnya untuk membatalkan. |

Pilihan yang Anda cari belum tersedia? Lihat [[Docs/Developer/Label Platform dan Genre]].

## Mengatur Konten Samping

Konten samping adalah kotak informasi di sisi kiri halaman Pro. Gunakan untuk hal yang sering dicari pengunjung, misalnya versi terbaru atau jadwal kegiatan.

1. Pilih jenisnya di [[^field|Select to Add Content]].
2. Ubah judulnya di bagian atas kotak.
3. Isi kontennya.
4. Klik [[^button|Save Pro]].

| Jenis | Isi |
| --- | --- |
| [[^field|Table]] | Baris berisi judul dan nilai. |
| [[^field|Text]] | Tulisan bebas. |
| [[^field|Schedule]] | Daftar tanggal, jam, atau rentang waktu beserta namanya. |
| [[^field|Table : General]] | Tabel yang sudah berisi informasi umum Pro. |

### Mengisi Tabel

Pilih baris di [[^field|Select to Add Title]]. Sebagian baris terisi sendiri dari data Pro, sebagian lagi Anda tulis.

| Baris | Nilainya |
| --- | --- |
| [[^field|Product Tag]], [[^field|Status]], [[^field|Rating/Progress]], [[^field|Active User]], [[^field|Total User]] | Terisi otomatis. |
| [[^field|Latest Version]], [[^field|Latest Updated]], [[^field|Project Started]], [[^field|Released]], [[^field|Country/State]] | Anda tulis. |
| [[^field|Custom]] | Judul dan nilainya Anda tulis. |

Klik ikon panah di sisi kiri untuk menurunkan baris, atau ikon silang di sisi kanan untuk membuangnya.

### Mengisi Jadwal

Pilih bentuk waktunya di [[^field|Select to Add Row]], misalnya [[^field|Only Date]] untuk satu tanggal atau [[^field|Time Range]] untuk jam mulai dan selesai. Beri nama pada [[^field|Label Name...]], lalu isi waktunya.

### Membatasi Konten

Bagian [[^field|Configuration]] di bawah setiap konten berisi:

| Pengaturan | Fungsi |
| --- | --- |
| [[^field|Non-Basic Subs Only]] | Konten hanya tampil bagi pelanggan. |
| [[^field|Spesific Subs Only]] | Konten hanya tampil bagi pelanggan Subscription yang dipilih. |
| [[^field|Expireable]] | Konten berhenti tampil pada waktu yang ditentukan. |

>**note** Simpan konten baru terlebih dahulu
> Pengaturan di bagian ini berlaku untuk konten yang sudah tersimpan. Klik [[^button|Save Pro]], buka lagi edit mode, lalu atur pembatasannya.

### Menghapus Konten

1. Klik ikon tempat sampah di bagian atas kotak. Kotaknya ditandai akan dihapus.
2. Klik [[^button|Save Pro]].

Klik ikon yang sama sebelum menyimpan untuk membatalkannya.

## Mengatur Jenis dan Keterlihatan

Bagian [[^field|Configuration]] di tengah halaman berisi jenis, status, keterlihatan, rating, dan izin berlangganan. Isinya sama dengan halaman Configuration di Developer studio. Penjelasannya ada di [[Docs/Developer/Mengonfigurasi Pro#Keterlihatan dan Partisipasi]].

## Praktik Terbaik

- **Mulai dari [[^field|Table : General]]**, lalu buang baris yang tidak diperlukan.
- **Perbarui [[^field|Latest Version]]** setiap kali Anda merilis pembaruan.
- **Gunakan [[^field|Expireable]]** untuk jadwal dan promosi, agar halaman tidak menampilkan informasi lama.

## Lihat Juga

- [[Docs/Pro/Halaman Pro]]
- [[Docs/Developer/Postingan Pro]]

<!--
  * [TODO] Pengaturan Scheduled Publish tersimpan, tetapi konten sudah tampil sebelum waktunya, sehingga tidak ditulis di sini. Tambahkan setelah diperbaiki di server.
  * [TODO] Pembatasan pada konten yang baru dibuat tidak ikut tersimpan. Hapus catatan di [[#Membatasi Konten]] setelah diperbaiki di server.
  * [TODO] Isian persen di samping Pro Progress mengubah pengaturan tampil atau tidaknya, bukan angkanya. Tulis cara mengubah kemajuan karya setelah diperbaiki.
  * [TODO] Pilihan Set to Highlight untuk menampilkan gambar postingan di bagian atas halaman belum diaktifkan, sehingga berita dan gambar sampul Pro belum dapat diatur dari aplikasi.
  * [TODO] Tambahkan gambar edit mode dengan penanda pada judul, konten samping, dan bilah bawah.
-->


