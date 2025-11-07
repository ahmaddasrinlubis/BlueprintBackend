
# Blueprint Arsitektur Perangkat Lunak: Sistem Manajemen Informasi Aset Sekolah (SMIAS)

**Versi**: 1.0  
**Tanggal**: 6 November 2025  
**Penulis**: MiniMax Agent  
**Status**: Final

---

## Lisensi

MIT License

Copyright (c) 2025 MiniMax Agent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 1. Scope dan Referensi

### 1.1. Tujuan Sistem

Sistem Manajemen Informasi Aset Sekolah (SMIAS) adalah solusi perangkat lunak komprehensif yang dirancang untuk membantu lembaga pendidikan K-12 di Indonesia dalam mengelola seluruh siklus hidup aset mereka. Tujuan utama dari SMIAS adalah:

1.  **Sentralisasi dan Digitalisasi Inventaris**: Menyediakan platform terpusat untuk mencatat, melacak, dan mengelola semua aset sekolah, termasuk peralatan, furnitur, buku, aset Teknologi Informasi (TI), dan peralatan laboratorium.
2.  **Kepatuhan Regulasi**: Memastikan kepatuhan penuh terhadap regulasi pemerintah Indonesia terkait pengelolaan aset dan pelaporan keuangan, termasuk pelaporan Bantuan Operasional Sekolah (BOS) dan Barang Milik Negara (BMN).
3.  **Peningkatan Akuntabilitas dan Transparansi**: Menciptakan jejak audit yang lengkap dan transparan untuk setiap aset, mulai dari pengadaan hingga penghapusan, untuk mendukung audit internal dan eksternal.
4.  **Efisiensi Operasional**: Mengotomatiskan proses manual, seperti penjadwalan pemeliharaan, pelacakan peminjaman, dan pembuatan laporan, untuk mengurangi beban kerja staf administrasi.
5.  **Dukungan Pengambilan Keputusan**: Menyediakan data dan analisis yang akurat untuk membantu manajemen sekolah dalam membuat keputusan strategis terkait pengadaan, pemeliharaan, dan penghapusan aset.

Sistem ini dirancang untuk dapat dioperasikan dalam kondisi konektivitas internet yang tidak stabil (offline-first), dilokalkan sepenuhnya untuk Bahasa Indonesia, dan dapat diskalakan untuk melayani sekolah dengan populasi siswa dari 50 hingga 2000.

### 1.2. Referensi

Arsitektur dan fungsionalitas SMIAS didasarkan pada analisis mendalam terhadap serangkaian dokumen persyaratan, regulasi, dan praktik terbaik industri. Dokumen-dokumen referensi utama meliputi:

**Regulasi Pemerintah Indonesia:**

*   **UU No. 27 Tahun 2022** tentang Pelindungan Data Pribadi (UU PDP).
*   **Permendikdasmen No. 8/2025** tentang Petunjuk Teknis Pengelolaan Dana Bantuan Operasional Satuan Pendidikan (BOSP).
*   **PMK No. 22/2025** tentang Penyaluran dan Pelaporan Dana Alokasi Khusus nonfisik Tunjangan Guru ASN Daerah.
*   **Permendikbud No. 67 Tahun 2015** tentang Inventarisasi dan Pelaporan Barang Milik Negara di Lingkungan Kementerian Pendidikan dan Kebudayaan.
*   **GASB Statement No. 34** sebagai acuan standar pelaporan keuangan entitas pemerintah.

**Dokumen Analisis Internal:**

*   `docs/smias_requirements_analysis.md`: Analisis persyaratan fungsional dan non-fungsional.
*   `docs/quality_attributes_analysis.md`: Analisis atribut kualitas menggunakan metodologi PASSME.
*   `docs/ddd_bounded_contexts_analysis.md`: Analisis Domain-Driven Design (DDD) dan pemetaan bounded context.
*   `docs/architectural_patterns_analysis.md`: Analisis dan perbandingan pola arsitektur.
*   `docs/indonesian_regulations_compliance.md`: Analisis kepatuhan terhadap regulasi Indonesia.
*   `docs/architecture_decision_records.md`: Catatan keputusan arsitektur (ADR).

---

## 2. Architectural Goals dan Constraints

### 2.1. Atribut Kualitas (Quality Attributes)

Atribut kualitas berikut adalah pendorong utama di balik keputusan arsitektur SMIAS, dianalisis menggunakan metodologi PASSME dan skenario terukur.

| Atribut Kualitas | Deskripsi Singkat | Target Metrik Utama |
| :--- | :--- | :--- |
| **Performance** | Kemampuan sistem merespons permintaan dengan latensi rendah. | Waktu respons rata-rata ≤ 500ms untuk operasi baca. |
| **Availability** | Kemampuan sistem untuk tetap beroperasi dengan uptime minimal. | Uptime sistem ≥ 99.5% per bulan. |
| **Scalability** | Kemampuan sistem untuk menangani pertumbuhan pengguna dan data (50-2000 siswa). | Mendukung 100.000+ aset tanpa degradasi kinerja. |
| **Security** | Perlindungan data melalui enkripsi, otentikasi, dan otorisasi. | 100% data sensitif dienkripsi (AES-256 at-rest, TLS 1.3 in-transit). |
| **Maintainability** | Kemudahan dalam memodifikasi dan memelihara kode. | Rata-rata kompleksitas siklomatik ≤ 10 per metode. |
| **Extensibility** | Kemampuan untuk menambahkan fungsionalitas baru dengan mudah. | Waktu pengembangan plugin ≤ 1 minggu untuk tipe aset standar. |
| **Reliability** | Kemampuan sistem beroperasi secara konsisten tanpa kegagalan. | Tingkat keberhasilan pemulihan error otomatis ≥ 95%. |
| **Resilience** | Kemampuan beroperasi dalam mode offline dan sinkronisasi saat online. | ≥ 95% fitur inti tersedia secara offline. |
| **Usability** | Kemudahan penggunaan dengan antarmuka berbahasa Indonesia yang intuitif. | Tingkat keberhasilan tugas pengguna ≥ 95% untuk tugas umum. |

### 2.2. Kendala (Constraints)

Arsitektur SMIAS harus beroperasi dalam batasan-batasan berikut:

| Kategori | Kendala | Implikasi Arsitektur |
| :--- | :--- | :--- |
| **Regulasi** | **Kepatuhan UU PDP**: Kewajiban melindungi data pribadi siswa dan staf. | Implementasi enkripsi, RBAC yang ketat, dan jejak audit yang tidak dapat diubah. |
| **Regulasi** | **Pelaporan BOS & BMN**: Kewajiban pelaporan triwulanan dan tahunan. | Desain modul pelaporan yang fleksibel dan terintegrasi dengan data aset. |
| **Regulasi** | **Sinkronisasi Dapodik**: Data sekolah harus sinkron per 31 Agustus. | Mekanisme sinkronisasi data terjadwal dengan Dapodik. |
| **Teknis** | **Konektivitas Internet Terbatas**: Banyak sekolah di Indonesia memiliki koneksi internet yang tidak stabil. | Arsitektur **Offline-First** adalah wajib, dengan sinkronisasi data di latar belakang. |
| **Teknis** | **Tumpukan Teknologi (Tech Stack)**: Produksi harus menggunakan Java 21, Spring Boot 3.3, MySQL 8.0, dan React. | Desain harus selaras dan mengoptimalkan penggunaan teknologi yang ditentukan. |
| **Operasional**| **Tim Dukungan Terbatas**: Sekolah mungkin tidak memiliki staf IT khusus. | Sistem harus mudah dioperasikan (low-ops) dan dipelihara. Arsitektur **Modular Monolith** lebih disukai daripada Microservices. |
| **Anggaran** | **Biaya Rendah**: Solusi harus hemat biaya dalam hal implementasi dan operasional. | Menghindari arsitektur yang memerlukan infrastruktur mahal dan kompleks. Mengoptimalkan penggunaan sumber daya cloud. |

---

## 3. Logical Architecture

Arsitektur logis SMIAS dirancang menggunakan pendekatan **Domain-Driven Design (DDD)** untuk mengelola kompleksitas dan memastikan model sistem selaras dengan domain bisnis pengelolaan aset sekolah di Indonesia. Sistem dipecah menjadi **enam Bounded Contexts** yang berbeda, masing-masing dengan model dan bahasanya sendiri (Ubiquitous Language).

![C4 Container Diagram SMIAS](docs/ddd_bounded_contexts_analysis/images/smias/container_diagram.png)

### 3.1. Bounded Contexts

1.  **AssetManagement Context**:
    *   **Tanggung Jawab**: Merupakan *core domain*. Mengelola seluruh siklus hidup aset, mulai dari pencatatan (KIB A-F, KIR), kodifikasi, mutasi (transfer, pemindahan), hingga penghapusan.
    *   **Model Inti**: `Asset`, `Room`, `Location`, `AssetCondition`, `AssetMutation`.
    *   **Bahasa Ubiquitous**: Aset, Barang, Inventaris, KIB, KIR, Ruang, Lokasi, Kondisi, Mutasi.

2.  **UserAccess Context**:
    *   **Tanggung Jawab**: Mengelola identitas, otentikasi, dan otorisasi pengguna. Mendefinisikan peran seperti Kepala Sekolah, Staf TI, Guru, dan Auditor.
    *   **Model Inti**: `Identity`, `Role`, `Permission`, `AccessPolicy`.
    *   **Bahasa Ubiquitous**: Pengguna, Peran, Izin, Sesi, Kebijakan Akses.

3.  **MaintenanceScheduling Context**:
    *   **Tanggung Jawab**: Mengelola penjadwalan dan pelaksanaan pemeliharaan aset, baik preventif maupun korektif, serta opname fisik.
    *   **Model Inti**: `MaintenanceSchedule`, `WorkOrder`, `Technician`, `Evidence`.
    *   **Bahasa Ubiquitous**: Jadwal Pemeliharaan, Perintah Kerja, Status, Teknisi, Bukti.

4.  **Reporting Context**:
    *   **Tanggung Jawab**: Menghasilkan laporan kepatuhan resmi seperti laporan BMN (LBKP, LBP) dan laporan realisasi dana BOS.
    *   **Model Inti**: `ReportRun`, `ReportBatch`, `DistributionLog`.
    *   **Bahasa Ubiquitous**: Laporan, Ekspor, Periode, LBKP, LBP, Rekonsiliasi.

5.  **Compliance Context**:
    *   **Tanggung Jawab**: Bertindak sebagai penjaga aturan dan kepatuhan. Menerapkan **Anti-Corruption Layer (ACL)** untuk menerjemahkan format data dari sistem eksternal (seperti SIM-BMN) ke model internal SMIAS.
    *   **Model Inti**: `Policy`, `Checklist`, `AuditTrail`, `RetentionPolicy`.
    *   **Bahasa Ubiquitous**: Kepatuhan, Aturan, Verifikasi, Jejak Audit, Retensi.

6.  **Notification Context**:
    *   **Tanggung Jawab**: Mengirimkan notifikasi dan peringatan kepada pengguna, seperti pengingat tenggat waktu pelaporan atau status perintah kerja pemeliharaan.
    *   **Model Inti**: `NotificationRequest`, `Template`, `Channel`.
    - **Bahasa Ubiquitous**: Notifikasi, Peringatan, Email, SMS.

### 3.2. Context Mapping

Hubungan antar Bounded Contexts dipetakan menggunakan pola DDD strategis untuk memastikan *loose coupling* dan evolusi independen.

![Context Map SMIAS](docs/ddd_bounded_contexts_analysis/images/smias/context_map_overview.png)

| Konteks Hulu (Upstream) | Pola | Konteks Hilir (Downstream) | Deskripsi Relasi |
| :--- | :--- | :--- | :--- |
| **Reporting** | Open Host Service (OHS) + Published Language | Sistem Regulator Eksternal | `Reporting` menyediakan API publik yang stabil dan terdokumentasi untuk dikonsumsi oleh regulator. |
| **Layanan Otentikasi** | Conformist | **UserAccess** | `UserAccess` mengadopsi model data dari layanan otentikasi eksternal tanpa memodifikasinya. |
| **Compliance** | Anti-Corruption Layer (ACL) | **AssetManagement** | `Compliance` menerjemahkan format data KIB/SIM-BMN dari luar menjadi model `Asset` internal. |
| **AssetManagement** | Partnership | **MaintenanceScheduling** | Kedua konteks berkolaborasi erat dan berevolusi bersama untuk menyinkronkan data kondisi aset dan jadwal pemeliharaan. |
| **MaintenanceScheduling**| Customer-Supplier | **Reporting** | Kebutuhan dari `Reporting` (hilir) memengaruhi prioritas pengembangan di `MaintenanceScheduling` (hulu). |

---

## 4. Process Architecture

Arsitektur proses SMIAS dirancang untuk mendukung operasi yang *resilient*, *asynchronous*, dan dapat diaudit, dengan fokus pada kapabilitas offline-first dan integrasi yang *loosely coupled* antar bounded context.

### 4.1. Pola Arsitektur Utama: Modular Monolith dengan Event-Driven Components

Berdasarkan analisis trade-off (ADR-001), SMIAS mengadopsi arsitektur **Modular Monolith**. Keputusan ini diambil untuk menyeimbangkan antara kompleksitas pengembangan, biaya operasional, dan kebutuhan skalabilitas dalam konteks sekolah di Indonesia. 

*   **Modular Monolith**: Sistem dibangun sebagai satu unit yang dapat di-deploy (monolith), namun secara internal terstruktur menjadi modul-modul yang sangat independen (berdasarkan Bounded Contexts DDD). Ini menyederhanakan proses deployment dan operasional (dibandingkan microservices) namun tetap menjaga *maintainability* dan pemisahan domain yang jelas.
*   **Event-Driven Components**: Komunikasi antar modul utama (terutama untuk proses yang tidak memerlukan konsistensi seketika) dilakukan melalui *events*. Ini memungkinkan *loose coupling*, meningkatkan resiliensi, dan menjadi fondasi untuk kapabilitas offline-first.

### 4.2. Alur Proses Kunci

#### Sinkronisasi Offline-First

Kapabilitas offline adalah inti dari arsitektur proses SMIAS (ADR-002), dirancang untuk menangani konektivitas yang tidak stabil.

1.  **Operasi Lokal**: Saat pengguna melakukan aksi (misalnya, memperbarui kondisi aset) secara offline, perintah tersebut tidak langsung dikirim ke server. Sebaliknya, perintah tersebut diubah menjadi sebuah *event* (misalnya, `AssetConditionUpdatedEvent`) dan disimpan dalam antrean (queue) lokal di perangkat (misalnya, menggunakan IndexedDB).
2.  **Antrean Sinkronisasi**: Sebuah *service worker* di latar belakang secara berkala memeriksa status koneksi internet.
3.  **Sinkronisasi Otomatis**: Ketika koneksi kembali tersedia, *service worker* mengirimkan *event-event* dari antrean lokal ke server secara berurutan.
4.  **Penanganan Konflik**: Server memproses setiap *event*. Jika terjadi konflik (misalnya, dua pengguna mengubah aset yang sama), sistem menggunakan strategi resolusi konflik (misalnya, *last-write-wins* berdasarkan timestamp atau menandai konflik untuk resolusi manual oleh administrator).
5.  **Event Sourcing**: Di sisi server, setiap perubahan disimpan sebagai serangkaian *event* yang tidak dapat diubah (immutable) dalam sebuah *event store*. Ini tidak hanya memfasilitasi sinkronisasi tetapi juga menyediakan jejak audit yang sempurna.

#### Alur Kerja Berbasis Peran (RBAC)

Setiap tindakan dalam sistem divalidasi terhadap peran dan izin pengguna (ADR-004).

1.  **Permintaan Aksi**: Pengguna menginisiasi sebuah aksi (misalnya, permintaan penghapusan aset).
2.  **Validasi Izin**: Middleware atau *gateway* di level aplikasi memeriksa token otentikasi pengguna dan memvalidasi apakah peran pengguna (`UserRole`) memiliki izin (`Permission`) yang diperlukan untuk aksi tersebut.
3.  **Proses Multi-Persetujuan**: Untuk aksi kritis (misalnya, penghapusan aset atau pengadaan bernilai tinggi), sistem memicu alur kerja persetujuan multi-langkah. Sebuah *event* `ApprovalRequiredEvent` dipublikasikan, dan notifikasi dikirim ke peran yang berwenang (misalnya, Kepala Sekolah dan Petugas Keuangan).
4.  **Pencatatan Keputusan**: Setiap langkah persetujuan (disetujui/ditolak) dicatat dalam jejak audit.

### 4.3. Pola Integrasi

*   **Komunikasi Sinkron (REST API)**: Digunakan untuk operasi yang memerlukan respons segera (request-response), seperti mengambil data aset untuk ditampilkan di UI atau memvalidasi input pengguna. Setiap modul dalam monolith mengekspos API internal yang jelas.
*   **Komunikasi Asinkron (Events)**: Digunakan untuk notifikasi, proses latar belakang, dan komunikasi antar bounded context yang tidak memerlukan konsistensi seketika. Contoh: `AssetManagement` mempublikasikan `AssetCreatedEvent`, yang kemudian dikonsumsi oleh `Reporting` untuk memperbarui data laporan secara asinkron.

---

## 5. Development Architecture

Arsitektur pengembangan berfokus pada kualitas kode, *maintainability*, dan kolaborasi tim melalui penerapan prinsip-prinsip desain yang ketat dan standar pengkodean.

### 5.1. Prinsip Desain SOLID

Implementasi prinsip SOLID secara ketat adalah wajib untuk semua kode yang dikembangkan untuk SMIAS (ADR-008), seperti yang dijelaskan dalam `Method Writing Code.md`.

*   **Single Responsibility Principle (SRP)**: Setiap kelas memiliki satu tanggung jawab. Contoh: `AssetRepository` hanya bertanggung jawab untuk persistensi data `Asset`, sementara `AssetService` menangani logika bisnis.
    ```java
    // UserRepository hanya untuk persistensi
    class AssetRepository {
        public void save(Asset asset) { /* ... */ }
    }

    // AssetService untuk logika bisnis
    class AssetService {
        private final AssetRepository repository;
        public Asset createAsset(...) { /* ... */ }
    }
    ```
*   **Open/Closed Principle (OCP)**: Sistem terbuka untuk ekstensi tetapi tertutup untuk modifikasi. Contoh: Menggunakan `interface` seperti `AssetCategoryHandler` memungkinkan penambahan penanganan untuk kategori aset baru tanpa mengubah kode yang ada.
    ```java
    public interface AssetCategoryHandler {
        AssetCategory getSupportedCategory();
        void processAsset(Asset asset);
    }
    ```
*   **Liskov Substitution Principle (LSP)**: Sub-tipe harus dapat menggantikan tipe dasarnya. Ini dihindari dengan lebih menyukai komposisi daripada pewarisan (inheritance) yang kaku.
*   **Interface Segregation Principle (ISP)**: Klien tidak boleh dipaksa untuk bergantung pada metode yang tidak mereka gunakan. Contoh: Memecah `interface Worker` yang besar menjadi `Workable`, `Feedable`, `Restable`.
*   **Dependency Inversion Principle (DIP)**: Modul tingkat tinggi tidak bergantung pada modul tingkat rendah, tetapi pada abstraksi. Contoh: `DataService` bergantung pada `interface Database`, bukan implementasi konkret seperti `MySqlDatabase`.
    ```java
    class DataService {
        private final Database db; // Bergantung pada abstraksi

        public DataService(Database db) { // Dependensi di-inject
            this.db = db;
        }
    }
    ```

### 5.2. Struktur Direktori dan Organisasi Kode

Kode diorganisir berdasarkan **Bounded Context** untuk mencerminkan arsitektur logis. Setiap modul konteks memiliki struktur internal yang konsisten, biasanya mengikuti pola *Layered Architecture*.

```
/src
└── main
    └── java
        └── com
            └── smias
                ├── assetmanagement
                │   ├── application // Use Cases / Application Services
                │   ├── domain      // Entities, Aggregates, Domain Services, Repositories (Interfaces)
                │   ├── infrastructure // Implementation of repositories, external services
                │   └── presentation // REST Controllers
                ├── maintenancescheduling
                │   ├── ... (struktur yang sama)
                └── ... (bounded context lainnya)
```

### 5.3. Standar Pengkodean dan Kualitas

*   **Naming Conventions**: Mengikuti standar penamaan Java yang jelas (misalnya, `UserService` untuk kelas, `calculateArea()` untuk metode).
*   **Ukuran Metode dan Kelas**: Metode harus pendek (ideal < 15 baris). Kelas harus memiliki satu tanggung jawab.
*   **Komentar**: Kode harus *self-documenting*. Komentar hanya digunakan untuk menjelaskan algoritma yang kompleks atau sebagai peringatan.
*   **Quality Gates**: Proses CI/CD akan menerapkan *quality gates* otomatis, termasuk:
    *   **Analisis Kode Statis**: Menggunakan SonarQube atau Spotbugs untuk mendeteksi *code smells* dan potensi bug.
    *   **Cakupan Tes (Test Coverage)**: Minimal 90% cakupan tes unit.
    *   **Pemeriksaan Kompleksitas**: Kompleksitas siklomatik maksimum 10 untuk setiap metode.

---

## 6. Physical Architecture

Arsitektur fisik mendefinisikan bagaimana perangkat lunak di-deploy dan dijalankan pada infrastruktur perangkat keras.

### 6.1. Arsitektur Deployment

SMIAS akan di-deploy menggunakan arsitektur berbasis cloud untuk skalabilitas, ketersediaan, dan kemudahan pengelolaan.

*   **Deployment Target**: Aplikasi Modular Monolith akan dikemas sebagai sebuah kontainer Docker.
*   **Container Orchestration**: Menggunakan layanan orkestrasi seperti Amazon ECS atau Google Kubernetes Engine (GKE) untuk mengelola deployment, scaling, dan failover kontainer aplikasi.
*   **Load Balancer**: Sebuah Application Load Balancer (ALB) akan mendistribusikan lalu lintas masuk ke beberapa instans kontainer aplikasi untuk memastikan ketersediaan dan skalabilitas.
*   **Database**: Menggunakan layanan database terkelola (Managed Database) seperti Amazon RDS for MySQL atau Google Cloud SQL for MySQL. Ini menyederhanakan manajemen database, termasuk backup, patching, dan replikasi.
*   **CDN (Content Delivery Network)**: Aset statis dari frontend (JavaScript, CSS, gambar) akan disajikan melalui CDN seperti Amazon CloudFront untuk mengurangi latensi bagi pengguna di seluruh Indonesia.

### 6.2. Desain Database

Sesuai ADR-006, SMIAS menggunakan **MySQL 8.0** dengan pendekatan hybrid:

1.  **Model Relasional**: Untuk data inti yang memerlukan transaksi ACID dan kueri kompleks (misalnya, data aset, pengguna, laporan). Tabel-tabel ini dinormalisasi untuk memastikan integritas data.

    ```sql
    -- Contoh tabel aset inti
    CREATE TABLE assets (
        id CHAR(36) PRIMARY KEY,
        name VARCHAR(255) NOT NULL,
        category ENUM('EQUIPMENT', 'FURNITURE', 'BOOKS', 'IT_ASSETS', 'LAB_EQUIPMENT'),
        status ENUM('ACTIVE', 'INACTIVE', 'MAINTENANCE', 'DISPOSED'),
        location_id CHAR(36),
        purchase_date DATE,
        purchase_price DECIMAL(15,2),
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );
    ```

2.  **Tabel Event Store**: Sebuah tabel khusus (`event_store`) digunakan untuk mengimplementasikan pola Event Sourcing. Tabel ini menyimpan semua perubahan state sebagai *events* dalam format JSON. Ini penting untuk jejak audit dan mekanisme sinkronisasi offline.

    ```sql
    -- Tabel untuk Event Sourcing
    CREATE TABLE event_store (
        event_id CHAR(36) PRIMARY KEY,
        aggregate_id CHAR(36) NOT NULL,
        event_type VARCHAR(100) NOT NULL,
        event_data JSON NOT NULL,
        event_version INT NOT NULL,
        timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );
    ```

*   **Strategi Pengarsipan**: Untuk mengelola pertumbuhan tabel `event_store`, sebuah prosedur otomatis akan mengarsipkan *event* yang lebih lama dari 2 tahun ke tabel arsip (`event_store_archive`).

### 6.3. Frontend PWA

Sesuai ADR-005, frontend adalah sebuah **Progressive Web App (PWA)** yang dibangun menggunakan **React 18+**.

*   **Service Workers**: Digunakan untuk mencegat permintaan jaringan, mengelola cache, dan mengaktifkan fungsionalitas offline.
*   **Local Storage**: Menggunakan IndexedDB (melalui library seperti `Dexie.js`) untuk menyimpan data aplikasi dan antrean sinkronisasi di sisi klien.
*   **App Manifest**: Sebuah `manifest.json` akan memungkinkan pengguna untuk "menginstal" aplikasi ke layar utama perangkat mereka, memberikan pengalaman seperti aplikasi native.
*   **Strategi Caching**: Menerapkan strategi *cache-first* untuk aset statis dan *network-first* (dengan fallback ke cache) untuk data dinamis. 

---

## 7. Scenarios

Skenario-skenario berikut mengilustrasikan bagaimana arsitektur SMIAS mendukung kasus penggunaan kunci dan memenuhi atribut kualitas yang telah ditetapkan.

### 7.1. Skenario Pengguna (Use Cases)

Skenario ini didasarkan pada analisis persyaratan fungsional dari `docs/smias_requirements_analysis.md`.

**Skenario 1: Pencatatan Aset Baru yang Dibiayai Dana BOS**

1.  **Aktor**: Petugas TU (Peran: Petugas Keuangan).
2.  **Pemicu**: Sekolah menerima pengiriman laptop baru yang dibeli menggunakan dana BOS.
3.  **Alur Proses**:
    a. Petugas TU login ke SMIAS.
    b. Memilih menu "Tambah Aset Baru".
    c. Mengisi formulir aset: kategori (Aset TI), nama (Laptop XYZ), jumlah, nomor seri, tanggal perolehan.
    d. Di bagian pembiayaan, memilih "BOS" sebagai sumber dana dan mengunggah pindaian faktur sebagai bukti.
    e. Sistem secara otomatis menghasilkan nomor inventaris unik untuk setiap laptop.
    f. Petugas TU menugaskan laptop ke laboratorium komputer (Lokasi) dengan penanggung jawab (Guru TI).
    g. Sistem mencatat transaksi ini dalam jejak audit, menghubungkan aset ke sumber dana BOS dan bukti pembeliannya.
4.  **Hasil**: Aset laptop baru tercatat, dapat dilacak, dan siap untuk audit pelaporan dana BOS.

**Skenario 2: Guru Melaporkan Kerusakan Proyektor di Kelas (Offline)**

1.  **Aktor**: Guru (Peran: Guru).
2.  **Pemicu**: Guru menemukan proyektor di ruang kelas tidak berfungsi, dan koneksi internet di area tersebut buruk.
3.  **Alur Proses**:
    a. Guru membuka aplikasi SMIAS PWA di tabletnya (yang sudah terinstal).
    b. Aplikasi berjalan dalam mode offline. Guru menavigasi ke daftar aset untuk ruang kelasnya.
    c. Guru memilih proyektor yang rusak dan mengubah statusnya menjadi "Rusak Ringan" serta menambahkan catatan "Lampu proyektor mati".
    d. Aplikasi menyimpan perubahan ini sebagai *event* di antrean sinkronisasi lokal di tablet.
    e. Ketika guru kembali ke ruang guru yang memiliki koneksi WiFi, tablet secara otomatis terhubung ke internet.
    f. *Service worker* di latar belakang mendeteksi koneksi dan mengirimkan *event* pembaruan status ke server.
    g. Di server, `MaintenanceScheduling Context` menerima `AssetConditionUpdatedEvent` dan secara otomatis membuat `WorkOrder` baru untuk perbaikan proyektor, lalu mengirim notifikasi ke Staf Pemeliharaan.
4.  **Hasil**: Laporan kerusakan berhasil dibuat meskipun dalam kondisi offline, dan proses perbaikan dapat segera ditindaklanjuti tanpa penundaan.

### 7.2. Skenario Atribut Kualitas

Skenario ini berasal dari `docs/quality_attributes_analysis.md` untuk memvalidasi desain arsitektur.

**Skenario Ketersediaan (Availability)**

*   **Sumber**: Sistem monitoring.
*   **Stimulus**: Server aplikasi utama mengalami kegagalan saat jam sibuk (500+ pengguna aktif).
*   **Artefak**: Load Balancer, Pool Server Aplikasi, Klaster Database.
*   **Lingkungan**: Produksi, dengan lalu lintas puncak.
*   **Respons**: Load balancer mendeteksi kegagalan, secara otomatis mengalihkan semua lalu lintas ke server sekunder yang standby.
*   **Ukuran Respons**: Pemulihan layanan terjadi dalam waktu **≤ 30 detik**, tanpa kehilangan data, dan sesi pengguna tetap terjaga.

**Skenario Keamanan (Security)**

*   **Sumber**: Penyerang eksternal.
*   **Stimulus**: Upaya akses tidak sah ke data pribadi siswa melalui injeksi SQL pada API pencarian aset.
*   **Artefak**: API Gateway, Service Aplikasi, Lapisan Akses Data.
*   **Lingkungan**: Sistem terekspos ke internet.
*   **Respons**: Lapisan aplikasi menggunakan *prepared statements* dan validasi input yang ketat, menolak permintaan berbahaya. Upaya serangan dicatat dalam log keamanan, dan alamat IP penyerang diblokir sementara.
*   **Ukuran Respons**: **100%** upaya injeksi SQL digagalkan. Insiden keamanan dicatat dan notifikasi dikirim ke administrator dalam waktu **≤ 1 menit**.

---

## 8. Size dan Performance Characteristics

Karakteristik ukuran dan performa SMIAS dirancang untuk memenuhi kebutuhan sekolah dengan berbagai skala, berdasarkan target metrik dari `docs/quality_attributes_analysis.md`.

### 8.1. Karakteristik Ukuran

| Metrik | Target | Catatan |
| :--- | :--- | :--- |
| **Kapasitas Pengguna** | 50 - 2.000 pengguna konkuren | Cukup untuk sekolah skala kecil hingga besar. |
| **Kapasitas Aset** | 1.000 - 100.000+ aset | Mendukung pertumbuhan inventaris dari waktu ke waktu. |
| **Volume Data** | Pertumbuhan data 10-20% per tahun | Arsitektur database harus dapat menangani pertumbuhan ini. |
| **Ukuran Aplikasi PWA** | ≤ 50 MB (setelah instalasi) | Memastikan instalasi cepat bahkan pada koneksi lambat. |

### 8.2. Karakteristik Performa

| Metrik | Target | Skenario Pengujian |
| :--- | :--- | :--- |
| **Waktu Respons Rata-Rata**| ≤ 500 ms | Kueri pencarian aset dengan filter standar. |
| **Waktu Respons Maksimum** | ≤ 2 detik | Pembuatan laporan rekap aset tahunan yang kompleks. |
| **Throughput** | 1000+ permintaan per menit | Selama jam sibuk (misalnya, awal/akhir jam sekolah). |
| **Waktu Muat Dashboard** | ≤ 3 detik (muat awal) | Dashboard administrator dengan 10+ widget. |
| **Latensi Sinkronisasi Offline** | ≤ 30 detik | Waktu yang dibutuhkan untuk menyinkronkan 10+ aksi offline setelah online. |
| **Rasio Cache Hit** | ≥ 85% | Untuk data yang sering diakses seperti daftar kategori aset dan lokasi. |

---

## 9. Quality Assessment

Penilaian kualitas arsitektur SMIAS dilakukan melalui analisis trade-off, manajemen risiko, dan rencana evaluasi berkelanjutan untuk memastikan arsitektur tetap selaras dengan tujuan bisnis dan atribut kualitas.

### 9.1. Analisis Trade-off

Keputusan arsitektur utama melibatkan trade-off yang disadari, seperti yang didokumentasikan dalam `docs/architecture_decision_records.md`.

| Trade-off | Keputusan yang Diambil | Alasan dan Mitigasi |
| :--- | :--- | :--- |
| **Kompleksitas vs. Skalabilitas** | Memilih **Modular Monolith** daripada Microservices. | **Alasan**: Microservices menawarkan skalabilitas horizontal yang superior tetapi dengan kompleksitas operasional dan biaya yang jauh lebih tinggi, yang tidak sesuai untuk konteks tim IT sekolah yang terbatas. **Mitigasi**: Desain modular memungkinkan modul yang paling "panas" untuk diekstraksi menjadi layanan terpisah di masa depan jika skala benar-benar menuntutnya. |
| **Konsistensi Data vs. Ketersediaan Offline** | Mengadopsi **Eventual Consistency** untuk sinkronisasi offline. | **Alasan**: Konsistensi seketika (strong consistency) tidak mungkin dicapai dalam arsitektur offline-first. Eventual consistency memastikan sistem tetap tersedia untuk input data saat offline. **Mitigasi**: Konflik data diminimalkan dengan timestamp dan antrean event yang berurutan. Konflik yang jarang terjadi akan ditandai untuk resolusi manual. |
| **Performa vs. Konsistensi Cache** | Menggunakan strategi **Cache-Aside (Lazy Loading)**. | **Alasan**: Ini adalah strategi caching yang paling sederhana dan memberikan peningkatan performa yang signifikan untuk operasi baca. **Mitigasi**: Risiko data usang (stale data) dikelola dengan kebijakan invalidasi cache yang cerdas (misalnya, cache di-invalidate ketika ada event perubahan data terkait) dan Time-To-Live (TTL) yang sesuai. |

### 9.2. Risiko Arsitektural dan Mitigasi

| Risiko | Deskripsi | Probabilitas | Dampak | Strategi Mitigasi |
| :--- | :--- | :--- | :--- | :--- |
| **Monolithic Sprawl** | Seiring waktu, batas antar modul dalam monolith menjadi kabur, mengarah ke "big ball of mud". | Sedang | Tinggi | 1. Terapkan aturan linting yang ketat untuk mencegah dependensi antar modul yang tidak sah. 2. Lakukan tinjauan arsitektur secara berkala. 3. Gunakan pengujian kontrak antar modul. |
| **Kompleksitas Sinkronisasi**| Logika untuk menangani urutan event, percobaan ulang (retry), dan resolusi konflik bisa menjadi sangat kompleks. | Sedang | Tinggi | 1. Lakukan Proof-of-Concept (POC) untuk validasi mekanisme sinkronisasi. 2. Implementasikan monitoring yang kuat untuk panjang antrean dan tingkat kegagalan sinkronisasi. 3. Sederhanakan aturan resolusi konflik (misalnya, default ke *last-write-wins*). |
| **Perubahan Regulasi** | Perubahan mendadak pada regulasi (UU PDP, Juknis BOS) dapat memerlukan perubahan signifikan pada sistem. | Tinggi | Tinggi | 1. Isolasi logika kepatuhan dalam **Compliance Context** dengan **Anti-Corruption Layer (ACL)**. 2. Gunakan *feature flags* untuk mengaktifkan/menonaktifkan aturan baru. 3. Alokasikan kapasitas tim untuk pemantauan dan implementasi pembaruan regulasi. |

### 9.3. Metode Evaluasi (ATAM)

Arsitektur akan dievaluasi secara formal menggunakan **Architecture Tradeoff Analysis Method (ATAM)** pada akhir setiap fase pengembangan utama. Proses ATAM akan melibatkan pemangku kepentingan (Kepala Sekolah, Petugas TU, Auditor) dan tim teknis untuk:

1.  **Menganalisis Skenario**: Menjalankan skenario (use case dan quality attribute) terhadap desain arsitektur.
2.  **Mengidentifikasi Titik Sensitivitas**: Menemukan parameter arsitektur yang perubahannya akan berdampak signifikan pada atribut kualitas (misalnya, ukuran pool koneksi database memengaruhi performa).
3.  **Mengidentifikasi Trade-off**: Memformalkan keputusan trade-off yang telah dibuat.
4.  **Menemukan Risiko**: Mengidentifikasi keputusan arsitektural yang berpotensi menyebabkan masalah di masa depan.

---

## 10. Appendices

### 10.1. Ringkasan Architecture Decision Records (ADR)

Berikut adalah ringkasan keputusan arsitektur paling signifikan yang telah dibuat untuk SMIAS.

| ID ADR | Keputusan | Alasan Utama | Tingkat Kepercayaan |
| :--- | :--- | :--- | :--- |
| **ADR-001**| **Modular Monolith dengan Komponen Event-Driven** | Biaya implementasi dan operasional 5x lebih rendah dari microservices, lebih sesuai untuk tim kecil. | Tinggi (90%) |
| **ADR-002**| **Event Sourcing untuk Offline-First** | Memastikan konsistensi data saat offline dan menyediakan jejak audit yang lengkap. | Sangat Tinggi (95%) |
| **ADR-003**| **DDD dengan 6 Bounded Contexts** | Memastikan batas domain yang jelas, mengurangi kompleksitas, dan meningkatkan *maintainability*. | Tinggi (85%) |
| **ADR-004**| **RBAC dengan Izin Fine-Grained** | Keamanan tinggi, kepatuhan terhadap UU PDP, dan pemisahan tugas yang jelas untuk 9 peran pengguna. | Sangat Tinggi (95%) |
| **ADR-005**| **React PWA untuk Frontend** | Memberikan pengalaman offline yang superior, lintas platform, dan dapat diinstal di perangkat. | Tinggi (90%) |
| **ADR-006**| **MySQL 8.0 dengan Tabel Event Store** | Teknologi yang matang, mendukung transaksi ACID dan JSON untuk event sourcing, serta banyak dukungan di Indonesia. | Sangat Tinggi (95%) |
| **ADR-007**| **Framework Kepatuhan Terotomatisasi** | Memastikan kepatuhan berkelanjutan terhadap regulasi Indonesia (UU PDP, BOS, GASB) melalui kode. | Tinggi (90%) |
| **ADR-008**| **Implementasi Prinsip SOLID yang Ketat** | Menjamin kualitas kode yang tinggi, *maintainability*, dan *testability* jangka panjang. | Sangat Tinggi (100%) |

**Tingkat Kepercayaan Arsitektur Keseluruhan: 92.5%**

### 10.2. Spesifikasi Teknis

| Komponen | Teknologi | Versi | Catatan |
| :--- | :--- | :--- | :--- |
| **Backend** | Java | 21 (LTS) | Platform yang stabil dan didukung secara luas. |
| | Spring Boot | 3.3 | Framework utama untuk membangun aplikasi monolitik modular. |
| **Database** | MySQL | 8.0 | Database relasional dengan dukungan JSON untuk event store. |
| **Frontend** | React | 18+ | Library JavaScript untuk membangun antarmuka pengguna PWA. |
| | Workbox | 6.5+ | Untuk manajemen service worker dan caching. |
| **Infrastruktur** | Docker | Terbaru | Kontainerisasi aplikasi untuk portabilitas deployment. |
| | Kubernetes/ECS | - | Orkestrasi kontainer di lingkungan cloud. |
| **CI/CD** | GitHub Actions | - | Otomatisasi proses build, test, dan deployment. |
| **Monitoring** | Prometheus & Grafana | - | Pemantauan metrik sistem dan alerting. |

### 10.3. Roadmap Implementasi

Roadmap implementasi dirancang secara bertahap untuk memberikan nilai secara iteratif dan mengelola risiko. Setiap modul/fase diperkirakan memakan waktu 2-3 minggu.

| Fase | Modul / Fokus Utama | Perkiraan Durasi | Hasil Utama |
| :--- | :--- | :--- | :--- |
| **Fase 1** | **Fondasi & Inti Aset** | 4 Minggu | - Struktur Modular Monolith.<br>- Bounded Context: `AssetManagement` & `UserAccess` (CRUD dasar).<br>- Pengaturan database MySQL. |
| **Fase 2** | **Kepatuhan & Pelaporan Awal** | 3 Minggu | - Bounded Context: `Compliance` (ACL dasar) & `Reporting` (ekspor KIB/KIR dasar).<br>- Implementasi RBAC untuk peran inti. |
| **Fase 3** | **Fungsionalitas Offline (PWA)**| 4 Minggu | - Frontend React PWA dengan service worker.<br>- Implementasi Event Sourcing dan antrean sinkronisasi offline.<br>- Pengujian di perangkat dengan koneksi tidak stabil. |
| **Fase 4** | **Manajemen Pemeliharaan** | 3 Minggu | - Bounded Context: `MaintenanceScheduling` (Work Order & Jadwal).<br>- Integrasi event dengan `AssetManagement`. |
| **Fase 5** | **Pelaporan Lanjutan & Notifikasi** | 3 Minggu | - Laporan dana BOS dan BMN yang lengkap.<br>- Bounded Context: `Notification` untuk peringatan otomatis.<br>- Dashboard analitik dasar. |
| **Fase 6** | **Pengujian, Keamanan & Deployment** | 4 Minggu | - Pengujian End-to-End dan UAT.<br>- Pengerasan keamanan (security hardening).<br>- Penyiapan infrastruktur produksi dan deployment awal (pilot). |

### 10.4. Sumber dan Referensi Eksternal

Arsitektur ini dikembangkan berdasarkan analisis dari sumber-sumber berikut:

*   [1] [The Implementation of Asset Management Concept in Educational Institutions](https://www.atlantis-press.com/article/25882330.pdf) - Atlantis Press - High Reliability
*   [2] [Assistance In School Asset Administration Through The Preparation Of Room Inventory Cards KIR](https://www.researchgate.net/publication/394913255_Assistance_In_School_Asset_Administration_Through_The_Preparation_Of_Room_Inventory_Cards_KIR_At_SD_Negeri_Inpres_Yoka_Pantai_In_Jayapura_City) - ResearchGate - Medium Reliability
*   [3] [The Use and Usefulness of School Grants: Research from Southeast Asia](https://smeru.or.id/sites/default/files/publication/rr_bos_synthesis_eng_final.pdf) - SMERU Research Institute - High Reliability
*   [4] [The Management of Facilities and Infrastructures in Educational Institution](https://www.researchgate.net/publication/374916835_The_Management_of_Facilities_and_Infrastructures_in_Educational_Institution) - ResearchGate - Medium Reliability
*   [5] [Software Architecture Methodology](https://magdamiu.com/2021/02/22/software-architecture-methodology/) - Magda Miu - High Reliability
*   [6] [Asset Management Software For Schools: Top Tools And Key Features](https://blog.invgate.com/asset-management-software-schools) - Invgate - High Reliability
*   [7] [What is Role-Based Access Control (RBAC) and Why Schools Need It](https://ilerno.com/what-is-role-based-access-control-rbac-and-why-schools-need-it/) - Ilerno - Medium Reliability
*   [8] [Strategic DDD by Example: Bounded Contexts Mapping](https://levelup.gitconnected.com/strategic-ddd-by-example-bounded-contexts-mapping-d94ffcd45954) - LevelUp - High Reliability
*   [9] [Permendikbud Nomor 67 Tahun 2015 tentang Inventarisasi dan Pelaporan Barang Milik Negara](https://sma.dikdasmen.go.id/data/files/Permendikbud%20Nomor%2067%20Tahun%202015%20Tentang%20Inventarisasi%20dan%20Pelaporan%20Barang.pdf) - Kementerian Pendidikan dan Kebudayaan - High Reliability
*   [10] [Law No. 27 of 2022 on Personal Data Protection (UU PDP)](https://www.abnrlaw.com/lib/files/IND-ENG-UU%2027-2022%20Pelindungan%20Data%20Pribadi%20(ABNR).pdf) - ABNR Law Firm - High Reliability
*   [11] [Permendikdasmen No. 8/2025 - Technical Guidelines for BOSP Fund Management](https://peraturan.bpk.go.id/Download/382901/Permendikdasmen-no-8-tahun-2025.pdf) - Ministry of Education and Culture - High Reliability
*   [12] [PMK 22/2025 - Direct Disbursement and Reporting of Non-Physical DAK Funds](https://jdih.kemenkeu.go.id/api/download/b33cb886-f6a8-481a-bd0c-ec76d3287b7b/KMK~22~Tahun~2025.pdf) - Ministry of Finance - High Reliability
*   [13] [GASB Statement No. 34 - Basic Financial Statements and Management's Discussion and Analysis](https://www.gasb.org/page/PageContent?pageId=/standards-and-guidance/pronouncements/summary-statement-no-34.html) - GASB - High Reliability
*   [14] [Attribute Driven Design in Software Architecture](https://declanbright.com/software-architecture-attribute-driven-design/) - Declan Bright - High Reliability
*   [15] [What is better? Modular Monolith vs Microservices](https://medium.com/codex/what-is-better-modular-monolith-vs-microservices-994e1ec70994) - Medium/CodeX - Medium Reliability
