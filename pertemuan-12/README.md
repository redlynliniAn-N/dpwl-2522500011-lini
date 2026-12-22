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


## C. Implementasi Model Pengembalian

### File yang Diimplementasikan

`application/models/Pengembalian_model.php`

Model Pengembalian dibuat untuk mengelola data pengembalian kendaraan. Model ini bertugas mengambil daftar transaksi yang bisa diproses, mengambil detail transaksi, memeriksa persyaratan, membuat kode pengembalian, serta menyimpan data pengembalian dan memperbarui status transaksi maupun kendaraan.

### Method Model

| Method | Fungsi |
|---|---|
| `__construct()` | Menghubungkan Model dengan basis data MySQLi. |
| `getDaftarPengembalian()` | Mengambil daftar transaksi yang memenuhi syarat pengembalian. |
| `getDetailPengembalian()` | Mengambil detail transaksi, penyewa, pembayaran, dan kendaraan. |
| `getDaftarKendaraan()` | Mengambil seluruh kendaraan berdasarkan transaksi. |
| `buatKodePengembalian()` | Membuat kode pengembalian dengan format `RET/YYYYMMDD/NN`. |
| `prosesPengembalian()` | Memeriksa persyaratan, menyimpan data pengembalian, dan memperbarui status transaksi serta kendaraan. |

### Implementasi Basis Data

- Menggunakan MySQLi dan prepared statement untuk menjalankan kueri.
- Menghubungkan tabel transaksi, penyewa, pembayaran, dan kendaraan.
- Menggunakan transaksi basis data melalui `begin_transaction()`, `commit()`, dan `rollback()` agar perubahan data tetap konsisten.
- Waktu pengembalian diambil dari waktu peladen basis data.

### Status Implementasi dan Pemeriksaan

- [ ] Model Pengembalian telah diimplementasikan.
- [ ] Pemeriksaan sintaks PHP telah dilakukan.
- [ ] Pengujian seluruh skenario pengembalian.
- [ ] Pemeriksaan data pada tabel `t_kembali`, `t_sewa`, dan `t_mobil`.

**Catatan:** Pengujian fungsional dan pemeriksaan konsistensi data secara menyeluruh dilakukan pada tahap F.7 setelah seluruh komponen aplikasi terintegrasi.


git add .
git commit -m "Mengimplementasikan Model Pengembalian Kendaraan P12"
git push



## D. Implementasi Controller Pengembalian

### File yang Diimplementasikan

`application/controllers/Pengembalian_controller.php`

Controller Pengembalian dibuat untuk mengatur proses pengembalian kendaraan. Controller bertugas menampilkan daftar transaksi, menampilkan detail transaksi, dan menerima proses pengembalian dari admin.

Controller menggunakan `Pengembalian_model` untuk mengambil dan mengolah data pengembalian.

### Method Controller

| Method | Fungsi |
|---|---|
| `__construct()` | Memuat helper autentikasi dan menginisialisasi Model Pengembalian. |
| `index()` | Menampilkan daftar transaksi yang siap dikembalikan. |
| `detail()` | Menampilkan detail transaksi yang akan dikembalikan. |
| `proses()` | Menerima data formulir dan memproses pengembalian kendaraan. |
| `wajibMetode()` | Membatasi permintaan berdasarkan metode HTTP. |
| `redirectDenganPesan()` | Mengatur pesan notifikasi dan mengalihkan halaman menggunakan PRG. |

### Pengendalian Akses dan Permintaan

- Akses Controller dibatasi menggunakan `require_admin_login()`.
- Halaman daftar dan detail menggunakan metode HTTP GET.
- Proses pengembalian menggunakan metode HTTP POST.
- Pesan hasil proses disimpan melalui session `flash_pengembalian`.
- Pengalihan halaman menggunakan pola Post-Redirect-Get (PRG).
- Pemeriksaan persyaratan pengembalian tetap dilakukan oleh Model.

### Status Implementasi dan Pemeriksaan

- [ ] Controller Pengembalian telah diimplementasikan.
- [ ] Kesesuaian pemanggilan method Controller dan Model telah diperiksa.
- [ ] Pemeriksaan sintaks PHP telah dilakukan.
- [ ] Pengujian fungsional melalui aplikasi setelah Route dan View terintegrasi.

**Catatan:** Pengujian melalui browser dilakukan setelah Route dan View selesai diintegrasikan pada tahap berikutnya.

git add .
git commit -m "Mengimplementasikan Controller Pengembalian P12"
git push

## E. Integrasi Route dan Menu Pengembalian Kendaraan

### File yang Diubah

1. `application/config/routes.php`
2. `application/views/templates/sidebar.php`

### Implementasi Route

Menambahkan tiga route untuk menghubungkan URL dengan `Pengembalian_controller`:

| URL | Controller dan Method |
|---|---|
| `admin/pengembalian` | `Pengembalian_controller/index` |
| `admin/pengembalian/detail/(:any)` | `Pengembalian_controller/detail/$1` |
| `admin/pengembalian/proses/(:any)` | `Pengembalian_controller/proses/$1` |

### Implementasi Menu

Menambahkan menu **Pengembalian Kendaraan** pada sidebar admin dengan tautan menuju `admin/pengembalian`.

### Pemeriksaan

- [ ] Pemetaan ketiga route telah diperiksa.
- [ ] Kesesuaian nama Controller dan method telah diperiksa.
- [ ] Tautan menu Pengembalian Kendaraan telah diperiksa.
- [ ] Pengujian navigasi melalui browser setelah View selesai diimplementasikan.

git add .
git commit -m "Mengintegrasikan Route dan Menu Pengembalian P12"
git push