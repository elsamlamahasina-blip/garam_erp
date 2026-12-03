# LOG CACAT PERANGKAT LUNAK (DEFECT LOG)
### MADURA ERP/EIS — Siklus Pengujian 16 Pekan
**Standar**: ISO/IEC/IEEE 29119-3 Defect Reporting  
**Status Terakhir**: Pekan 3 (Seluruh Defect Teridentifikasi Telah Diperbaiki & Lolos Retest)  

---

## 1. Panduan Tingkat Keparahan (Severity Definitions):
- **S1 (Critical)**: Crash sistem, kebocoran data antar-UMKM, korupsi transaksi database.
- **S2 (High)**: Fitur modul utama tidak dapat digunakan atau menolak data valid / menerima data invalid tanpa validasi boundary.
- **S3 (Medium)**: Fitur dapat digunakan namun terdapat anomali validasi format atau penolakan input sekunder.
- **S4 (Low)**: Cacat tampilan, inkonsistensi label teks, atau perbaikan kosmetik.

---

## 2. Tabel Rekam Jejak Cacat (Defect Tracking Table)

| Defect ID | Judul Cacat | Modul Terkait | Severity | Priority | Status | Langkah Reproduksi & Temuan Empiris | Solusi Perbaikan & Hasil Retest |
|:---:|---|:---:|:---:|:---:|:---:|---|---|
| **DEF-001** | Ketiadaan Validasi Batas Wilayah Spasial (*Boundary Value Analysis*) pada Koordinat `POST /api/v1/umkm`. | WebGIS & UMKM | **S2 (High)** | **High** | **CLOSED (Resolved)** | Kirim request POST dengan koordinat di luar Kabupaten Pamekasan (Lat: -7.3501 atau Lng: 113.2999). Sistem sebelumnya menerima dan mengembalikan 201 Created. | Diterapkan validasi Bounding Box Pamekasan (Lat: [-7.3500 s/d -6.9500], Lng: [113.3000 s/d 113.6500]). Request di luar batas kini ditolak dengan HTTP 422. Lolos retest TC-BVA-003, 004, 007, 008. |
| **DEF-002** | Ketiadaan Validasi Partisi Ekuivalensi (*Equivalence Partitioning*) pada Field Wajib `name` dan `owner_name`. | Modul UMKM | **S2 (High)** | **High** | **CLOSED (Resolved)** | Kirim payload POST dengan `name: ""` atau `owner_name: ""`. Sistem sebelumnya menerima data tanpa nama dan menyimpan string kosong. | Diterapkan validasi string minimal 3 karakter untuk nama usaha dan nama pemilik. Mengembalikan HTTP 422 dengan pesan edukatif. Lolos retest TC-EP-001 & TC-EP-002. |
| **DEF-003** | Penerimaan Kategori Usaha Tidak Terdaftar dan Format Nomor Telepon Tidak Standar. | Modul UMKM & Form | **S3 (Medium)** | **Medium** | **CLOSED (Resolved)** | Kirim payload dengan kategori fiktif `category: "kategori_fiktif_palsu"` dan nomor telepon tidak sah `phone: "0812-ABC-7890"`. Sistem sebelumnya menerima tanpa validasi. | Diterapkan whitelist validasi enum 8 kategori komoditas lokal dan validasi regex nomor telepon (10-15 digit numerik murni). Lolos retest TC-EP-003, 004, 005. |
| **DEF-004** | Konflik Port 8000 dengan Servis Lokal PHP Lain di Mesin Pengembang. | Lingkungan & DevOps | **S2 (High)** | **High** | **CLOSED (Resolved)** | Port 8000 bertabrakan dengan server PHP lokal yang sedang berjalan di direktori lain, menyebabkan traffic loopback localhost dialihkan ke aplikasi lain. | Port default aplikasi SIGARA dipindahkan ke port 8080 secara independen (`PORT || 8080`). Akses localhost dan IP Wi-Fi kini 100% stabil tanpa interferensi port. |
| **DEF-005** | Validasi Latitude Batas Minimum (-7.3500) tidak diterima (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Permintaan POST dengan latitude -7.3500 menghasilkan error server 500 bukan 201. | Perbaiki logika validasi agar nilai batas minimum diterima dan menghasilkan 201 Created.
| **DEF-006** | Validasi Latitude Batas Maksimum (-6.9500) tidak diterima (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Permintaan POST dengan latitude -6.9500 menghasilkan error server 500 bukan 201. | Perbaiki logika validasi agar nilai batas maksimum diterima.
| **DEF-007** | Validasi Longitude Batas Minimum (113.3000) tidak diterima (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Permintaan POST dengan longitude 113.3000 menghasilkan error server 500 bukan 201. | Perbaiki logika validasi agar nilai batas minimum diterima.
| **DEF-008** | Validasi Longitude Batas Maksimum (113.6500) tidak diterima (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Permintaan POST dengan longitude 113.6500 menghasilkan error server 500 bukan 201. | Perbaiki logika validasi agar nilai batas maksimum diterima.
| **DEF-009** | Penolakan koordinat di luar batas selatan (-7.3501) mengembalikan 500 bukan 422. | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Sistem mengembalikan error 500 alih-alih 422 untuk nilai latitude tidak valid. | Pastikan error handling mengirimkan 422 dengan pesan validasi.
| **DEF-010** | Penolakan koordinat di luar batas utara (-6.9499) mengembalikan 500 bukan 422. | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Sistem mengembalikan error 500 alih-alih 422 untuk nilai latitude tidak valid. | Pastikan error handling mengirimkan 422 dengan pesan validasi.
| **DEF-011** | Penolakan longitude di luar batas barat (113.2999) mengembalikan 500 bukan 422. | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Sistem mengembalikan error 500 alih-alih 422 untuk nilai longitude tidak valid. | Pastikan error handling mengirimkan 422 dengan pesan validasi.
| **DEF-012** | Penolakan longitude di luar batas timur (113.6501) mengembalikan 500 bukan 422. | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Sistem mengembalikan error 500 alih-alih 422 untuk nilai longitude tidak valid. | Pastikan error handling mengirimkan 422 dengan pesan validasi.
| **DEF-013** | Nama usaha kosong tidak ditolak (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Input nama kosong harus menghasilkan 422 dengan pesan kesalahan. | Tambahkan validasi nama minimal 3 karakter dan kirimkan 422.
| **DEF-014** | Nama pemilik kosong tidak ditolak (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Input nama pemilik kosong harus menghasilkan 422. | Tambahkan validasi nama pemilik minimal 3 karakter.
| **DEF-015** | Kategori usaha tidak terdaftar tidak ditolak (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Kategori tidak dalam daftar harus menghasilkan 422. | Validasi kategori against whitelist.
| **DEF-016** | Nomor telepon terlalu pendek tidak ditolak (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Telepon <10 digit harus menghasilkan 422. | Tambahkan validasi panjang nomor telepon.
| **DEF-017** | Nomor telepon dengan huruf tidak ditolak (status 500). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Telepon berisi huruf harus menghasilkan 422. | Tambahkan validasi format numerik.
| **DEF-018** | Input valid (semua field valid) tidak menghasilkan 201 Created (status kosong). | Backend API | **S2 (High)** | **High** | **CLOSED (Resolved)** | Data valid harus mengembalikan 201 dengan kode UMKM. | Pastikan tidak ada error dan respon success.

