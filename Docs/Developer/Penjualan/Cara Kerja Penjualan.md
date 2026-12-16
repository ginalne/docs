---
    status: release
    title: "Cara Kerja Penjualan"
    description: "Cara Item, Subscription, dan Pro saling terhubung ketika Anda berjualan di Ginalne, serta cara memilih susunan yang tepat."
    pageDecoration:
      tree:
        priority: 100
---

# Cara Kerja Penjualan

>**note** Baca halaman ini sebelum membuat Item atau Subscription, agar susunannya tidak perlu dibongkar ulang.

Penjualan di Ginalne memakai dua bahan: [[Docs/Developer/Penjualan/Membuat Item|Item]] dan [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]]. Keduanya baru tampil kepada pembeli setelah dihubungkan ke sebuah [[Docs/Pro/Apa itu Pro|Pro]].

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Developer/Penjualan/Membuat Item|Item]] | Hal yang dipakai pembeli, lengkap dengan masa aktif serta batas Pro dan penggunanya. |
| [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] | Penawaran berlangganan dengan harga dan, bila perlu, isi berupa Item. |
| [[Docs/Developer/Penjualan/Membuat Item#Kemampuan Item|Item Ability]] | Kemampuan yang membuat Item dapat dipakai setelah dibeli. |
| [[Docs/Pro/Halaman Pro#Shop|Shop]] | Tempat pembeli melihat semua yang dijual sebuah Pro. |

## Cara Kerja

```mermaid
flowchart LR
  ITEM["Item"] -.->|"&nbsp;menjadi isi&nbsp;"| SUBS["Subscription"]
  ITEM -->|"&nbsp;dihubungkan ke&nbsp;"| PRO["Pro"]
  SUBS -->|"&nbsp;dihubungkan ke&nbsp;"| PRO
  PRO -->|"&nbsp;tampil di&nbsp;"| SHOP["Shop"]
  SHOP -->|"&nbsp;dibeli&nbsp;"| INV["Inventory pembeli"]
```

1. Anda membuat Item dan menentukan kemampuannya.
2. Anda menjual Item itu sendiri, atau memasukkannya ke dalam Subscription.
3. Anda menghubungkannya ke satu atau beberapa Pro.
4. Pembeli memesan, membayar, lalu menerima Item di [[Docs/Inventory/Apa itu Inventory|Inventory]].
5. Pembeli menekan [[^button|Use]], dan masa aktifnya mulai berjalan.

## Menjual Item atau Subscription?

| Kebutuhan | Pilihan |
| --- | --- |
| Menjual satu hal tanpa ikatan berlangganan | Item langsung di Pro |
| Menjual paket berisi beberapa hal | Subscription berisi Item |
| Memberi pelanggan akses ke postingan khusus | Subscription, dengan atau tanpa Item |
| Memberi uji coba gratis sekali per akun | Item gratis dengan batas per akun |

## Syarat agar Dapat Dibeli

| Yang dijual | Syarat |
| --- | --- |
| Item sendiri | Memiliki harga atau batas per akun, dan terhubung ke Pro. |
| Subscription | Bersifat publik dan terhubung ke Pro. |
| Item di dalam Subscription | Tidak perlu harga sendiri. Harganya sudah tercakup. |

>**warning** Subscription gratis berisi Item
> Subscription tanpa harga hanya dapat dipesan satu kali oleh setiap akun. Beri harga bila pembeli boleh memesannya berulang.

## Contoh Penggunaan

**Menjual aplikasi dengan paket bulanan dan tahunan**

Sebuah tim menjual aplikasi yang dipakai bersama oleh beberapa orang dan ingin memberi potongan bagi yang berkomitmen setahun.

| Langkah | Yang dibuat | Peran |
| --- | --- | --- |
| 1 | [[Docs/Developer/Penjualan/Membuat Item|Item]] akses bulanan dan Item akses tahunan | Menentukan masa aktif dan jumlah pengguna. |
| 2 | [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] bulanan dan Subscription tahunan | Menentukan harga, termasuk potongan untuk paket tahunan. |
| 3 | [[Docs/Developer/Mengonfigurasi Pro#Menghubungkan Subscription|Hubungan ke Pro]] | Menampilkan kedua pilihan di halaman Pro. |

Pembeli cukup membandingkan dua pilihan, sedangkan tim tidak perlu mengatur akses satu per satu.

## Praktik Terbaik

- **Buat [[Docs/Developer/Penjualan/Membuat Item|Item]] terlebih dahulu**, baru [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] yang memuatnya.
- **Tulis deskripsi dari sisi pembeli:** apa yang didapat, untuk berapa orang, dan berapa lama.
- **Uji sebagai pembeli** lewat halaman Pro sebelum mengumumkan penawaran.

## Batasan dan Catatan

- Harga yang Anda isi belum termasuk VAT 11%. Pembeli melihat pajaknya di [[Docs/Pembelian/Keranjang dan Pembayaran#Meninjau Pesanan|ringkasan pesanan]].
- Perubahan pada [[Docs/Developer/Penjualan/Membuat Item#Kemampuan Item|Item Ability]] juga berlaku bagi pembeli lama.
- Penjualan mengikuti [[Legal/Developer|Developer & Pro Guidelines]] dan [[Legal/Refund|Refund & Dispute Policy]].

## TL:DR

- [[Docs/Developer/Penjualan/Membuat Item|Item]] adalah yang dipakai pembeli, [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] adalah penawarannya.
- Keduanya harus [[Docs/Developer/Mengonfigurasi Pro#Menghubungkan Subscription|terhubung ke Pro]] agar dapat dibeli.
- Item yang dijual sendiri membutuhkan harga atau batas per akun.
- Pembeli menerima Item di [[Docs/Inventory/Apa itu Inventory|Inventory]] dalam keadaan belum dipakai.

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Bolehkah satu Subscription dipakai oleh beberapa Pro?**
> Boleh. Orang yang berlangganan akan tercatat di semua Pro yang tercakup.
> **Apakah menaikkan harga memengaruhi pembeli lama?**
> Tidak. Harga baru berlaku untuk pesanan berikutnya.
> **Kapan saya menerima hasil penjualan?**
> Ketentuannya ada di [[Legal/Developer|Developer & Pro Guidelines]].

<!--
  * [TODO] Jelaskan cara dan jadwal pencairan hasil penjualan kepada developer. Aplikasi belum memiliki halaman untuk itu.
  * [TODO] Konfirmasi bahwa order yang sudah dibuat tetap memakai harga lama ketika harga diubah.
-->
