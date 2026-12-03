# Proyek Akhir — Sistem Pengelolaan Layanan dan Tiket Bantuan Berbasis Document Database

## 1. Ringkasan studi kasus

Sebuah perusahaan layanan digital menerima pertanyaan, keluhan, dan permintaan bantuan. Setiap tiket dapat memiliki kategori, prioritas, kanal, bahasa, dan isi pesan yang berbeda. Kelompok membangun prototipe pengelolaan tiket menggunakan document database (MongoDB atau setara), dengan memanfaatkan dataset tiket bantuan publik.

**Prinsip data:** seluruh isi tiket harus berasal dari dataset publik yang ditautkan di bawah. Mahasiswa tidak boleh membuat ratusan tiket fiktif untuk memenuhi jumlah data. Transformasi struktur CSV menjadi dokumen JSON diperbolehkan selama nilai sumber tidak direkayasa.

## 2. Sumber dataset

**Dataset utama: Customer IT Support — Multilingual Customer Support Tickets**

- Halaman dataset Kaggle: https://www.kaggle.com/datasets/tobiasbueck/multilingual-customer-support-tickets
- Versi dataset yang dirujuk: https://www.kaggle.com/datasets/tobiasbueck/multilingual-customer-support-tickets/versions/10
- Alternatif akses berkas: https://huggingface.co/datasets/Tobi-Bueck/customer-support-tickets
- Format: CSV.
- Isi yang dilaporkan sumber: tiket/pesan dukungan dalam beberapa bahasa, termasuk subjek, isi pesan, jawaban agen, jenis/antrean, prioritas, bahasa, dan tag.
- Salah satu dokumentasi dataset menyebutkan 28.587 baris pada versi 10. Periksa kembali jumlah dan nama kolom pada berkas yang benar-benar diunduh.

**Lisensi dan atribusi:** dokumentasi repositori yang merujuk versi Kaggle menyatakan CC BY 4.0. Mahasiswa wajib memeriksa kembali lisensi dan ketentuan pada halaman sumber saat mengunduh, mencantumkan nama pembuat, judul dataset, URL, versi/tanggal akses, serta lisensinya pada README. Jangan menganggap salinan pada platform lain memiliki lisensi identik; salah satu mirror Hugging Face menampilkan CC BY-NC 4.0.

## 3. Pengguna dan kebutuhan

**Peran:** petugas layanan dan administrator.

Fitur minimum:
1. Mengimpor seluruh atau subset yang dapat dipertanggungjawabkan dari dataset tiket publik.
2. Menyimpan setiap tiket sebagai dokumen dengan identitas sumber yang stabil.
3. Menampilkan isi tiket dan jawaban/solusi jika kolom tersebut tersedia.
4. Mencari tiket berdasarkan atribut yang benar-benar tersedia, misalnya jenis, antrean, prioritas, bahasa, atau tag.
5. Menampilkan ringkasan jumlah tiket per jenis/prioritas/bahasa dan distribusi tag.
6. Menyediakan validasi field wajib dan penanganan nilai kosong.
7. Menyediakan ekspor atau laporan hasil kueri.

**Penyesuaian terhadap data sumber:** jangan mengasumsikan dataset menyediakan status alur `open → assigned → in_progress → resolved → closed`, identitas pelanggan, komentar berulang, lampiran, atau waktu penyelesaian jika kolom tersebut tidak ada. Fitur alur status dan percakapan multi-komentar tidak menjadi kewajiban kecuali ditemukan pada dataset yang dipilih dan dapat dibuktikan.

## 4. Ketentuan teknis

- Gunakan MongoDB atau document database setara.
- Impor data dari CSV sumber; jangan mengganti data dengan data sintetis.
- Setiap dokumen harus menyimpan `source_dataset`, `source_row_id` (atau nomor baris yang stabil), dan metadata impor.
- Buat dokumen JSON yang mempertahankan kolom asli. Pengelompokan tag ke array atau pembentukan subdokumen diperbolehkan sebagai transformasi struktur, bukan penciptaan nilai baru.
- Terapkan validasi minimal untuk field yang memang wajib dan tersedia.
- Buat indeks untuk kueri yang sering digunakan; jelaskan alasan pemilihannya.
- Tangani nilai kosong, duplikasi, encoding, dan variasi bahasa secara eksplisit.
- Hindari menyimpan informasi pribadi jika ditemukan. Hapus atau samarkan nama, alamat email, nomor telepon, atau identitas lain sebelum data dipakai/dipublikasikan. Jangan mengunggah data mentah yang berisi informasi pribadi ke repositori publik.
- Gunakan semua baris atau jelaskan alasan teknis pemilihan subset. Laporkan jumlah baris sumber, jumlah dokumen berhasil diimpor, baris gagal, dan duplikasi.

## 5. Tahapan pengerjaan

1. Unduh dataset dari tautan utama dan catat versi, tanggal akses, lisensi, serta atribusi.
2. Periksa struktur CSV: jumlah baris, nama kolom, tipe data, nilai kosong, duplikasi, dan potensi informasi pribadi.
3. Tentukan skema dokumen berdasarkan kolom yang benar-benar tersedia.
4. Buat keputusan embedded/reference dan jelaskan manfaat serta konsekuensinya.
5. Implementasikan proses impor CSV ke MongoDB dengan pencatatan kesalahan.
6. Implementasikan CRUD, filter, indeks, dan agregasi.
7. Uji pencarian berdasarkan beberapa kombinasi field dan variasi nilai kosong.
8. Bandingkan minimal dua desain dokumen atau konfigurasi indeks menggunakan dataset yang sama.
9. Dokumentasikan kualitas data, privasi, keterbatasan dataset, dan hasil pengukuran.

## 6. Keluaran wajib
**Lapoan berupa dokumen berisi :**
- Source code aplikasi dan `README.md`.
- Tautan dataset, informasi lisensi, atribusi, versi, dan langkah pengunduhan.
- Skrip pemeriksaan, pembersihan, dan impor data.
- Diagram model dokumen dan minimal 5 contoh dokumen yang diambil dari baris dataset (nilai sensitif disamarkan).
- Daftar endpoint atau rancangan layar.
- Minimal 4 kueri agregasi yang relevan dengan kolom sumber.
- Hasil pengujian dan tabel pengukuran kueri.
- Laporan keputusan embedded/reference, indeks, validasi, dan batasan.
