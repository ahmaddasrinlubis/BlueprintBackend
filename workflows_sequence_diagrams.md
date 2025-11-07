# Blueprint Laporan: Workflows dan Sequence Diagrams SMIAS (K–12 Indonesia)

## Pendahuluan & Ruang Lingkup

Laporan ini menyajikan blueprint naratif, analitis, dan preskriptif untuk merancang, mengimplementasikan, dan menguji workflow operasional Sistem Manajemen Inventaris Aset Sekolah (SMIAS) bagi satuan pendidikan K–12 di Indonesia. Tujuannya adalah memastikan keterlacakan penuh dari perencanaan pengadaan hingga penghapusan aset, penjadwalan pemeliharaan yang efektif, kontrol akses berbasis peran yang tegas, kemampuan offline-first yang andal, serta kepatuhan pelaporan (KIB/KIR) dan akuntabilitas Bantuan Operasional Sekolah (BOS). Hasil akhir yang diharapkan adalah dokumen workflows dan sequence diagram ber-swimlanes dalam bahasa Indonesia, termasuk penanganan error/exception untuk tiap alur kritis.

Kerangka pelaporan dan kesiapan audit yang diasaskan pada praktik berbasis bukti menuntut desain sistem yang иммутабель terhadap manipulasi, taat terhadap tenggat, dan transparan terhadap pemangku kepentingan. Batasan laporan ini meliputi: ketiadaan spesifikasi endpoint integrasi regulator (misalnya API SIM-BMN/BMD atau Dapodik), variasi format KIB/KIR lintas daerah, belum adanya kebijakan depresiasi lokal yang definitif, serta ukuran performa (NFR) yang belum ditetapkan. Dengan demikian, rancangan yang disajikan mengadopsi pola integrasi dan kontrak data generik (OHS/ACL) serta template baseline yang dapat disesuaikan oleh sekolah dan otoritas daerah sebelum go-live.

![Pemetaan konteks SMIAS dan aktor ekosistem](images/smias/context_diagram.png)
*Gambar 1. Pemetaan konteks SMIAS dan aktor ekosistem*

Gambar 1 memetakan SMIAS terhadap lingkungan sekolah dan regulator. Ia menegaskan bahwa workflow operasional harus dapat menghasilkan artefak KIB/KIR yang taat формат, menyokong akuntabilitas BOS, dan menyiapkan audit trail lengkap. Dengan demikian, sekolah tidak hanya “mengelola aset”, tetapi juga “membuktikan” bahwa pengelolaan tersebut dilakukan sesuai aturan dan standar pelayanan publik[^1][^2].

[^1]: Permendikdasmen No. 8 Tahun 2025 — Petunjuk Teknis Pengelolaan Dana BOSP.  
[^2]: Audit Board of the Republic of Indonesia (BPK). Peer Review of the Audit Board of the Republic of Indonesia.

---

## Metodologi & Sumber Dasar

Rancangan workflow dan sequence diagram disusun berdasarkan pendekatan Domain-Driven Design (DDD) yang memisahkan enam bounded contexts inti: AssetManagement, MaintenanceScheduling, UserAccess (RBAC), Reporting (KIB/KIR), Compliance (kewajiban regulasi), dan Notification. Setiap konteks memiliki bahasa ubiquitius, kontrak publik, dan kebijakan internal yang mencegah pollusi model dan berjalan stabil meski konten regulasi berubah.

Alur kerja antarkonteks dipetakan menggunakan context mapping patterns: Open Host Service (OHS) + Published Language untuk Reporting ke regulator (LBKP/LBP), Conformist untuk integrasi autentikasi/identifikasi upstream, serta Anti-Corruption Layer (ACL) untuk memetakan format regulator (SIM-BMN, KIB A–F, KIR) ke model SMIAS. Untuk menjaga decoupling, event-driven integration digunakan pada MaintenanceScheduling dan Notification. pendekatan ini mengikuti praktik terbaik mikroservis dan pemisahan preocup yang jelas[^3][^4].

Prinsip auditability dan evidence-driven menjadi fondasi: setiap event penting (akuisisi, mutasi, pemeliharaan, pelaporan) harus memiliki audit trail immutable, bukti lampiran, dan status persetujuan yang tercatat.so

![Overview context map SMIAS](images/smias/context_map_overview.png)
*Gambar 2. Overview context map SMIAS*

Tabel 1 berikut merangkum pemetaan bounded contexts terhadap proses inti, peruntukkannya, dan output/artefak yang dihasilkan. Tabel ini menjadi “peta perdagangan” lintas domain yang mengarahkan desain sequence diagrams.

Tabel 1. Pemetaan bounded context → proses inti → tujuan → output/artefak
| Bounded Context | Proses Inti | Tujuan | Output/Artefak |
|---|---|---|---|
| AssetManagement | Pengadaan, Registrasi, Transfer/Usage, Disposal | Kontrol siklus hidup aset | Asset register, mutation log, evidence store |
| MaintenanceScheduling | Preventif, Korektif, Darurat | SLA, prioritas, bukti selesai | Work order, maintenance evidence |
| UserAccess (RBAC) | AuthN/AuthZ, permission check, role assignment | Least privilege, segregasi tugas | Access policy, audit akses |
| Reporting (KIB/KIR) | Generate, validasi, submit | Kepatuhan format & tenggat | KIB/KIR ekspor, DistributionLog |
| Compliance | Checklists, retention, ACL | Audit readiness, harmonisasi | ComplianceReport, RetentionPolicy |
| Notification | Pengingat tenggat, status WO, laporan | Kecepatan respons | DeliveryReceipt |

[^3]: Domain analysis for microservices (Microsoft Azure).  
[^4]: Context Mapping (DDD Crew).

---

## Arsitektur Proses SMIAS & Pemetaan Bounded Contexts

Setiap bounded context memiliki alur event dan dependensi:

- AssetManagement触发 события AssetRegistered, AssetMoved, ConditionUpdated yang dibutuhkan MaintenanceScheduling untuk penjadwalan; Reporting memanfaatkan konsolidasi asset dan mutasi untuk KIB/KIR.
- MaintenanceScheduling mengemas event WorkOrderStarted/Completed; Reporting membutuhkan status penyelesaian untuk menyusun artefak pelaporan berkala.
- Reporting berfungsi sebagai OHS dengan Published Language untuk pelaporan regulator (LBKP/LBP), menjaga kontrak stabil meski upstream berubah.
- Compliance menegakkan invariants dan ACL: mapping field regulator, validasi completeness checklist, dan retention policy.

![Alur kontainer layanan SMIAS](images/smias/container_diagram.png)
*Gambar 3. Alur kontainer layanan SMIAS*

Tabel 2 merangkum relasi antar konteks, protokol, kontrak, dan SLA — sebagai panduan integrasi teknis dan koordinasi operasional.

Tabel 2. Relasi antar konteks → protokol → kontrak → SLA
| Pasangan Konteks | Protokol | Kontrak | SLA/Syarat |
|---|---|---|---|
| AssetMgmt ↔ MaintenanceScheduling | Events + REST | AssetConditionUpdated, WorkOrder events | WO started/completed ≤ SLA |
| MaintenanceScheduling ↔ Reporting | Events | MaintenanceReport payload | Status WO terekstraksi tepat waktu |
| Reporting ↔ Regulator | REST (OHS) | OpenAPI laporan (LBKP/LBP) | Submit sesuai periodisasi |
| Compliance ↔ Regulator | ACL/Batch | Mapping KIB/KIR → SMIAS | Completeness ≥ 99% |
| UserAccess ↔ Auth Service | REST/OIDC | Auth API | Session security & audit |
| Notification ↔ School | REST/Events | Template & channel | Alert ≤ SLA pengiriman |

Pemisahan concerns ini mengikuti prinsip arsitektur yang menanggalkan kekakuan integrasi, sehingga sistem tetap adaptif terhadap perubahan format regulator atau kebutuhan operasional sekolah[^3][^4].

---

## Desain Workflow: Asset Lifecycle Management

Siklus hidup aset meliputi pengadaan (procurement), registrasi, penggunaan/transfer (usage), pemeliharaan (maintenance), hingga penghapusan (disposal). Setiap tahap membutuhkan validasi, persetujuan, dan audit trail. Agar bukti lengkap dan siap audit, sekolah perlu menegakkan regras: nomor inventaris unik, lokasi/ruang yang valid, prasyarat persetujuan Administrator dan Petugas Keuangan, dan enforcement soft-delete (hard-delete dinonaktifkan). Retensi dokumen mengikuti kebijakan arsip nasional untuk memastikan sekolah siap audit tanpa kehilangan bukti[^5][^2][^6][^7].

![Entitas inti manajemen aset](images/smias/asset_mgmt_diagram.png)
*Gambar 4. Entitas inti manajemen aset*

### Workflow Pengadaan

Permintaan pengadaan diajukan oleh fungsi operasional (mis. Staff TI atau Staff Pemeliharaan) melalui formulir permintaan yang memuat justifikasi, sumber pembiayaan (BOS/BOSDK/filantropi/pemerintah), dan estimasi biaya. Validasi awal meliputi verifikasi anggaran dan ketersediaan sumberpendanaan, lalu permintaan dikirim ke persetujuan Administrator Sekolah dan Petugas Keuangan. Setelah disetujui, record aset dibuat (nomor inventaris unik), bukti faktur/surat jalan disimpan, dan transaksi direkonsiliasi dengan catatan keuangan. Jika ada penolakan, sistem mengembalikan permintaan beserta alasan.

Tabel 3. RACI pengadaan aset
| Langkah | Administrator Sekolah | Petugas Keuangan | Staff TI | Staff Pemeliharaan |
|---|---|---|---|---|
| Permintaan pengadaan | I | I | R | R |
| Validasi anggaran | A | R | C | C |
| Persetujuan | A | A | I | I |
| Record aset & bukti | R | R | C | C |
| Rekonsiliasi keuangan | C | R | I | I |

Alur peran ini menegakkan segregasi tugas: eksekusi pengadaan dipisahkan dari persetujuan finansial, meminimalkan risiko fraud dan memastikan akuntabilitas.

### Workflow Registrasi

Registrasi memastikan identitas aset mantap: nomor inventaris unik, barcode/QR, merk/model, seri, sumber pembiayaan, lokasi/ruang, penanggung jawab, kondisi, dan status. Audit log mencatat perubahan (sebelum/sesudah) beserta actor dan timestamp. Persetujuan transisi status (mis. dari “baru” ke “aktif”) berada pada Administrator, menjaga integritas state.

Tabel 4. Field wajib registrasi aset
| Field | Deskripsi |
|---|---|
| Nomor inventaris | Unik per sekolah |
| Barcode/QR | Identifikasi lapangan |
| Merk/model, seri | Identitas teknis |
| Sumber pembiayaan | BOS, BOSDK, filantropi, pemerintah |
| Lokasi/ruang, penanggung jawab | Akuntabilitas ruang |
| Kondisi, status | Baik/Rusak (berat/sedang/ringan), Aktif/Dalam Pemeliharaan/Retired |
| Nilai perolehan, tgl perolehan | Basis keuangan dan pelaporan |
| Bukti | Faktur, surat jalan, foto |

### Workflow Penggunaan/Transfer

Aset dapat dipindahkan antar ruang atau perubahan penanggung jawab. Setiap transfer membutuhkan otorisasi Administrator, update lokasi/ruang, dan pencatatan audit mutasi. Aset berstatus “dalam pemeliharaan kritis” tidak dapat ditransfer sebelum status pulih ke “aktif”.

Tabel 5. State & transisi siklus hidup aset
| State | Deskripsi | Transisi |
|---|---|---|
| Baru | Baru didaftar | → Aktif |
| Aktif | Digunakan | → Dalam Pemeliharaan / Retired |
| Dalam Pemeliharaan | Sedang diperbaiki | → Aktif / Retired |
| Retired | Dihapuskan/dipensiunkan | — |

### Workflow Pemeliharaan

Tindakan pemeliharaan (berasal dari event ConditionUpdated atau jadwal preventif) menciptakan work order. Teknisi mencatat bukti, suku cadang, dan catatan. Kepala Pemeliharaan memverifikasi, Administrator menutup work order, dan sistem menyimpan evidence untuk audit. Jadwal preventif dapat diturunkan dari profil risiko aset dan kebutuhan keselamatan belajar[^8][^5].

Tabel 6. Template checklist pemeliharaan per tipe aset
| Tipe Aset | Item Cek | Bukti |
|---|---|---|
| TI | Patch/backup; kondisi perangkat | Log patch; foto perangkat |
| Lab | Inspeksi keselamatan; kalibrasi | Checklist; sertifikat kalibrasi |
| Furnitur | Keausan; keselamatan | Foto; catatan perbaikan |
| AV/Proyektor | Pembersihan;optik | Laporan layanan; suku cadang |

### Workflow Disposal

Penghapusan dilakukan melalui persetujuan Administrator dan Petugas Keuangan. Sekolah memilih metode (jual/kehancuran/donasi), menyimpan bukti, memperbarui status aset, dan menautkan evidence. Untuk aset TI, sanitisasi data wajib sebelum penghapusan, dan prosedur lingkungan harus diikuti. Seluruh proses tercatat dalam audit trail immutable[^5].

Tabel 7. Jenis disposal → dokumen wajib
| Metode | Dokumen Wajib |
|---|---|
| Jual | Surat penjualan; bukti Transfer; faktur |
| Kehancuran | Sertifikat kehancuran; foto |
| Donasi | Surat donasi; bukti serah terima |

Rangkaian workflow ini memastikan bahwa setiap perubahan pada aset ditelusuri, disahkan, dan dapat diverifikasi oleh auditor. Pada akhirnya, sekolah memperoleh kontrol penuh terhadap siklus hidup aset dan bukti yang rapi untuk pelaporan dan audit[^5][^2][^7].

#### Sequence Diagram Mermaid — Procurement
```mermaid
sequenceDiagram
  participant Staff as Staff TI/Pemeliharaan
  participant Finance as Petugas Keuangan
  participant Admin as Administrator Sekolah
  participant Asset as Layanan Aset
  participant Evidence as Evidence Store
  participant Ledger as Keuangan
  Staff->>Asset: Ajukan permintaan pengadaan (detail kebutuhan)
  Asset->>Finance: Validasi anggaran & sumber dana
  Finance-->>Asset: Hasil validasi (OK/Tolak)
  alt Disetujui
    Asset->>Admin: Kirim untuk persetujuan akhir
    Admin-->>Asset: Persetujuan
    Asset->>Asset: Buat record aset (no. inventaris unik)
    Asset->>Evidence: Simpan faktur/suratjalan/foto
    Asset->>Ledger: Rekonsiliasi transaksi pengadaan
  else Ditolak
    Asset-->>Staff: Permintaan ditolak + alasan
  end
```

#### Sequence Diagram Mermaid — Registration
```mermaid
sequenceDiagram
  participant Operator as Operator Aset
  participant Asset as Layanan Aset
  participant Audit as Audit Service
  participant Admin as Administrator
  Operator->>Asset: Input data aset (inventoryNumber, merk/model, lokasi, kondisi, status, sumber biaya)
  Asset->>Asset: Validasi field wajib & referensi lokasi
  alt Valid
    Asset->>Audit: Catat perubahan (append-only log)
    Asset-->>Operator: Berhasil didaftarkan
  else Tidak valid
    Asset-->>Operator: Error referensial/integritas
  end
  Admin->>Asset: Setuju transisi status (Baru→Aktif)
  Asset->>Audit: Catat persetujuan & timestamp
```

#### Sequence Diagram Mermaid — Usage/Transfer
```mermaid
sequenceDiagram
  participant Admin as Administrator
  participant Asset as Layanan Aset
  participant Audit as Audit Service
  participant Room as Room Service
  Admin->>Asset: Ajukan transfer aset (dari/ke ruang, penanggung jawab baru)
  Asset->>Room: Validasi referensi ruang & penanggung jawab
  alt Aset aktif
    Asset->>Asset: Update lokasi/penanggung jawab
    Asset->>Audit: Catat mutasi (AssetMoved)
  else Status tidak eligible
    Asset-->>Admin: Gagal: Aset dalam pemeliharaan kritis
  end
```

#### Sequence Diagram Mermaid — Maintenance
```mermaid
sequenceDiagram
  participant Asset as Asset Service
  participant WO as Work Order Service
  participant Tech as Teknisi
  participant QA as Kepala Pemeliharaan
  participant Evidence as Evidence Store
  Asset->>WO: Event: ConditionUpdated / Jadwal preventif
  WO->>WO: Buat work order (prioritas, SLA)
  WO->>Tech: Tugaskan teknisi
  Tech->>Tech: Eksekusi pemeliharaan
  Tech->>Evidence: Upload bukti (foto, laporan, suku cadang)
  Tech->>WO: Nyatakan selesai
  QA->>WO: Verifikasi hasil
  alt Lulus
    QA->>WO: Approved → Closed
  else Gagal
    QA->>WO: Reject → Kembali ke In Progress
  end
```

#### Sequence Diagram Mermaid — Disposal
```mermaid
sequenceDiagram
  participant Admin as Administrator
  participant Finance as Petugas Keuangan
  participant Asset as Asset Service
  participant Evidence as Evidence Store
  participant Compliance as Compliance Service
  Admin->>Asset: Ajukan disposal (alasan, metode)
  Asset->>Finance: Request persetujuan finansial
  Finance-->>Asset: Persetujuan/Tolak
  alt Disetujui
    Asset->>Asset: Update status Retired
    Asset->>Evidence: Sertifikat kehancuran/donasi; foto; faktur
    Compliance->>Asset: Cek retensi & catatComplianceReport
  else Ditolak
    Asset-->>Admin: Penolakan + alasan
  end
```

---

## Desain Workflow: Maintenance Scheduling

Penjadwalan pemeliharaan分为preventif, korektif, dan darurat. Setiap work order memiliki state transitions, SLA, dan prioritas. Trigger utama adalah event dari AssetManagement (ConditionUpdated) dan kalender preventif. Peran yang terlibat: Staff Pemeliharaan (eksekusi), Kepala Pemeliharaan (verifikasi), Administrator (persetujuan/eskalasi), Staff TI (aset TI), dan Auditor (akses lihat-saja). Kepatuhan keselamatan dan fasilitas belajar menjadi dasar evaluasi kualitas penjadwalan dan pelaksanaan[^8][^9].

![Diagram penjadwalan pemeliharaan](images/smias/maintenance_scheduling_diagram.png)
*Gambar 5. Diagram penjadwalan pemeliharaan*

Tabel 8. Matriks state transitions WO
| State | Deskripsi | Transisi |
|---|---|---|
| Requested | Kebutuhan diidentifikasi | → Approved/Rejected |
| Approved | WO resmi | → Assigned |
| Assigned | Teknisi ditugaskan | → In Progress |
| In Progress | Pemeliharaan berlangsung | → On Hold/Completed |
| On Hold | Menunggu suku cadang/sumber daya | → In Progress/Completed |
| Completed | Selesai | → Verified |
| Verified | Quality check lulus | → Closed |
| Closed | Dokumentasi final | — |

Tabel 9. Matriks prioritas vs SLA per jenis pemeliharaan
| Jenis | Prioritas | SLA Penyelesaian | Catatan |
|---|---|---|---|
| Darurat | Sangat tinggi | ≤ 24–48 jam | Risiko keselamatan/operasional |
| Korektif | Tinggi | ≤ 5–7 hari | Dilihat dari dampak pembelajaran |
| Preventif | Sedang | Sesuai jadwal | Interval berkala (mis. triwulanan/semesteran) |

#### Sequence Diagram Mermaid — Preventive WO
```mermaid
sequenceDiagram
  participant WO as WO Service
  participant Tech as Teknisi
  participant Evidence as Evidence Store
  participant QA as Kepala Pemeliharaan
  participant Admin as Administrator
  WO->>WO: Jadwalkan pemeliharaan preventif
  WO->>Tech: Tugaskan teknisi
  Tech->>Tech: Eksekusi sesuai checklist
  Tech->>Evidence: Upload bukti (checklist, foto)
  Tech->>WO: Nyatakan Completed
  QA->>WO: Verifikasi & Approved
  Admin->>WO: Closed (arsip bukti)
```

#### Sequence Diagram Mermaid — Corrective WO
```mermaid
sequenceDiagram
  participant Asset as Asset Service
  participant WO as WO Service
  participant Tech as Teknisi
  participant Evidence as Evidence Store
  participant Admin as Administrator
  Asset->>WO: Event: Kerusakan dilaporkan
  WO->>WO: Prioritas & buat WO
  WO->>Tech: Tugaskan
  Tech->>Tech: Diagnosa & perbaikan
  Tech->>Evidence: Bukti suku cadang/foto
  Tech->>WO: Completed
  Admin->>WO: Approved → Closed
```

#### Sequence Diagram Mermaid — Emergency WO
```mermaid
sequenceDiagram
  participant Admin as Administrator
  participant WO as WO Service
  participant Tech as Teknisi
  participant Notification as Notification Service
  participant Evidence as Evidence Store
  Admin->>WO: Buka WO darurat (eskalasi)
  WO->>Tech: Tugas prioritas tertinggi
  Notification->>Stakeholders: Broadcast insiden (jika perlu)
  Tech->>Tech: Penanganan segera
  Tech->>Evidence: Bukti tindakan
  Tech->>WO: Completed
  Admin->>WO: Closed (laporan insiden)
```

---

## Desain Workflow: User Role-Based Access (RBAC)

RBAC (Role-Based Access Control) menegakkan least privilege, segregasi tugas, dan audit akses. Pola integrasi Conformist dengan layanan autentikasi upstream untuk menyepakati kontrak identitas. Enforce permission check pada operasi CRUD aset, persetujuan, dan laporan. Auditor diberikan akses lihat-saja pada laporan dan log audit; Administrator Sistem mengelola peran/izin dengan audit trail yang tidak boleh diubah. Prinsip desain ini meniru praktik terbaik RBAC modern dan penerapan di sistem administrasi pendidikan[^10][^11][^12].

![Peran dan izin user access](images/smias/user_access_diagram.png)
*Gambar 6. Peran dan izin user access*

Tabel 10. Matriks peran → izin (CRUD aset, maintenance, laporan, keuangan, admin)
| Peran | CRUD Aset | Persetujuan | Maintenance | Laporan | Keuangan | Admin Config |
|---|---|---|---|---|---|---|
| Administrator Sekolah | Buat/Perbarui (dengan persetujuan) | Ya | Memetujui | Hasilkan/ekspor | Memetujui akuisisi/disposal | Konfigurasi peran/izin |
| Staff TI | Buat/Perbarui aset TI | Tidak | Jalankan WO TI | Lihat laporan TI | Tidak | Tidak |
| Petugas Keuangan | Lihat aset | Ya (finansial) | Lihat biaya | Laporan BOS | Rekam entri keuangan | Tidak |
| Staff Pemeliharaan | Perbarui field maintenance | Tidak | Buat/jalankan/selesikan WO | Lihat laporan | Catat suku cadang | Tidak |
| Guru | Lihat aset kelas; minta maintenance | Tidak | Minta order | Lihat kelas | Tidak | Tidak |
| Siswa | Lihat aset kelas | Tidak | Tidak | Tidak | Tidak | Tidak |
| Orang Tua | Lihat aset relevan | Tidak | Tidak | Tidak | Tidak | Tidak |
| Auditor Pemerintah | Lihat-saja log/laporan | Tidak | Lihat-saja | Lihat-saja | Lihat-saja | Tidak |
| Administrator Sistem | Tidak ada | Tidak | Tidak | Tidak | Tidak | Kelola pengguna/peran |

#### Sequence Diagram Mermaid — Login & Session
```mermaid
sequenceDiagram
  participant User as User
  participant Auth as Auth Service (Conformist)
  participant Policy as Access Policy Service
  participant Audit as Audit Service
  User->>Auth: Login (identitas)
  Auth-->>User: Token/Session
  User->>Policy: Request akses resource
  Policy->>Audit: Catat akses (append-only)
  Policy-->>User: Izin/Ditolak
```

#### Sequence Diagram Mermaid — Permission Enforcement
```mermaid
sequenceDiagram
  participant Client as Client App
  participant API as SMIAS API
  participant Policy as RBAC Policy
  participant Audit as Audit Service
  Client->>API: Operasi (CRUD/persetujuan/laporan)
  API->>Policy: Cek izin (role → resource → action)
  alt Diizinkan
    Policy->>Audit: Log akses
    API-->>Client: Hasil operasi
  else Ditolak
    API-->>Client: 403 Forbidden + pesan
  end
```

#### Sequence Diagram Mermaid — Role Assignment
```mermaid
sequenceDiagram
  participant AdminSys as Administrator Sistem
  participant Policy as RBAC Policy
  participant Audit as Audit Service
  AdminSys->>Policy: Grant/Revoke peran
  Policy->>Audit: Catat perubahan kebijakan
  Audit-->>AdminSys: Konfirmasi audit entry
```

---

## Desain Workflow: Offline Synchronization

Sekolah membutuhkan kemampuan offline-first: input lapangan harus tercatat lokal dan antri sinkronisasi saat konektivitas pulih. Sistem menegakkan strategi konflik resolver dan validasi referensi (lokasi, pengguna). Audit trail offline disamakan principnya dengan online: immutable, aktor, timestamp, dan sumber (device ID). Batch operations dan backoff retry diterapkan untuk stabilitas; layanan notifikasi memberi pengingat Sinkronisasi.

Tabel 11. Matriks skenario konflik → resolver → persistensi bukti
| Skenario Konflik | Resolver | Bukti |
|---|---|---|
| Edit paralel pada field yang sama (kondisi, lokasi) | Last-write-wins + eskalasi persetujuan jika kritis | Audit log, device ID, timestamp |
| Transaksi ganda (2 permintaan dispose aset sama) | Idempotency key; deteksi duplikat | Duplicate log, resolver decision |
| Referensi invalid (lokasi dihapus) | Validation rollback; perbaikan manual | Error log, referensi yang gagal |
| Mutasi aset saat offline | Queue reorder; konflik dengan state server | Conflict queue, resolution note |

Tabel 12. Struktur antrian sinkronisasi (operation type, priority, retry policy)
| Tipe Operasi | Prioritas | Retry Policy | Batas |
|---|---|---|---|
| Persetujuan kritis | Tinggi | Exponential backoff + alert | Maks 5 kali |
| Pembaruan kondisi aset | Tinggi | Retry cepat (3 kali) | Maks 3 kali |
| Registrasi aset baru | Sedang | Retry normal | Maks 3 kali |
| Laporan periodik | Sedang | Retry batch | Maks 3 kali |
| Notifikasi rutin | Rendah | Best-effort | — |

#### Sequence Diagram Mermaid — Capture Offline
```mermaid
sequenceDiagram
  participant Device as Device Client
  participant Queue as Sync Queue
  participant Audit as Audit Service
  Device->>Device: Input data (aset/WO/laporan)
  Device->>Queue: Enqueue operasi offline
  Queue->>Audit: Catat audit trail (device ID, timestamp)
```

#### Sequence Diagram Mermaid — Sync & Conflict Resolution
```mermaid
sequenceDiagram
  participant Device as Device Client
  participant Sync as Sync Service
  participant Server as Server Services
  participant Policy as Conflict Resolver
  participant Audit as Audit Service
  Device->>Sync: Kirim batch operasi
  Sync->>Server: Terapkan operasi
  Server->>Policy: Deteksi konflik (cek versi/validasi)
  alt Tidak ada konflik
    Server-->>Sync: OK
  else Ada konflik
    Policy->>Policy: Terapkan resolver (LWW/eskalasi)
    Policy->>Audit: Catat resolusi
    Sync-->>Device: Hasil resolusi
  end
```

---

## Desain Workflow: KIB/KIR Reporting

Pelaporan KIB (Inventaris Barang) dan KIR (Inventaris Ruang) menjadi jantung akuntabilitas sekolah. Workflow inti: generate laporan → validasi kelengkapan (checklist) → submit ke regulator (OHS) → catat DistributionLog → simpan evidence. ACL Compliance memetakan field regulator ke model internal (Published Language), sehingga perubahan формат upstream tidak menggoyahkan aggregate Asset. Periodisasi mengikuti kalender pelaporan dan tenggat yang berlaku[^13][^5][^14][^2].

![Flow pelaporan BMN (KIB/KIR)](images/smias/reporting_flow_diagram.png)
*Gambar 7. Flow pelaporan BMN (KIB/KIR)*

![Contoh layout KIB-B](images/smias/kib_b_sample.png)
*Gambar 8. Contoh layout KIB-B*

Tabel 13. Mapping field KIB/KIR ke field sistem
| Laporan | Field Regulator | Field SMIAS | Catatan |
|---|---|---|---|
| KIB | Nomor inventaris | Asset.inventoryNumber | Identifier unik |
| KIB | Merk/Type | Asset.make/model | Deskriptif |
| KIB | Tanggal perolehan | Asset.acquisitionDate | Format lokal |
| KIB | Biaya | Asset.acquisitionValue | IDR |
| KIB | Sumber pembiayaan | Asset.financingSource | BOS/BOSDK/filantropi/pemerintah |
| KIB | Lokasi | Location.building/room | Hierarkis |
| KIB | Penanggung jawab | Asset.custodian | Referensial |
| KIR | Kode ruang | Room.roomID | Kartu ruang |
| KIR | Daftar aset | Asset.inventoryNumber + deskripsi | Filter per ruang |
| KIR | Tanggal inventaris terakhir | Asset.lastInventoryDate | Audit ruang |

Tabel 14. Checklist kelengkapan pelaporan per periode
| Periode | Artefak | Kelengkapan |
|---|---|---|
| Semesteran | LBKPS | 100% field wajib; bukti mutasi |
| Tahunan | LBKPT | 100% field wajib; rekonsiliasi |
| Ruang | KIR | Daftar aset ruang; penanggung jawab |
| Triwulan BOS | Laporan akuntabilitas | Bukti submit; status; persetujuan |

#### Sequence Diagram Mermaid — Generate & Validate KIB/KIR
```mermaid
sequenceDiagram
  participant Operator as Operator Laporan
  participant Reporting as Reporting Service
  participant Compliance as Compliance Service
  participant Audit as Audit Service
  participant Storage as Evidence Store
  Operator->>Reporting: Generate laporan (periode, filter)
  Reporting->>Reporting: Komposisi data (Asset + Mutation)
  Reporting->>Compliance: Validasi kelengkapan checklist
  alt Lengkap
    Compliance->>Audit: Catat hasil validasi
    Compliance->>Storage: Simpan draft & metadata
    Reporting-->>Operator: OK (siap submit)
  else Tidak lengkap
    Reporting-->>Operator: Error + daftar kurang
  end
```

#### Sequence Diagram Mermaid — Submit ke Regulator
```mermaid
sequenceDiagram
  participant Reporting as Reporting Service
  participant Regulator as Regulator OHS
  participant Distribution as Distribution Log
  participant Notification as Notification Service
  Reporting->>Regulator: Submit artefak (LBKP/LBP/KIB/KIR)
  Regulator-->>Reporting: Ack/Error
  Reporting->>Distribution: Catat tembusan & timestamp
  Notification->>Stakeholders: Notifikasi submit berhasil/gagal
```

---

## Desain Workflow: BOS Tracking

Penganggaran, penggunaan, dan pelaporan BOS/KIR mengikuti kalender triwulan dan persyaratan bukti submit. Sistem harus mengaitkan pengadaan aset ke pos BOS, menghasilkan ringkasan penggunaan, dan menyelaraskan dengan RKAS. Laporan akuntabilitas triwulanan menjadi syarat akses pencairan berikutnya; sekolah harus menyimpan status submit dan bukti[^1][^15][^16][^17].

Tabel 15. Timeline triwulan BOS → deliverable → bukti submit
| Triwulan | Deliverable | Bukti |
|---|---|---|
| Q1 | Laporan akuntabilitas | Status submit, timestamp, persetujuan |
| Q2 | Laporan lanjutan + rekonsiliasi | Status submit; rekonsiliasi varians |
| Q3 | Update progres | Status submit |
| Q4 | Ringkasan tahunan | Status submit; lampiran |

Tabel 16. Matriks sumber pembiayaan → transaksi aset
| Sumber | Jenis Akuisisi | Bukti | Pelaporan |
|---|---|---|---|
| BOS | Peralatan, TI, AV | Faktur, surat jalan | KIB + ringkasan BOS |
| BOSDK | Daerah (jika berlaku) | Faktur, surat jalan | KIB + laporan daerah |
| Filantropi | Sumbangan | Surat donasi | KIB + publikasi transparansi |
| Pemerintah | Hibah lain | Surat keputusan | KIB + lampiran |

#### Sequence Diagram Mermaid — Alokasi & Pelacakan BOS
```mermaid
sequenceDiagram
  participant Finance as Petugas Keuangan
  participant Asset as Asset Service
  participant Reporting as Reporting Service
  participant Audit as Audit Service
  Finance->>Asset: Kaitkan akuisisi ke BOS
  Asset->>Reporting: Rangkum penggunaan aset per triwulan
  Reporting->>Audit: Catat evidence (bukti submit)
  Finance->>Reporting: Rekonsiliasi (varians jika ada)
```

#### Sequence Diagram Mermaid — Monitoring & Rekonsiliasi
```mermaid
sequenceDiagram
  participant Reporting as Reporting Service
  participant Ledger as Keuangan
  participant Compliance as Compliance Service
  Reporting->>Ledger: Ambil data pengeluaran
  Reporting->>Compliance: Validasi kelengkapan bukti
  alt Konsisten
    Compliance-->>Reporting: OK
  else Ada varians
    Reporting-->>Finance: Jadwalkan rekonsiliasi
  end
```

---

## Desain Workflow: Compliance Validation

Compliance merupakan penjaga aturan danACL terhadap sistem regulator. Ia menegakkan kebijakan retensi arsip, audit trail immutable, checklist pelaporan, serta harmonisasi field SIM-BMN/KIB/KIR dengan model internal. Fungsi ini pula yang memeriksa kelengkapan bukti, memvalidasi tenggat, dan menyiapkan ComplianceReport untuk audit internal dan eksternal[^5][^14][^18].

![ACL Compliance terhadap regulator](images/smias/compliance_acl_diagram.png)
*Gambar 9. ACL Compliance terhadap regulator*

Tabel 17. Matriks kewajiban regulasi → artefak → tenggat → bukti → konsumen
| Regulasi | Kewajiban | Artefak | Tenggat | Bukti | Konsumen |
|---|---|---|---|---|---|
| Permendikbud 67/2015 | Inventarisasi & pelaporan BMN | LBKP/LBP, KIB/KIR | Semester/Tahunan | DistributionLog | UPPB-W/E1, KPKNL |
| Permendikbud 45/2016 | Retensi arsip | Arsip aktif/inaktif | Sesuai jadwal | Bukti retensi | Auditor |
| Permendikdasmen 8/2025 | Sinkron Dapodik & akuntabilitas BOS | Laporan akuntabilitas | Triwulan | Status submit | Kemendikdasmen/Dinas |
| PMK 22/2025 | Penyaluran tunjangan guru (jika relevan) | Laporan triwulan | Triwulan | Bukti pembayaran | DJPb/DJP |

#### Sequence Diagram Mermaid — Validasi Kepatuhan
```mermaid
sequenceDiagram
  participant Reporting as Reporting Service
  participant Compliance as Compliance Service
  participant Audit as Audit Service
  participant Retention as Retention Policy
  participant Storage as Evidence Store
  Reporting->>Compliance: Jalankan checklist kelengkapan
  Compliance->>Compliance: ACL mapping regulator (jika perlu)
  Compliance->>Audit: AuditTrail (append-only)
  Compliance->>Retention: Terapkan retensi (aktif/inaktif)
  Compliance->>Storage: Simpan ComplianceReport
```

---

## Penanganan Error & Exception Scenarios

Rancangan yang robust harus memetakan error umum ke mitigation, retry, dan escalation. Audit trail/error log，记录 actor, timestamp, dan penyebab. Untuk offline, file antrian mempertahankan idempotency dan retry dengan exponential backoff. Notifikasi eskalasi segera dikirim untuk deadline-sensitive proses (mis. pelaporan BOS).

Tabel 18. Matriks error → cause → mitigation → escalation → audit artifact
| Error | Penyebab | Mitigasi | Eskalasi | Artefak |
|---|---|---|---|---|
| Validasi gagal | Field wajib hilang/referensi invalid | Inform error; perbaiki input | — | Error log |
| Persetujuan tertunda | Peran berwenang tidak tersedia | Retry; notifikasi | ke Administrator | Audit: persetujuan |
| Konflik data offline | Edit paralel | Resolver LWW/eskalasi | ke Admin/Kepsek | Conflict log |
| Kegagalan sinkronisasi | Konektivitas rendah | Retry + backoff | ke Tim IT | Sync log |
| Bukti pelaporan hilang | Upload gagal/server error | Re-upload; simpan lokal | ke Compliance | Evidence log |
| Pelanggaran akses | RBAC gagal | 403; notifikasi | ke Admin Sistem | Access log |

#### Sequence Diagram Mermaid — Error Handling Umum
```mermaid
sequenceDiagram
  participant Client as Client
  participant API as SMIAS API
  participant Audit as Audit Service
  participant Notification as Notification Service
  Client->>API: Operasi
  alt Sukses
    API-->>Client: OK
  else Error (validasi/izin/server)
    API->>Audit: Catat error (timestamp, actor, cause)
    API-->>Client: Error message
    Notification->>Stakeholders: Notifikasi (jika kritis)
  end
```

#### Sequence Diagram Mermaid — Retry & Escalation
```mermaid
sequenceDiagram
  participant Client as Client
  participant API as API
  participant Retry as Retry Handler
  participant Admin as Administrator
  participant Notification as Notification
  Client->>API: Operasi (gagal)
  API->>Retry: Jalankan retry (backoff)
  alt Berhasil
    API-->>Client: OK
  else Gagal setelah batas
    Retry->>Notification: Kirim eskalasi
    Notification->>Admin: Alert (deadline-risk)
```

---

## Kebijakan & Kontrol: RBAC, Keamanan, Privasi

Kontrol akses membatasi operasi sesuai peran; akses ke data sensitif (mis. data pribadi) dibatasi dan dicatat. Audit trail immutable untuk perubahan aset, akses laporan, dan konfigurasi izin. Enkripsi at-rest dan in-transit, data minimization untuk data anak/orang tua, serta kebijakan retensi/pemusnahan sesuai arsip nasional.visi ini menyeimbangkan kebutuhan operasional dengan hak subjek data dan kesiapan audit[^10][^11][^19].

Tabel 19. Kontrol keamanan → tujuan → implementasi → bukti audit
| Kontrol | Tujuan | Implementasi | Bukti |
|---|---|---|---|
| RBAC | Least privilege | Role → permission | Audit akses & perubahan |
| Enkripsi | Kerahasiaan data | AES-256 at-rest; TLS in-transit | Laporan enkripsi |
| Audit log | Akuntabilitas | Append-only | Log immutable |
| Consent | Hak subjek data | Manajemen persetujuan | Catatan consent |
| Retention | Kepatuhan arsip | Jadwal retensi | Bukti retensi |

#### Sequence Diagram Mermaid — Security Controls Enforcement
```mermaid
sequenceDiagram
  participant Client as Client
  participant Policy as RBAC Policy
  participant Crypto as Crypto Service
  participant Audit as Audit Service
  Client->>Policy: Request operasi
  Policy->>Crypto: Pastikan enkripsi data sensitif
  Crypto-->>Policy: OK
  Policy->>Audit: Log akses/perubahan
  Policy-->>Client: Izinkan/止тан
```

---

## Integrasi Data & Interoperabilitas

Integrasi dengan sistem pendidikan (Dapodik) dan keuangan sekolah menggunakan OHS, ACL, dan Conformist sesuai kebutuhan. Sinkronisasi terjadwal menjaga konsistensi identitas (NPSN, NISN), jadwal cut-off, dan validasi referensi. Export laporan ke regulator (LBKP/LBP/KIB/KIR) menyediakan bukti submit dan tembusan. Perubahan skema upstream diisolasi oleh ACL, menjaga stabilitas model internal[^3][^4][^5].

Tabel 20. Titik integrasi → sistem eksternal → data → trigger → tujuan
| Titik Integrasi | Sistem External | Data | Trigger | Tujuan |
|---|---|---|---|---|
| Dapodik Sync | Dapodik | NPSN, NISN, izin | Sinkron periodik | Validasi identitas & kelayakan BOS |
| Keuangan Sekolah | GL/Keuangan | Pengeluaran BOS | Event akuisisi | Rekonsiliasi aset & biaya |
| Regulator Reporting | Portal Daerah | LBKP/LBP, KIB/KIR | Submit periodik | Kepatuhan & pengawasan |

#### Sequence Diagram Mermaid — Sinkronisasi Data Eksternal
```mermaid
sequenceDiagram
  participant Master as Master Data Service
  participant Dapodik as Dapodik
  participant Validation as Validation Service
  participant Audit as Audit Service
  Master->>Dapodik: Ambil data NPSN/NISN (cut-off 31 Agustus)
  Dapodik-->>Master: Dataset
  Master->>Validation: Validasi format & referensi
  Validation->>Audit: Catat hasil sinkronisasi
```

---

## Observability, Auditability, dan Retensi

Observability diterapkan melalui logging, monitoring SLA pemeliharaan, dan status pelaporan. Audit trail immutable menangkap event domain penting (akuisisi, mutasi, pemeliharaan, pelaporan). Retensi dokumen按照 Permendikbud 45/2016, dengan kebijakan aktif/inaktif, bukti retensi, dan mekanisme retrieval untuk audit. Repositori bukti menyediakan faktur, foto, surat jalan, laporan pemeliharaan, dan DistributionLog[^18][^2].

Tabel 21. Katalog artefak audit → penyimpanan → retensi → akses
| Artefak | Penyimpanan | Retensi | Akses |
|---|---|---|---|
| Faktur/surat jalan | Evidence store | Jadwal arsip | Auditor/Admin |
| Foto instalasi | Evidence store | Jadwal arsip | Auditor/Admin |
| Laporan pemeliharaan | Evidence store | Jadwal arsip | Auditor/Admin |
| DistributionLog | Compliance | Jadwal arsip | Auditor/Admin |
| Audit trail | Append-only log | Tetap (tidak boleh dihapus) | Auditor/Admin |

#### Sequence Diagram Mermaid — Evidence Collection & Archival
```mermaid
sequenceDiagram
  participant Service as Layanan SMIAS
  participant Evidence as Evidence Store
  participant Retention as Retention Policy
  participant Audit as Audit Service
  Service->>Evidence: Simpan artefak (faktur/foto/laporan)
  Evidence->>Retention: Terapkan jadwal retensi
  Evidence->>Audit: Catat penyimpanan (timestamp, jenis)
```

---

## Lampiran: Template KIB/KIR dan Glosarium

Template baseline KIB/KIR disediakan sebagai acuan lapangan. Contoh layout KIB-A dan KIB-C ditambahkan untuk kesesuaian format inventaris. Glosarium istilah memastikan konsistensi bahasa lintas konteks.

![Contoh layout KIB-A (Tanah)](images/smias/kib_a_sample.png)
*Gambar 10. Contoh layout KIB-A (Tanah)*

![Contoh layout KIB-C (Gedung dan Bangunan)](images/smias/kib_c_sample.png)
*Gambar 11. Contoh layout KIB-C (Gedung dan Bangunan)*

Tabel 22. Glosarium → definisi operasional → konteks
| Istilah | Definisi | Konteks |
|---|---|---|
| Barang/Aset | Benda tidak habis pakai; BMN/BMD tercatat | AssetManagement |
| Ruang (Room) | Lokasi internal sekolah | AssetManagement |
| Kondisi (Condition) | Keadaan fisik aset | AssetManagement |
| Status (Status) | Tahapan work order | MaintenanceScheduling |
| Mutasi (Mutation) | Perubahan penguasaan/penempatan | AssetManagement |
| KIB/KIR | Kartu inventaris barang/ruang | Compliance/Reporting |
| LBKP/LBP | Laporan barang kuasa pengguna/pengguna | Reporting |
| DBP/DBKP | Daftar barang pengguna/kuasa pengguna | AssetManagement/Reporting |

---

## Information Gaps

Beberapa informasi masih memerlukan konfirmasi sebelum implementasi skala luas:
- Struktur/formulir resmi KIB/KIR lintas daerah dapat bervariasi, membutuhkan penyesuaian template.
- Spesifikasi integrasi API dengan sistem pendidikan/Dapodik dan keuangan belum tersedia secara rinci.
- Kebijakan depresiasi aset pemerintah Indonesia dan aplicabilitas lokal belum final.
- Ukuran performa/NFR (jumlah aset, SLI/SLO, throughput) belum ditetapkan.
- Struktur organisasi sekolah spesifik (peran UPKPB/UPPB-W/UPPB-E1) harus dikonfirmasi.
- Konfirmasi penerapan Perda/Permendagri BMD versus BMN bagi sekolah tertentu.

---

## Kesimpulan

Blueprint ini memadukan analisis domain, pola integrasi, dan rancangan workflow untuk memastikan SMIAS tidak hanya mencatat aset, tetapi juga memastikan kepatuhan pelaporan (KIB/KIR), akuntabilitas BOS, keselamatan pemeliharaan, keamanan RBAC, dan ketahanan offline-first. Dengan segregasi tugas, audit trail immutable, bukti yang lengkap, dan ACL yang tegas, sekolah mendapatkan sistem yang siap audit, responsif terhadap tenggat, dan transparan bagi pemangku kepentingan. Implementasi perlu mengadaptasi template baseline ke konteks daerah, melengkapi informasi yang belum tersedia, dan menegakkan SOP yang diawasi secara berkala. Dengan begitu, SMIAS menjadi tulang punggung tata kelola aset sekolah yang akuntabel dan berkelanjutan.

---

## Referensi

[^1]: Permendikdasmen No. 8 Tahun 2025 — Petunjuk Teknis Pengelolaan Dana BOSP. https://peraturan.bpk.go.id/Download/382901/Permendikdasmen-no-8-tahun-2025.pdf  
[^2]: Audit Board of the Republic of Indonesia (BPK). Peer Review of the Audit Board of the Republic of Indonesia. https://www.bpk.go.id/assets/files/storage/2022/07/file_storage_1658299895.pdf  
[^3]: Microsoft Azure Architecture Center. Domain analysis for microservices. https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis  
[^4]: DDD Crew. Context Mapping. https://github.com/ddd-crew/context-mapping  
[^5]: Permendikbud No. 67 Tahun 2015 — Inventarisasi dan Pelaporan Barang Milik Negara. https://sma.dikdasmen.go.id/data/files/Permendikbud%20Nomor%2067%20Tahun%202015%20Tentang%20Inventarisasi%20dan%20Pelaporan%20Barang.pdf  
[^6]: Fixed Asset Management in the Indonesian Government Agencies: A Conceptual Analysis (IRJE). https://ijecm.co.uk/wp-content/uploads/2017/12/51240.pdf  
[^7]: Permendikbud No. 45 Tahun 2016 — Jadwal Retensi Arsip. https://peraturan.bpk.go.id/Download/218963/Salinan_Permendikbud%20Nomor%2045%20Tahun%202016.pdf  
[^8]: Preventive Maintenance Model for National School Buildings in Indonesia (MDPI Sustainability). https://www.mdpi.com/2071-1050/13/4/1874  
[^9]: A Survey of Maintenance Management Systems in Indonesia (IEOM Society). http://ieomsociety.org/proceedings/2022istanbul/73.pdf  
[^10]: Frontegg. What Is Role-Based Access Control (RBAC)? A Complete Guide. https://frontegg.com/guides/rbac  
[^11]: IBM. What Is Role-Based Access Control (RBAC)? https://www.ibm.com/think/topics/rbac  
[^12]: Role-based Access Control in Educational Administration System (Matec Conferences). https://www.matec-conferences.org/articles/matecconf/pdf/2017/53/matecconf_icmite2017_00120.pdf  
[^13]: Assistance in School Asset Administration Through the Preparation of Room Inventory Cards (KIR) (IJCSNET). https://ijcsnet.id/index.php/go/article/view/869  
[^14]: Sistem Manajemen Aset Sekolah (Nugroho, 2014). https://jurnal.polinema.ac.id/index.php/jtim/article/download/1179/889/4179  
[^15]: The Use and Usefulness of School Grants: Research from Southeast Asia (BOS Synthesis) (SMERU). https://smeru.or.id/sites/default/files/publication/rr_bos_synthesis_eng_final.pdf  
[^16]: Supporting the BOS Program (World Bank). https://documents1.worldbank.org/curated/en/648361468269096105/pdf/577810REPLACEM10Box353815B01PUBLIC1.pdf  
[^17]: Improving school financing: the use and usefulness of school grants (UNESCO). https://unesdoc.unesco.org/ark:/48223/pf0000258768  
[^18]: Permendikbud No. 45 Tahun 2016 — Jadwal Retensi Arsip. https://peraturan.bpk.go.id/Download/218963/Salinan_Permendikbud%20Nomor%2045%20Tahun%202016.pdf  
[^19]: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP) — teks lengkap (ABNR). https://www.abnrlaw.com/lib/files/IND-ENG-UU%2027-2022%20Pelindungan%20Data%20Pribadi%20(ABNR).pdf