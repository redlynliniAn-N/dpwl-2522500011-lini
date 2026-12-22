# pertemuan-12

## A. Dokumentasi Persiapan Baseline P11

### A.1. Workspace dan Artefak P11

Artefak P11 telah disalin ke workspace `dpwl-nim\` sebagai dasar pengembangan P12. Pengembangan dilakukan secara kumulatif dengan mempertahankan struktur aplikasi dan fitur dari pertemuan sebelumnya.

### A.2. Struktur Aplikasi dan Basis Data

Struktur aplikasi homemade MVC dan konfigurasi basis data MySQL telah diperiksa. Tabel yang digunakan dalam proses pengembalian meliputi `t_sewa`, `t_pilih`, `t_mobil`, `t_bayar`, `t_penyewa`, dan `t_kembali`.

Pemeriksaan konfigurasi dan koneksi basis data dilakukan sebelum implementasi P12 dimulai.

### A.3. Pemeriksaan Fitur Serah Terima P11

Fitur serah terima kendaraan P11 diperiksa melalui aplikasi. Pemeriksaan mencakup daftar transaksi, detail transaksi, informasi penyewa dan kendaraan, proses konfirmasi, pencatatan waktu aktual pengambilan, perubahan status, serta pencegahan pemrosesan ulang.

Hasil pemeriksaan:
- Status pengujian: [isi sesuai hasil aktual].
- Temuan: [isi jika terdapat kendala].
- Perbaikan: [isi jika dilakukan].

### A.4. Pemeriksaan Fitur Pembayaran dan Pelunasan

Fitur pembayaran DP, verifikasi pembayaran, dan pelunasan diperiksa melalui aplikasi. Pemeriksaan mencakup nominal pembayaran, jenis pembayaran, status verifikasi, keterkaitan pembayaran dengan transaksi, perubahan status transaksi, serta penyajian informasi pembayaran.

Hasil pemeriksaan:
- Status pengujian: [isi sesuai hasil aktual].
- Temuan: [isi jika terdapat kendala].
- Perbaikan: [isi jika dilakukan].

### A.5. Dokumentasi dan Repositori Git

Dokumentasi P12 disiapkan pada `pertemuan-12\README.md`. Workspace `dpwl-nim\` digunakan untuk pengembangan aplikasi secara kumulatif, sedangkan hasil pekerjaan disimpan pada direktori `pertemuan-12\`.

Pengelolaan versi dilakukan secara bertahap menggunakan Git dengan perintah `git add .`, `git commit -m`, dan `git push`.

Perintah Git yang digunakan:

```bash
git add .
git commit -m "Menyiapkan artefak P11 untuk baseline pengembangan P12"
git push
```

## B. Analisis Persyaratan Pengembalian Kendaraan

Pada P12, fitur pengembalian kendaraan dibuat untuk mencatat kendaraan yang sudah dikembalikan oleh penyewa. Proses ini hanya dapat dilakukan apabila transaksi sudah berstatus `lunas`, pembayaran DP dan pelunasan sudah valid, serta transaksi belum pernah diproses pengembaliannya.

Proses pengembalian menggunakan beberapa tabel, yaitu `t_sewa`, `t_bayar`, `t_penyewa`, `t_pilih`, `t_mobil`, dan `t_kembali`. Data pengembalian disimpan pada tabel `t_kembali`, yang berisi waktu pengembalian aktual, kondisi kendaraan, keterangan, dan kode pembayaran pelunasan.

Kondisi pengembalian dibagi menjadi tiga jenis:

1. **Normal:** status transaksi berubah menjadi `selesai` dan seluruh kendaraan menjadi `tersedia`.
2. **Terlambat:** status transaksi tetap `lunas` sampai proses denda pada P13, sedangkan kendaraan menjadi `tersedia`.
3. **Rusak:** status transaksi berubah menjadi `selesai` dan seluruh kendaraan dalam transaksi menjadi `tidaktersedia`.

Pengembalian dicatat satu kali untuk setiap transaksi, sehingga seluruh kendaraan dalam transaksi tersebut diproses secara bersamaan.

Implementasi P12 menggunakan konsep MVC dengan pembagian sebagai berikut:

- **Model:** Mengambil, memeriksa, dan menyimpan data pengembalian kendaraan.
- **Controller:** Mengatur proses pengembalian dan memastikan hanya admin yang dapat melakukannya.
- **View:** Menampilkan daftar transaksi, detail kendaraan, informasi pembayaran, dan formulir pengembalian.

Analisis ini digunakan sebagai dasar untuk mengembangkan fitur pengembalian kendaraan pada tahap berikutnya. Pencatatan denda dan riwayat transaksi tidak termasuk dalam implementasi P12.

git add .
git commit -m "Mendokumentasikan konsep dan persyaratan pengembalian kendaraan P12"
git push