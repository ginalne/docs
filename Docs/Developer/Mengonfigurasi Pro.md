---
    status: release
    title: "Mengonfigurasi Pro"
    description: "Cara mengubah data Pro, mengatur keterlihatan dan rating, serta menghubungkan Subscription dan Item yang dijual."
    pageDecoration:
      tree:
        priority: 70
---

# Mengonfigurasi Pro

>**note** Halaman ini mengatur data Pro dan hal yang dijual. Untuk postingan dan tampilan halaman Pro, lihat [[Docs/Developer/Mengatur Halaman Pro]].

Buka [[^field|Developer]] ➜ [[^field|Pro]] ➜ pilih Pro Anda ➜ [[^field|Configuration]].

## Menyimpan Perubahan

Perubahan belum berlaku sampai Anda menyimpannya. Ketika ada yang berubah, muncul tulisan "Seems like you've made changes" beserta dua tombol:

| Tombol | Fungsi |
| --- | --- |
| [[^button|Update]] | Menyimpan semua perubahan. |
| [[^button|Cancel]] | Mengembalikan isian seperti semula. |

Bagian [[#Masuk dengan Ginalne]] tersimpan otomatis dan tidak memakai kedua tombol ini.

## Data Pro

Bagian [[^field|Details]] berisi [[^field|Name]], [[^field|Subname]], [[^field|Logo]], [[^field|Description]], [[^field|Type]], dan [[^field|Status]]. Pilihan [[^field|Status]] mengikuti [[^field|Type]] yang dipilih, sehingga Anda mungkin perlu memilihnya lagi setelah mengganti jenis.

## Keterlihatan dan Partisipasi

| Pengaturan | Bila dicentang |
| --- | --- |
| [[^field|Public]] | Pro tampil di daftar, pencarian, dan rekomendasi. |
| [[^field|Let people subscribe from this Pro's page]] | Orang dapat berlangganan dari halaman Pro. |
| [[^field|Let people rate this Pro]] | Orang dapat memberi rating, dan nilainya tampil di halaman Pro. |
| [[^field|Show this Pro's progress]] | Kemajuan karya tampil dalam persen. |

>**warning** Tidak Public bukan berarti rahasia
> Orang yang memiliki tautan Pro tetap dapat membukanya meskipun [[^field|Public]] tidak dicentang. Jangan menulis hal rahasia di halaman Pro.

## Menghubungkan Subscription

1. Di bagian [[^field|Subscriptions]], klik nama Subscription yang ingin ditawarkan.
2. Klik [[^button|Update]].

Yang baru dipilih ditandai [[^field|(not saved yet)]] sampai Anda menyimpannya. Belum memiliki Subscription? Klik [[^button/add|Add New Subscription]] atau baca [[Docs/Developer/Penjualan/Membuat Subscription]].

## Menghubungkan Item

Bagian [[^field|Items]] bekerja dengan cara yang sama, dan Item yang dihubungkan dijual sendiri tanpa Subscription.

>**note** Item tidak muncul di daftar?
> Hanya Item yang memiliki harga, atau Item gratis dengan batas per akun, yang dapat dijual sendiri. Lihat [[Docs/Developer/Penjualan/Membuat Item#Harga dan Batas]].

## Masuk dengan Ginalne

Bagian [[^field|Sign-in with Ginalne]] memungkinkan orang masuk ke aplikasi Anda dengan akun Ginalne (OAuth). Anda membutuhkannya hanya bila Pro ini memiliki aplikasi sendiri. Panduannya ada di [[Docs/Developer/Integrasi/Masuk dengan Ginalne]].

## Praktik Terbaik

- **Periksa halaman Pro setelah menyimpan** untuk memastikan tampilannya sesuai.
- **Perbarui [[^field|Status]]** setiap karya memasuki tahap baru.
- **Lepaskan Subscription lama** yang tidak lagi ditawarkan, bukan menghapus isinya. Pembeli sebelumnya tetap memakai yang sudah dibeli.

## Lihat Juga

- [[Docs/Developer/Membuat Pro]]
- [[Docs/Developer/Penjualan/Cara Kerja Penjualan]]

<!--
  * [TODO] Pengaturan "Let people subscribe from this Pro's page" belum diperiksa di server: permintaan berlangganan masih diterima meskipun tidak dicentang. Perbaiki di server atau sesuaikan penjelasannya.
  * [TODO] Tambahkan gambar halaman Configuration.
-->
