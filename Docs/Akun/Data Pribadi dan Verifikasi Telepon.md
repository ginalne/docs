---
    status: release
    title: "Data Pribadi dan Verifikasi Telepon"
    description: "Cara melihat data pribadi, mengisi tanggal lahir, dan memverifikasi nomor telepon di akun Ginalne."
    pageDecoration:
      tree:
        priority: 70
---

# Data Pribadi dan Verifikasi Telepon

>**note** Nomor telepon yang terverifikasi dibutuhkan untuk membuat [[Docs/Pro/Apa itu Pro|Pro]] dan memakai Developer studio. Untuk berlangganan dan membeli, konfirmasi email sudah cukup.

## Data Pribadi

Buka Account ➜ [[^field|Privacy & personal data]]. Hanya Anda yang dapat melihat halaman ini.

| Data | Dapat diubah? |
| --- | --- |
| [[^field|Username]] | Tidak |
| [[^field|Email]] | Tidak |
| [[^field|Phone]] | Dapat ditambahkan satu kali lewat verifikasi |
| [[^field|Date of birth]] | Dapat diisi satu kali |

### Mengisi Tanggal Lahir

1. Isi [[^field|Date of birth]], lalu klik [[^button|Save]].
2. Periksa tanggal yang ditampilkan.
3. Klik [[^button|Yes, save it]], atau pilih [[^button|Change the date]] bila keliru.

>**warning** Tanggal lahir hanya dapat diisi satu kali
> Setelah disimpan, tanggal lahir tidak dapat diubah lagi dari halaman akun.

## Memverifikasi Nomor Telepon

1. Buka Account ➜ [[^field|Phone]].
2. Pilih [[^field|Country/State]] dan isi [[^field|Phone Number]].
3. Klik [[^button|Send code]]. Ginalne mengirim kode lewat SMS.
4. Isi kode 6 angka di [[^field|Code]].
5. Klik [[^button|Verify]].

Kode belum masuk? Klik [[^button|Send again]]. Nomornya keliru? Klik [[^button|Change number]] dan isi ulang.

>**success** Nomor telepon terverifikasi
> Anda sekarang dapat membuka [[Docs/Developer/Pengenalan|Developer studio]] dan membuat Pro.

>**warning** Satu nomor untuk satu akun
> Nomor yang sudah terverifikasi tidak dapat dipakai akun lain, dan belum dapat diganti atau dihapus. Gunakan nomor yang akan terus Anda pakai.

## Lihat Juga

- [[Docs/Akun/Membuat Akun]]
- [[Docs/Developer/Membuat Pro]]
- [[Legal/Policy|Privacy Policy]]

<!--
  * [TODO] Privacy Policy menyebut pengguna dapat mengubah dan menghapus data di pengaturan akun, sedangkan aplikasi belum menyediakannya untuk email, telepon, dan tanggal lahir. Tentukan jalur resminya (misalnya lewat kontak admin), lalu tulis di halaman ini.
  * [TODO] Uji pengiriman SMS sampai selesai dengan nomor asli.
-->
