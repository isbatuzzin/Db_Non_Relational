# Proyek Akhir — Analitik Telemetri Perangkat Berbasis Wide-Column Database

## 1. Ringkasan studi kasus

Sistem pemantauan gedung mengumpulkan pengukuran lingkungan dari sejumlah perangkat IoT. Operator perlu membaca data berdasarkan perangkat dan waktu, menampilkan kondisi terbaru, serta menelusuri riwayat pengukuran. Kelompok membangun prototipe menggunakan wide-column/column-family database, misalnya Apache Cassandra.

**Prinsip data:** seluruh pengukuran harus diambil dari dataset sensor publik. Mahasiswa tidak boleh membuat 100 perangkat atau 100.000 baris telemetri sintetis. Jika dataset memiliki skala lebih kecil, gunakan ukuran aslinya dan sesuaikan evaluasi.

## 2. Sumber dataset

**Dataset utama: Multi-sensor, Multi-device Smart Building Indoor Environmental Dataset**

- Repositori data resmi University of Bristol: https://data.bris.ac.uk/data/dataset/fwlmb11wni392kodtyljkw4n2
- Artikel deskripsi dataset: https://doi.org/10.1016/j.dib.2023.109392
- Ringkasan artikel open access: https://pmc.ncbi.nlm.nih.gov/articles/PMC10375552/
- Format: CSV yang diarsipkan per berkas/periode.
- Cakupan yang dijelaskan artikel: pengukuran dari 8 perangkat IoT di beberapa lokasi laboratorium, dikumpulkan berkala setiap 10 detik selama sekitar enam bulan (Februari–September 2022).
- Parameter yang dilaporkan mencakup suhu, kelembapan, tekanan, gas, intensitas cahaya, akselerometer, indikator kualitas pengukuran, dan RSSI.

Baca README pada repositori untuk memahami nama berkas, struktur folder, satuan, identitas perangkat, dan arti setiap kolom. Jangan mengasumsikan semua parameter tersedia pada setiap perangkat atau setiap berkas.

**Alternatif dataset yang lebih ringan:** UCI Appliances Energy Prediction  
https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction

Dataset UCI berisi 19.735 observasi time-series dengan pengukuran suhu dan kelembapan beberapa area pada interval 10 menit selama sekitar 4,5 bulan. Dataset ini lebih mudah diunduh, tetapi bukan pengganti yang identik: identitas perangkat tidak sama dengan dataset multi-device Bristol. Jika menggunakan alternatif ini, modelkan setiap kanal pengukuran (misalnya T1/RH_1) sebagai sumber pengukuran logis dan jelaskan batasannya.

**Lisensi dan atribusi:** artikel dataset Bristol menyatakan data tersedia melalui repositori resmi dan diterbitkan dengan lisensi Creative Commons. Periksa halaman repositori untuk ketentuan lisensi data yang berlaku. Dataset UCI Appliances Energy Prediction mencantumkan CC BY 4.0. Cantumkan sitasi dan tanggal akses.

## 3. Pengguna dan kebutuhan

**Peran:** operator, analis, dan layanan ingest.

Fitur minimum:
1. Mengimpor pengukuran sensor dari dataset publik.
2. Menampilkan data terbaru per perangkat atau kanal sensor.
3. Mengambil riwayat satu perangkat/kanal dalam rentang waktu.
4. Menampilkan pengukuran berdasarkan jenis parameter, jika tersedia.
5. Membuat ringkasan harian per perangkat/kanal berdasarkan data sumber.
6. Menampilkan nilai hilang, kualitas pengukuran, atau RSSI jika kolom tersedia.
7. Mengukur throughput ingest dan waktu baca menggunakan data hasil impor.

## 5. Ketentuan teknis

- Gunakan Apache Cassandra atau wide-column database setara.
- Rancang minimal 3 tabel untuk pola akses berbeda, misalnya:
  - `latest_by_device` — pembacaan nilai terakhir per perangkat.
  - `history_by_device_day` — riwayat perangkat/kanal per hari.
  - `measurements_by_metric_day` — pembacaan berdasarkan jenis parameter dan hari, jika pola ini memang diperlukan.
- Tentukan partition key dan clustering key berdasarkan kueri yang ditargetkan.
- Jelaskan strategi mencegah partisi terlalu besar, misalnya pembagian berdasarkan hari atau rentang waktu.
- Hindari kueri yang memerlukan pemindaian seluruh tabel atau `ALLOW FILTERING` sebagai solusi utama.
- Gunakan timestamp dan zona waktu secara konsisten; dokumentasikan zona waktu sumber (atau nyatakan jika sumber menggunakan UTC/tidak menyebutkannya).
- Pertahankan nilai pengukuran asli dan satuannya. Jangan mengubah satuan tanpa mendokumentasikannya.
- Jika ID perangkat tidak tersedia pada alternatif dataset, jangan mengarang ID perangkat fisik; gunakan identitas kanal/seri yang dijelaskan sebagai pemetaan analitis.
- Terapkan kebijakan retensi hanya sebagai eksperimen desain dan jelaskan bahwa TTL bukan atribut yang berasal dari dataset.
- Gunakan seluruh dataset jika memungkinkan. Jika memilih subset, catat berkas dan periode yang dipakai.

## 6. Tahapan pengerjaan

1. Unduh data dari repositori resmi dan baca README/dokumentasi.
2. Inventarisasi berkas, perangkat/kanal, parameter, timestamp, satuan, dan nilai hilang.
3. Tentukan pola kueri operator.
4. Rancang tabel dari pola kueri; dokumentasikan partition key dan clustering key.
5. Buat keyspace/tabel dan skrip impor dari CSV.
6. Validasi jumlah baris, rentang waktu, dan beberapa nilai sampel terhadap sumber.
7. Implementasikan pembacaan data terbaru, riwayat rentang waktu, dan ringkasan harian.
8. Uji rentang waktu pendek/panjang, perangkat/kanal dengan data jarang, dan timestamp duplikat.
9. Ukur laju tulis dan waktu baca pada beberapa ukuran subset dari dataset yang sama.
10. Evaluasi ukuran partisi, retensi, replikasi, dan keterbatasan agregasi.

## 7. Keluaran wajib
**Dokumen Laporan berupa:**
- Source code, skrip CQL, skrip impor, dan `README.md`.
- Tautan sumber data, sitasi, lisensi, dan deskripsi versi/berkas yang dipakai.
- Diagram alur ingest dan model tabel.
- Matriks pola kueri → tabel yang melayani kueri.
- Penjelasan partition key, clustering key, dan strategi retensi.
- Laporan validasi jumlah baris dan rentang waktu.
- Hasil pengujian performa dan keterbatasan.
