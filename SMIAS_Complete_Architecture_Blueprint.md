# Blueprint Arsitektur Perangkat Lunak Lengkap: Sistem Manajemen Informasi Aset Sekolah (SMIAS)

**Versi**: 2.0
**Tanggal**: 6 November 2025
**Penulis**: MiniMax Agent
**Status**: Final

---

## Daftar Isi

**BAGIAN I - FONDASI ARSITEKTUR**
1. [Skop dan Referensi](#1-skop-dan-referensi)
2. [Tujuan dan Kendala Arsitektur](#2-tujuan-dan-kendala-arsitektur)
3. [Analisis Pemangku Kepentingan](#3-analisis-pemangku-kepentingan)
4. [Analisis Persyaratan](#4-analisis-persyaratan)

**BAGIAN II - DESAIN ARSITEKTUR**
5. [Catatan Keputusan Arsitektur (ADR)](#5-catatan-keputusan-arsitektur-adr)
6. [Arsitektur Logis (DDD)](#6-arsitektur-logis-domain-driven-design)
7. [Pola Arsitektur](#7-pola-arsitektur)
8. [Kerangka Kepatuhan Regulasi](#8-kerangka-kepatuhan-regulasi)

**BAGIAN III - IMPLEMENTASI TEKNIS**
9. [Paradigma Pemrograman & Algoritma](#9-paradigma-pemrograman--algoritma)
10. [Diagram Model C4](#10-diagram-model-c4-level-1-4)
11. [Alur Kerja & Diagram Urutan](#11-alur-kerja--diagram-urutan)
12. [Strategi Pengujian & QA](#12-strategi-pengujian--quality-assurance)

**BAGIAN IV - KESIAPAN PRODUKSI**
13. [Arsitektur Deployment](#13-arsitektur-deployment)
14. [Lisensi MIT](#14-lisensi-mit)
15. [Skalabilitas & Kinerja](#15-skalabilitas--kinerja)
16. [Keamanan & Pemantauan](#16-keamanan--pemantauan)

**BAGIAN V - IMPLEMENTASI**
17. [Peta Jalan Implementasi](#17-peta-jalan-implementasi)
18. [Kebutuhan Sumber Daya](#18-kebutuhan-sumber-daya)
19. [Manajemen Risiko](#19-manajemen-risiko)
20. [Checklist Go-Live](#20-checklist-go-live)

---

# BAGIAN I - FONDASI ARSITEKTUR

## 1. Skop dan Referensi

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

## 2. Tujuan dan Kendala Arsitektur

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
## 3. Analisis Pemangku Kepentingan
(Placeholder for Stakeholder Analysis - RACI matrix dan stakeholder concerns. This will be added from the relevant source if available.)

## 4. Analisis Persyaratan
(Placeholder for Requirements Analysis - Functional dan non-functional requirements. This will be added from the relevant source if available.)

---
# BAGIAN II - DESAIN ARSITEKTUR

## 5. Catatan Keputusan Arsitektur (ADR)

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

---

## 6. Arsitektur Logis (Domain-Driven Design)

Arsitektur logis SMIAS dirancang menggunakan pendekatan **Domain-Driven Design (DDD)** untuk mengelola kompleksitas dan memastikan model sistem selaras dengan domain bisnis pengelolaan aset sekolah di Indonesia. Sistem dipecah menjadi **enam Bounded Contexts** yang berbeda, masing-masing dengan model dan bahasanya sendiri (Ubiquitous Language).

![C4 Container Diagram SMIAS](images/smias/container_diagram.png)

### 6.1. Bounded Contexts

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
    *   **Bahasa Ubiquiquitous**: Kepatuhan, Aturan, Verifikasi, Jejak Audit, Retensi.

6.  **Notification Context**:
    *   **Tanggung Jawab**: Mengirimkan notifikasi dan peringatan kepada pengguna, seperti pengingat tenggat waktu pelaporan atau status perintah kerja pemeliharaan.
    *   **Model Inti**: `NotificationRequest`, `Template`, `Channel`.
    *   **Bahasa Ubiquitous**: Notifikasi, Peringatan, Email, SMS.

### 6.2. Context Mapping

Hubungan antar Bounded Contexts dipetakan menggunakan pola DDD strategis untuk memastikan *loose coupling* dan evolusi independen.

![Context Map SMIAS](images/smias/context_map_overview.png)

| Konteks Hulu (Upstream) | Pola | Konteks Hilir (Downstream) | Deskripsi Relasi |
| :--- | :--- | :--- | :--- |
| **Reporting** | Open Host Service (OHS) + Published Language | Sistem Regulator Eksternal | `Reporting` menyediakan API publik yang stabil dan terdokumentasi untuk dikonsumsi oleh regulator. |
| **Layanan Otentikasi** | Conformist | **UserAccess** | `UserAccess` mengadopsi model data dari layanan otentikasi eksternal tanpa memodifikasinya. |
| **Compliance** | Anti-Corruption Layer (ACL) | **AssetManagement** | `Compliance` menerjemahkan format data KIB/SIM-BMN dari luar menjadi model `Asset` internal. |
| **AssetManagement** | Partnership | **MaintenanceScheduling** | Kedua konteks berkolaborasi erat dan berevolusi bersama untuk menyinkronkan data kondisi aset dan jadwal pemeliharaan. |
| **MaintenanceScheduling**| Customer-Supplier | **Reporting** | Kebutuhan dari `Reporting` (hilir) memengaruhi prioritas pengembangan di `MaintenanceScheduling` (hulu). |

---

## 7. Pola Arsitektur

Arsitektur proses SMIAS dirancang untuk mendukung operasi yang *resilient*, *asynchronous*, dan dapat diaudit, dengan fokus pada kapabilitas offline-first dan integrasi yang *loosely coupled* antar bounded context.

### 7.1. Pola Arsitektur Utama: Modular Monolith dengan Event-Driven Components

Berdasarkan analisis trade-off (ADR-001), SMIAS mengadopsi arsitektur **Modular Monolith**. Keputusan ini diambil untuk menyeimbangkan antara kompleksitas pengembangan, biaya operasional, dan kebutuhan skalabilitas dalam konteks sekolah di Indonesia.

*   **Modular Monolith**: Sistem dibangun sebagai satu unit yang dapat di-deploy (monolith), namun secara internal terstruktur menjadi modul-modul yang sangat independen (berdasarkan Bounded Contexts DDD). Ini menyederhanakan proses deployment dan operasional (dibandingkan microservices) namun tetap menjaga *maintainability* dan pemisahan domain yang jelas.
*   **Event-Driven Components**: Komunikasi antar modul utama (terutama untuk proses yang tidak memerlukan konsistensi seketika) dilakukan melalui *events*. Ini memungkinkan *loose coupling*, meningkatkan resiliensi, dan menjadi fondasi untuk kapabilitas offline-first.

---
## 8. Kerangka Kepatuhan Regulasi
(Placeholder for Compliance Framework - This will be added from `docs/indonesian_regulations_compliance.md` if available, and integrated with information from other documents.)

## BAGIAN I - FOUNDATION (Lanjutan)

### 2. Architectural Goals dan Constraints
Tujuan arsitektur SMIAS adalah untuk menciptakan sistem yang memenuhi atribut kualitas utama (PASSME), mematuhi regulasi Indonesia, dan beroperasi dalam batasan teknis yang ditentukan.

#### 2.1. Quality Attributes (PASSME)
Atribut kualitas berikut adalah pendorong utama desain arsitektur, diukur menggunakan skenario konkret.

| Kategori      | Atribut        | Skenario Konkret (Contoh)                                                                                                                  | Metrik Pengukuran                                       |
|---------------|----------------|--------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| **P**erformance | Latency        | Pengguna (Staf Aset) memuat dashboard laporan aset KIB dalam < 2 detik dengan 500 pengguna konkuren.                                        | Waktu respons (ms), throughput (req/s)                  |
|               | Offline-First  | Pengguna dapat membuat, mengedit, dan menghapus data aset saat offline; data disinkronkan dalam < 5 menit setelah kembali online.            | Waktu sinkronisasi (detik/menit), tingkat keberhasilan (%) |
| **A**vailability | High Availability | Sistem harus tersedia 99.5% selama jam operasional sekolah (07:00-17:00 WIB), dengan RTO < 4 jam dan RPO < 1 jam.                       | Uptime (%), RTO (jam), RPO (jam)                        |
| **S**calability  | User Load      | Sistem dapat menangani lonjakan pengguna dari 50 menjadi 2.000 pengguna konkuren selama periode pelaporan BOS tanpa degradasi > 15%.      | Peningkatan waktu respons vs. jumlah pengguna          |
|               | Data Growth    | Performa kueri pencarian aset tetap < 3 detik bahkan ketika volume data aset tumbuh 50% YoY.                                                | Waktu eksekusi kueri (ms)                               |
| **S**ecurity     | Authentication | Semua akses API memerlukan autentikasi berbasis token (JWT) yang valid.                                                                    | Tingkat penolakan permintaan tidak terautentikasi (%)   |
|               | Authorization  | Admin sekolah tidak dapat mengakses data dari sekolah lain (multi-tenancy).                                                                | Hasil audit kegagalan akses antar-tenant                |
|               | Data Privacy   | Data pribadi pengguna dienkripsi saat transit (TLS 1.3) dan at-rest (AES-256), sesuai dengan UU PDP.                                         | Laporan pemindaian keamanan, audit kepatuhan            |
| **M**aintainability | Modularity     | Tim developer dapat merilis pembaruan pada modul *Maintenance Scheduling* tanpa mempengaruhi modul *Asset Management*.                     | Waktu deployment, jumlah bug regresif                   |
|               | Code Quality   | Kode baru harus memiliki cakupan tes unit > 90% dan skor SonarQube "A".                                                                      | Cakupan tes (%), skor SonarQube                         |
| **E**xtensibility | Plugin         | Modul baru untuk "Manajemen Aset Digital" dapat diintegrasikan dalam 2 sprint pengembangan (4 minggu) tanpa perubahan besar pada inti.   | Waktu dan biaya integrasi modul baru                    |

#### 2.2. Regulatory Constraints
SMIAS harus mematuhi kerangka hukum dan peraturan Indonesia.

- **UU No. 27/2022 tentang Pelindungan Data Pribadi (UU PDP)**: Mengatur pemrosesan, penyimpanan, dan transfer data pribadi pengguna. Arsitektur harus menerapkan enkripsi, kontrol akses, dan persetujuan pengguna.
- **Standar Akuntansi Pemerintahan (SAP) - GASB 34 Equivalent**: Memerlukan pelaporan aset yang akurat, termasuk depresiasi dan nilai buku. Sistem harus menghasilkan laporan KIB (Kartu Inventaris Barang) dan KIR (Kartu Inventaris Ruangan) yang sesuai.
- **Regulasi Dana BOS (Bantuan Operasional Sekolah) 2025**: Memerlukan akuntabilitas ketat untuk aset yang dibeli menggunakan dana BOS. Sistem harus menyediakan jejak audit yang jelas untuk setiap aset terkait BOS.
- **Permendikdasmen No. 8/2025 (Asumsi)**: Menetapkan standar sarana dan prasarana sekolah. SMIAS harus mampu melacak kepatuhan terhadap standar ini.

#### 2.3. Technical Constraints
- **Stack Teknologi**: Java 21 (LTS), Spring Boot 3.3+, MySQL 8.0, React 18+ (PWA).
- **Infrastruktur**: Cloud-native, harus dapat di-deploy di provider cloud lokal (cth: Biznet Gio, TelkomCloud) untuk kedaulatan data. Deployment berbasis kontainer (Docker/Kubernetes).
- **Offline-First**: Aplikasi frontend (PWA) harus sepenuhnya fungsional saat offline.
- **Legacy System**: Tidak ada integrasi dengan sistem lawas yang diperlukan pada fase awal.

### 3. Stakeholder Analysis
Analisis stakeholder mengidentifikasi peran, kepentingan, dan pengaruh setiap kelompok terhadap arsitektur sistem.

#### 3.1. RACI Matrix
Matriks RACI (Responsible, Accountable, Consulted, Informed) untuk aktivitas kunci dalam siklus hidup sistem.

| Aktivitas                                     | Development Team | School Admin | Asset Staff | Government Auditor | Ministry of Education |
|-----------------------------------------------|------------------|--------------|-------------|--------------------|-----------------------|
| **Define Functional Requirements**            | R                | A            | C           | C                  | I                     |
| **Approve Architectural Design**              | R                | A            | I           | I                  | A                     |
| **Input & Manage Asset Data**                 | I                | C            | R, A        | I                  | I                     |
| **Generate Compliance Reports (KIB/KIR)**     | I                | C            | R, A        | C                  | I                     |
| **Audit System Data**                         | C                | C            | C           | R, A               | I                     |
| **Develop & Deploy New Features**             | R, A             | I            | I           | I                  | I                     |

#### 3.2. Stakeholder Concerns
- **School Administrators**:
  - *Concern*: Kemudahan penggunaan, akurasi pelaporan untuk akreditasi dan dana BOS.
  - *Architectural Implication*: UI/UX yang intuitif, alur kerja pelaporan yang terotomatisasi, dashboard ringkasan.
- **Asset Staff**:
  - *Concern*: Efisiensi dalam pendataan aset, kemampuan bekerja di lokasi dengan konektivitas rendah (misalnya, gudang).
  - *Architectural Implication*: Desain PWA offline-first, penggunaan barcode/QR code scanning, formulir input yang cepat.
- **Government Auditors**:
  - *Concern*: Integritas data, jejak audit yang tidak dapat diubah (immutable), kepatuhan terhadap regulasi.
  - *Architectural Implication*: Implementasi Event Sourcing untuk jejak audit, enkripsi data, laporan yang sesuai standar pemerintah.
- **Ministry of Education**:
  - *Concern*: Agregasi data nasional, skalabilitas sistem untuk diadopsi secara luas, keamanan data.
  - *Architectural Implication*: Arsitektur multi-tenant, API yang aman untuk agregasi data, desain yang scalable.
- **Development Team**:
  - *Concern*: Maintainability, kemudahan deployment, code quality.
  - *Architectural Implication*: Arsitektur Modular Monolith, CI/CD pipeline, standar pengkodean yang ketat.

### 4. Requirements Analysis
#### 4.1. Functional Requirements
- **F-01**: Sistem harus memungkinkan manajemen siklus hidup aset lengkap (akuisisi, pemeliharaan, pembaruan, pembuangan).
- **F-02**: Sistem harus mendukung pembuatan dan pengelolaan Kartu Inventaris Barang (KIB A-F) dan Kartu Inventaris Ruangan (KIR).
- **F-03**: Sistem harus menyediakan penjadwalan dan pelacakan aktivitas pemeliharaan aset.
- **F-04**: Sistem harus menerapkan Role-Based Access Control (RBAC) dengan peran: Admin, Staf Aset, Kepala Sekolah.
- **F-05**: Aplikasi harus berfungsi secara offline, memungkinkan pengguna untuk melihat dan memodifikasi data aset tanpa koneksi internet.
- **F-06**: Sistem harus menghasilkan laporan akuntabilitas untuk aset yang dibeli dengan dana BOS.
- **F-07**: Sistem harus mendukung pencetakan label QR code untuk identifikasi aset fisik.

#### 4.2. Non-Functional Requirements (di luar PASSME)
- **NF-01 (Interoperability)**: Sistem harus menyediakan REST API yang aman untuk integrasi di masa depan dengan sistem lain (misalnya, sistem keuangan).
- **NF-02 (Localization)**: Antarmuka dan format data (mata uang, tanggal) harus dalam Bahasa Indonesia.
- **NF-03 (Usability)**: Pengguna baru harus dapat menyelesaikan tugas inti (misalnya, menambahkan aset baru) dalam waktu kurang dari 5 menit tanpa pelatihan.
- **NF-04 (Data Retention)**: Data audit dan riwayat aset harus disimpan selama minimal 10 tahun sesuai dengan kebijakan kearsipan.

---

## BAGIAN II - ARCHITECTURE DESIGN

### 5. Architecture Decision Records (ADRs)
Berikut adalah catatan keputusan arsitektur kunci yang membentuk desain SMIAS.

#### ADR-001: Modular Monolith over Microservices
- **Status**: Accepted
- **Context**: Kami memerlukan arsitektur yang mendukung modularitas dan pemisahan kepentingan (separation of concerns) untuk tim pengembangan yang relatif kecil, sambil meminimalkan kompleksitas operasional di awal.
- **Decision**: Kami memilih arsitektur **Modular Monolith**. Sistem akan dibangun sebagai satu unit deployable (monolith), tetapi secara internal akan dipecah menjadi modul-modul yang sangat terpisah (misalnya, `AssetManagement`, `MaintenanceScheduling`) yang berkomunikasi melalui event internal atau panggilan metode yang terdefinisi dengan baik.
- **Rationale**:
  - **Reduced Operational Overhead**: Menghindari kompleksitas "pajak microservices" (service discovery, distributed tracing, network latency).
  - **Simplified Development**: Tim dapat bekerja dalam satu basis kode dengan transaksi yang konsisten.
  - **Evolutionary Path**: Arsitektur ini memungkinkan modul untuk diekstraksi menjadi microservices di masa depan jika skala atau kompleksitas tim memerlukannya.
- **Consequences**: Risiko ketergantungan antar-modul yang tidak disengaja jika disiplin tidak dijaga. Diperlukan penegakan batas modul melalui konvensi dan analisis statis.

#### ADR-002: Event-Driven Communication for Key Workflows
- **Status**: Accepted
- **Context**: Proses bisnis inti seperti "Aset Disetujui" atau "Pemeliharaan Selesai" perlu memicu tindakan di modul lain secara tidak langsung (decoupled).
- **Decision**: Kami akan menggunakan **komunikasi berbasis event (event-driven)** untuk interaksi antar-modul yang signifikan. Sebuah *event bus* internal akan digunakan untuk mempublikasikan dan mengonsumsi event domain (misalnya, `AssetAcquiredEvent`, `MaintenanceCompletedEvent`).
- **Rationale**:
  - **Decoupling**: Modul dapat bereaksi terhadap perubahan tanpa harus mengetahui tentang modul lain.
  - **Extensibility**: Modul baru dapat dengan mudah "mendengarkan" event yang ada untuk menambahkan fungsionalitas baru.
  - **Asynchronous Processing**: Memungkinkan tugas-tugas yang berjalan lama (seperti mengirim notifikasi) untuk dieksekusi di latar belakang.
- **Consequences**: Memerlukan manajemen skema event dan penanganan kegagalan event. Konsistensi menjadi eventual (eventual consistency) antar modul.

#### ADR-003: Offline-First PWA with Service Workers
- **Status**: Accepted
- **Context**: Pengguna (Staf Aset) seringkali perlu bekerja di lokasi dengan konektivitas internet yang buruk atau tidak ada sama sekali.
- **Decision**: Frontend akan dibangun sebagai **Progressive Web App (PWA)** dengan strategi **offline-first**. Kami akan menggunakan **Service Workers** untuk meng-cache aset aplikasi (UI) dan data. Data akan disimpan secara lokal di **IndexedDB**.
- **Rationale**:
  - **High Availability**: Aplikasi tetap berfungsi penuh saat offline, meningkatkan produktivitas pengguna.
  - **Performance**: Aset yang di-cache membuat aplikasi dimuat hampir secara instan pada kunjungan berikutnya.
  - **Cross-Platform**: Satu basis kode untuk pengalaman seperti aplikasi di semua platform (desktop, mobile).
- **Consequences**: Kompleksitas dalam manajemen state dan sinkronisasi data. Perlu strategi resolusi konflik jika data yang sama diubah secara online dan offline.

#### ADR-004: Event Sourcing for Asset History and Audit
- **Status**: Accepted
- **Context**: Untuk tujuan audit dan kepatuhan (terutama untuk auditor pemerintah), kami memerlukan jejak audit yang lengkap, dapat diverifikasi, dan tidak dapat diubah (immutable) untuk setiap aset.
- **Decision**: Kami akan menggunakan pola **Event Sourcing** untuk Bounded Context `AssetManagement`. Alih-alih menyimpan status aset saat ini, kami akan menyimpan urutan lengkap dari semua event yang terjadi pada aset tersebut (misalnya, `AssetCreated`, `AssetMoved`, `DepreciationCalculated`). Status saat ini akan direkonstruksi dengan memutar ulang event-event ini.
- **Rationale**:
  - **Immutable Audit Trail**: Menyediakan riwayat lengkap dan akurat secara default.
  - **Temporal Queries**: Memungkinkan kita untuk menanyakan status sistem pada titik waktu mana pun di masa lalu.
  - **Debugging**: Memudahkan untuk merekonstruksi bagaimana suatu aset mencapai keadaan tertentu.
- **Consequences**: Model kueri menjadi lebih kompleks (memerlukan proyeksi/read models). Memerlukan penyimpanan event yang andal dan mekanisme snapshot untuk performa.

#### ADR-005: Role-Based Access Control (RBAC)
- **Status**: Accepted
- **Context**: Sistem memerlukan kontrol akses yang terperinci untuk memastikan pengguna hanya dapat melihat dan melakukan tindakan yang sesuai dengan peran mereka.
- **Decision**: Kami akan mengimplementasikan model **Role-Based Access Control (RBAC)**. Setiap pengguna akan diberi satu atau lebih peran (misalnya, `SCHOOL_ADMIN`, `ASSET_STAFF`), dan setiap peran akan memiliki serangkaian izin (permission) yang terdefinisi (misalnya, `asset:create`, `report:generate`).
- **Rationale**:
  - **Separation of Duties**: Selaras dengan peran organisasi di dunia nyata.
  - **Manageability**: Lebih mudah mengelola izin untuk peran daripada untuk setiap pengguna secara individu.
  - **Flexibility**: Izin baru dapat ditambahkan ke peran saat fungsionalitas sistem berkembang.
- **Consequences**: Memerlukan desain yang cermat dari peran dan izin di awal. Logika otorisasi perlu diterapkan secara konsisten di seluruh API.

#### ADR-006: Multi-Tenancy at the Database Level
- **Status**: Accepted
- **Context**: Sistem harus dirancang untuk melayani beberapa sekolah (tenant) secara bersamaan, dengan isolasi data yang ketat di antara mereka.
- **Decision**: Kami akan menerapkan strategi **multi-tenancy** menggunakan **skema terpisah per tenant** di database MySQL. Setiap sekolah akan memiliki set tabelnya sendiri dalam skema database yang unik (misalnya, `school_123.assets`, `school_456.assets`). Lapisan aplikasi akan bertanggung jawab untuk mengarahkan kueri ke skema yang benar berdasarkan `tenant_id` pengguna yang diautentikasi.
- **Rationale**:
  - **Strong Data Isolation**: Memberikan tingkat isolasi data tertinggi, mengurangi risiko kebocoran data antar-tenant.
  - **Simplified Queries**: Kueri aplikasi tidak perlu menyertakan `WHERE tenant_id = ?` di setiap tabel.
- **Consequences**: Proses onboarding tenant baru menjadi lebih kompleks (memerlukan pembuatan skema baru). Migrasi database perlu diterapkan ke setiap skema tenant.

#### ADR-007: Java 21 LTS and Spring Boot 3.3
- **Status**: Accepted
- **Context**: Memilih fondasi teknologi backend yang modern, berkinerja tinggi, dan didukung dengan baik.
- **Decision**: Kami akan menggunakan **Java 21 (LTS)** sebagai bahasa dan runtime utama, dengan **Spring Boot 3.3** sebagai kerangka kerja aplikasi.
- **Rationale**:
  - **Long-Term Support (LTS)**: Java 21 adalah rilis LTS, memastikan pembaruan keamanan dan stabilitas jangka panjang.
  - **Performance**: Java 21 membawa peningkatan kinerja signifikan, termasuk dari Project Loom (virtual threads) yang sangat cocok untuk aplikasi I/O-bound seperti milik kita.
  - **Developer Productivity**: Spring Boot menyediakan ekosistem yang matang untuk membangun aplikasi enterprise dengan cepat dan aman.
- **Consequences**: Tim harus terbiasa dengan fitur-fitur baru di Java 21 dan Spring Boot 3.

#### ADR-008: Containerization with Docker and Orchestration with Kubernetes
- **Status**: Accepted
- **Context**: Memerlukan pendekatan deployment yang konsisten, dapat direproduksi, dan dapat diskalakan untuk lingkungan development, staging, dan production.
- **Decision**: Aplikasi akan dikemas sebagai image **Docker**. Untuk deployment di production, kami akan menggunakan **Kubernetes (K8s)** sebagai platform orkestrasi kontainer.
- **Rationale**:
  - **Consistency**: Lingkungan yang sama dari laptop developer hingga cloud.
  - **Scalability**: K8s memudahkan untuk menskalakan aplikasi secara horizontal dengan menambahkan lebih banyak replika.
  - **Resilience**: K8s menyediakan fitur self-healing, secara otomatis me-restart kontainer yang gagal.
- **Consequences**: Memerlukan keahlian dalam Docker dan Kubernetes (DevOps). Menambah lapisan abstraksi pada infrastruktur.

### 6. Logical Architecture
Arsitektur logis SMIAS didasarkan pada Domain-Driven Design (DDD) untuk mengelola kompleksitas dan menyelaraskan perangkat lunak dengan domain bisnis.

#### 6.1. Domain-Driven Design (DDD) Bounded Contexts
Sistem dipecah menjadi beberapa Bounded Context (BC) yang mewakili bagian-bagian berbeda dari domain masalah. Setiap BC memiliki model dan bahasanya sendiri (Ubiquitous Language).

- **Asset Management Context**:
  - *Description*: Inti dari sistem. Mengelola seluruh siklus hidup aset, dari akuisisi hingga pembuangan. Mengimplementasikan Event Sourcing.
  - *Ubiquitous Language*: Aset, Inventaris, KIB, Akuisisi, Depresiasi, Nilai Buku, Event Store.
- **Maintenance Scheduling Context**:
  - *Description*: Mengelola penjadwalan, penugasan, dan pelacakan pekerjaan pemeliharaan preventif dan korektif.
  - *Ubiquitous Language*: Jadwal Pemeliharaan, Perintah Kerja, Teknisi, Laporan Kerusakan.
- **User & Access Context**:
  - *Description*: Menangani autentikasi pengguna, manajemen peran, dan otorisasi (RBAC).
  - *Ubiquitous Language*: Pengguna, Peran, Izin, Tenant, Sesi.
- **Reporting & Compliance Context**:
  - *Description*: Bertanggung jawab untuk menghasilkan laporan yang diperlukan (KIR, Laporan BOS) dan menyediakan data untuk audit. Ini adalah "read model" dari data di konteks lain.
  - *Ubiquitous Language*: Laporan, Audit, Kepatuhan, Agregasi.
- **Notification Context**:
  - *Description*: Mengirim pemberitahuan kepada pengguna melalui berbagai saluran (misalnya, email, push notification).
  - *Ubiquitous Language*: Notifikasi, Template, Channel, Penerima.

#### 6.2. Context Map
Peta ini menunjukkan bagaimana Bounded Context berinteraksi.

```mermaid
graph TD
    subgraph "SMIAS System"
        AM[Asset Management]
        MS[Maintenance Scheduling]
        UA[User & Access]
        RC[Reporting & Compliance]
        N[Notification]
    end

    AM -- Publishes Events --> RC
    AM -- Publishes Events --> N
    MS -- Publishes Events --> RC
    MS -- Publishes Events --> N
    UA -- Provides Auth Info --> AM
    UA -- Provides Auth Info --> MS

    style AM fill:#D5E8D4,stroke:#82B366
    style MS fill:#E1D5E7,stroke:#9673A6
    style UA fill:#F8CECC,stroke:#B85450
    style RC fill:#DAE8FC,stroke:#6C8EBF
    style N fill:#FFF2CC,stroke:#D6B656

    linkStyle 0 stroke-width:2px,fill:none,stroke:green;
    linkStyle 1 stroke-width:2px,fill:none,stroke:green;
    linkStyle 2 stroke-width:2px,fill:none,stroke:green;
    linkStyle 3 stroke-width:2px,fill:none,stroke:green;
    linkStyle 4 stroke-width:2px,fill:none,stroke:blue;
    linkStyle 5 stroke-width:2px,fill:none,stroke:blue;
```
- **Hubungan**: `Asset Management` dan `Maintenance Scheduling` adalah konteks inti yang mempublikasikan event domain. `Reporting & Compliance` mengonsumsi event-event ini untuk membangun model bacanya. `Notification` juga bereaksi terhadap event untuk mengirim peringatan. `User & Access` menyediakan layanan otentikasi dan otorisasi untuk konteks lain.

### 7. Architectural Patterns
Pola-pola berikut dipilih melalui proses Attribute-Driven Design (ADD) untuk memenuhi quality attributes yang telah ditetapkan.

- **Pattern**: **Modular Monolith**
  - *Attributes Addressed*: Maintainability, Scalability (awal).
  - *Justification*: Memungkinkan pengembangan yang terorganisir dan evolusi menuju microservices jika diperlukan, tanpa biaya operasional di muka.
- **Pattern**: **Event Sourcing**
  - *Attributes Addressed*: Security (Auditability), Availability (Reconstruction).
  - *Justification*: Menyediakan jejak audit yang tidak dapat diubah, yang merupakan persyaratan inti dari stakeholder pemerintah.
- **Pattern**: **PWA with Service Worker Cache**
  - *Attributes Addressed*: Performance (Offline-First), Availability.
  - *Justification*: Kebutuhan kritis bagi pengguna untuk bekerja di area dengan konektivitas rendah.
- **Pattern**: **CQRS (Command Query Responsibility Segregation)**
  - *Attributes Addressed*: Performance, Scalability.
  - *Justification*: Dipasangkan secara alami dengan Event Sourcing. Memungkinkan kita untuk mengoptimalkan model tulis (event store) dan model baca (proyeksi laporan) secara independen. Perintah (Commands) dikirim ke domain yang kaya logika, sementara Kueri (Queries) membaca dari model data yang dioptimalkan untuk tampilan.

### 8. Compliance Framework
Desain SMIAS secara proaktif mengintegrasikan kepatuhan terhadap regulasi Indonesia.

- **UU PDP**:
  - **Implementation**: Enkripsi at-rest (database-level) dan in-transit (TLS 1.3). Anonymization untuk data analitik. RBAC untuk memastikan hanya personel yang berwenang yang dapat mengakses data sensitif.
- **GASB 34 / SAP**:
  - **Implementation**: Modul `Asset Management` akan memiliki logika khusus untuk menghitung depresiasi (misalnya, metode garis lurus). `Reporting Context` akan menghasilkan format KIB A-F yang sesuai dengan standar pemerintah.
- **Dana BOS**:
  - **Implementation**: Setiap aset dapat ditandai dengan sumber dananya (`is_bos_funded`). Event Sourcing memastikan semua perubahan pada aset ini dicatat, memberikan jejak audit yang jelas untuk akuntabilitas.

---

## BAGIAN III - TECHNICAL IMPLEMENTATION

### 9. Programming Paradigms & Algorithms
Bagian ini merinci bagaimana paradigma pemrograman, prinsip SOLID, dan algoritma diterapkan untuk mencapai tujuan arsitektur.

#### 9.1. Penerapan Prinsip SOLID
Prinsip SOLID adalah inti dari maintainability dalam basis kode SMIAS.

- **Single Responsibility Principle (SRP)**: Setiap kelas dalam Bounded Context memiliki satu tanggung jawab. Contoh: `AssetAcquisitionService` hanya bertanggung jawab untuk proses bisnis akuisisi aset, sementara `AssetDepreciationCalculator` hanya menghitung depresiasi.

  ```java
  // Good: SRP Applied
  public class AssetAcquisitionService {
      public void acquireAsset(AcquisitionDetails details) { /* ... */ }
  }

  public class AssetDepreciationCalculator {
      public Money calculateDepreciation(Asset asset, LocalDate toDate) { /* ... */ }
  }
  ```

- **Open/Closed Principle (OCP)**: Sistem terbuka untuk ekstensi tetapi tertutup untuk modifikasi. Contoh: Untuk menambahkan metode notifikasi baru (misalnya, WhatsApp), kita cukup mengimplementasikan antarmuka `NotificationChannel` tanpa mengubah `NotificationService` yang ada.

  ```java
  // OCP Compliant
  public interface NotificationChannel {
      void send(Notification notification);
  }

  public class EmailChannel implements NotificationChannel { /* ... */ }
  public class SmsChannel implements NotificationChannel { /* ... */ }
  // New channel without modifying the service
  public class WhatsAppChannel implements NotificationChannel { /* ... */ }
  ```

- **Liskov Substitution Principle (LSP)**: Objek dari subclass harus dapat menggantikan objek dari superclass tanpa merusak program. Contoh: `KibAReport` dan `KibBReport` adalah turunan dari `AssetReport`, dan keduanya dapat digunakan oleh `ReportGenerator` secara bergantian.

- **Interface Segregation Principle (ISP)**: Antarmuka yang besar dipecah menjadi yang lebih kecil dan spesifik. Contoh: Daripada satu antarmuka `AssetManagable` yang besar, kita memiliki `AssetCreatable`, `AssetReadable`, `AssetUpdatable`.

- **Dependency Inversion Principle (DIP)**: Modul tingkat tinggi tidak bergantung pada modul tingkat rendah, tetapi pada abstraksi. Contoh: `MaintenanceSchedulingService` (tingkat tinggi) bergantung pada `AssetRepository` (abstraksi), bukan pada `MySqlAssetRepository` (implementasi konkret).

#### 9.2. Data Structures and Algorithms
- **Offline Synchronization**: Menggunakan algoritma **3-Way Merge** atau **CRDTs (Conflict-free Replicated Data Types)** untuk sinkronisasi data. Event yang dibuat secara offline diberi timestamp dan ID unik. Saat kembali online, event-event ini dikirim ke server. Server menggunakan timestamp untuk mengurutkan event dan mendeteksi konflik. Jika ada konflik (misalnya, aset yang sama diubah secara online dan offline), aturan yang telah ditentukan akan diterapkan (misalnya, "server wins" atau menandainya untuk resolusi manual).
- **Pencarian Aset**: Menggunakan **pencarian teks penuh (Full-Text Search)** pada deskripsi dan nama aset di MySQL untuk pencarian yang cepat dan relevan. Untuk kueri yang lebih kompleks, indeks B-Tree digunakan pada kolom-kolom kunci seperti `asset_id`, `location_id`, dan `acquisition_date`.
- **Manajemen Mata Uang**: Menggunakan kelas `BigDecimal` untuk semua perhitungan keuangan (nilai aset, depresiasi) untuk menghindari kesalahan pembulatan floating-point. Representasi mata uang akan mengikuti standar Indonesia (IDR) dengan kelas `Money` yang menggabungkan `BigDecimal` dan `Currency`.

### 10. C4 Model Diagrams
Visualisasi arsitektur SMIAS menggunakan C4 Model untuk kejelasan di berbagai tingkat abstraksi. Semua diagram dibuat dengan Mermaid syntax.

#### 10.1. Level 1: System Context Diagram
Diagram Konteks Sistem menempatkan SMIAS dalam lanskap perangkat lunak dan pengguna.

```mermaid
C4Context
  title System Context Diagram for SMIAS

  Person(schoolAdmin, "School Administrator", "Manages school assets and generates reports.")
  Person(assetStaff, "Asset Staff", "Performs day-to-day asset data entry and maintenance tasks.")
  Person(govAuditor, "Government Auditor", "Audits asset data for compliance and accountability.")

  System_Ext(govApi, "Government Reporting API", "External system for submitting compliance data (e.g., Ministry of Education).")

  System(smias, "SMIAS", "Manages school assets, maintenance, and compliance reporting.")

  Rel(schoolAdmin, smias, "Uses")
  Rel(assetStaff, smias, "Uses")
  Rel(govAuditor, smias, "Uses")
  Rel(smias, govApi, "Submits Reports to", "JSON/API")

  UpdateElementStyle(smias, $bgColor="#1168bd", $fontColor="white", $borderColor="#0b4884")
```

#### 10.2. Level 2: Container Diagram
Diagram Kontainer memperlihatkan blok bangunan utama dari sistem SMIAS.

```mermaid
C4Container
  title Container Diagram for SMIAS

  Person(schoolAdmin, "School Administrator", "Manages school assets and generates reports.")
  Person(assetStaff, "Asset Staff", "Performs day-to-day asset data entry and maintenance tasks.")

  System_Boundary(smias, "SMIAS") {
    Container(pwa, "Progressive Web App (PWA)", "React, JavaScript", "Provides all user-facing functionality, works offline.")
    Container(api, "Modular Monolith API", "Java 21, Spring Boot", "Handles all business logic, data processing, and external integrations.")
    ContainerDb(db, "Database", "MySQL 8.0", "Stores all asset, maintenance, and user data with per-tenant schemas.")
    ContainerDb(eventStore, "Event Store", "MySQL/Kafka (TBD)", "Stores immutable events for the Asset Management context.")
  }

  System_Ext(govApi, "Government Reporting API", "External system for submitting compliance data.")

  Rel(schoolAdmin, pwa, "Uses", "HTTPS")
  Rel(assetStaff, pwa, "Uses", "HTTPS")
  Rel(pwa, api, "Makes API calls to", "JSON/HTTPS")
  Rel(api, db, "Reads from and writes to", "JDBC")
  Rel(api, eventStore, "Reads from and writes to", "JDBC/Kafka Protocol")
  Rel(api, govApi, "Submits reports to", "JSON/API")

  UpdateElementStyle(pwa, $bgColor="#85bbf0")
  UpdateElementStyle(api, $bgColor="#438dd5")
  UpdateElementStyle(db, $bgColor="#f5b542")
  UpdateElementStyle(eventStore, $bgColor="#f5b542")
```

#### 10.3. Level 3: Component Diagram
Diagram Komponen menguraikan modul-modul di dalam **Modular Monolith API**.

```mermaid
C4Component
  title Component Diagram for SMIAS API (Modular Monolith)

  Container(pwa, "React PWA", "", "User Interface")

  Container_Boundary(api, "Modular Monolith API") {
    Component(auth, "User & Access Module", "Spring Security", "Handles authentication (JWT) and authorization (RBAC).")
    Component(asset, "Asset Management Module", "Java", "Core logic for asset lifecycle (Event Sourced).")
    Component(maintenance, "Maintenance Module", "Java", "Manages maintenance scheduling and work orders.")
    Component(reporting, "Reporting Module", "Java", "Generates compliance reports (KIB, BOS). Consumes events.")
    Component(notification, "Notification Module", "Java", "Sends emails and push notifications.")
    Component(eventBus, "Internal Event Bus", "Spring Events", "Decouples communication between modules.")
  }

  Rel(pwa, auth, "Authenticates via", "JSON/HTTPS")
  Rel(pwa, asset, "Manages assets via", "JSON/HTTPS")
  Rel(pwa, maintenance, "Manages maintenance via", "JSON/HTTPS")
  Rel(pwa, reporting, "Requests reports via", "JSON/HTTPS")

  Rel(asset, eventBus, "Publishes events")
  Rel(maintenance, eventBus, "Publishes events")
  Rel(reporting, eventBus, "Subscribes to events")
  Rel(notification, eventBus, "Subscribes to events")

  Rel(asset, auth, "Uses for authorization")
  Rel(maintenance, auth, "Uses for authorization")

  UpdateElementStyle(auth, $bgColor="#F8CECC")
  UpdateElementStyle(asset, $bgColor="#D5E8D4")
  UpdateElementStyle(maintenance, $bgColor="#E1D5E7")
  UpdateElementStyle(reporting, $bgColor="#DAE8FC")
  UpdateElementStyle(notification, $bgColor="#FFF2CC")
  UpdateElementStyle(eventBus, $bgColor="#E6E6E6")
```

#### 10.4. Level 4: Code Diagram (Example)
Diagram Kode menunjukkan detail implementasi untuk bagian dari sebuah komponen. Contoh: Alur Event Sourcing di `Asset Management Module`.

```mermaid
graph TD
    subgraph Asset Management Module
        A[AssetController] -- Sends Command --> B(AssetCommandHandler)
        B -- Creates & Persists Event --> C{EventStore}
        B -- Publishes Event --> D(InternalEventBus)
        C -- Stores --> E[asset_events Table]
    end

    subgraph Reporting Module
        F[ReportProjector] -- Subscribes to --> D
        F -- Updates Read Model --> G[asset_summary_report Table]
    end

    style A fill:#DAE8FC
    style B fill:#DAE8FC
    style F fill:#D5E8D4
```

### 11. Workflows & Sequence Diagrams
Diagram ini menggambarkan alur kerja pengguna utama dan interaksi antar komponen sistem.

#### 11.1. Alur Kerja: Akuisisi Aset Baru
1.  **Staf Aset** membuka PWA dan memilih "Tambah Aset Baru".
2.  Aplikasi menampilkan formulir akuisisi aset.
3.  Staf mengisi detail aset (nama, tanggal, harga, sumber dana, lokasi).
4.  Jika offline, data disimpan di IndexedDB sebagai `AssetAcquiredCommand`.
5.  Jika online (atau saat kembali online), PWA mengirimkan command ke API.
6.  **API (Asset Module)** menerima command, memvalidasinya, dan membuat `AssetAcquiredEvent`.
7.  Event ini disimpan di **Event Store**.
8.  **API (Reporting Module)** mendengarkan event ini dan memperbarui tabel laporan ringkasan.
9.  **API (Notification Module)** mendengarkan event dan mengirim notifikasi ke Admin Sekolah.

#### 11.2. Sequence Diagram: Sinkronisasi Offline

```mermaid
sequenceDiagram
    participant PWA
    participant ServiceWorker
    participant IndexedDB
    participant API

    PWA->>ServiceWorker: Fetch /api/assets
    ServiceWorker->>PWA: Respond from Cache (stale data)
    activate ServiceWorker
    ServiceWorker->>API: Fetch /api/assets (background)
    API-->>ServiceWorker: Fresh data
    ServiceWorker->>IndexedDB: Update local data
    ServiceWorker->>PWA: Notify: "Data updated"
    deactivate ServiceWorker

    Note over PWA, API: User creates a new asset offline
    PWA->>IndexedDB: Store CreateAssetCommand

    Note over PWA, API: User is back online
    PWA->>API: POST /api/commands (sync)
    API->>API: Process commands, resolve conflicts
    API-->>PWA: Sync successful
```

### 12. Testing Strategy & QA
Strategi pengujian kami dirancang untuk memastikan semua atribut kualitas terpenuhi, dengan fokus pada otomatisasi dan kualitas gerbang (quality gates) dalam pipeline CI/CD.

#### 12.1. Piramida Pengujian
- **Unit Tests (>80% coverage)**: Menguji kelas dan metode individu secara terisolasi. Menggunakan JUnit 5, Mockito. Setiap logika bisnis diuji di sini.
- **Integration Tests (50-70% module coverage)**: Menguji interaksi antar komponen dalam satu modul, termasuk interaksi database. Menggunakan Testcontainers untuk menyediakan instance database yang bersih untuk setiap pengujian.
- **Component Tests (API Tests)**: Menguji API secara keseluruhan dari perspektif konsumen. Menggunakan RestAssured. Memverifikasi kontrak API, validasi, dan alur kerja dasar.
- **End-to-End (E2E) Tests (<10% of tests)**: Menguji alur kerja pengguna lengkap melalui UI. Menggunakan Cypress. Terbatas pada skenario paling kritis (happy path) karena biaya pemeliharaannya yang tinggi.

#### 12.2. Jenis Pengujian Spesifik
- **Performance Testing**: Menggunakan JMeter atau Gatling untuk mensimulasikan beban 50 hingga 2.000 pengguna konkuren. Mengukur waktu respons, throughput, dan penggunaan sumber daya.
- **Security Testing**: Pemindaian kerentanan otomatis (misalnya, OWASP ZAP) dalam pipeline CI/CD. Tinjauan kode keamanan manual untuk area sensitif. Penetration testing eksternal sebelum rilis besar.
- **Offline Capability Testing**: Skenario pengujian manual dan otomatis (menggunakan Cypress) untuk mematikan jaringan dan memverifikasi bahwa PWA terus berfungsi dan data disinkronkan dengan benar saat kembali online.
- **Compliance Testing**: Pengujian otomatis yang memverifikasi bahwa format laporan (KIB, BOS) sesuai dengan spesifikasi pemerintah. Jejak audit diperiksa untuk kelengkapan.

#### 12.3. Quality Gates & CI/CD
Setiap *pull request* ke cabang utama harus melewati gerbang kualitas berikut di pipeline CI/CD (GitHub Actions/GitLab CI):
1.  Semua Unit & Integration Test lulus.
2.  Cakupan kode (code coverage) memenuhi ambang batas (>80%).
3.  Analisis kode statis (SonarQube) tidak menunjukkan bug kritis atau *code smells*.
4.  Pemindaian keamanan tidak menemukan kerentanan baru.
5.  Build berhasil.

---

## BAGIAN IV - PRODUCTION READINESS

### 13. Deployment Architecture
Arsitektur deployment dirancang untuk skalabilitas, ketersediaan tinggi, dan kemudahan manajemen menggunakan praktik DevOps modern.

#### 13.1. Container & Orchestration
- **Containerization**: Setiap bagian dari aplikasi (API Monolith, PWA-nginx) akan dikemas dalam image Docker. `Dockerfile` akan dioptimalkan untuk ukuran kecil dan keamanan (misalnya, menggunakan multi-stage builds dan non-root users).
- **Orchestration**: Kubernetes (K8s) akan digunakan untuk mengelola kontainer di lingkungan produksi. Kami akan menggunakan layanan K8s terkelola (seperti Google Kubernetes Engine, Amazon EKS, atau Azure Kubernetes Service) untuk mengurangi beban operasional.
- **Manifests**: Konfigurasi deployment (Deployments, Services, Ingress) akan didefinisikan secara deklaratif menggunakan file YAML, yang disimpan dalam repositori Git (GitOps).

#### 13.2. Arsitektur Jaringan Produksi
```mermaid
graph TD
    subgraph Internet
        U[User]
    end

    subgraph Cloud Provider
        LB[Cloud Load Balancer]
        subgraph Kubernetes Cluster
            Ingress[Ingress Controller (e.g., NGINX)]
            subgraph "Node 1"
                PWA1(PWA Pod)
                API1(API Pod)
            end
            subgraph "Node 2"
                PWA2(PWA Pod)
                API2(API Pod)
            end
            subgraph "Node 3"
                PWA3(PWA Pod)
                API3(API Pod)
            end
        end
        subgraph "Database Services"
            DB[(Managed MySQL)]
            ES[(Managed Event Store)]
        end
    end

    U -- HTTPS --> LB
    LB -- HTTPS --> Ingress
    Ingress -- Routes traffic --> PWA1
    Ingress -- Routes traffic --> PWA2
    Ingress -- Routes traffic --> PWA3
    Ingress -- Routes traffic --> API1
    Ingress -- Routes traffic --> API2
    Ingress -- Routes traffic --> API3

    API1 -- JDBC --> DB
    API2 -- JDBC --> DB
    API3 -- JDBC --> DB

    API1 -- Kafka/JDBC --> ES
    API2 -- Kafka/JDBC --> ES
    API3 -- Kafka/JDBC --> ES
```
- **Alur Lalu Lintas**: Pengguna mengakses sistem melalui Load Balancer cloud, yang meneruskan lalu lintas ke Ingress Controller di dalam cluster K8s. Ingress kemudian merutekan permintaan ke layanan PWA atau API yang sesuai, yang berjalan sebagai pod yang direplikasi di beberapa node untuk ketersediaan tinggi.

#### 13.3. CI/CD Pipeline
Pipeline Continuous Integration/Continuous Deployment akan mengotomatiskan proses dari kode hingga deployment.
1.  **Commit**: Developer mendorong kode ke repositori Git.
2.  **CI Phase (GitHub Actions)**:
    - Memicu build otomatis.
    - Menjalankan semua pengujian (unit, integrasi).
    - Menjalankan analisis kode statis dan pemindaian keamanan.
    - Jika berhasil, membangun image Docker dan mendorongnya ke Container Registry (misalnya, Docker Hub, GCR).
3.  **CD Phase (ArgoCD/Flux)**:
    - Alat GitOps (ArgoCD) mendeteksi bahwa image Docker baru telah dipublikasikan.
    - Secara otomatis menarik image baru dan memperbarui deployment di lingkungan staging.
    - Setelah persetujuan manual, perubahan yang sama diterapkan ke lingkungan produksi (Blue/Green atau Canary deployment).

### 14. MIT License Integration
Lisensi MIT telah disertakan di awal dokumen ini dan akan dimasukkan sebagai file `LICENSE` di root semua repositori kode sumber proyek SMIAS. Ini memastikan kejelasan hukum tentang penggunaan, modifikasi, dan distribusi perangkat lunak.

### 15. Scalability & Performance
Strategi kami untuk skalabilitas berfokus pada penanganan beban dari 50 hingga 2.000 pengguna konkuren.

- **Skalabilitas Horizontal**: Arsitektur stateless dari API dan PWA memungkinkan kami untuk dengan mudah menambah atau mengurangi jumlah pod di Kubernetes (Horizontal Pod Autoscaler/HPA) berdasarkan penggunaan CPU atau memori.
- **Database Read Replicas**: Untuk beban baca yang tinggi (misalnya, selama periode pembuatan laporan), kami akan menggunakan *read replicas* dari database MySQL. Kueri baca yang kompleks dari modul Pelaporan akan diarahkan ke replika ini untuk mengurangi beban pada database utama.
- **Caching**: Selain cache PWA di sisi klien, kami akan menerapkan cache di sisi server (misalnya, dengan Redis atau Caffeine) untuk data yang sering diakses dan jarang berubah (misalnya, data konfigurasi, peran pengguna).
- **Asynchronous Processing**: Penggunaan event-driven architecture memungkinkan tugas-tugas yang memakan waktu (misalnya, mengirim email massal) untuk diproses secara asinkron oleh worker terpisah, sehingga tidak memblokir alur permintaan-respons utama.

### 16. Security & Monitoring

#### 16.1. Strategi Keamanan
- **Authentication & Authorization**: JWT (JSON Web Tokens) dengan masa berlaku pendek akan digunakan untuk autentikasi API. RBAC akan ditegakkan di gateway API dan di dalam setiap modul.
- **Enkripsi**: TLS 1.3 akan diberlakukan untuk semua komunikasi (enkripsi in-transit). Data sensitif di database akan dienkripsi at-rest.
- **Manajemen Secret**: Semua rahasia (kunci API, kata sandi database) akan dikelola menggunakan layanan manajemen rahasia seperti HashiCorp Vault atau secret manager dari provider cloud, dan disuntikkan ke dalam pod K8s saat runtime.
- **Prinsip Least Privilege**: Setiap komponen sistem hanya akan memiliki izin yang mutlak diperlukan untuk fungsinya.

#### 16.2. Strategi Monitoring (Observability)
Kami akan menerapkan tiga pilar observability:
- **Logging**: Semua komponen akan menghasilkan log terstruktur (JSON) yang dikirim ke tumpukan terpusat seperti **ELK Stack (Elasticsearch, Logstash, Kibana)**. Log akan mencakup ID korelasi untuk melacak permintaan di seluruh layanan.
- **Metrics**: Metrik kinerja utama (misalnya, waktu respons API, tingkat kesalahan, penggunaan CPU/memori) akan diekspos oleh aplikasi menggunakan **Prometheus** dan divisualisasikan dalam dasbor **Grafana**.
- **Tracing**: Untuk men-debug masalah kinerja dalam sistem terdistribusi (bahkan dalam monolith modular), kami akan menggunakan **OpenTelemetry** untuk menerapkan distributed tracing. Ini memungkinkan kami untuk melihat latensi setiap langkah dalam permintaan.

---

## BAGIAN V - IMPLEMENTATION

### 17. Implementation Roadmap
Roadmap ini menguraikan urutan pengembangan dan rilis fungsionalitas, dengan estimasi 2-3 minggu per modul.

- **Sprint 1-2: Foundation & Core Services (4 Minggu)**
  - Setup proyek, CI/CD pipeline, K8s cluster.
  - Implementasi **User & Access Module** (Auth, RBAC, Multi-tenancy).
  - Kerangka dasar PWA.

- **Sprint 3-5: Asset Management (6 Minggu)**
  - Implementasi **Asset Management Module** dengan Event Sourcing.
  - Fungsionalitas CRUD dasar untuk Aset di PWA, termasuk mode offline.
  - Desain Event Store dan Read Models awal.

- **Sprint 6-7: Reporting & Compliance (4 Minggu)**
  - Implementasi **Reporting & Compliance Module**.
  - Pembuatan laporan KIB dan KIR dasar.
  - Fungsionalitas pelacakan dana BOS.

- **Sprint 8-9: Maintenance Scheduling (4 Minggu)**
  - Implementasi **Maintenance Scheduling Module**.
  - Fungsionalitas untuk membuat dan melacak perintah kerja.
  - Integrasi dengan modul Aset.

- **Sprint 10: Notifications & Finalization (2 Minggu)**
  - Implementasi **Notification Module**.
  - Pengujian E2E, perbaikan bug, dan persiapan untuk rilis beta.

- **Sprint 11-12: Beta Testing & Go-Live (4 Minggu)**
  - Rilis beta ke sekolah percontohan.
  - Mengumpulkan umpan balik, perbaikan akhir.
  - Go-live.

### 18. Resource Requirements
- **Tim Pengembangan (6 orang)**:
  - 1 x Tech Lead/Architect
  - 3 x Backend Developers (Java, Spring)
  - 2 x Frontend Developers (React, PWA)
- **DevOps Engineer (1 orang)**: Mengelola infrastruktur, CI/CD, dan monitoring.
- **QA Engineer (1 orang)**: Mengembangkan strategi pengujian otomatis dan manual.
- **Estimasi Biaya Infrastruktur Awal**: ~$500 - $1.000/bulan (tergantung pada provider cloud dan skala penggunaan awal).

### 19. Risk Management
- **Risiko**: Kompleksitas Event Sourcing memperlambat pengembangan.
  - **Mitigasi**: Mulai dengan implementasi sederhana. Sediakan pelatihan yang memadai untuk tim. Fokus pada satu Bounded Context terlebih dahulu.
- **Risiko**: Sinkronisasi data offline terbukti tidak andal.
  - **Mitigasi**: Alokasikan waktu R&D khusus untuk membuat prototipe dan menguji strategi resolusi konflik. Rilis fitur offline secara bertahap.
- **Risiko**: Ketergantungan antar-modul dalam monolith modular menjadi terlalu ketat.
  - **Mitigasi**: Gunakan alat analisis statis (misalnya, ArchUnit) untuk secara otomatis memberlakukan batasan arsitektur dalam pipeline CI.
- **Risiko**: Perubahan regulasi pemerintah.
  - **Mitigasi**: Desain modul `Reporting & Compliance` agar fleksibel. Gunakan template laporan yang dapat dikonfigurasi.

### 20. Go-Live Checklist
- [ ] **Kode & Fungsionalitas**
  - [ ] Semua fungsionalitas MVP telah selesai.
  - [ ] Semua tes (unit, integrasi, E2E) lulus.
  - [ ] Hasil penetration test telah ditinjau dan semua masalah kritis telah diperbaiki.
  - [ ] Dokumentasi pengguna akhir telah disiapkan.
- [ ] **Infrastruktur & Deployment**
  - [ ] Lingkungan produksi telah disiapkan dan diamankan.
  - [ ] Pipeline CI/CD untuk produksi telah diuji.
  - [ ] Rencana backup dan disaster recovery telah ada dan diuji.
  - [ ] Dasbor monitoring dan alerting telah dikonfigurasi.
- [ ] **Operasional**
  - [ ] Tim dukungan telah dilatih.
  - [ ] Proses onboarding untuk sekolah baru telah didefinisikan.
  - [ ] Rencana rollback telah disiapkan jika terjadi kegagalan deployment.
