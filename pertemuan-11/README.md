# pertemuan-11
## A. Memastikan Pekerjaan P10 Siap Digunakan

### 1. Tujuan Pengerjaan

Tahap A bertujuan untuk memastikan bahwa aplikasi rental mobil yang telah dibuat pada Pertemuan 10 (P10) sudah siap digunakan sebagai dasar pengembangan pada Pertemuan 11 (P11).

Pada tahap ini dilakukan pemeriksaan terhadap struktur proyek, konfigurasi aplikasi, koneksi database, serta fitur-fitur yang telah dibuat sebelumnya. Pemeriksaan ini penting agar penambahan fitur Serah Terima Kendaraan pada P11 dapat dilakukan tanpa mengganggu fungsi aplikasi yang sudah tersedia.

### 2. Deskripsi Pengerjaan

Pada tahap persiapan ini, proyek aplikasi rental mobil dari P10 digunakan kembali sebagai proyek utama. Proyek tersebut ditempatkan pada workspace utama agar dapat dilanjutkan pengembangannya melalui Visual Studio Code.

Selanjutnya, lingkungan pengembangan disiapkan menggunakan Laragon dengan memastikan layanan Apache dan MySQL dapat dijalankan. Konfigurasi aplikasi, khususnya pengaturan base URL dan koneksi database, juga perlu diperiksa agar aplikasi dapat terhubung dengan database yang digunakan.

Selain itu, dilakukan pemeriksaan terhadap database melalui phpMyAdmin untuk memastikan tabel-tabel yang dibutuhkan oleh aplikasi tersedia dan dapat diakses.

### 3. Langkah-Langkah Pengerjaan

1. Mengambil folder proyek aplikasi rental mobil dari hasil pengerjaan P10.
2. Menyalin folder proyek tersebut ke dalam workspace utama dengan nama dpwl-nim.
3. Membuka proyek menggunakan Visual Studio Code.
4. Menjalankan Laragon dan memastikan layanan Apache serta MySQL tersedia.
5. Memeriksa konfigurasi aplikasi pada file application/config/config.php, terutama bagian base_url.
6. Memeriksa koneksi database agar aplikasi dapat terhubung dengan MySQL.
7. Membuka aplikasi melalui browser untuk memastikan halaman aplikasi dapat diakses.
8. Membuka phpMyAdmin untuk memeriksa database dan tabel yang digunakan oleh aplikasi.
9. Melakukan pemeriksaan ulang terhadap fitur-fitur yang telah dibuat pada P10.

### 4. Pemeriksaan Fitur P10

| No. | Fitur yang Diperiksa | Keterangan |
|---|---|---|
| 1 | Login Admin | Memastikan admin dapat masuk ke sistem. |
| 2 | Login Penyewa | Memastikan penyewa dapat masuk ke sistem. |
| 3 | Pemilihan Kendaraan | Memastikan penyewa dapat memilih mobil. |
| 4 | Keranjang Transaksi | Memastikan kendaraan yang dipilih masuk ke keranjang. |
| 5 | Checkout | Memastikan proses pengajuan transaksi berjalan. |
| 6 | Upload Bukti Pembayaran DP | Memastikan penyewa dapat mengunggah bukti pembayaran. |
| 7 | Verifikasi DP | Memastikan admin dapat memeriksa pembayaran DP. |
| 8 | Pelunasan | Memastikan proses pelunasan dapat dilakukan. |
| 9 | Dokumen dan Riwayat Pembayaran | Memastikan informasi transaksi dan pembayaran dapat ditampilkan. |

### 5. File yang Digunakan

- Folder proyek utama dpwl-nim.
- application/config/config.php untuk pengaturan konfigurasi aplikasi.
- File koneksi database yang telah tersedia pada proyek P10.
- Database db_dpwl_alin sebagai database utama aplikasi rental mobil.
- Folder pertemuan-11 untuk menyimpan dokumentasi pengerjaan P11.

### 6. Hasil Pengerjaan

Tahap A menjadi dasar persiapan sebelum pengembangan fitur P11 dilakukan. Proyek rental mobil dari P10 digunakan sebagai proyek lanjutan sehingga pengembangan tidak perlu dimulai dari awal.

Pemeriksaan konfigurasi aplikasi, lingkungan pengembangan, database, dan fitur sebelumnya dilakukan untuk memastikan kesiapan proyek. Khusus database db_dpwl_alin, proses pemulihan dan verifikasi akses masih perlu diselesaikan sebelum aplikasi dinyatakan sepenuhnya siap.

### 7. Kesimpulan Tahap A

Berdasarkan tahap persiapan yang dilakukan, pengembangan P11 menggunakan aplikasi rental mobil yang telah dibuat pada P10. Pemeriksaan terhadap konfigurasi, database, dan fitur sebelumnya menjadi langkah penting untuk menjaga agar pengembangan fitur baru tidak mengganggu sistem yang sudah ada.

Dengan adanya tahap persiapan ini, proses pengembangan selanjutnya dapat dilakukan secara lebih terarah sesuai dengan struktur aplikasi yang telah tersedia.

### 8. Dokumentasi Git

Setelah seluruh pekerjaan pada tahap A selesai dan hasilnya telah diperiksa, perubahan dokumentasi dan file proyek disimpan ke repositori GitHub menggunakan perintah berikut:

```bash
git add .
git commit -m "Persiapan proyek P11"
git push
```