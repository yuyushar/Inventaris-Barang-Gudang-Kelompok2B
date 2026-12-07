# Sistem Inventaris Barang Gudang (Gudang 2B)

Aplikasi web manajemen inventaris gudang dan peralatan laboratorium berbasis **Laravel**, dikembangkan oleh **Kelompok 2B** Program Studi Pendidikan Teknik Informatika dan Komputer (PTIK), Fakultas Keguruan dan Ilmu Pendidikan, **Universitas Sebelas Maret (UNS)** — 2026.

Sistem ini memisahkan hak akses antara **Administrator** dan **Petugas Gudang**, melacak stok secara *real-time* berdasarkan kondisi fisik barang (`baik`, `rusak_ringan`, `rusak`, dan `dipinjam`), memisahkan alur pinjam-kembali dari barang keluar habis pakai dengan dokumentasi bukti foto ganda, serta menyediakan log audit mutasi stok dan laporan siap cetak PDF maupun ekspor Excel/CSV.

---

## Anggota Kelompok

| Nama | NIM |
| :--- | :--- |
| Estu Setyoadi Galih Ramadani | K3524050 |
| Fatih Nur Faiq | K3524052 |
| Hammam Dhiyaulhaq | K3524056 |
| Naufal Hanif Satria Wijayanto | K3524064 |
| Yusharyahya Al-Ghifari | K3524070 |

---

## Fitur Utama

### 1. Autentikasi & Otorisasi Berbasis Peran
- Login dan logout berbasis sesi (`AuthController`) dengan pengalihan otomatis sesuai peran (`admin` atau `petugas`).
- Proteksi rute menggunakan middleware `auth`, `guest`, dan `RoleMiddleware` (`role:admin`, `role:petugas`).

### 2. Area Administrator (`/admin/*`)
- **Dashboard Statistik** (`AdminDashboardController`):
  - 6 kartu ringkasan (jenis barang, stok baik tersedia, sedang dipinjam, barang rusak & rusak ringan, stok menipis, unit masuk 7 hari terakhir).
  - 3 grafik interaktif **Chart.js** (barang masuk & keluar 7 hari terakhir, komposisi kondisi stok, stok per kategori).
  - Tabel barang perlu perhatian (`stok_baik <= stok_minimum`), peminjaman aktif, dan aktivitas stok terbaru.
- **Kelola User** (`UserController`): CRUD pengguna (`admin`/`petugas`) dengan validasi kata sandi minimal 6 karakter yang mengandung angka serta proteksi agar admin tidak menghapus akunnya sendiri.
- **Kelola Supplier** (`SupplierController`): CRUD data pemasok dengan proteksi hapus jika sudah memiliki riwayat pasokan.
- **Kelola Kategori** (`KategoriController`): CRUD kategori barang dengan validasi unik dan proteksi hapus jika masih dipakai barang.
- **Data Induk Barang** (`BarangController`): CRUD katalog barang (`kode_barang` unik, kategori, satuan, `stok_minimum`, keterangan, dan foto katalog), dilengkapi modal detail untuk memantau rincian 4 kolom stok (`stok_baik`, `stok_rusak_ringan`, `stok_rusak`, `stok_dipinjam`).
- **Riwayat Stok / Log Audit** (`/riwayat-stok`): Tampilan *read-only* dengan filter tanggal, jenis transaksi, barang, petugas, serta pencarian bebas.
- **Laporan Gudang** (`LaporanController`): Laporan **Posisi Stok** dan **Mutasi Stok** dengan pratinjau tabel, tampilan siap cetak A4 lanskap (`/admin/laporan/cetak`), serta ekspor CSV/Excel (`/admin/laporan/export`) yang aman dari *CSV injection*.

### 3. Area Petugas Gudang (`/petugas/*`)
- **Dashboard Operasional** (`PetugasDashboardController`): Pintasan cepat transaksi, ringkasan transaksi harian petugas, antrean peminjaman yang belum dikembalikan, antrean barang perlu restok, dan aktivitas terakhir.
- **Barang Masuk** (`BarangMasukController`): Pencatatan penerimaan barang dari supplier untuk input tunggal maupun **multi-item** (hingga 20 barang dalam satu transaksi) dengan nomor transaksi otomatis `BM-...`.
- **Barang Keluar** (`BarangKeluarController`): Pencatatan pengeluaran barang habis pakai beserta tujuan penggunaan dengan nomor transaksi `BK-...` dan validasi kecukupan `stok_baik`.
- **Peminjaman & Pengembalian** (`PeminjamanController`):
  - Pencatatan peminjaman dengan input manual nama peminjam (`peminjam_nama`), tanggal pinjam, nomor `PM-...`, dan unggah foto bukti pinjam (`gambar_bukti_pinjam`).
  - Proses pengembalian dengan pilihan kondisi saat kembali (`baik`, `rusak_ringan`, `rusak`), tanggal kembali, petugas penerima (`user_pengembali_id`), dan unggah foto bukti kembali (`gambar_bukti_kembali`).
- **Riwayat Stok** (`/petugas/riwayat-stok`): Pemantauan log audit mutasi stok secara *read-only*.

### 4. Halaman Publik
- **Panduan Penggunaan Sistem** (`/panduan`): Dapat diakses baik sebelum maupun sesudah login sebagai dokumentasi penggunaan peran Admin dan Petugas.

---

## Struktur Database & Layanan Mutasi Stok

Basis data menggunakan **SQLite** (`database/database.sqlite`) dengan 8 tabel bisnis utama:

| Tabel | Model | Deskripsi Singkat |
| :--- | :--- | :--- |
| `users` | `User` | Akun pengguna dengan peran `admin` atau `petugas`. |
| `kategori` | `Kategori` | Kategori pengelompokan barang (`nama_kategori` unik). |
| `supplier` | `Supplier` | Data pemasok barang masuk. |
| `barang` | `Barang` | Data induk barang: `kode_barang` (unik), `gambar`, `stok_baik`, `stok_rusak_ringan`, `stok_rusak`, `stok_dipinjam`, `stok_minimum`. |
| `barang_masuk` | `BarangMasuk` | Transaksi penerimaan barang (`nomor_transaksi` unik `BM-...`). |
| `barang_keluar` | `BarangKeluar` | Transaksi barang habis pakai keluar (`nomor_transaksi` unik `BK-...`). |
| `peminjaman` | `Peminjaman` | Transaksi pinjam-kembali (`nomor_peminjaman` unik `PM-...`, `peminjam_nama`, bukti ganda kondisi & foto saat pinjam dan kembali). |
| `riwayat_stok` | `RiwayatStok` | Log audit mutasi stok (`jenis_transaksi`: `masuk`, `keluar`, `penyesuaian`, `peminjaman`, `pengembalian`; `kondisi`: `baik`, `rusak_ringan`, `rusak`; `gambar_kondisi`). |

Seluruh perubahan stok dikelola secara terpusat oleh `App\Services\StockMovementService::record()` di dalam `DB::transaction()` menggunakan `lockForUpdate()` agar pembaruan kolom stok pada `barang` dan pencatatan log pada `riwayat_stok` selalu konsisten dan atomik.

---

## Teknologi yang Digunakan

- **Backend**: PHP `^8.3`, Laravel Framework `^13.17`, SQLite (`DB_CONNECTION=sqlite`)
- **Frontend**: Blade Templates, Bootstrap `5.3.2`, DataTables `1.13.8`, Chart.js `4.4.1`, SweetAlert2 `11`, FilePond `4.32.14` (+ plugin *image preview*), Tailwind CSS `^4.0` & Vite `^8.0`
- **Testing & Code Style**: Pest `^5.3` (`tests/Feature/`), Laravel Pint `^1.27`

---

## Struktur Direktori Penting

```text
app/
├── Http/
│   ├── Controllers/        # Auth, Dashboard, CRUD Master, Transaksi, Riwayat, Laporan
│   └── Middleware/         # RoleMiddleware (admin / petugas)
├── Models/                 # User, Kategori, Supplier, Barang, BarangMasuk, BarangKeluar, Peminjaman, RiwayatStok
└── Services/
    └── StockMovementService.php
database/
├── migrations/             # Skema tabel & indeks transaksi
├── seeders/                # DatabaseSeeder.php
└── database.sqlite         # File database SQLite lokal
resources/views/
├── admin/                  # View dashboard & master data admin + laporan
├── petugas/                # View dashboard & transaksi petugas + riwayat stok
├── components/             # layout.blade.php & navbar.blade.php
├── login.blade.php
└── panduan.blade.php
routes/web.php              # Definisi seluruh rute web
tests/Feature/              # 11 berkas pengujian fitur Pest
```

---

## Instalasi & Menjalankan Proyek

### Prasyarat
- PHP `>= 8.3` (beserta ekstensi `pdo_sqlite`, `sqlite3`, `mbstring`, `fileinfo`)
- Composer
- Node.js & npm (untuk build aset Vite apabila diperlukan)

### Langkah Setup
1. **Pasang dependensi PHP & JavaScript:**
   ```bash
   composer install
   npm install
   ```
2. **Siapkan konfigurasi lingkungan:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Pastikan pada `.env` konfigurasi database mengarah ke SQLite (`DB_CONNECTION=sqlite`, tanpa perlu password database) dan zona waktu `APP_TIMEZONE=Asia/Jakarta`.
3. **Buat tautan storage publik** (agar foto barang & foto bukti peminjaman dapat diakses):
   ```bash
   php artisan storage:link
   ```
4. **Jalankan migrasi (dan seeder opsional jika memulai dari database kosong):**
   ```bash
   php artisan migrate
   # Opsional jika database belum berisi data:
   php artisan db:seed
   ```
   > **Catatan:** Repositori/lingkungan kerja lokal dapat langsung menggunakan `database/database.sqlite` yang sudah terisi data barang dan transaksi uji tanpa perlu menjalankan ulang seeder.
5. **Bangun aset frontend dan jalankan server lokal:**
   ```bash
   npm run build
   php artisan serve
   ```
   Atau jalankan mode pengembangan sekaligus (*server*, *queue*, *vite*):
   ```bash
   composer run dev
   ```
   Buka aplikasi pada browser di `http://localhost:8000`.

---

## Akun Bawaan (`DatabaseSeeder`)

| Peran | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@gudang.com` | `admin123` |
| Petugas | `petugas@gudang.com` | `petugas123` |

---

## Pengujian

Aplikasi dilengkapi 11 berkas pengujian fitur Pest pada direktori `tests/Feature/` (`AdminDashboardTest`, `BarangControllerAuditTest`, `BarangMasukKeluarTest`, `LaporanTest`, `NavigasiTest`, `PanduanTest`, `PeminjamanTest`, `PetugasDashboardTest`, `RiwayatStokControllerTest`, `TransaksiPetugasFormTest`, `ExampleTest`). Jalankan dengan perintah:

```bash
php artisan test
```
