---
    status: draft
    title: "Sinkronisasi Item"
    description: "Cara aplikasi Anda menerima perubahan akses dari Item yang dibeli di Ginalne."
    pageDecoration:
      icon: x
      tree:
        priority: 90
    tags:
      draft
---

# Sinkronisasi Item

>**note** Sinkronisasi memberi tahu aplikasi Anda siapa saja yang boleh memakainya. Anda membutuhkannya bila [[Docs/Developer/Penjualan/Membuat Item#Kemampuan Item|Item]] membuka akses ke aplikasi milik Anda.

## Cara Kerja

```mermaid
flowchart LR
  BUYER["Pembeli"] -->|"&nbsp;Use, Update, Renew&nbsp;"| INV["Inventory"]
  INV -->|"&nbsp;setiap menit&nbsp;"| SYNC["Sinkronisasi"]
  SYNC -->|"&nbsp;mengirim akses&nbsp;"| APP["Aplikasi Anda"]
  TIME["Masa aktif habis"] -.->|"&nbsp;mencabut akses&nbsp;"| SYNC
```

Ginalne mengirim perubahan ketika:

- Item mulai dipakai atau diperpanjang;
- Pro atau pengguna ditambahkan dan dihapus;
- orang yang diundang menerima undangannya;
- masa aktif Item berakhir.

Akses dihitung untuk setiap pasangan Pro dan orang. Jika beberapa Item mencakup Pro yang sama, seseorang tetap memiliki akses selama masih ada satu Item yang berjalan untuknya.

## Mengatur Sync URL dan Sync Auth

1. Buka [[^field|Developer]] ➜ [[^field|Item]] ➜ pilih Item ➜ [[^field|Configuration]].
2. Pada kemampuan `Pro & User`, isi:

| Isian | Keterangan |
| --- | --- |
| [[^field|Sync URL]] | Alamat di aplikasi Anda yang menerima data. |
| [[^field|Sync Auth]] | Kunci rahasia yang dikirim bersama data, agar aplikasi Anda dapat memastikan pengirimnya. |

3. Klik [[^button|Update]].

Jika Anda menjual beberapa paket untuk aplikasi yang sama, gunakan alamat yang hanya berbeda di bagian akhirnya, misalnya `https://aplikasi.contoh.com/integration/basic` dan `https://aplikasi.contoh.com/integration/plus`. Bagian akhir itu menunjukkan paket yang dibeli.

>**warning** Jaga kerahasiaan Sync Auth
> Siapa pun yang mengetahui kunci ini dapat mengirim data palsu ke aplikasi Anda. Tolak permintaan tanpa kunci yang benar.

## Data yang Dikirim

Data dikirim dengan metode `POST` sebagai formulir. Isi [[^field|Sync Auth]] dikirim pada *header* `Authorization`.

| Isian | Arti |
| --- | --- |
| `data[0][pro][id]` | Nomor Pro. |
| `data[0][pro][tag]` | Tag Pro. |
| `data[0][pro][name]` | Nama Pro. |
| `data[0][pro][active]` | `1` bila masih ada Item yang berjalan, `0` bila sudah berakhir. |
| `data[0][users][n][id]` | Nomor akun pengguna. |
| `data[0][users][n][username]` | Username pengguna. |
| `data[0][users][n][name]` | Nama pengguna. |
| `data[0][users][n][avatar]` | Avatar pengguna. Dapat kosong. |
| `data[0][users][n][active]` | `1` bila boleh memakai, `0` bila aksesnya dicabut. |

Daftar pengguna berisi orang yang aksesnya berubah, bukan selalu semuanya. Perbarui hanya pengguna yang disebut.

Balas dengan status `200` setelah data tersimpan, paling lama dalam 20 detik.

## Memeriksa Kegagalan

Balasan dengan status galat, atau tanpa balasan, dianggap gagal. Ginalne mengirimnya lagi pada menit berikutnya sampai berhasil.

| Kendala | Yang dapat diperiksa |
| --- | --- |
| Pengguna masih bertanda [[^field|Waiting to sync]] | Aplikasi Anda belum membalas dengan status `200`. |
| Semua permintaan ditolak | [[^field|Sync Auth]] di Item dan di aplikasi Anda berbeda. |
| Paket yang diterima keliru | Bagian akhir [[^field|Sync URL]] tidak sesuai paketnya. |

## Praktik Terbaik

- **Terima data yang sama lebih dari satu kali.** Pengiriman dapat terulang, sehingga hasilnya harus tetap sama.
- **Kenali pengguna dengan nomor akun**, karena nama dan avatar dapat berubah.
- **Simpan data pengguna yang aksesnya dicabut.** Ia mungkin memperpanjang Item di kemudian hari.

## Lihat Juga

- [[Docs/Developer/Penjualan/Membuat Item]]
- [[Docs/Developer/Integrasi/Masuk dengan Ginalne]]
- [[Docs/Inventory/Apa itu Inventory]]

<!--
  * [TODO] Halaman ini sudah lengkap sesuai perilaku server, tetapi belum diterbitkan. Tentukan apakah fitur ini dibuka untuk developer luar atau hanya untuk aplikasi Ginalne. Jika dibuka, ubah status menjadi release. Jika hanya internal, hapus halaman ini dan tautannya di [[Docs/Developer/Penjualan/Membuat Item]].
  * [TODO] Developer belum memiliki halaman untuk melihat riwayat pengiriman yang gagal.
-->


