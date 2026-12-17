---
    status: draft
    title: "Memberi Rating"
    description: "Cara memberi rating pada sebuah Pro, menggantinya, dan membaca penilaian orang lain."
    pageDecoration:
      icon: x
      tree:
        priority: 60
    tags:
      draft
---

# Memberi Rating

>**note** Rating adalah nilai 1 sampai 10 beserta alasannya, yang membantu developer dan calon pendukung.

## Syarat

- Anda sudah masuk ke akun Ginalne. Anda tidak harus berlangganan.
- Developer mengaktifkan rating pada Pro tersebut. Jika tidak aktif, nilainya tidak tampil di halaman Pro.

## Memberi Rating

1. Buka halaman Pro, lalu klik nilai ratingnya.
2. Klik [[^button|Rate this Pro!]].
3. Pilih jumlah bintang di [[^field|Rate]].
4. Tulis alasan Anda di [[^field|Testimonial]], paling banyak 512 karakter.
5. Baca lalu centang persetujuannya. Dengan ini, penilaian Anda boleh dipakai developer sebagai bahan evaluasi.
6. Kirim penilaian Anda.

>**warning** Penilaian bersifat publik
> Username, nilai, dan alasan Anda dapat dibaca siapa saja. Jangan menulis data pribadi.

## Mengganti Rating

Beri rating sekali lagi pada Pro yang sama. Nilai terbaru menggantikan yang lama dalam perhitungan rata-rata, sehingga satu orang selalu dihitung satu kali. Penilaian lama tetap terlihat di daftar.

Pemberitahuan tentang penilaian baru maupun yang diganti dikirim kepada developer.

## Membaca Rating Orang Lain

Halaman rating menampilkan penilaian terbaru lebih dahulu. Setiap penilaian memuat username, jumlah bintang, tanggal, dan alasannya. Masuk ke akun Anda untuk memuat penilaian yang lebih lama.

Angka di halaman Pro adalah rata-rata nilai terbaru dari setiap orang, beserta jumlah pemberi nilai.

## Praktik Terbaik

- **Coba dahulu** sebelum menilai, agar alasannya membantu orang lain.
- **Sebutkan hal yang spesifik**, misalnya fitur yang disukai atau kendala yang ditemui.
- **Perbarui nilai Anda** setelah developer memperbaiki kendala tersebut.

## Lihat Juga

- [[Docs/Pro/Halaman Pro]]
- [[Legal/Community|Community Guidelines]]

<!--
  * [TODO] Halaman ini sudah lengkap dan sengaja belum diterbitkan: pengiriman rating selalu gagal (400) karena server membaca `id`, sedangkan website mengirim `tag`. Ubah status menjadi release setelah diperbaiki.
  * [TODO] Pilihan Edit dan Delete pada penilaian serta kolom Search Rate here... belum berfungsi. Tulis cara menghapus penilaian setelah berjalan.
  * [TODO] Daftar penilaian dapat menampilkan balasan developer, tetapi belum ada tempat untuk menulisnya.
  * [TODO] Konfirmasi apakah rating memang terbuka untuk semua akun atau hanya untuk pelanggan.
-->


