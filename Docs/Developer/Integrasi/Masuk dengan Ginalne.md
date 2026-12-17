---
    status: draft
    title: "Masuk dengan Ginalne"
    description: "Cara menambahkan masuk dengan akun Ginalne (OAuth) ke aplikasi Anda."
    pageDecoration:
      icon: x
      tree:
        priority: 100
    tags:
      draft
---

# Masuk dengan Ginalne

>**note** Dengan fitur ini, orang dapat masuk ke aplikasi Anda memakai akun Ginalne. Pengalaman dari sisi pengguna dijelaskan di [[Docs/Akun/Satu Akun untuk Semua Aplikasi]].

## Mengapa Menggunakan Fitur Ini?

- **Pengguna tidak perlu mendaftar ulang.** Mereka cukup menyetujui satu halaman.
- **Anda tidak menyimpan password.** Pemeriksaannya dilakukan di Ginalne.
- **Pelanggan mudah dikenali.** Username yang sama dipakai di Pro dan aplikasi Anda.

## Cara Kerja

```mermaid
flowchart LR
  APP["Aplikasi Anda"] -->|"&nbsp;membuka&nbsp;"| LOGIN["Halaman masuk Ginalne"]
  LOGIN -->|"&nbsp;pengguna masuk&nbsp;"| ASK["Authorize Application"]
  ASK -->|"&nbsp;disetujui&nbsp;"| TOKEN["Token sekali pakai"]
  TOKEN -->|"&nbsp;diterima&nbsp;"| SERVER["Server aplikasi Anda"]
  SERVER -->|"&nbsp;menukar token&nbsp;"| DATA["Data pengguna"]
```

Aplikasi Anda menerima:

| Data | Keterangan |
| --- | --- |
| ID | Nomor tetap milik akun. Gunakan ini untuk mengenali pengguna. |
| Username | Dapat ditampilkan di aplikasi Anda. |
| Nama | Nama yang ditulis pengguna di profilnya. |
| Avatar | Gambar pilihan pengguna. |

Email dan nomor telepon tidak dibagikan.

## Mengaktifkan OAuth pada Pro

1. Buka [[^field|Developer]] ➜ [[^field|Pro]] ➜ pilih Pro Anda ➜ [[^field|Configuration]].
2. Di bagian [[^field|Sign-in with Ginalne]], centang [[^field|Enable Ginalne OAuth for this Pro]].

Bagian ini tersimpan otomatis. Anda tidak perlu menekan [[^button|Update]].

## Mendapatkan Token

Setelah diaktifkan, muncul [[^field|OAuth Claiming Token]]. Salin dan simpan di server aplikasi Anda.

>**warning** Token hanya ditampilkan sekali
> Setelah halaman ditutup, token tidak dapat dilihat lagi. Perlakukan seperti password: jangan menaruhnya di kode yang dikirim ke browser atau ponsel pengguna.

Jika token hilang atau diketahui orang lain, klik [[^button|Reset Token]]. Token lama langsung tidak berlaku, sehingga aplikasi Anda perlu diperbarui dengan token yang baru.

## Mengatur Redirect URI

Redirect URI adalah alamat tujuan setelah pengguna menyetujui. Tulis semua alamat yang dipakai aplikasi Anda di [[^field|Redirect URI (Separate by enter or space)]], satu alamat di setiap baris.

- Tulis alamat lengkap, misalnya `https://aplikasi.contoh.com/masuk`.
- Tambahkan alamat terpisah untuk aplikasi ponsel.
- Hapus alamat yang tidak lagi dipakai.

## Alur Masuk

| Langkah | Yang terjadi |
| --- | --- |
| 1 | Aplikasi Anda membuka halaman masuk Ginalne dengan tag Pro dan Redirect URI. |
| 2 | Pengguna masuk, lalu menyetujui di halaman [[^field|Authorize Application]]. Langkah persetujuan dilewati bila sudah pernah dilakukan. |
| 3 | Ginalne mengembalikan pengguna ke Redirect URI beserta token sekali pakai. |
| 4 | Server Anda menukar token tersebut dengan data pengguna. |
| 5 | Aplikasi Anda membuat sesi sendiri untuk pengguna. |

## Praktik Terbaik

- **Simpan ID, bukan username**, sebagai kunci data pengguna.
- **Tukar token dari server**, bukan dari browser.
- **Sediakan tombol keluar sendiri.** Keluar dari Ginalne tidak mengakhiri sesi di aplikasi Anda.

## Lihat Juga

- [[Docs/Developer/Mengonfigurasi Pro]]
- [[Docs/Akun/Satu Akun untuk Semua Aplikasi]]

<!--
  * [TODO] Halaman ini sengaja belum diterbitkan. Bagian Sign-in with Ginalne di Configuration belum dapat menyimpan pengaturannya di server lokal (500), dan kontraknya akan berubah. Selesaikan catatan Pro OAuth di backlog terlebih dahulu, lalu periksa ulang setiap bagian.
  * [TODO] Tulis alamat endpoint, parameter, dan contoh permintaan setelah kontraknya dianggap stabil.
  * [TODO] Tambahkan gambar bagian Sign-in with Ginalne dan halaman Authorize Application.
-->


