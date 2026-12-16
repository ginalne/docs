---
    status: release
    title: "Apa itu Pro?"
    description: "Pro adalah halaman untuk sebuah proyek, program, atau produk di Ginalne, tempat pendukung mengikuti, berlangganan, dan membeli."
    pageDecoration:
      tree:
        priority: 100
---

# Apa itu Pro?

>**note** Pro adalah inti dari Ginalne. Hampir semua hal lain, seperti Subscription, Item, postingan, dan rating, terhubung dengan sebuah Pro.

Pro adalah halaman yang mewakili sebuah proyek, produk, program, atau profesi. Developer membuatnya untuk memperkenalkan karya, dan pendukung memakainya untuk mengikuti serta membeli yang ditawarkan.

Setiap Pro memiliki alamat sendiri sesuai tag-nya, misalnya `www.ginalne.com/contoh`, sehingga mudah dibagikan di luar Ginalne.

## Mengapa Menggunakan Pro?

- **Satu alamat untuk semua hal.** Penjelasan, kabar, rating, dan penawaran ada di satu halaman.
- **Pendukung tetap terhubung.** Pelanggan menerima pemberitahuan ketika ada postingan baru.
- **Siap berjualan.** Subscription dan Item yang dihubungkan langsung tampil di Shop.
- **Dapat dikelola bersama.** Developer dapat mengundang admin dengan peran yang berbeda.

## Konsep Utama

| Istilah | Penjelasan |
| --- | --- |
| [[#Jenis Pro|Type]] | Jenis karya yang diwakili Pro. |
| [[#Status dan Keterlihatan|Status]] | Tahap perkembangan karya saat ini. |
| [[Docs/Pro/Halaman Pro|Halaman Pro]] | Tampilan Pro yang dilihat semua orang. |
| [[Docs/Pro/Berlangganan Pro|Subscription]] | Cara mengikuti dan mendukung sebuah Pro. |
| [[Docs/Developer/Mengonfigurasi Pro|Configuration]] | Pengaturan Pro untuk developer. |

## Jenis Pro

Tersedia sembilan jenis: [[^value|Game]], [[^value|Course]], [[^value|Education]], [[^value|Shop]], [[^value|Health]], [[^value|Website]], [[^value|SaaS]], [[^value|Event]], dan [[^value|Community]]. Jenis menentukan pilihan status yang tersedia.

## Status dan Keterlihatan

Status memberi tahu pendukung sampai di mana sebuah karya. Pilihannya mengikuti jenis Pro, misalnya [[^value|In Development]] untuk Game atau [[^value|Open Register]] untuk Course.

- Pro berstatus [[^value|Draft]] tidak diterbitkan saat dibuat.
- Pro dengan status lain langsung diterbitkan dan dapat muncul di beranda.
- Pengaturan [[^field|Public]] menentukan apakah Pro tampil di daftar, pencarian, dan rekomendasi. Orang yang memiliki tautannya tetap dapat membuka halamannya.

## Contoh Penggunaan

**Meluncurkan aplikasi kasir untuk usaha kecil**

Sebuah tim kecil mengembangkan aplikasi kasir dan ingin mengumpulkan pengguna pertama sebelum aplikasinya selesai.

| Langkah | Yang digunakan | Hasil |
| --- | --- | --- |
| Memperkenalkan aplikasi | Pro berjenis [[^value|SaaS]] | Calon pengguna memahami manfaatnya dari satu halaman. |
| Mengabarkan perkembangan | Postingan di halaman Pro | Pelanggan menerima pemberitahuan setiap ada kabar. |
| Menjual paket | [[Docs/Developer/Penjualan/Membuat Subscription|Subscription]] berisi Item | Pembeli langsung mendapat akses lewat Inventory. |
| Mengumpulkan tanggapan | Rating dan percakapan langsung | Tim tahu apa yang perlu diperbaiki. |

Tim tidak perlu membangun situs, sistem pembayaran, dan daftar pelanggan secara terpisah.

## Praktik Terbaik

- **Pilih tag yang singkat dan mudah diingat**, karena tag menjadi alamat Pro.
- **Jujur soal status.** Pendukung lebih percaya pada Pro yang perkembangannya jelas.
- **Kirim kabar secara rutin**, agar pelanggan tahu karyanya masih berjalan.

## Batasan dan Catatan

- Membuat Pro membutuhkan [[Docs/Akun/Data Pribadi dan Verifikasi Telepon#Memverifikasi Nomor Telepon|nomor telepon yang terverifikasi]].
- Dua Pro tidak dapat memakai tag yang sama.
- Developer bertanggung jawab atas isi Pro sesuai [[Legal/Developer|Developer & Pro Guidelines]].

## TL:DR

- Pro adalah halaman untuk sebuah karya di Ginalne.
- Pendukung memakainya untuk mengikuti, [[Docs/Pro/Berlangganan Pro|berlangganan]], dan membeli.
- [[^value|Draft]] dan [[^field|Public]] mengatur apakah Pro terlihat di Ginalne.
- Buat Pro pertama Anda lewat [[Docs/Developer/Membuat Pro]].

## FAQ : Pertanyaan yang Sering Diajukan

> **faq**
> **Apa kepanjangan Pro?**
> Pro mewakili *projects*, *products*, *professionals*, dan *programs*.
> **Apakah saya harus membayar untuk membuat Pro?**
> Tidak ada biaya yang diminta saat membuat Pro.
> **Bolehkah saya memiliki lebih dari satu Pro?**
> Boleh. Anda juga dapat mengelompokkannya dalam satu Label.

<!--
  * [TODO] Konfirmasi apakah jumlah Pro per akun dibatasi.
  * [TODO] Contoh aplikasi kasir hanyalah penamaan generik. Ganti bila ada contoh nyata yang boleh ditampilkan.
-->
