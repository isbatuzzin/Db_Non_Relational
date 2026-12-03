# Proyek Akhir — Analisis Sesi dan Keranjang Belanja Berbasis Key-Value Store

## 1. Ringkasan studi kasus

Toko daring merekam aktivitas pengunjung seperti melihat produk, menambahkan produk ke keranjang, menghapus produk dari keranjang, dan membeli produk. Kelompok membangun prototipe menggunakan key-value store (Redis atau setara) untuk menyimpan status sesi dan keranjang hasil rekonstruksi dari event e-commerce publik.

**Prinsip data:** event, pengguna, produk, harga, dan waktu harus berasal dari dataset sumber. Mahasiswa boleh merekonstruksi keadaan keranjang dengan memutar urutan event, tetapi tidak boleh membuat event transaksi fiktif.

## 2. Sumber dataset

**Dataset utama: eCommerce Events History in Cosmetics Shop (REES46)**

- Halaman Kaggle: https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop
- Sumber penyedia dataset: https://data.rees46.com/
- Dokumentasi struktur kolom: https://github.com/nemusa/ecommerce-pipeline/blob/main/docs/dataset.md
- Format: CSV bulanan.
- Periode yang dijelaskan pada dataset kosmetik: Oktober 2019–Februari 2020.
- Kolom utama: `event_time`, `event_type`, `product_id`, `category_id`, `category_code`, `brand`, `price`, `user_id`, `user_session`.
- Jenis event yang dapat dijumpai: `view`, `cart`, `remove_from_cart`, dan `purchase`.

Dataset berukuran besar. Untuk praktikum, pilih satu berkas bulan atau subset baris berdasarkan rentang waktu yang jelas. Catat nama berkas, rentang tanggal, jumlah baris sebelum/sesudah pemilihan, dan alasan pemilihan. Jangan menggabungkan bulan tanpa mencatat sumber setiap baris.

**Lisensi dan atribusi:** periksa ketentuan penggunaan pada halaman Kaggle dan REES46 sebelum mengunduh/mendistribusikan ulang. Cantumkan sumber, nama dataset, penyedia, URL, tanggal akses, dan ketentuan lisensi yang berlaku. Jangan menganggap dataset bebas lisensi hanya karena dapat diunduh.

## 3. Pengguna dan kebutuhan

**Peran:** pelanggan simulasi, layanan aplikasi, dan administrator toko.

Fitur minimum:
1. Mengimpor event e-commerce dari dataset publik.
2. Mengelompokkan event berdasarkan `user_session` dan `user_id`.
3. Merekonstruksi isi keranjang dari event `cart` dan `remove_from_cart` sesuai urutan `event_time`.
4. Menampilkan sesi, produk yang pernah dilihat, isi keranjang hasil rekonstruksi, dan event pembelian.
5. Menghitung nilai keranjang berdasarkan `price` dan produk yang masih berada di keranjang, jika informasi event memadai.
6. Mengidentifikasi sesi yang berakhir tanpa event `purchase` sebagai **indikasi sesi tanpa pembelian**, bukan bukti pasti keranjang ditinggalkan.
7. Menyimpan state sesi/keranjang dalam Redis dengan TTL yang ditentukan sebagai parameter aplikasi.
8. Menyajikan analisis jumlah sesi, event, produk yang sering masuk keranjang, dan rasio sesi dengan event pembelian.

**Fitur yang dihapus karena tidak tersedia pada sumber:** kode promo, batas penggunaan kupon, kredensial/login, percobaan login, dan alamat IP. Fitur tersebut tidak boleh diisi dengan data rekaan. TTL boleh ditentukan sebagai konfigurasi eksperimen karena merupakan kebijakan cache, bukan atribut transaksi yang diklaim berasal dari dataset.

## 4. Ketentuan teknis

- Gunakan Redis atau key-value store setara.
- Rancang konvensi key yang konsisten, misalnya `session:<user_session>` dan `cart:<user_session>`.
- Pilih tipe data Redis yang sesuai (hash, set, sorted set, list, atau struktur lain) dan jelaskan alasannya.
- Simpan identitas event sumber agar state hasil rekonstruksi dapat ditelusuri.
- Urutkan event berdasarkan `event_time`; tangani event yang memiliki timestamp sama secara konsisten.
- Jelaskan keterbatasan jika dataset tidak merekam kuantitas eksplisit atau perubahan jumlah item secara lengkap.
- Terapkan TTL pada state sesi/keranjang dan jelaskan bahwa TTL adalah parameter simulasi.
- Pastikan replay event yang sama tidak menggandakan item secara keliru; bahas idempotensi.
- Jangan menyimpan kredensial atau data pembayaran nyata.
- Gunakan subset dataset yang cukup untuk pengujian dan laporkan ukuran serta batasannya.

## 5. Tahapan pengerjaan

1. Unduh berkas dataset dan dokumentasikan sumber serta lisensinya.
2. Periksa skema, nilai kosong, event type, rentang waktu, dan jumlah pengguna/sesi.
3. Pilih rentang data yang dapat diproses oleh perangkat kelompok.
4. Rancang key, struktur value, dan aturan TTL.
5. Buat pipeline impor event ke Redis atau penyimpanan staging.
6. Implementasikan replay event untuk membangun state sesi dan keranjang.
7. Implementasikan pembacaan sesi, isi keranjang, ringkasan aktivitas, dan invalidasi TTL.
8. Uji event berulang, event tidak berurutan, sesi tanpa pembelian, dan key kedaluwarsa.
9. Jalankan uji beban sederhana dengan beberapa tingkat konkurensi.
10. Bandingkan hasil pembacaan state Redis dengan hasil rekonstruksi dari data sumber.
11. Dokumentasikan keterbatasan, strategi pemulihan, dan data yang sebaiknya disimpan permanen di database utama.

## 7. Keluaran wajib
**Dokumen Laporan berisi :**
- Source code dan `README.md`.
- Tautan sumber dataset, informasi berkas/bulan, lisensi, dan atribusi.
- Skrip unduh (jika diizinkan), pemeriksaan, dan impor event.
- Diagram alur event → rekonstruksi state → Redis → pembacaan.
- Tabel pola key, tipe value, TTL, dan alasan desain.
- Minimal 5 skenario uji berbasis event sumber.
- Hasil uji fungsional dan uji beban (latensi, throughput, error).
- Perbandingan state Redis dengan hasil perhitungan dari event sumber.

