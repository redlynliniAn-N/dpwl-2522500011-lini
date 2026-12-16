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


## B. ANALISIS PROSES SERAH TERIMA KENDARAAN

### 1. Tujuan Pengerjaan

Tahap ini bertujuan untuk memahami proses serah terima kendaraan yang akan diterapkan pada aplikasi rental mobil. Sebelum fitur dibuat, perlu diketahui terlebih dahulu alur penyerahan kendaraan, persyaratan transaksi, dokumen yang harus tersedia, hubungan antar tabel database, serta perubahan status yang terjadi setelah kendaraan diserahkan kepada penyewa.

Dengan adanya analisis ini, proses pembuatan fitur dapat dilakukan sesuai kebutuhan dan tidak mengganggu proses penyewaan yang sudah tersedia pada tahap sebelumnya.

### 2. Deskripsi Proses Serah Terima Kendaraan

Serah terima kendaraan merupakan proses penyerahan mobil dari pihak rental kepada penyewa setelah transaksi memenuhi persyaratan yang telah ditentukan.

Proses ini dilakukan oleh admin melalui aplikasi. Admin terlebih dahulu memeriksa transaksi penyewaan, memastikan pembayaran uang muka (DP) sudah valid, serta memeriksa kelengkapan dokumen identitas penyewa berupa KTP dan SIM A.

Setelah seluruh persyaratan terpenuhi, admin dapat melakukan konfirmasi bahwa kendaraan benar-benar sudah diserahkan kepada penyewa. Sistem kemudian mencatat waktu aktual pengambilan kendaraan dan mengubah status transaksi menjadi aktif.

Pada tahap P11 ini, proses hanya berfokus pada penyerahan kendaraan. Proses pengembalian kendaraan belum termasuk dalam pengerjaan karena akan dibahas pada pertemuan berikutnya.

### 3. Analisis Persyaratan Serah Terima

Sebelum admin melakukan konfirmasi serah terima, terdapat beberapa persyaratan yang harus dipenuhi, yaitu:

| No. | Persyaratan | Keterangan |
|---|---|---|
| 1 | Status transaksi disetujui | Transaksi penyewaan sudah mendapatkan persetujuan. |
| 2 | Pembayaran DP valid | Pembayaran uang muka sudah diperiksa dan dinyatakan valid oleh admin. |
| 3 | Data penyewa tersedia | Identitas penyewa sudah tercatat di dalam sistem. |
| 4 | KTP tersedia | Dokumen KTP penyewa sudah tersedia. |
| 5 | SIM A tersedia | Dokumen SIM A penyewa sudah tersedia. |
| 6 | Kendaraan tersedia dalam transaksi | Terdapat minimal satu kendaraan yang tercatat dalam transaksi penyewaan. |

Selain persyaratan tersebut, transaksi tidak boleh pernah diproses serah terima sebelumnya. Apabila dokumen KTP atau SIM A belum tersedia, admin harus mengunggah dokumen tersebut terlebih dahulu.

Ketentuan dokumen yang diunggah:
- Format file yang diperbolehkan adalah JPEG, PNG, atau WEBP.
- Ukuran maksimal setiap file adalah 5 MB.

### 4. Analisis Hubungan Tabel Database

Proses serah terima kendaraan membutuhkan beberapa tabel yang saling berhubungan untuk mengambil informasi transaksi, penyewa, pembayaran, dan kendaraan.

Tabel yang digunakan adalah sebagai berikut:

| No. | Nama Tabel | Fungsi |
|---|---|---|
| 1 | t_sewa | Menyimpan data transaksi penyewaan, termasuk status dan waktu pengambilan kendaraan. |
| 2 | t_bayar | Menyimpan informasi pembayaran uang muka (DP). |
| 3 | t_penyewa | Menyimpan data identitas penyewa serta dokumen KTP dan SIM A. |
| 4 | t_pilih | Menyimpan daftar kendaraan yang dipilih dalam suatu transaksi. |
| 5 | t_mobil | Menyimpan informasi data kendaraan yang disewakan. |

Kelima tabel tersebut saling mendukung dalam proses serah terima. Data transaksi digunakan untuk mengetahui pesanan yang akan diproses, data pembayaran untuk memastikan DP sudah valid, data penyewa untuk memeriksa identitas, sedangkan data pemilihan dan kendaraan digunakan untuk mengetahui mobil yang harus diserahkan.

Pengambilan data dari beberapa tabel dapat dilakukan dengan menggunakan JOIN agar informasi yang dibutuhkan dapat ditampilkan secara bersamaan.

### 5. Analisis Perubahan Status Transaksi

Setelah proses serah terima berhasil dilakukan, terdapat beberapa perubahan data yang harus diperhatikan, yaitu:

| No. | Data | Kondisi Setelah Serah Terima |
|---|---|---|
| 1 | t_sewa.wkt_ambil | Diisi dengan waktu aktual saat kendaraan diserahkan kepada penyewa. |
| 2 | t_sewa.status_sewa | Diubah menjadi aktif. |
| 3 | Status mobil | Tetap disewa. |
| 4 | Data pembayaran | Tidak ditambah atau diubah pada proses serah terima. |

Status kendaraan tetap disewa karena perubahan status tersebut sudah dilakukan pada proses verifikasi pembayaran DP di tahap sebelumnya. Oleh karena itu, pada P11 sistem hanya perlu memperbarui status transaksi dan mencatat waktu aktual penyerahan kendaraan.

### 6. Analisis Penerapan Konsep MVC

Dalam pembuatan fitur serah terima kendaraan, digunakan konsep MVC (Model, View, Controller). Setiap bagian memiliki tugas yang berbeda agar kode program lebih terstruktur dan mudah dikelola.

**a. Model**

Model bertugas mengelola data yang berhubungan dengan database. Pada fitur ini, Model digunakan untuk mengambil daftar transaksi yang siap diserahterimakan, mengambil detail transaksi, memeriksa persyaratan, serta menyimpan perubahan data setelah proses serah terima berhasil.

File yang digunakan:
application/models/SerahTerima_model.php

**b. Controller**

Controller bertugas mengatur jalannya proses antara Model dan View. Controller menerima permintaan dari admin, menampilkan daftar dan detail transaksi, memeriksa kelengkapan persyaratan, serta menjalankan proses konfirmasi serah terima.

File yang digunakan:
application/controllers/SerahTerima_controller.php

**c. View**

View merupakan bagian yang menampilkan informasi kepada admin melalui halaman aplikasi. Pada fitur ini, View digunakan untuk menampilkan daftar transaksi, detail penyewa, informasi pembayaran, daftar kendaraan, dokumen KTP dan SIM A, serta tombol konfirmasi serah terima.

File yang digunakan:
- application/views/admin/serah_terima.php
- application/views/admin/serah_terima_detail.php

### 7. Hasil Analisis

Berdasarkan analisis yang telah dilakukan, fitur serah terima kendaraan membutuhkan pemeriksaan terhadap status transaksi, validitas pembayaran DP, kelengkapan identitas penyewa, serta daftar kendaraan yang terdapat dalam transaksi.

Proses serah terima hanya dapat dilakukan apabila seluruh persyaratan sudah terpenuhi dan transaksi belum pernah diproses sebelumnya. Setelah admin melakukan konfirmasi, sistem harus mencatat waktu aktual penyerahan dan mengubah status transaksi menjadi aktif, tanpa mengubah status kendaraan yang sudah disewa maupun data pembayaran.

Analisis ini menjadi dasar dalam pembuatan Model, Controller, dan View pada tahap selanjutnya.

### 8. Kesimpulan Tahap B

Tahap analisis memberikan gambaran mengenai kebutuhan dan aturan yang harus diterapkan pada fitur serah terima kendaraan. Dengan memahami alur proses, persyaratan, hubungan tabel database, perubahan status, serta pembagian tugas MVC, proses pengembangan fitur pada tahap berikutnya dapat dilakukan dengan lebih terarah.

### 9. Dokumentasi Git

Setelah hasil analisis dicatat pada README, perubahan dokumentasi disimpan ke repositori GitHub dengan perintah berikut:


## C. PEMBUATAN MODEL SERAH TERIMA

### 1. Tujuan Pengerjaan

Tahap ini bertujuan untuk membuat Model yang bertugas mengelola data pada fitur serah terima kendaraan. Model menjadi bagian yang menghubungkan aplikasi dengan database, sehingga proses pengambilan informasi transaksi, pemeriksaan persyaratan, dan penyimpanan perubahan data dapat dilakukan secara terstruktur.

Pembuatan Model dilakukan agar proses pengelolaan database tidak dicampur dengan Controller maupun View. Dengan demikian, setiap bagian program memiliki tugas masing-masing sesuai konsep MVC.

### 2. Deskripsi Pengerjaan

Pada tahap ini dibuat file Model baru dengan nama SerahTerima_model.php. File tersebut digunakan untuk mengelola seluruh kebutuhan data yang berkaitan dengan proses serah terima kendaraan.

Model akan mengambil informasi dari beberapa tabel database, yaitu t_sewa, t_bayar, t_penyewa, t_pilih, dan t_mobil. Data tersebut diperlukan untuk mengetahui transaksi yang sudah disetujui, memastikan pembayaran DP valid, memeriksa dokumen penyewa, serta menampilkan kendaraan yang terdapat dalam transaksi.

Selain mengambil data, Model juga bertugas menjalankan proses serah terima. Apabila seluruh persyaratan sudah terpenuhi, Model akan menyimpan waktu aktual penyerahan kendaraan dan mengubah status transaksi menjadi aktif.

### 3. Langkah-Langkah Implementasi

**a. Membuat file Model**

Buat file baru dengan nama SerahTerima_model.php pada folder:

application/models/SerahTerima_model.php

File ini menjadi tempat untuk menuliskan fungsi-fungsi yang berhubungan dengan pengelolaan data serah terima kendaraan.

**b. Menghubungkan Model dengan database**

Model menggunakan koneksi MySQLi yang sudah tersedia pada aplikasi melalui variabel $db. Koneksi ini digunakan agar Model dapat menjalankan perintah SQL dan berkomunikasi dengan database rental mobil.

**c. Membuat fungsi getDaftarSerahTerima()**

Fungsi ini digunakan untuk mengambil daftar transaksi yang memenuhi persyaratan awal untuk proses serah terima.

Informasi yang dibutuhkan antara lain kode transaksi, data penyewa, jadwal pengambilan, jumlah kendaraan, serta ketersediaan dokumen KTP dan SIM A.

**d. Membuat fungsi getDetailSerahTerima()**

Fungsi ini digunakan untuk mengambil informasi lengkap dari satu transaksi yang dipilih admin.

Data yang ditampilkan meliputi informasi transaksi, identitas penyewa, pembayaran DP, periode penyewaan, dan informasi kendaraan yang dipesan.

**e. Membuat fungsi getDaftarKendaraan()**

Fungsi ini digunakan untuk mengambil seluruh kendaraan yang terdapat dalam suatu transaksi. Hal ini penting karena satu transaksi dapat berisi lebih dari satu kendaraan, sehingga semua kendaraan harus ditampilkan dan diserahkan secara bersamaan.

**f. Membuat fungsi prosesSerahTerima()**

Fungsi ini bertugas menjalankan proses konfirmasi serah terima kendaraan. Sebelum perubahan disimpan, Model harus memastikan bahwa transaksi sudah disetujui, pembayaran DP valid, dokumen KTP dan SIM A tersedia, kendaraan tercatat, serta transaksi belum pernah diproses serah terima sebelumnya.

Jika seluruh persyaratan terpenuhi, sistem akan mencatat waktu aktual pengambilan kendaraan dan mengubah status transaksi menjadi aktif.

**g. Menerapkan validasi dan transaksi database**

Untuk menjaga keamanan dan konsistensi data, Model menggunakan beberapa ketentuan berikut:

- Menggunakan prepared statement ketika menjalankan perintah SQL.
- Menggunakan JOIN untuk menghubungkan data dari beberapa tabel.
- Menggunakan database transaction melalui begin_transaction(), commit(), dan rollback().
- Memastikan proses tidak tersimpan sebagian apabila terjadi kegagalan.
- Mencegah transaksi yang sama diproses serah terima lebih dari satu kali.

### 4. File yang Dibuat

| No. | Nama File | Keterangan |
|---|---|---|
| 1 | SerahTerima_model.php | File Model untuk mengelola data dan proses serah terima kendaraan. |

Lokasi file:

application/models/SerahTerima_model.php

### 5. Hasil Pengerjaan dan Pemeriksaan

Model yang dibuat harus memiliki fungsi untuk mengambil daftar transaksi, mengambil detail transaksi, menampilkan seluruh kendaraan dalam transaksi, serta memproses konfirmasi serah terima.

Pemeriksaan Model dilakukan dengan memastikan bahwa:

1. Model dapat terhubung dengan database menggunakan koneksi MySQLi yang tersedia.
2. Data transaksi dapat diambil dari tabel yang saling berhubungan.
3. Detail penyewa, pembayaran, dan kendaraan dapat diperoleh sesuai transaksi.
4. Transaksi yang belum memenuhi persyaratan tidak dapat diproses.
5. Proses serah terima mencatat waktu aktual dan mengubah status transaksi menjadi aktif.
6. Apabila proses gagal, perubahan database dibatalkan sehingga data tetap konsisten.
7. Transaksi yang sudah pernah diproses tidak dapat diserahterimakan kembali.

**Catatan:** Hasil pemeriksaan aktual diisi setelah Model selesai dibuat dan diuji menggunakan database proyek.

### 6. Kesimpulan Tahap C

Pada tahap ini dilakukan pembuatan Model Serah Terima yang berfungsi mengelola data dan menjalankan proses serah terima kendaraan melalui database. Model dirancang agar dapat mengambil informasi transaksi, penyewa, pembayaran, dan kendaraan, sekaligus memastikan seluruh persyaratan terpenuhi sebelum perubahan data disimpan.

Dengan adanya Model ini, pengelolaan database pada fitur serah terima kendaraan menjadi lebih terstruktur dan dapat digunakan oleh Controller pada tahap berikutnya.


## D. Membuat Controller Serah Terima

### 1. Tujuan Pengerjaan

Tahap ini bertujuan untuk membuat Controller yang mengatur proses serah terima kendaraan pada aplikasi rental mobil. Controller menjadi penghubung antara Model dan View, sehingga permintaan dari admin dapat diproses sesuai aturan yang telah ditentukan.

### 2. Deskripsi Pengerjaan

Pada tahap ini dibuat file baru bernama `SerahTerima_controller.php` yang diletakkan pada folder:

`application/controllers/SerahTerima_controller.php`

Controller bertugas menerima permintaan dari admin, memanggil fungsi yang tersedia pada Model, kemudian mengirimkan data ke View untuk ditampilkan.

Terdapat tiga method utama yang dibuat, yaitu:

1. **index()**  
   Digunakan untuk menampilkan daftar transaksi yang siap diproses serah terima. Data transaksi diperoleh melalui Model.

2. **detail()**  
   Digunakan untuk menampilkan informasi lengkap transaksi, seperti data penyewa, pembayaran DP, dokumen KTP dan SIM A, serta kendaraan yang terdapat dalam transaksi.

3. **proses()**  
   Digunakan untuk menerima permintaan konfirmasi serah terima dari admin. Controller akan memeriksa permintaan dan meneruskannya kepada Model untuk menjalankan proses serah terima.

### 3. Langkah-Langkah Pengerjaan

Berikut langkah-langkah yang dilakukan pada tahap ini:

1. Membuat file `SerahTerima_controller.php` di dalam folder `application/controllers/`.
2. Menyesuaikan Controller dengan struktur MVC dan pola penulisan kode yang sudah digunakan pada proyek P10.
3. Membuat method `index()` untuk menampilkan daftar transaksi.
4. Membuat method `detail()` untuk menampilkan detail transaksi.
5. Membuat method `proses()` untuk menangani konfirmasi serah terima kendaraan.
6. Menambahkan pemeriksaan login agar fitur hanya dapat diakses oleh admin yang sudah masuk ke aplikasi.
7. Memeriksa metode HTTP GET dan POST sesuai kebutuhan setiap proses.
8. Melakukan validasi dan sanitasi terhadap input yang diterima.
9. Menambahkan validasi upload dokumen KTP dan SIM A, termasuk format JPEG, PNG, WEBP, serta ukuran maksimal 5 MB.
10. Menerapkan Post-Redirect-Get (PRG) agar formulir tidak terkirim ulang ketika halaman diperbarui.
11. Mencegah transaksi yang sudah selesai diserahterimakan agar tidak diproses kembali.

### 4. File yang Dibuat

File yang dibuat pada tahap ini adalah:

`application/controllers/SerahTerima_controller.php`

File tersebut berisi method `index()`, `detail()`, dan `proses()` untuk mengatur proses serah terima kendaraan.

### 5. Pemeriksaan Controller

Pemeriksaan dilakukan untuk memastikan bahwa:

- Controller dapat memanggil fungsi Model sesuai kebutuhan.
- Daftar transaksi dapat diminta untuk ditampilkan.
- Detail transaksi dapat diminta dengan benar.
- Permintaan konfirmasi serah terima diteruskan ke Model.
- Akses fitur diperiksa agar hanya admin yang dapat menggunakannya.
- Input dan dokumen yang dikirimkan melalui formulir divalidasi.
- Transaksi yang sudah diproses tidak dapat diserahterimakan kembali.

**Catatan:** Poin-poin di atas merupakan daftar pemeriksaan yang perlu dilakukan. Hasil pengujian sebenarnya diisi setelah Controller selesai dibuat dan diuji pada aplikasi.

### 6. Kesimpulan

Pada tahap D dilakukan pembuatan Controller Serah Terima yang berfungsi mengatur hubungan antara Model dan View. Controller memiliki tiga method utama, yaitu `index()`, `detail()`, dan `proses()`. Selain itu, diterapkan pemeriksaan akses admin, validasi input dan dokumen, serta pencegahan agar proses serah terima tidak dilakukan lebih dari satu kali.

### 7. Pengarsipan dan Git

Setelah Controller selesai dibuat dan diperiksa, langkah berikutnya adalah:

1. Memperbarui dokumentasi pada `pertemuan-11/README.md`.
2. Menyalin file dan perubahan terbaru ke folder arsip P11.
3. Membuka terminal pada folder repositori Git.
4. Menjalankan perintah berikut:

```bash
git add .
git commit -m "Membuat Controller Serah Terima"
git push
```

5. Memastikan perubahan berhasil dikirim ke GitHub.

Dengan demikian, tahap D dapat dilanjutkan ke tahap E, yaitu menambahkan route dan menu Serah Terima pada aplikasi.


## E. Menambahkan Route dan Menu Serah Terima

### 1. Tujuan Pengerjaan

Tahap ini bertujuan untuk menghubungkan fitur Serah Terima Kendaraan dengan sistem navigasi aplikasi rental mobil. Dengan menambahkan route dan menu, admin dapat membuka halaman daftar serah terima, melihat detail transaksi, dan menjalankan proses konfirmasi serah terima kendaraan.

### 2. Deskripsi Pengerjaan

Pada tahap ini dilakukan penambahan route pada file konfigurasi aplikasi dan penambahan menu Serah Terima pada sidebar admin.

Route berfungsi untuk menghubungkan alamat URL dengan method yang terdapat pada Controller. Sementara itu, menu sidebar berfungsi sebagai navigasi agar admin lebih mudah menemukan dan membuka fitur Serah Terima.

### 3. Langkah-Langkah Pengerjaan

**A. Menambahkan Route**

1. Membuka file `application/config/routes.php`.
2. Memeriksa pola route yang sudah digunakan pada aplikasi P10.
3. Menambahkan route untuk halaman daftar serah terima.
4. Menambahkan route untuk melihat detail transaksi.
5. Menambahkan route untuk menjalankan proses serah terima.

Route yang perlu ditambahkan sesuai modul adalah:

- `admin/serah-terima`
- `admin/serah-terima/detail/...`
- `admin/serah-terima/proses/...`

Route tersebut diarahkan ke method yang sesuai pada `SerahTerima_controller.php`.

**B. Menambahkan Menu pada Sidebar**

1. Membuka file `application/views/templates/sidebar.php`.
2. Memeriksa susunan menu admin yang sudah tersedia.
3. Menambahkan menu dengan nama **Serah Terima**.
4. Menghubungkan menu tersebut dengan route `admin/serah-terima`.
5. Menyesuaikan tampilan menu dengan desain sidebar yang sudah digunakan pada aplikasi.

### 4. File yang Diubah

File yang digunakan pada tahap ini adalah:

1. `application/config/routes.php` — untuk menambahkan alamat route fitur Serah Terima.
2. `application/views/templates/sidebar.php` — untuk menambahkan menu Serah Terima pada navigasi admin.

### 5. Pemeriksaan Route dan Menu

Pemeriksaan dilakukan untuk memastikan bahwa:

- Route daftar serah terima dapat diarahkan ke Controller yang benar.
- Route detail transaksi dapat membuka halaman detail.
- Route proses dapat meneruskan permintaan konfirmasi kepada Controller.
- Menu Serah Terima muncul pada sidebar admin.
- Menu dapat dibuka dan mengarah ke halaman yang sesuai.
- Route dan menu lama tetap berfungsi seperti sebelumnya.

**Catatan:** Daftar di atas merupakan hal-hal yang perlu diperiksa setelah perubahan diterapkan. Status keberhasilan pengujian diisi berdasarkan hasil pengujian sebenarnya.

### 6. Kesimpulan

Pada tahap E dilakukan penambahan route dan menu Serah Terima agar fitur yang telah dibuat dapat diakses melalui aplikasi. Route menghubungkan URL dengan Controller, sedangkan menu sidebar memudahkan admin membuka halaman Serah Terima Kendaraan.

### 7. Pengarsipan dan Git

Setelah penambahan route dan menu selesai serta diperiksa, langkah berikutnya adalah:

1. Memperbarui dokumentasi pada `pertemuan-11/README.md`.
2. Menyalin file dan perubahan terbaru ke folder arsip P11.
3. Membuka terminal pada folder repositori Git.
4. Menjalankan perintah berikut:

```bash
git add .
git commit -m "Menambahkan Route dan Menu Serah Terima"
git push
```

5. Memastikan perubahan berhasil dikirim ke GitHub.

Dengan demikian, tahap E dapat dilanjutkan ke tahap F, yaitu membuat tampilan halaman daftar dan detail Serah Terima Kendaraan.


## F. Membuat View Serah Terima

### 1. Tujuan Pengerjaan

Tahap ini bertujuan untuk membuat halaman tampilan Serah Terima Kendaraan agar admin dapat melihat daftar transaksi yang memenuhi persyaratan, memeriksa detail penyewa dan kendaraan, serta melakukan konfirmasi serah terima melalui aplikasi.

### 2. Deskripsi Pengerjaan

Pada tahap ini dibuat dua file View, yaitu `serah_terima.php` dan `serah_terima_detail.php`. Kedua file tersebut diletakkan di dalam folder:

`application/views/admin/`

View berfungsi menampilkan data yang dikirimkan oleh Controller. Oleh karena itu, View hanya bertugas mengatur tampilan halaman dan tidak digunakan untuk menjalankan perintah SQL secara langsung.

### 3. Langkah-Langkah Pengerjaan

**A. Membuat Halaman Daftar Serah Terima**

1. Membuat file `serah_terima.php` di dalam folder `application/views/admin/`.
2. Menampilkan daftar transaksi yang memenuhi persyaratan untuk dilakukan serah terima.
3. Menampilkan informasi transaksi yang diperlukan, seperti:
   - Kode transaksi.
   - Nama penyewa.
   - Jadwal pengambilan kendaraan.
   - Jumlah kendaraan dalam transaksi.
   - Ketersediaan dokumen KTP.
   - Ketersediaan dokumen SIM A.
4. Menambahkan tautan atau tombol untuk membuka halaman detail transaksi.

**B. Membuat Halaman Detail Serah Terima**

1. Membuat file `serah_terima_detail.php` di dalam folder `application/views/admin/`.
2. Menampilkan informasi lengkap mengenai transaksi dan penyewa.
3. Menampilkan informasi periode sewa dan pembayaran DP.
4. Menampilkan seluruh kendaraan yang terdapat dalam satu transaksi.
5. Menampilkan dokumen KTP dan SIM A milik penyewa.
6. Menyediakan formulir upload dokumen apabila KTP atau SIM A belum tersedia.
7. Menyediakan tombol konfirmasi serah terima kendaraan setelah seluruh persyaratan terpenuhi.

**C. Menambahkan Fitur Upload Dokumen**

Pada halaman detail, admin dapat mengunggah dokumen KTP dan SIM A apabila dokumen belum tersedia.

Ketentuan file yang diperbolehkan adalah:

- Format file JPEG.
- Format file PNG.
- Format file WEBP.
- Ukuran maksimal file 5 MB.

Apabila dokumen sudah tersedia, admin dapat melihat dokumen tersebut. Penggantian dokumen dapat dilakukan jika diperlukan.

**D. Menambahkan Tombol Konfirmasi Serah Terima**

Tombol konfirmasi digunakan oleh admin untuk menyatakan bahwa kendaraan telah diserahkan kepada penyewa.

Sebelum proses dilakukan, sistem harus memastikan bahwa seluruh persyaratan serah terima telah terpenuhi. Setelah dikonfirmasi, proses diteruskan melalui Controller untuk diproses oleh Model.

### 4. File yang Dibuat

Pada tahap ini dibuat dua file View, yaitu:

1. `application/views/admin/serah_terima.php` — halaman untuk menampilkan daftar transaksi yang siap diserahterimakan.
2. `application/views/admin/serah_terima_detail.php` — halaman untuk menampilkan detail transaksi, dokumen penyewa, kendaraan, dan tombol konfirmasi serah terima.

### 5. Pemeriksaan View

Pemeriksaan dilakukan untuk memastikan bahwa:

- Halaman daftar serah terima dapat ditampilkan.
- Informasi transaksi ditampilkan sesuai data dari Controller.
- Halaman detail dapat menampilkan data penyewa dan seluruh kendaraan dalam transaksi.
- Dokumen KTP dan SIM A dapat ditampilkan apabila tersedia.
- Formulir upload menerima format JPEG, PNG, dan WEBP dengan ukuran maksimal 5 MB.
- Tombol konfirmasi hanya dapat digunakan apabila persyaratan serah terima terpenuhi.
- View tidak menjalankan query SQL secara langsung.
- Tampilan halaman tetap sesuai dengan desain aplikasi P10.


### 6. Kesimpulan

Pada tahap F dilakukan pembuatan dua halaman View untuk fitur Serah Terima Kendaraan, yaitu halaman daftar transaksi dan halaman detail transaksi. Kedua halaman tersebut membantu admin memeriksa informasi penyewa, pembayaran, kendaraan, serta dokumen yang dibutuhkan sebelum melakukan konfirmasi serah terima.

Dengan selesainya tahap ini, seluruh tahapan dokumentasi pembuatan fitur Serah Terima Kendaraan dari bagian A sampai F telah disusun.

### 7. Pengarsipan dan Git

Setelah kedua halaman View selesai dibuat dan diperiksa, langkah berikutnya adalah:

1. Memperbarui dokumentasi pada `pertemuan-11/README.md`.
2. Menyalin file dan perubahan terbaru ke folder arsip P11.
3. Membuka terminal pada folder repositori Git.
4. Menjalankan perintah berikut:

```bash
git add .
git commit -m "Membuat View Serah Terima Kendaraan"
git push
```

5. Memastikan perubahan berhasil dikirim ke GitHub.

### 8. Pengujian Akhir Fitur Serah Terima

Setelah seluruh bagian A sampai F selesai, dilakukan pemeriksaan menyeluruh terhadap fitur Serah Terima Kendaraan, meliputi:

1. Memastikan transaksi yang memenuhi persyaratan dapat ditampilkan.
2. Memastikan transaksi yang belum memenuhi persyaratan tidak dapat diproses.
3. Memastikan dokumen KTP dan SIM A wajib tersedia sebelum konfirmasi.
4. Memastikan file dengan format yang tidak diperbolehkan atau ukuran lebih dari 5 MB ditolak.
5. Memastikan satu transaksi tidak dapat diserahterimakan lebih dari satu kali.
6. Memastikan waktu pengambilan aktual tersimpan pada kolom `t_sewa.wkt_ambil`.
7. Memastikan status transaksi berubah menjadi `aktif`.
8. Memastikan status kendaraan tetap `disewa`.
9. Memastikan data pembayaran tidak berubah akibat proses serah terima.
10. Memastikan fitur-fitur yang sudah dibuat pada P10 tetap berjalan dengan baik.

