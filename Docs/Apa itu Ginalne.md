---
    status: release
    title: "Apa itu Ginalne?"
    description: "Ginalne adalah platform komunitas tempat developer menerbitkan karya digital dan pendukungnya berlangganan, membeli, serta mengikuti perkembangannya."
    pageDecoration:
      tree:
        priority: 99
---

# Apa itu Ginalne?

>**note** Baru pertama kali di sini? Baca halaman ini untuk gambaran umum, lalu lanjutkan ke [[Docs/Memulai]].

Ginalne adalah platform komunitas untuk developer, aktivis, dan kreator produk serta proyek digital. Semboyannya "Limitless Imagination, Empowering Creativity".

Setiap karya diterbitkan sebagai [[Docs/Pro/Apa itu Pro|Pro]]. Satu halaman Pro memuat penjelasan karya, kabar terbaru, rating, percakapan langsung, dan hal yang dapat dibeli, sehingga pendukung tidak perlu berpindah tempat.

## Mengapa Menggunakan Ginalne?

- **Satu tempat untuk karya dan pendukungnya.** Developer bercerita, pendukung mengikuti dan memberi tanggapan di halaman yang sama.
- **Pembelian yang rapi.** Semua yang Anda beli tersimpan di [[Docs/Inventory/Apa itu Inventory|Inventory]] dan baru berjalan ketika Anda mulai memakainya.
- **Bisa dibagikan.** Item tertentu dapat dipakai bersama orang lain, cukup dengan username atau email mereka.
- **Satu akun untuk semua.** Akun Ginalne yang sama dipakai untuk masuk ke aplikasi lain seperti Phoenix, Raven, Griffin, dan Garuda.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[Docs/Pro/Apa itu Pro|Pro]] | Halaman untuk sebuah proyek, program, atau produk. |
| [[Docs/Pro/Berlangganan Pro|Subscription]] | Pilihan berlangganan pada sebuah Pro, gratis maupun berbayar. |
| [[Docs/Inventory/Menggunakan Item|Item]] | Hal yang dapat dibeli dan dipakai, misalnya paket akses sebuah aplikasi. |
| [[Docs/Inventory/Apa itu Inventory|Inventory]] | Tempat item milik Anda disimpan, dipakai, dan diperpanjang. |
| [[Docs/Developer/Pengenalan|Developer studio]] | Area untuk membuat Pro, menjual item, dan melihat statistik. |

## Cara Kerja

```mermaid
flowchart TB
  DEV["Developer"] -->|"&nbsp;menerbitkan&nbsp;"| PRO["Pro"]
  PRO -->|"&nbsp;menawarkan&nbsp;"| SUBS["Subscription"]
  PRO -->|"&nbsp;menjual&nbsp;"| ITEM["Item"]
  SUBS -.->|"&nbsp;dapat berisi&nbsp;"| ITEM
  USER["Pendukung"] -->|"&nbsp;berlangganan&nbsp;"| SUBS
  USER -->|"&nbsp;membeli&nbsp;"| ITEM
  ITEM -->|"&nbsp;tersimpan di&nbsp;"| INV["Inventory"]
```

1. Developer membuat Pro dan menentukan apa yang ditawarkan.
2. Pendukung berlangganan atau membeli lewat halaman Pro.
3. Item yang dibeli masuk ke Inventory dalam keadaan belum dipakai.
4. Pendukung memakai item tersebut dan, bila perlu, mengajak orang lain untuk ikut memakainya.

## Siapa yang Menggunakan Ginalne?

| Peran | Yang dilakukan |
| --- | --- |
| Pendukung | Berlangganan, membeli, memberi rating, dan mengikuti kabar Pro. |
| Developer | Membuat dan mengelola Pro, Subscription, serta Item. |
| Admin Pro | Membantu developer mengelola Pro sesuai peran yang diberikan. |

Satu akun dapat menjalankan ketiganya sekaligus.

## Batasan dan Catatan

- Ginalne mempertemukan developer dan pendukung, tetapi tidak menjamin keberhasilan sebuah proyek. Pelajari Pro sebelum membeli.
- Anda harus berusia minimal 18 tahun, atau usia dewasa menurut hukum setempat, untuk melakukan transaksi keuangan.
- Aturan lengkapnya ada di [[Legal/TNC|Terms & Conditions]] dan [[Legal/Refund|Refund & Dispute Policy]].

## TL:DR

- Ginalne adalah tempat developer menerbitkan karya dan pendukung mengikutinya.
- Setiap karya memiliki halaman sendiri yang disebut [[Docs/Pro/Apa itu Pro|Pro]].
- Anda dapat berlangganan atau membeli item, lalu memakainya dari [[Docs/Inventory/Apa itu Inventory|Inventory]].
- Siapa pun dapat menjadi developer lewat [[Docs/Developer/Pengenalan|Developer studio]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Apakah membuat akun dipungut biaya?**
> Tidak. Anda dapat membuat akun dan berlangganan Basic tanpa biaya.
> **Apakah saya harus menjadi developer?**
> Tidak. Anda dapat memakai Ginalne hanya untuk mengikuti dan mendukung Pro milik orang lain.
> **Apakah saya bisa melihat Pro tanpa akun?**
> Bisa. Halaman Pro dapat dibuka siapa saja. Akun dibutuhkan ketika Anda ingin berlangganan, membeli, atau memberi rating.

<!--
  * [TODO] Pastikan daftar aplikasi yang memakai akun Ginalne (Phoenix, Raven, Griffin, Garuda) sudah sesuai dengan yang tersedia untuk umum.
  * [TODO] Dokumen legal menyebut pendanaan (*funding*) sebuah Pro. Fitur itu belum terlihat di aplikasi, sehingga tidak ditulis di sini. Tambahkan bila sudah tersedia.
-->
