# Project 2 — Snack Super Saestu Website

Tugas Besar 2 Mata Kuliah **Internet dan Teknologi Web (IF25W0107)**, Tahun Akademik 2026/2027.

- Nama : Rayhan Jhody Ramadhan Juliansah
- NIM : 263040089
- Kelas : B
- Program Studi : Teknik Informatika, Universitas Pasundan
- Live : https://rayhanjhody20-prog.github.io/itw2026_project2_263040089/

## Deskripsi

Website profil dan katalog digital berbasis *multi-page* untuk **Snack Super Saestu** yang bergerak di bidang **kuliner (aneka camilan / makanan ringan)**. Dibangun menggunakan HTML5 semantik dan CSS3 murni (tanpa JavaScript maupun framework CSS) dengan satu stylesheet terpusat (`css/style.css`) dan tata letak responsif (*mobile-first*).

### Struktur Halaman (Multi-Page)

1. **`index.html` (Beranda):** Hero banner usaha, ringkasan keunggulan (produk berkualitas dengan harga terjangkau), produk unggulan Slondok Super asli Magelang, testimoni singkat, dan ajakan kontak (*call-to-action*).
2. **`about.html` (Tentang Kami):** Sejarah berdirinya usaha (berawal dari berwirausaha setelah terkena PHK), visi dan misi, serta profil pengelola.
3. **`catalog.html` (Katalog Produk / Layanan):** Daftar 16 produk camilan beserta harga, deskripsi, dan kategori. Layanan penjualan masih dilakukan secara luring (*offline*).
4. **`gallery.html` (Galeri):** Dokumentasi foto produk, tempat usaha, dan aktivitas penjualan.
5. **`contact.html` (Kontak & Lokasi):** Formulir pemesanan/pertanyaan statis, jam operasional, alamat lengkap, nomor WhatsApp/email, serta peta lokasi statis.

## Desain
• Minimalis dan modern 

### Palet Warna

Palet warna dipilih untuk mencerminkan karakter **Snack Super Saestu** yang **ceria, hangat, dan tepercaya**. Seluruh warna dikelola menggunakan CSS Variables di `:root`.

| Peran | Warna | Dipakai untuk | Alasan |
| :--- | :--- | :--- | :--- |
| Primary | `#174A78` | Header, judul utama, tombol utama, footer | Biru tua memberikan kesan tepercaya dan profesional, serta kontras baik dengan teks putih |
| Accent | `#FFC928` | Badge harga, sorotan teks, tautan aktif, efek hover | Kuning memberikan kesan ceria dan menarik perhatian; kontras kuat terhadap biru primary |
| Background Main | `#FFFDF5` | Latar utama halaman | Putih krem membuat tampilan terasa hangat dan nyaman dibaca |
| Background Alt | `#FFF2C9` | Latar section selang-seling & kotak info | Kuning pucat membedakan antar-section dan tetap selaras dengan warna aksen |
| Surface | `#FFFFFF` | Kartu produk/layanan & formulir | Putih membuat kartu dan formulir tampil lebih menonjol di atas latar krem |
| Text Body | `#343A40` | Teks paragraf & deskripsi katalog | Abu gelap berkontras tinggi sehingga teks panjang mudah dibaca, tidak sekeras hitam murni |

### Tipografi (Google Fonts)

- **Poppins** untuk judul halaman, nama merek, dan harga: bentuknya geometris, tegas, dan modern sehingga judul serta harga mudah terlihat.
- **Nunito Sans** untuk teks paragraf, menu navigasi, dan detail katalog: bersih dan sangat terbaca pada ukuran kecil sehingga nyaman untuk teks yang panjang.

## Kredit Aset

- **Logo & Ikon (`favicon.png`):** [Isi sumber pembuatan logo/favicon, misal: dibuat sendiri / dari banner usaha].
- **Foto Produk & Galeri (`*.webp`):** [Isi: dokumentasi pribadi / sumber foto beserta nama kreatornya].
- **Font:** Google Fonts (Poppins dan Nunito Sans).

## AI Log

| Tanggal | Tool | Untuk apa | Yang saya ambil |
| :--- | :--- | :--- | :--- |
| 2026-12-11 | Gemini | Perancangan konsep arsitektur *multi-page* (5 halaman) dan penyusunan struktur dokumentasi `README.md` Project 2 | Kerangka struktur 5 halaman dan templat README; isi dan topik klien saya tentukan sendiri |
| 2026-12-13 | Claude | Rekomendasi palet warna dan font, serta melengkapi README dengan data usaha | Format tabel palet dan penulisan deskripsi; pilihan akhir warna, font, dan isi usaha saya tentukan sendiri |

## Bonus yang Diklaim

- [Isi jika sudah diterapkan di `css/style.css`, beserta nomor barisnya]