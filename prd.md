# ✍️ Product Requirements Document (PRD) - Sistem Manajemen Inventaris ATK

| Informasi Proyek | Detail |
| :--- | :--- |
| **Nama Proyek** | Sistem Manajemen Inventaris ATK (ATK-Inventory) |
| **Versi Dokumen** | 1.0 |
| **Tanggal Pembuatan** | 16 November 2025 |
| **Penanggung Jawab (PM)** | [Nama Product Manager Anda] |
| **Status Proyek** | Baru/Inisiasi |
| **Teknologi** | **Frontend:** Nuxt 3 (Vue.js), **Backend/DB:** Supabase |

---

## 1. Pendahuluan dan Tujuan

### 1.1. Latar Belakang
Perusahaan saat ini mengelola inventaris Alat Tulis Kantor (ATK) secara manual atau menggunakan alat yang tidak terintegrasi, yang seringkali menyebabkan:
* Ketidakakuratan data stok.
* Proses permintaan ATK yang lambat dan tidak efisien.
* Kesulitan dalam melakukan pengadaan ulang (re-order) tepat waktu.
* Pemborosan dan kurangnya visibilitas penggunaan.

### 1.2. Tujuan (Goals)
Tujuan utama proyek ini adalah:
1.  **Meningkatkan Akurasi Stok:** Mencapai akurasi data inventaris ATK hingga $\mathbf{98\%}$.
2.  **Efisiensi Proses:** Mengurangi waktu yang dibutuhkan untuk proses permintaan dan persetujuan ATK sebesar $\mathbf{50\%}$.
3.  **Transparansi Penggunaan:** Memberikan visibilitas real-time mengenai ketersediaan stok dan riwayat penggunaan.
4.  **Pengadaan Tepat Waktu:** Mengimplementasikan notifikasi *low-stock* untuk mencegah kehabisan ATK.

### 1.3. Sasaran Pengguna (Target Users)
* **Karyawan:** Meminta ATK untuk penggunaan pribadi/departemen.
* **Admin Inventaris/GA (General Affairs):** Mengelola stok, menerima pengiriman, memproses permintaan, dan menghasilkan laporan.
* **Manajer Departemen:** Menyetujui atau menolak permintaan ATK dari karyawan di bawahnya.

---

## 2. Fitur dan Persyaratan Fungsional (Functional Requirements)

### 2.1. Manajemen Inventaris Inti (Core Inventory Management)
| Fitur | Deskripsi | Persyaratan (ID) |
| :--- | :--- | :--- |
| **CRUD Data ATK** | Admin dapat menambah, melihat, memperbarui, dan menghapus item ATK (Nama, SKU/Kode, Kategori, Satuan, Harga Beli, Supplier). | FR-INV-001 |
| **Stok Saat Ini** | Menampilkan jumlah stok ATK *real-time* yang tersedia. | FR-INV-002 |
| **Batas Stok Minimum** | Admin dapat menetapkan batas stok minimum (*reorder point*) untuk setiap item. | FR-INV-003 |
| **Pencatatan Penerimaan** | Admin dapat mencatat penambahan stok (barang masuk) dari pembelian, termasuk tanggal, kuantitas, dan referensi faktur. | FR-INV-004 |

### 2.2. Manajemen Permintaan ATK (Request Management)
| Fitur | Deskripsi | Persyaratan (ID) |
| :--- | :--- | :--- |
| **Pengajuan Permintaan** | Karyawan dapat mengajukan permintaan ATK, memilih item dan kuantitas, serta mencantumkan tujuan/keperluan. | FR-REQ-001 |
| **Alur Persetujuan** | Permintaan harus melalui persetujuan Manajer (jika dikonfigurasi). Manajer dapat **Menyetujui** atau **Menolak**. | FR-REQ-002 |
| **Status Permintaan** | Setiap permintaan memiliki status: **Menunggu Persetujuan**, **Disetujui**, **Ditolak**, **Diproses**, **Selesai**. | FR-REQ-003 |
| **Pemrosesan Pengeluaran** | Admin dapat mencatat pengeluaran stok (barang keluar) setelah permintaan disetujui dan diserahkan kepada pemohon. | FR-REQ-004 |

### 2.3. Manajemen Pengguna dan Akses (User & Access Management)
| Fitur | Deskripsi | Persyaratan (ID) |
| :--- | :--- | :--- |
| **Login/Logout** | Pengguna dapat masuk/keluar menggunakan email perusahaan. **(Menggunakan Supabase Auth)**. | FR-AUTH-001 |
| **Otorisasi Berbasis Peran** | Sistem harus mendukung 3 peran: **Karyawan** (Hanya mengajukan), **Manajer** (Mengajukan + Menyetujui), **Admin** (Semua akses). **(Menggunakan RLS Supabase)**. | FR-AUTH-002 |
| **Manajemen Peran** | Admin dapat menetapkan dan mengubah peran pengguna. | FR-AUTH-003 |

### 2.4. Laporan dan Notifikasi (Reporting & Notifications)
| Fitur | Deskripsi | Persyaratan (ID) |
| :--- | :--- | :--- |
| **Laporan Stok** | Admin dapat melihat/mengunduh laporan stok saat ini dan riwayat pergerakan stok (in/out) dalam periode waktu. | FR-REP-001 |
| **Notifikasi Low Stock** | Sistem mengirimkan notifikasi (misalnya, via email atau *in-app*) kepada Admin jika stok suatu item mencapai batas minimum. | FR-NOTIF-001 |
| **Notifikasi Status Permintaan** | Pengguna menerima notifikasi ketika status permintaan mereka berubah (Disetujui/Ditolak/Selesai). | FR-NOTIF-002 |

---

## 3. Persyaratan Non-Fungsional (Non-Functional Requirements)

### 3.1. Kinerja dan Skalabilitas
* **Kecepatan Muat:** Waktu muat halaman (load time) harus kurang dari $\mathbf{2}$ detik.
* **Responsivitas:** Aplikasi harus berfungsi dengan baik di perangkat desktop dan seluler (responsif).
* **Skalabilitas:** Arsitektur harus mampu menangani hingga $\mathbf{500}$ pengguna aktif dan $\mathbf{100.000}$ catatan inventaris tanpa penurunan kinerja yang signifikan.

### 3.2. Keamanan (Supabase RLS)
* **Otentikasi:** Harus menggunakan sistem otentikasi standar industri (via Supabase Auth).
* **Row-Level Security (RLS):** Semua operasi database harus dilindungi oleh **RLS Supabase** untuk memastikan hanya pengguna yang berwenang (berdasarkan peran) yang dapat melihat/memodifikasi data. Contoh: Karyawan hanya dapat melihat daftar ATK dan permintaan mereka sendiri.
* **Koneksi Aman:** Semua komunikasi antara Nuxt dan Supabase harus melalui koneksi $\mathbf{SSL/TLS}$ yang aman.

### 3.3. Arsitektur Teknis
* **Frontend:** Dibangun dengan **Nuxt 3** untuk rendering cepat dan pengembang yang efisien.
* **Backend & DB:** Menggunakan **Supabase** (PostgreSQL) untuk basis data, otentikasi, dan *API*.
* **Integrasi:** Menggunakan *module* resmi `@nuxtjs/supabase` atau integrasi *client* secara langsung.
* **Pengembangan:** Menggunakan **TypeScript** untuk stabilitas kode yang lebih baik.

---

## 4. Model Data Dasar (Supabase Schema)
Berikut adalah tabel-tabel utama yang diperlukan dalam skema basis data Supabase:

| Nama Tabel | Kolom Utama | Deskripsi |
| :--- | :--- | :--- |
| **`users`** | `id` (UUID - Supabase Auth), `role` (enum: 'admin', 'manager', 'karyawan'), `department_id` | Data pengguna dan peran mereka. |
| **`items`** | `id`, `sku`, `name`, `category`, `unit`, `reorder_point`, `current_stock` | Master data ATK. |
| **`requests`** | `id`, `user_id` (FK), `manager_id` (FK, *approver*), `request_date`, `status` (enum), `notes` | Daftar permintaan ATK yang diajukan. |
| **`request_details`** | `id`, `request_id` (FK), `item_id` (FK), `quantity_requested`, `quantity_fulfilled` | Detail item dalam setiap permintaan. |
| **`stock_movements`** | `id`, `item_id` (FK), `type` (enum: 'in', 'out'), `quantity`, `reference` (faktur/req ID), `movement_date` | Mencatat semua pergerakan stok (Audit Trail). |

---

## 5. Kriteria Penerimaan (Acceptance Criteria)

Sistem dianggap berhasil dan siap dirilis jika:

1.  Admin dapat melakukan *initial stock taking* dan data $\mathbf{100\%}$ cocok dengan inventaris fisik.
2.  Proses permintaan ATK (dari pengajuan hingga stok berkurang) dapat diselesaikan dalam waktu kurang dari **10 menit** (di luar waktu persetujuan manajer).
3.  Notifikasi *low stock* terkirim secara otomatis dan *real-time* saat item mencapai *reorder point*.
4.  Semua peran pengguna hanya dapat mengakses fungsionalitas yang ditentukan oleh peran mereka (**RLS** bekerja dengan benar).

---

## 6. Ruang Lingkup (Scope)
### In Scope (Termasuk)
* Manajemen Inventaris ATK (CRUD, Stock Level, Re-order Point).
* Sistem Permintaan dan Persetujuan Sederhana.
* Otorisasi Berbasis Peran (Admin, Manajer, Karyawan).
* Laporan dasar Stok dan Pergerakan.

### Out of Scope (Tidak Termasuk - untuk Fase 1)
* Integrasi dengan sistem akuntansi atau pengadaan pihak ketiga.
* Pembuatan anggaran atau pelacakan biaya per departemen yang kompleks.
* Aplikasi seluler *native* (hanya versi *web* yang responsif).
* Pembacaan *barcode* atau *RFID* untuk stok.