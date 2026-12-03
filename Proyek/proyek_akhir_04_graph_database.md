# Proyek Akhir — Analisis Jaringan Relasi dan Komunitas Berbasis Graph Database

## 1. Ringkasan studi kasus

Sebuah platform komunitas ingin memahami struktur hubungan antaranggota, menemukan kelompok/komunitas, dan menganalisis kedekatan antaranggota. Kelompok membangun prototipe menggunakan graph database, misalnya Neo4j, berdasarkan dataset jaringan sosial publik yang telah dianonimkan oleh penyedia dataset.

**Penyesuaian ruang lingkup:** dataset SNAP yang direkomendasikan terutama menyediakan node dan edge pertemanan/follow. Dataset tersebut tidak selalu menyediakan posting, likes, topik minat, atau riwayat konten. Karena itu, proyek berfokus pada analisis jaringan, common neighbors, centrality, community detection, dan shortest path. Jangan membuat relasi `LIKES`, `POSTED`, atau `INTERESTED_IN` jika tidak tersedia pada sumber.

## 2. Sumber dataset

**Dataset utama: Stanford SNAP — Social Circles / ego-Facebook**

- Katalog dataset SNAP: https://snap.stanford.edu/data/
- Halaman ego-Facebook: https://snap.stanford.edu/data/ego-Facebook.html
- Alternatif jaringan terarah Twitter: https://snap.stanford.edu/data/ego-Twitter.html
- Katalog penjelasan jenis dataset: https://snap-stanford.github.io/datasets/

Dataset ego-Facebook yang dijelaskan SNAP berisi 4.039 node dan 88.234 edge, dengan jaringan pertemanan dan informasi lingkaran/komunitas. File yang tersedia mencakup arsip jaringan dan daftar edge gabungan. Periksa README dan format file pada halaman sumber sebelum impor.

Alternatif ego-Twitter menyediakan jaringan terarah dan informasi circles/ego networks. Perhatikan bahwa struktur serta jumlah node/edge berbeda dari ego-Facebook.

**Lisensi, privasi, dan sitasi:** baca ketentuan penggunaan pada halaman SNAP dan publikasi sumber dataset. Dataset jaringan sosial dapat mengandung informasi relasional meskipun identitas telah dianonimkan. Gunakan hanya untuk analisis akademik sesuai ketentuan sumber; jangan mencoba mengidentifikasi individu.

## 3. Pengguna dan kebutuhan

**Peran:** analis jaringan dan administrator sistem.

Fitur minimum:
1. Mengimpor node dan edge dari dataset SNAP.
2. Menampilkan jumlah node, edge, derajat node, dan komponen jaringan.
3. Menemukan tetangga langsung dan common neighbors dari dua node.
4. Menghitung jalur terpendek antar-node dengan batas kedalaman.
5. Mengidentifikasi komunitas/circles jika file sumber menyediakan informasi tersebut.
6. Menampilkan node dengan degree centrality atau metrik centrality lain.
7. Memvisualisasikan subgraph kecil dan hasil kueri.

## 4. Ketentuan teknis

- Gunakan Neo4j atau graph database setara.
- Gunakan dataset ego-Facebook atau ego-Twitter dari SNAP.
- Jangan membuat node atau relasi sintetis untuk memenuhi target jumlah.
- Buat constraint/indeks untuk identitas node.
- Pertahankan ID node sumber dan simpan properti provenance seperti `source_dataset` dan `source_file`.
- Tentukan apakah relasi dimodelkan sebagai `FRIEND_OF` (tidak terarah secara konseptual) atau `FOLLOWS`/`CONNECTED_TO` sesuai arah dan makna sumber.
- Jika dataset hanya menyediakan edge tanpa atribut, jangan menciptakan properti profil, topik, posting, atau aktivitas.
- Batasi kedalaman traversal dan sediakan penanganan ketika tidak ada jalur.
- Bandingkan hasil kueri graph dengan pendekatan adjacency list atau tabel edge sederhana bila memungkinkan.
- Untuk visualisasi, batasi subgraph agar tetap terbaca.

## 5. Tahapan pengerjaan

1. Pilih satu dataset SNAP dan baca dokumentasi serta format file.
2. Catat jumlah node/edge yang dilaporkan sumber dan statistik hasil impor.
3. Periksa apakah edge terarah atau tidak terarah dan apakah terdapat file circles.
4. Rancang model node/relationship dan kamus properti.
5. Buat skrip impor dengan pemetaan ID sumber ke node.
6. Validasi jumlah node/edge dan beberapa relasi sampel terhadap file sumber.
7. Implementasikan minimal 5 kueri: tetangga, common neighbors, shortest path, degree/centrality, dan komunitas (jika label/algoritma tersedia).
8. Buat visualisasi subgraph kecil.
9. Uji graph terputus, node tanpa relasi, node berderajat tinggi, dan batas kedalaman traversal.
10. Bandingkan satu kueri graph dengan pendekatan tabel edge dan bahas biaya/kemudahan.
11. Dokumentasikan bias, keterbatasan, privasi, dan makna relasi.

## 7. Keluaran wajib
**Laporan berisi : **
- Source code, skrip impor, kueri Cypher (atau setara), dan `README.md`.
- Tautan dataset, sitasi, lisensi, dan file yang digunakan.
- Diagram model graph dan kamus node/relationship.
- Laporan jumlah node/edge sebelum dan sesudah impor.
- Minimal 5 kueri analitik dengan contoh hasil.
- Visualisasi jaringan kecil.
- Penjelasan logika analisis/rekomendasi struktural dan batasannya.

