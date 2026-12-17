---
    status: release
    title: "Satu Akun untuk Semua Aplikasi"
    description: "Cara memakai akun Ginalne untuk masuk ke aplikasi lain, data yang dibagikan, dan cara keluar."
    pageDecoration:
      tree:
        priority: 50
---

# Satu Akun untuk Semua Aplikasi

>**note** Akun Ginalne dapat dipakai untuk masuk ke aplikasi lain tanpa mendaftar ulang. Anda cukup mengingat satu password.

## Aplikasi yang Terhubung

| Kelompok | Contoh |
| --- | --- |
| Aplikasi Ginalne | Phoenix, Raven, Griffin, dan Garuda. |
| Aplikasi developer lain | Aplikasi yang menyediakan masuk dengan akun Ginalne. |

## Masuk dengan Akun Ginalne

1. Di aplikasi tujuan, pilih masuk dengan Ginalne. Di Phoenix, tombolnya bertuliskan [[^button|Log in to Ginalne]].
2. Isi username atau email dan password Anda di halaman Ginalne. Langkah ini dilewati bila Anda sudah masuk.
3. Jika muncul halaman [[^field|Authorize Application]], periksa nama aplikasinya, lalu klik [[^button|Continue]].

Anda lalu kembali ke aplikasi dalam keadaan sudah masuk. Aplikasi yang pernah Anda setujui tidak meminta persetujuan lagi.

Klik [[^button|Cancel]] bila Anda tidak merasa membuka aplikasi tersebut.

>**warning** Periksa alamatnya
> Isi password akun Ginalne hanya di halaman beralamat `ginalne.com`. Aplikasi lain tidak pernah membutuhkan password Anda.

## Data yang Dibagikan

Aplikasi yang Anda setujui menerima:

- avatar;
- username;
- nama.

Password Anda tidak pernah dibagikan. Perubahan pada [[Docs/Akun/Mengatur Profil|profil]] terlihat di aplikasi lain setelah Anda masuk kembali.

## Keluar dari Aplikasi

| Jenis aplikasi | Yang terjadi |
| --- | --- |
| Aplikasi web Ginalne di browser yang sama | Keluar dari salah satunya juga mengeluarkan Anda dari yang lain. |
| Aplikasi ponsel dan aplikasi developer lain | Memiliki sesi sendiri. Keluarlah dari masing-masing aplikasi. |

>**note** Memakai komputer bersama?
> Klik [[^button|Logout]] setelah selesai. Menutup tab saja tidak mengeluarkan Anda.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Apakah Item yang saya beli otomatis aktif di aplikasinya?**
> Belum. Pakai Item tersebut dari Inventory terlebih dahulu, lihat [[Docs/Inventory/Menggunakan Item]].
> **Apakah saya perlu mengganti password di setiap aplikasi?**
> Tidak. Password disimpan di Ginalne, sehingga cukup diganti satu kali. Lihat [[Docs/Akun/Masuk dan Reset Password#Reset Password]].
> **Saya developer. Bagaimana memasangnya di aplikasi saya?**
> Pengaturannya ada di [[Docs/Developer/Mengonfigurasi Pro#Masuk dengan Ginalne|Configuration]] milik Pro Anda.

## Lihat Juga

- [[Docs/Akun/Masuk dan Reset Password]]
- [[Docs/Developer/Integrasi/Masuk dengan Ginalne]]

<!--
  * [TODO] Masuk, keluar, dan data yang dibagikan sudah diperiksa di Ginalne dan Phoenix. Konfirmasi bahwa Raven, Griffin, dan Garuda bekerja dengan cara yang sama dan sudah terbuka untuk umum.
  * [TODO] Tambahkan gambar halaman Authorize Application.
-->


