---
    status: release
    title: "Menggunakan Item"
    description: "Cara mulai memakai Item dari Inventory Ginalne, memilih jumlahnya, dan menentukan Pro serta penggunanya."
    pageDecoration:
      tree:
        priority: 90
---

# Menggunakan Item

>**note** Item adalah hal yang Anda beli lalu pakai, misalnya paket akses sebuah aplikasi. Semuanya tersimpan di [[Docs/Inventory/Apa itu Inventory|Inventory]].

## Syarat

- Item berstatus [[^value|unused]] di tab [[^field|All]].
- Untuk Item yang dipakai pada Pro, siapkan nama atau tag Pro tersebut. Belum punya? Lihat [[Docs/Developer/Membuat Pro]].

## Mulai Memakai Item

1. Buka menu akun ➜ [[^field|Inventory]] ➜ [[^field|All]].
2. Klik [[^button|Use]] pada Item yang ingin dipakai.
3. Jika Anda memiliki lebih dari satu, isi [[^field|How many to use]]. Setiap unit menambah masa aktifnya.
4. Pilih Pro dan orang yang boleh memakainya. Lihat [[Docs/Inventory/Mengatur Pro dan Pengguna Item]].
5. Periksa tanggal berakhirnya, lalu klik [[^button|Use]].

>**success** Item sudah berjalan
> Item berpindah ke tab [[^field|Active]]. Akses ke aplikasi tujuan biasanya siap dalam satu sampai dua menit.

>**warning** Waktu langsung berjalan
> Masa aktif dihitung sejak Anda menekan [[^button|Use]] dan tidak dapat dihentikan sementara. Jika belum siap, tutup dialognya dan kembali lagi nanti.

## Memakai atau Memperpanjang?

Jika Anda sudah memiliki Item yang sama dan masa aktifnya hampir atau sudah habis, dialog menawarkan [[^button|Renew it instead]].

| Pilihan | Hasil | Cocok untuk |
| --- | --- | --- |
| [[^button|Use]] | Item baru dengan Pro dan pengguna yang Anda pilih sekarang. | Pro atau kelompok yang berbeda. |
| [[^button|Renew it instead]] | Masa aktif Item lama bertambah, Pro dan penggunanya tetap. | Melanjutkan yang sudah berjalan. |

## Membaca Kartu Item

| Bagian | Arti |
| --- | --- |
| Sisa waktu | Berapa lama lagi Item berakhir, beserta tanggalnya. |
| [[^field|Pros and people]] | Pro dan orang yang sedang memakai Item. |
| [[^field|Invited]] | Orang tersebut belum menerima undangan. |
| [[^field|Waiting to sync]] | Perubahan masih dikirim ke aplikasi tujuan. |

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Bolehkah saya menekan [[^button|Use]] tanpa memilih Pro?**
> Boleh, tetapi belum ada yang dapat memakainya sementara waktunya tetap berjalan. Tambahkan Pro lewat [[^button|Update]].
> **Mengapa Item saya tertulis Never expires?**
> Penjualnya tidak menetapkan masa aktif, sehingga Item berlaku terus.
> **Item saya berstatus [[^value|Suspended]]. Apa artinya?**
> Item dihentikan sementara dan tidak dapat dipakai. Jika menurut Anda ini keliru, laporkan lewat [[Docs/Bantuan/Penyelesaian Masalah#Menghubungi Kami]].

## Lihat Juga

- [[Docs/Inventory/Mengatur Pro dan Pengguna Item]]
- [[Docs/Inventory/Memperpanjang Item]]

<!--
  * [TODO] Status Suspended belum diberikan oleh bagian mana pun di aplikasi, sehingga hanya dapat dipasang langsung di database. Tentukan alasannya dan siapa yang dapat mencabutnya.
  * [TODO] Tambahkan gambar dialog Use.
-->
