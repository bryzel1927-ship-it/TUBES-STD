LAPORAN TUGAS BESAR STRUKTUR DATA

TAHAP 1 - KONSULTASI DOKTER DAN PASIEN (TOPIK 12)

Mata Kuliah: Struktur Data

Topik: 12 - Konsultasi Dokter dan Pasien (MLL-02)

Anggota Kelompok:

1. Thania Brova Sastaviana
2. Febrian Chandra Anisah Putra

---

1. LATAR BELAKANG

Pelayanan kesehatan merupakan salah satu bidang yang membutuhkan pengelolaan informasi secara terstruktur, terutama dalam mengelola data dokter, pasien, dan riwayat konsultasi. Dalam suatu klinik, setiap dokter memiliki identitas, spesialisasi, dan jadwal praktik yang berbeda. Di sisi lain, pasien memiliki identitas serta riwayat konsultasi yang perlu dikelola dengan baik.

Apabila pengelolaan data tersebut tidak dilakukan secara terorganisasi, proses pencarian informasi pasien, pengelolaan hubungan antara dokter dan pasien, serta pencatatan riwayat konsultasi dapat menjadi kurang efisien.

Berdasarkan permasalahan tersebut, kelompok kami memilih topik Konsultasi Dokter dan Pasien sebagai tugas besar mata kuliah Struktur Data. Proyek ini dirancang untuk menerapkan konsep Multi Linked List (MLL-02) dan Binary Search Tree (BST) dalam pengelolaan data konsultasi dokter dan pasien.

Melalui penerapan kedua struktur data tersebut, diharapkan program dapat membantu pengelolaan data secara terstruktur serta mendukung proses pencarian dan pengolahan informasi konsultasi.

2. ANALISIS MASALAH

Berdasarkan gambaran sistem konsultasi dokter dan pasien, terdapat beberapa permasalahan yang perlu diperhatikan dalam pengembangan program.

2.1 Pengelolaan Data Dokter

Setiap dokter memiliki informasi berupa ID dokter, nama, spesialisasi, dan hari praktik. Data tersebut perlu dikelola agar dapat ditambahkan, dicari, ditampilkan, dan dihapus sesuai kebutuhan sistem.

2.2 Pengelolaan Data Pasien

Setiap pasien memiliki nomor rekam medis, nama, dan usia. Data pasien perlu disimpan secara terstruktur agar dapat dikenali dan ditemukan kembali ketika dibutuhkan.

2.3 Hubungan Dokter dan Pasien

Dalam proses konsultasi, terdapat hubungan antara dokter dan pasien. Sistem perlu mampu mengelola hubungan tersebut sehingga informasi konsultasi dapat dikaitkan dengan dokter dan pasien yang bersangkutan.

2.4 Pengelolaan Riwayat Konsultasi

Setiap konsultasi memiliki informasi berupa tanggal, keluhan, dan biaya. Riwayat konsultasi perlu dikelola agar dapat ditampilkan kembali berdasarkan pasien maupun dokter.

2.5 Proses Pencarian dan Pengolahan Data

Sistem membutuhkan mekanisme pencarian data pasien berdasarkan nomor rekam medis serta pengolahan informasi untuk mengetahui jumlah konsultasi dan total pendapatan setiap dokter.

Dengan demikian, diperlukan struktur data yang dapat mengelola hubungan antardata sekaligus mendukung proses pencarian dan pengolahan informasi.

3. PERENCANAAN SOLUSI

Untuk mengatasi permasalahan tersebut, kelompok kami merencanakan pengembangan program menggunakan bahasa pemrograman C++ dengan menerapkan Multi Linked List (MLL-02) dan Binary Search Tree (BST).

3.1 Penerapan Multi Linked List (MLL-02)

Multi Linked List direncanakan sebagai struktur data utama untuk mengelola hubungan antara dokter, pasien, dan konsultasi.

Rancangan data meliputi:

- Parent: Dokter, yang menyimpan ID dokter, nama, spesialisasi, dan hari praktik.
- Child: Pasien, yang menyimpan nomor rekam medis, nama, dan usia.
- Relasi: Konsultasi, yang menyimpan tanggal konsultasi, keluhan, dan biaya.

Struktur ini direncanakan untuk mendukung pengelolaan data dokter, pasien, serta hubungan konsultasi di antara keduanya.

3.2 Penerapan Binary Search Tree (BST)

Binary Search Tree direncanakan untuk membantu proses pencarian data pasien berdasarkan nomor rekam medis.

Data pasien akan digunakan sebagai data yang diorganisasikan dalam BST sehingga proses pencarian dapat dilakukan berdasarkan nilai kunci yang telah ditentukan.

3.3 Rencana Fungsionalitas Program

Program direncanakan memiliki beberapa fungsionalitas khusus, yaitu:

1. Mendaftarkan konsultasi dengan melakukan pengecekan hari praktik dokter.
2. Menampilkan riwayat konsultasi seorang pasien melalui BST.
3. Menampilkan dokter dengan jumlah konsultasi terbanyak per spesialisasi.
4. Menghitung total pendapatan klinik per dokter.

3.4 Rencana Pengembangan

Tahapan pengembangan program direncanakan sebagai berikut:

1. Merancang struktur node dan hubungan pointer pada MLL-02.
2. Merancang struktur node Binary Search Tree.
3. Membuat operasi dasar untuk pengelolaan data dokter dan pasien.
4. Membuat operasi dasar BST untuk pengelolaan dan pencarian data pasien.
5. Mengintegrasikan MLL-02 dan BST.
6. Mengimplementasikan fungsionalitas khusus sesuai kebutuhan topik.
7. Melakukan pengujian terhadap setiap fungsi program.

3.5 Hasil yang Diharapkan

Melalui pengembangan program ini, diharapkan terbentuk sistem konsultasi dokter dan pasien berbasis console yang mampu mengelola data dokter, pasien, serta riwayat konsultasi dengan menerapkan konsep Multi Linked List dan Binary Search Tree sesuai ketentuan tugas besar.