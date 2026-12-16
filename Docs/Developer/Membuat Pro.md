---
    status: release
    title: "Membuat Pro"
    description: "Panduan membuat Pro di Ginalne dalam tujuh langkah, dari memilih Label sampai menerbitkan."
    pageDecoration:
      tree:
        priority: 90
---

# Membuat Pro

>**note** Belum yakin apa itu Pro? Baca [[Docs/Pro/Apa itu Pro]] terlebih dahulu.

## Syarat

- [[Docs/Akun/Data Pribadi dan Verifikasi Telepon#Memverifikasi Nomor Telepon|Nomor telepon yang terverifikasi]].
- Logo Pro dalam format PNG.
- Nama, tag, dan deskripsi singkat. Lihat [[#Aturan Isian]].

Buka menu akun ➜ [[^field|Developer]] ➜ [[^field|Pro]], klik [[^button|Create New Pro]], lalu klik [[^button|Continue]]. Jika Anda belum memiliki Pro, halaman pembuatannya langsung tampil.

Selama pembuatan, klik [[^button|Next]] untuk maju dan [[^button|Back]] untuk memperbaiki langkah sebelumnya. Pro baru dibuat di langkah terakhir.

## Langkah 1: Label

Label adalah nama lembaga, tim, atau kelompok yang menaungi beberapa Pro, sehingga anggotanya dapat mengelola bersama.

- **Sudah punya Label?** Pilih di [[^field|Label]].
- **Belum punya?** Klik [[^button|Create one!]] lalu isi [[^field|Label Name]], [[^field|Tag]], [[^field|Logo]], [[^field|Description]], dan [[^field|Country/State]].
- **Bekerja sendiri?** Klik [[^button|Skip]].

## Langkah 2: Data Pro

| Isian | Keterangan |
| --- | --- |
| [[^field|Type]] | Jenis karya. Menentukan pilihan status. |
| [[^field|Name]] | Nama Pro. |
| [[^field|Tag]] | Alamat Pro, yaitu `www.ginalne.com/tag`. |
| [[^field|Logo]] | Gambar PNG. |
| [[^field|Sub Name]] | Keterangan singkat di bawah nama. |
| [[^field|Description]] | Penjelasan tentang karya Anda. |
| [[^field|Status]] | Tahap perkembangan karya. |

>**warning** Status menentukan penerbitan
> Dengan status selain [[^value|Draft]], Pro langsung dapat dilihat semua orang dan Anda diminta menyetujuinya. Pilih [[^value|Draft]] bila belum siap.

## Langkah 3 dan 4: Platform dan Genre

Pilih [[^field|Platform]] tempat karya Anda digunakan dan [[^field|Genre]] yang sesuai. Genre membantu orang menemukan Pro Anda. Keduanya boleh dikosongkan dan diatur nanti.

## Langkah 5: Mengundang

| Bagian | Kegunaan |
| --- | --- |
| [[^field|Invite member to manage]] | Mengajak orang membantu mengelola Pro. |
| [[^field|Invite someone to subscribe]] | Mengajak orang untuk berlangganan. |

Langkah ini boleh dilewati. Anda dapat menambah pengelola nanti lewat [[Docs/Developer/Mengundang Admin dan Mengatur Akses]].

## Langkah 6 dan 7: Memeriksa dan Membuat

1. Periksa ringkasan Pro Anda.
2. Baca lalu centang [[^field|Required Agreement]].
3. Klik [[^button|Create Pro]] dan tunggu sampai selesai.

>**success** Pro berhasil dibuat
> Lanjutkan ke [[Docs/Developer/Mengonfigurasi Pro]] untuk mengatur keterlihatan, rating, dan hal yang dijual.

Jika pembuatan gagal, baca pesannya. Klik [[^button|Retry]] untuk mencoba lagi atau [[^button|Back]] untuk memperbaiki isian.

## Aturan Isian

| Isian | Aturan |
| --- | --- |
| [[^field|Name]] | Paling banyak 32 karakter. |
| [[^field|Tag]] | 6 sampai 16 karakter: huruf kecil, angka, garis bawah, dan tanda hubung. |
| [[^field|Sub Name]] | Paling banyak 64 karakter. |
| [[^field|Description]] | Paling banyak 255 karakter. |
| [[^field|Label Name]] | 2 sampai 24 karakter. |

Tag harus diawali huruf, tidak boleh diakhiri garis bawah atau tanda hubung, tidak boleh memuat dua di antaranya secara berurutan, dan belum dipakai Pro lain. Aturan yang sama berlaku untuk tag Label.

## Lihat Juga

- [[Docs/Developer/Label Platform dan Genre]]
- [[Docs/Developer/Penjualan/Cara Kerja Penjualan]]
- [[Legal/Developer|Developer & Pro Guidelines]]

<!--
  * [TODO] Konfirmasi apakah tag Pro dapat diubah setelah dibuat. Halaman Configuration tidak menyediakannya.
  * [TODO] Server belum menolak tag yang sama dengan alamat halaman Ginalne (misalnya `docs`, `legal`, `login`). Tulis daftar tag yang tidak boleh dipakai setelah aturannya ada.
  * [TODO] Tambahkan gambar langkah 1 dan langkah 2.
-->
