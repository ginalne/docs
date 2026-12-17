---
    status: release
    title: "Apa itu Inventory?"
    description: "Inventory adalah tempat semua Item milik Anda di Ginalne: disimpan, dipakai, dibagikan, dan diperpanjang."
    pageDecoration:
      tree:
        priority: 100
---

# Apa itu Inventory?

>**note** Inventory hanya berisi Item. Subscription yang Anda ikuti dikelola dari halaman Pro, lihat [[Docs/Pro/Berlangganan Pro]].

Inventory adalah tempat penyimpanan Item milik Anda, baik yang dibeli, yang disertakan dalam Subscription, maupun yang diterima sebagai hadiah.

Item yang baru masuk belum berjalan. Anda menentukan kapan mulai memakainya, Pro mana yang memakainya, dan siapa saja yang boleh ikut. Buka lewat menu akun ➜ [[^field|Inventory]].

## Mengapa Menggunakan Inventory?

- **Waktu tidak terbuang.** Masa aktif baru berjalan setelah Anda menekan [[^button|Use]].
- **Dapat dipakai bersama.** Tambahkan rekan dengan username atau email.
- **Tidak terlewat.** Ginalne mengirim email sebelum Item berakhir.
- **Perpanjangan tanpa menyusun ulang.** Pro dan pengguna tetap tersimpan ketika Item diperpanjang.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Inventory/Menggunakan Item|Use]] | Mulai memakai Item yang masih tersimpan. |
| [[Docs/Inventory/Mengatur Pro dan Pengguna Item|Update]] | Mengubah Pro dan orang yang memakai Item. |
| [[Docs/Inventory/Memperpanjang Item|Renew]] | Menambah masa aktif Item. |
| [[#Status Item|Status]] | Keadaan Item saat ini. |

## Cara Kerja

```mermaid
flowchart LR
  BUY["Pembelian atau hadiah"] -->|"&nbsp;masuk&nbsp;"| UNUSED["unused"]
  UNUSED -->|"&nbsp;Use&nbsp;"| ACTIVE["Active"]
  ACTIVE -->|"&nbsp;masa aktif habis&nbsp;"| EXPIRED["Expired"]
  UNUSED -.->|"&nbsp;Renew&nbsp;"| ACTIVE
  EXPIRED -.->|"&nbsp;Renew&nbsp;"| ACTIVE
```

1. Item masuk dengan status [[^value|unused]].
2. Anda menekan [[^button|Use]], memilih Pro dan pengguna, lalu masa aktifnya mulai berjalan.
3. Menjelang berakhir, Ginalne mengirim email pengingat dan Item muncul di tab [[^field|Renewal]] bila dapat diperpanjang.
4. Item yang tidak diperpanjang menjadi [[^value|Expired]], dan orang-orang di dalamnya kehilangan akses.

## Tab pada Inventory

| Tab | Isi |
| --- | --- |
| [[^field|Active]] | Item yang sedang berjalan. |
| [[^field|Attention]] | Item yang perlu diperiksa. Lihat [[#Yang Perlu Diperiksa]]. |
| [[^field|Renewal]] | Item yang akan atau sudah berakhir dan dapat diperpanjang. |
| [[^field|Expired]] | Item yang sudah berakhir atau dihentikan sementara. |
| [[^field|All]] | Semua Item, termasuk yang belum dipakai. |

### Yang Perlu Diperiksa

Sebuah Item masuk ke tab [[^field|Attention]] ketika:

- masa aktifnya tinggal 30 hari atau kurang, dan belum ada penggantinya. Untuk masa aktif pendek, batasnya seperempat dari masa aktif tersebut;
- baru berakhir dalam 90 hari terakhir dan belum diperpanjang;
- belum memiliki Pro, atau ada Pro yang belum memiliki pengguna;
- perubahan akses belum terkirim ke aplikasinya lebih dari satu jam;
- sedang dihentikan sementara.

## Status Item

| Status | Arti |
| --- | --- |
| [[^value|unused]] | Belum dipakai. Masa aktifnya belum berjalan. |
| [[^value|Active]] | Sedang berjalan. |
| [[^value|Ends soon]] | Sedang berjalan dan segera berakhir. |
| [[^value|Expired]] | Masa aktifnya sudah habis. |
| [[^value|used to renew]] | Sudah dipakai untuk memperpanjang Item lain. |
| [[^value|Suspended]] | Dihentikan sementara, tidak dapat dipakai atau diperpanjang. |

## Praktik Terbaik

- **Periksa tab [[^field|Attention]] secara berkala** agar tidak ada Item berbayar yang belum dipakai siapa pun.
- **Perpanjang sebelum berakhir** supaya akses rekan Anda tidak terputus. Lihat [[Docs/Inventory/Memperpanjang Item]].
- **Tekan [[^button|Use]] ketika semuanya siap**, karena waktunya langsung berjalan.

## Batasan dan Catatan

- [[^button|Use]] tidak dapat diurungkan.
- Setiap Item memiliki batas jumlah Pro dan pengguna yang ditentukan penjualnya. Lihat [[Docs/Inventory/Mengatur Pro dan Pengguna Item#Batas Pro dan Pengguna]].
- Ketika Item berstatus [[^value|Expired]], aksesnya terputus tetapi data di aplikasi tidak dihapus.
- Email pengingat hanya dikirim kepada pemilik Item, 7 hari dan 1 hari sebelum berakhir. Item dengan masa aktif pendek hanya mendapat pengingat terakhir.

## TL:DR

- Inventory menyimpan semua [[Docs/Inventory/Menggunakan Item|Item]] milik Anda.
- Masa aktif dimulai saat Anda klik [[^button|Use]], bukan saat membeli.
- [[^button|Update]] mengatur [[Docs/Inventory/Mengatur Pro dan Pengguna Item|Pro dan pengguna]].
- [[^button|Renew]] [[Docs/Inventory/Memperpanjang Item|memperpanjang Item]] tanpa menyusun ulang.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Mengapa Inventory saya kosong setelah membeli?**
> Pastikan order sudah lunas di tab [[^field|Done]] pada halaman Checkout. Jika Anda hanya membeli Subscription tanpa Item, tidak ada yang masuk ke Inventory.
> **Apakah Item yang belum dipakai bisa hangus?**
> Tidak. Item berstatus [[^value|unused]] tidak memiliki batas waktu.
> **Apa yang terjadi pada data saya setelah Item berakhir?**
> Data di aplikasi tetap ada. Anda dapat membukanya lagi setelah [[Docs/Inventory/Memperpanjang Item|memperpanjang Item]].

<!--
  * [TODO] Konfirmasi berapa lama data disimpan di Raven dan Phoenix setelah Item berakhir.
  * [TODO] Tambahkan gambar halaman Inventory dengan penanda pada tab dan tombol.
-->
