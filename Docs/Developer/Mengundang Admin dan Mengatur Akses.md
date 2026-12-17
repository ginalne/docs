---
    status: release
    title: "Mengundang Admin dan Mengatur Akses"
    description: "Cara mengundang orang untuk mengelola Pro, memilih perannya, serta mengubah dan menghapus aksesnya."
    pageDecoration:
      tree:
        priority: 50
---

# Mengundang Admin dan Mengatur Akses

>**note** Orang yang diundang baru mendapat peran setelah menerima undangannya.

## Peran yang Tersedia

| Peran | Tugas |
| --- | --- |
| [[^value|Admin Master]] | Seluruh pengelolaan Pro. |
| [[^value|Content Admin]] | Isi halaman Pro. |
| [[^value|Side Content Admin]] | Konten samping. |
| [[^value|Post Content Admin]] | Postingan. |
| [[^value|Feedback Admin]] | Masukan dari pendukung. |
| [[^value|Report Admin]] | Laporan dari pendukung. |
| [[^value|Rating Admin]] | Rating. |
| [[^value|Service Master]] | Layanan untuk semua isi. |
| [[^value|Front Service]] | Layanan untuk bagian depan. |
| [[^value|Back Service]] | Layanan untuk bagian belakang. |

>**warning** Undang hanya orang yang Anda percaya
> Nama peran menunjukkan pembagian tugas. Saat ini setiap peran dapat membuka [[Docs/Developer/Mengatur Halaman Pro|edit mode]] dan menerbitkan [[Docs/Developer/Postingan Pro|postingan atas nama Pro]].

### Siapa yang Dapat Membuka Pengaturan

Halaman [[^field|Overview]], [[^field|Subscribers]], [[^field|Access]], dan [[^field|Configuration]] di Developer studio hanya dapat dibuka oleh:

- pemimpin [[Docs/Developer/Label Platform dan Genre#Label|Label]], bila Pro memiliki Label;
- [[^value|Admin Master]], bila Pro tidak memiliki Label.

## Mengundang Pengelola

1. Buka [[^field|Developer]] ➜ [[^field|Pro]] ➜ pilih Pro Anda ➜ [[^field|Access]].
2. Klik [[^button|Invite User]].
3. Ketik username di [[^field|Username]], atau pilih dari [[^field|Your subscribers]]. Orang tersebut tidak harus berlangganan.
4. Pilih [[^field|Role]].
5. Tulis alasan Anda di [[^field|Message to them]], paling banyak 500 karakter. Pesan ini ikut dikirim di email.
6. Baca lalu centang persetujuannya.
7. Klik [[^button|Send invitation]].

>**success** Undangan terkirim
> Orang tersebut menerima email dan pemberitahuan. Namanya muncul di daftar [[^field|Access]] setelah ia menerima undangan.

| Aturan | Keterangan |
| --- | --- |
| Masa berlaku | 7 hari. |
| Mengirim ulang | Undang orang yang sama sekali lagi setelah satu menit. Undangan lama tidak berlaku lagi. |
| Syarat | Orang tersebut sudah memiliki akun Ginalne dan belum memiliki peran di Pro ini. |

## Menerima Undangan

Undangan dapat dijawab dari dua tempat:

- **Email.** Buka tautannya, lalu klik [[^button|Accept invitation]] atau [[^button|Decline]].
- **Pemberitahuan.** Klik ikon lonceng, lalu [[^button|Accept]] atau [[^button|Decline]]. Lihat [[Docs/Akun/Notifikasi#Menerima Undangan dari Pemberitahuan]].

Setelah menerima, tombol utama di halaman Pro berubah menjadi [[^button|Go to Edit Mode]].

## Mengubah Peran

1. Di halaman [[^field|Access]], klik peran di samping nama orang tersebut.
2. Pilih peran baru di [[^field|Access]].
3. Isi [[^field|Reason/Confirmation Message]] dan centang persetujuannya.
4. Klik [[^button|Send]].

Peran baru langsung berlaku tanpa undangan.

## Menghapus Akses

1. Klik peran di samping nama orang tersebut.
2. Centang [[^field|Remove this account from admin access of this Pro]].
3. Isi alasannya dan centang persetujuannya.
4. Klik [[^button|Send]].

>**warning** Yang berubah setelah akses dihapus
> Orang tersebut tidak dapat lagi membuka edit mode atau menulis atas nama Pro. Postingan yang sudah ia terbitkan tetap ada.

Alasan yang Anda tulis belum dikirim kepada orang tersebut. Beri tahu ia secara langsung.

## Praktik Terbaik

- **Beri peran seperlunya** dan hapus ketika tugasnya selesai.
- **Periksa daftar [[^field|Access]] secara berkala**, terutama setelah anggota tim berganti.
- **Jangan berbagi akun.** Undang setiap orang dengan akunnya sendiri agar kegiatannya tercatat atas namanya.

## Lihat Juga

- [[Docs/Developer/Pengenalan]]
- [[Docs/Developer/Mengatur Halaman Pro]]

<!--
  * [TODO] Tentukan hak setiap peran. Server hanya membedakan Admin Master dan "memiliki peran", sehingga sembilan peran lainnya saat ini sama. Sesuaikan tabel [[#Peran yang Tersedia]] setelah dibedakan.
  * [TODO] Admin Master pada Pro yang memiliki Label belum dapat membuka halaman Configuration. Konfirmasi apakah memang begitu.
  * [TODO] Orang yang diundang lewat langkah Inviting saat membuat Pro tidak menerima email atau pemberitahuan, dan perannya langsung berlaku tanpa persetujuan. Samakan dengan halaman Access.
  * [TODO] Undangan yang belum dijawab tidak tampil di daftar Access dan belum dapat dibatalkan.
  * [TODO] Reason/Confirmation Message tidak disimpan maupun dikirim, padahal formulirnya menyebut akan dikirim.
  * [TODO] Tambahkan gambar dialog Invite to a role.
-->


