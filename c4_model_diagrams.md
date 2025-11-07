# Blueprint Laporan: Visualisasi C4 Model SMIAS (Levels 1–4) untuk Konteks Indonesia

## 1. Pendahuluan & Tujuan Laporan

Dokumen ini menyajikan Visualisasi C4 Model lengkap untuk Sistem Manajemen Informasi Aset Sekolah (SMIAS) pada empat tingkat: Level 1 (System Context), Level 2 (Container), Level 3 (Component), dan Level 4 (Code). Visualisasi dirancang menggunakan Mermaid agar mudah dibaca, kedepankan kejelasan bagi arsitek, tech lead, developer (FE/BE), Auditor pemerintah, dan petugas sekolah, serta selaras dengan kondisi nyata sekolah Indonesia: konektivitas tidak stabil, perangkat beragam, dan anggaran terbatas.

Tujuan laporan:
- Memetakan pengguna, sistem eksternal, dan alur data utama di Level 1.
- Menggambarkan container inti (React PWA, Spring Boot Modular Monolith, MySQL, Event Store) serta jalur integrasi offline-first di Level 2.
- Merinci komponen per container di Level 3 (UI, layanan backend, penyimpanan).
- Memodelkan struktur paket dan kelas dengan penerapan prinsip SOLID di Level 4.
- Menyertakan indikator offline-first, elemen kepatuhan regulasi nasional (Permendikbud 67/2015; Permendikbud 45/2016), serta strategi operasional ringan yang relevan.

Garis besar naratif: dari “apa” (konteks dan container), ke “bagaimana” (komponen dan kode), lalu “so what” (dampak operasional, kepatuhan, dan roadmap). Pendekatan C4 Model di sini dikaitkan dengan keputusan arsitektur berbasis Attribute-Driven Design (ADD) dan Architecture Decision Records (ADR), sehingga setiap keputusan desain dapat ditelusuri dan dipertanggungjawabkan secara transparan.[^1][^2][^3]

![C4 System Context SMIAS (Overview)](images/smias/context_diagram.png)

Gambar di atas memotret ekosistem SMIAS: pengguna inti (Administrator Sekolah, Staff IT, Guru, Petugas Keuangan, Staff Pemeliharaan, Siswa, Orang Tua, Auditor Pemerintah, Administrator Sistem), sistem eksternal (Government APIs, Sistem BOS, Sistem Kepatuhan), serta jalur data sinkronisasi. Visual ini menjadi pijakan untuk keseluruhan laporan.

Catatan kesenjangan informasi: format data/API regulator (SIM-BMN/BMD), target NFR spesifik (throughput, latensi, beban aset), konfirmasi penerapan Perda/Permendagri BMD vs BMN pada sekolah tertentu, detail format pelaporan harian (RKS/RKAS), serta rencana multi-sekolah district-wide masih memerlukan workshop lanjutan. Laporan ini seringkaskan asumsi kerja dan memberi ruang untuk verifikasi bertahap (lihat bagian “Informasi yang Masih Kurang”).[^5][^6][^10]

## 2. Metodologi & Sumber

Wiraga dokumentasi ini bertumpu pada:
- Analisis Pola Arsitektur SMIAS menggunakan ADD dan Matriks Keputusan (Modular Monolith + EDA ringan).
- Analisis Domain-Driven Design (DDD) dan enam bounded contexts yang telah dipetakan.
- Architecture Decision Records (ADR) yang memuat keputusan kunci: offline-first/event sourcing, React PWA, Spring Boot Modular Monolith, MySQL + Event Store, dan kepatuhan regulasi.

Langkah的制作diagram:
1) Ekstraksi model domain dan bounded contexts untuk memetakan entitas inti, layanan, dan event.
2) Identifikasi container dan teknologi (PWA, Spring Boot, MySQL, Event Store) beserta strategi offline-first.
3) Penurunan komponen UI/layanan dan relasi event antar konteks.
4) Pemetaan paket/kelas dan penerapan SOLID yang menjaga cohesion dan decoupling.

Verifikasi dicapai melalui review lintas aspek: bukti model/domain (KIB/KIR), jalur pelaporan (LBKP/LBP), pola ACL, dan seringkaskan konsistensi operasi offline.[^4][^5]

Untuk membantu pembaca, Tabel 1 memetakan sumber ke tingkat C4 yang terdampak.

Table 1. Pemetaan Sumber → Level C4 Terdampak
| Sumber | Level 1 (Context) | Level 2 (Container) | Level 3 (Component) | Level 4 (Code) |
|---|---|---|---|---|
| Analisis Pola Arsitektur + ADD | pemetaan pengguna & sistem eksternal | strategi offline-first, Event Bus, Sync Engine | penempatan modul event-driven | kebijakan kualitas (cache, retry, idempotency) |
| DDD Bounded Contexts | peran pengguna, konteks inti | container per bounded context | komponen per modul (Asset, Maintenance, Reporting, dsb.) | paket/domain, agregat, event schema |
| ADR | integrasi eksternal, teknologi frontend/backend/DB | kontrak sinkronisasi, event sourcing | komponen EventHandler, services | implementasi SRP/OCP/DIP, repository, mapper |

Catatan rujukan resmi akan mengikuti prinsip ekonomi kutipan; kita akan menandai patokan regulasi utama (Permendikbud 67/2015; 45/2016) pada bagian terkait.

## 3. C4 Level 1 — System Context Diagram (Konteks)

Level 1 memetakan pengguna SMIAS, sistem eksternal, serta alur data dan kontrol inti. Pengguna utama: Administrator Sekolah, Staff IT, Guru, Petugas Keuangan, Staff Pemeliharaan, Siswa, Orang Tua, Auditor Pemerintah, Administrator Sistem. Sistem eksternal: Government APIs (DJKN, KPKNL, Kanwil DJKN, SIM-BMN/BMD), Sistem BOS, Sistem Kepatuhan (Permendikbud 67/2015; 45/2016), Layanan Notifikasi. Interaksi terjadi secara sinkron (REST/OpenAPI) dan asinkron (events), dengan dukungan offline-first dan event sourcing pada modul kritikal.[^5][^6][^7]

Relasi Compliance terhadap regulator didukung Anti-Corruption Layer (ACL) untuk men-translate format upstream (KIB/KIR, SIM-BMN) ke model SMIAS, sehingga stabilitas model internal terjaga.[^5][^9]

![C4 Level 1 System Context Diagram SMIAS](images/smias/context_diagram.png)

Gambar tersebut menegaskan:
- Jalur pelaporan dari Reporting ke regulator (OHS + Published Language).
- Integrasi autentikasi (Conformist/OHS) dengan layanan identitas.
- ACL pada Compliance untuk isolir perubahan regulator.
- Event-driven notifications untuk remind tenggat dan status.

Table 2. Mapping Roles → Kebutuhan Akses & Fitur Utama
| Role | Kebutuhan Akses/Fitur Utama | Bukti Kepatuhan | Frekuensi |
|---|---|---|---|
| Administrator Sekolah | oversight, approve laporan, tetapkan kebijakan | tanda tangan laporan, DistributionLog | semester/tahunan |
| Staff IT | konfigurasi teknis, integrasi, kesehatan sistem | log konfigurasi, audit akses | harian |
| Guru | lihat aset kelas, minta pemeliharaan | permintaan kerja, notifikasi | harian |
| Petugas Keuangan | rekap biaya, laporan keuangan aset | LBKP turunan, bukti anggaran | periodik |
| Staff Pemeliharaan | jadwal & eksekusi opname/pemeliharaan | WorkOrder, Evidence | mingguan/bulanan |
| Siswa | lihat ketersediaan aset (mis. lab) | notifikasi ketersediaan | sporadis |
| Orang Tua | lihat penggunaan aset siswa (opsional) | notifikasi | sporadis |
| Auditor Pemerintah | akses read-only, audit trail | AuditTrail, evidence | sesuai jadwal audit |
| Administrator Sistem | kelola roles, policy, retensi | AuditTrail, RetentionPolicy | periodik |

Table 3. Daftar Sistem Eksternal & Peran Integrasi
| Sistem Eksternal | Peran Integrasi | Protocol | Notas Kepatuhan |
|---|---|---|---|
| Government APIs (DJKN/KPKNL/Kanwil) | pelaporan LBKP/LBP | REST/OpenAPI | OHS + Published Language |
| SIM-BMN/BMD | sinkronisasi data aset (KIB/KIR) | REST/Batch | ACL (mapping KIB/SIM-BMN) |
| Sistem BOS | pelacakan penggunaan dana BOS | REST/Batch | validasi biaya & sumber dana |
| Layanan Notifikasi | alert tenggat pelaporan/opname | Events + REST | DeliveryReceipt, audit notifikasi |
| Layanan Auth (Conformist) | login & otorisasi | OIDC/REST | audit akses, session security |

### 3.1 Konteks Offline-First

Operasi harian harus tetap возможна secara offline: entry aset baru, mutasi, penjadwalan opname, hingga pelaporan sederhana. Changes di-queue secara lokal (IndexedDB) dan di-posting saat online. Event sourcing memastikan auditability dan kemampuan replikasi state lintas perangkat. Sinkronisasi menganut eventual consistency dan idempotency, dengan retry/backoff untuk meminimalkan kegagalan saat konektivitas fluktuatif.[^7]

Implikasi:
- UX tetap responsif saat offline; pengguna tidak ditahan menunggu jaringan.
- Conflict resolution timestamp-based; konflik yang lebih kompleks ditangani dengan kebijakan domain.
- Observabilitas ringan (queue length, latency sync, error rate) untuk memberi gambaran kesehatan sinkronisasi.

## 4. C4 Level 2 — Container Diagram

Level 2 menyajikan empat container inti dan jalur integrasi: React PWA Frontend, Spring Boot Backend (Modular Monolith), MySQL Database, dan Event Store (tabel MySQL). Sync Engine menangani outbound/inbound sync. Event Bus (ringan) memediasi event antar modul. Peran React PWA adalah memberikan offline caching, local queue, background sync, dan instalabilitas; Spring Boot menyediakan API untuk operasi domain dan integrasi; MySQL menyimpan data operasional dan laporan; Event Store menyimpan event sourcing untuk audit dan replikasi state.[^4][^11]

![C4 Level 2 Container Diagram SMIAS](images/smias/container_diagram.png)

Gambar tersebut memperlihatkan:
- PWA melakukan operasi offline dan men-sync saat online.
- Backend mengekspos kontrak internal per bounded context.
- Event Store mencatat setiap perubahan kritikal (AssetMoved, ConditionUpdated, WorkOrderCompleted).
- Outbound sync mengirim laporan ke regulator via OHS; inbound sync menerima perubahan dari sistem eksternal.

Table 4. Pemetaan Container → Tanggung Jawab, Teknologi, Data, Konektivitas
| Container | Tanggung Jawab | Teknologi | Data Utama | Konektivitas |
|---|---|---|---|---|
| React PWA Frontend | offline-first UI, cache, local queue | React 18+, Workbox, IndexedDB | cache aset, antrian command | offline + background sync |
| Spring Boot Backend | layanan domain, API, integrasi | Java Spring Boot (Modular Monolith) | agregat: Asset, WorkOrder, ReportRun | REST, Events |
| MySQL Database | penyimpanan operasional & laporan | MySQL 8.0 | assets, rooms, assignments, reports | ACID, JSON support |
| Event Store (MySQL) | event sourcing, audit trail | MySQL table (event_store) | event_type, event_data, version | idempotent append |

Table 5. Strategi Offline & Sinkronisasi per Container
| Container | Strategi Offline | Pros | Kontras/Risiko |
|---|---|---|---|
| PWA | cache-first static; network-first dynamic; background sync | UX cepat; tetap produktif offline | SW update race; storage quota |
| Backend | outbox/inbox, idempotent endpoints | konsistensi operasi saat online | konflik versi; perlu backoff |
| MySQL | transaksi ACID; materialisasi laporan | akurasi read-heavy; robustness | pertumbuhan event store |
| Event Store | append-only; replay | audit penuh; recovery state | schema evolution; retensi arsip |

### 4.1 Indikator Offline-First pada Diagram

Untuk memudahkan pembacaan diagram, gunakan ikon dan notasi berikut:
- Layanan Worker (service worker) pada PWA.
- Tanda “queue” untuk offline command queue.
- Panah “sync” outbound/inbound dengan label idempotency key.
- “Cache” pada operasi read-heavy dan “precompute” untuk laporan periodik.

Table 6. Legenda Ikon & Notasi Offline-First untuk Mermaid
| Ikon/Notasi | Makna | Kapan Dipakai |
|---|---|---|
| [SW] | service worker aktif | UI offline, caching assets |
| [Q] | offline command queue | operasi saat offline |
| [SYNC↗] | outbound sync | posting ke server |
| [SYNC↘] | inbound sync | menerima update dari server |
| [IDEM] | idempotency key | mencegah duplikasi |
| [CACHE] | cache-aside | lookup aset, list ruang |
| [PRECOMP] | materialized views | laporan LBKP/LBP |

## 5. C4 Level 3 — Component Diagrams

Level 3 memodelkan komponen di tiap container dan relasi event-driven antar bounded contexts. Tujuan utama: menjaga modularitas domain, memisahkan read/write untuk performa, dan memperkuat auditability melalui event sourcing. Di backend, modul inti meliputi AssetService, UserService, ComplianceService, MaintenanceService, ReportingService, NotificationService, dan EventHandler. Di frontend, komponen UI dipetakan per domain (Asset, User, Maintenance, Reporting, Compliance, Notification). Di database, skema relasional dipadu event store untuk audit dan pelaporan.[^12][^5][^11][^5]

![C4 Level 3 Backend Components](images/smias/container_diagram.png)

Table 7. Inventaris Komponen per Container & Kontrak
| Container | Komponen | Tanggung Jawab | Antarmuka/Kontrak |
|---|---|---|---|
| Frontend (PWA) | AssetManagement UI | entry/mutasi aset, lookup | form aset; list; filter offline |
| Frontend (PWA) | UserManagement UI | login, role, permission | OIDC login; role switch |
| Frontend (PWA) | Reporting UI | generate/export laporan | wizard periode; preview |
| Frontend (PWA) | Compliance UI | checklist, evidence | upload bukti; audit trail |
| Frontend (PWA) | Notification UI | alert, inbox | subscribe events; DeliveryReceipt |
| Backend | AssetService |CRUD aset; invariant; event | REST API; Event: AssetMoved |
| Backend | UserService | autentikasi/otorisasi; audit akses | OIDC adapter; RBAC/PBAC |
| Backend | ComplianceService | policy, checklist, ACL | mapping KIB/SIM-BMN; audit |
| Backend | MaintenanceService | jadwal, work order, evidence | Events: AssetConditionUpdated |
| Backend | ReportingService | laporan LBKP/LBP; distrib. log | OpenAPI OHS; batch export |
| Backend | NotificationService | alert, reminder, receipt | Events: due date approaching |
| Backend | EventHandler | outbox/inbox; idempotency | event replay; backoff/retry |
| Database | Asset Tables | aset, ruang, mutasi | integrity; indexing |
| Database | User Tables | identity, role, policy | access audit |
| Database | Maintenance Tables | schedule, work order | SLA, status transitions |
| Database | Event Store | append-only events | versioned schema; archival |

Table 8. Event Sourcing Domain Events & Konsumen
| Event | Produsen | Konsumen | Efek |
|---|---|---|---|
| AssetRegistered | AssetService | Reporting, Notification |加入到 laporan, notifikasi |
| AssetMoved | AssetService | Maintenance, Reporting | update lokasi; mutasi |
| ConditionUpdated | AssetService | Maintenance, Reporting | trigger inspeksi; mutu data |
| WorkOrderStarted | MaintenanceService | Notification | alert petugas |
| WorkOrderCompleted | MaintenanceService | Reporting, Compliance | статус done; evidence |
| ReportGenerated | ReportingService | Notification, Compliance | distribusi; audit |
| ComplianceReportIssued | ComplianceService | Auditor, Administration | siap audit |

### 5.1 Frontend Components (React PWA)

Strategi komponen UI:
- Routing per domain; state management untuk offline queue dan cache.
- Asset Management UI: form tambah/edit aset, daftar ruang/lokasi, mutasi, historis.
- User Management: login, roles, permissions, audit akses.
- Reporting: generate laporan periode (LBKP/LBP), export/import data.
- Offline storage: IndexedDB; background sync saat konektivitas tersedia.
- Caching: cache-aside untuk list aset; precompute untuk laporan sering diakses.

Table 9. Pemetaan Fitur UI → Endpoint/API, Data Lokal, Strategi Cache
| Fitur UI | Endpoint/API | Data Lokal | Strategi Cache |
|---|---|---|---|
| Daftar Aset | GET /assets | assets (IndexedDB) | cache-aside; invalidation |
| Tambah/Edit Aset | POST/PUT /assets | offline queue | background sync; idempotency |
| Mutasi Aset | POST /assets/{id}/move | queue mutasi | sync + log event |
| Laporan LBKP | POST /reports/lbkp | report cache | precompute + export |
| Checklist Compliance | GET/POST /compliance/checklist | evidence store | versioning + retention |
| Notifikasi | GET /notifications | inbox local | push + DeliveryReceipt |

### 5.2 Backend Components (Spring Boot)

Struktur modular monolith mengikuti bounded contexts. Komponen inti:
- AssetService (agregat Asset, invariant, event).
- UserService (autentikasi, otorisasi, audit akses).
- ComplianceService (policy, ACL terhadap regulator).
- MaintenanceService (jadwal, work order, evidence).
- ReportingService (laporan, distribusi, log).
- NotificationService (alert tenggat, status).
- EventHandler (outbox/inbox, idempotency, replay).

Kontrak internal menggunakan REST/OpenAPI per modul. Integrasi event-driven antar context memberi responsivitas dan decoupling yang cukup untuk operasi sekolah.[^12][^13][^14]

Table 10. Layanan Backend → Repositori, Domain Events, Published/Consumed
| Layanan | Repositori | Events Published | Events Consumed |
|---|---|---|---|
| AssetService | AssetRepository | AssetRegistered, AssetMoved, ConditionUpdated | ComplianceReportIssued |
| UserService | UserRepository, PolicyRepository | UserCreated, RoleGranted | — |
| ComplianceService | ChecklistRepository, AuditRepository | PolicyEnforced, ComplianceReportIssued | ReportGenerated, WorkOrderCompleted |
| MaintenanceService | MaintenanceRepository | WorkOrderStarted, WorkOrderCompleted | ConditionUpdated |
| ReportingService | ReportRepository | ReportGenerated, DistributionLog | ReportGenerated |
| NotificationService | NotificationRepository | NotificationSent | Due date approaching, status changes |
| EventHandler | EventStoreRepository | — | semua domain events |

### 5.3 Database Components (MySQL + Event Store)

Skema inti relasional:
- assets (id, kode_barang, register_number, kondisi, lokasi_id, …).
- rooms (id, nama_ruang, penanggung_jawab, kondisi).
- assignments (asset_id, room_id, periode, active).
- mutations (asset_id, jenis_mutasi, tanggal, bukti).
- reports (report_run_id, periode, jenis, status).
- event_store (event_id, aggregate_id, event_type, event_data JSON, version, timestamp, created_by).

Keterkaitan ke modul: AssetManagement связана dengan assets/rooms/assignments/mutations; MaintenanceScheduling с work_orders; Reporting с report runs/batch; Compliance с audit_trails/checklists. Event store menyimpan audit trail untuk replikasi state dan pelaporan.[^11][^5]

Table 11. Skema Tabel Induk → Field Kunci, Relasi, Indeks
| Tabel | Field Kunci | Relasi | Indeks |
|---|---|---|---|
| assets | id, kode_barang, register_number | rooms (lokasi_id) | index on kode_barang, register_number |
| rooms | id, nama_ruang | assets (lokasi_id) | index on nama_ruang |
| assignments | id, asset_id, room_id, periode | assets, rooms | index on asset_id, active |
| mutations | id, asset_id, jenis_mutasi, tanggal | assets | index on asset_id, tanggal |
| reports | report_run_id, periode, jenis, status | — | index on periode, jenis |
| event_store | event_id, aggregate_id, event_type | aggregates | index on aggregate_id, timestamp |

## 6. C4 Level 4 — Code Structure Diagrams

Level 4 menurunkan arsitektur ke struktur paket dan kelas, dengan penerapan prinsip SOLID untuk menjaga koheinsi dan decoupling. Pola berikut direkomendasikan:
- Single Responsibility Principle (SRP): setiap kelas memiliki satu alasan berubah.
- Open/Closed Principle (OCP): terbuka untuk ekstensi, tertutup untuk modifikasi (strategi per kategori aset).
- Liskov Substitution Principle (LSP): substitusi subclass tidak merusak invariannya.
- Interface Segregation Principle (ISP): antarmuka spesifik per klien.
- Dependency Inversion Principle (DIP): bergantung pada abstraksi, bukan konkret (repository, handler).

Package organization: com.smiass.domain.asset, com.smiass.domain.user, com.smiass.domain.maintenance, com.smiass.domain.reporting, com.smiass.domain.compliance, com.smiass.domain.notification, com.smiass.infrastructure.persistence, com.smiass.infrastructure.integration, com.smiass.application.orchestration.

Table 12. Pemetaan SOLID → Kelas/Pattern, Manfaat, Risiko
| Prinsip | Kelas/Pattern | Manfaat | Risiko jika Dilanggar |
|---|---|---|---|
| SRP | AssetService (asset domain) | mudah diuji/ diganti | god object; sulit diuji |
| OCP | AssetCategoryHandler (per kategori) | extensibility tanpa ubah core | modification bias; regression |
| LSP | WorkOrderStatus transition | konsistensi state machine | breaking invariant |
| ISP | IAssetRepository, INotificationService | klien spesifik tidak dibebani |fat interfaces; kebocoran konteks|
| DIP | Repository injection, EventBus abstraction | decoupling infrastruktur | ketergantungan konkret, hard to swap |

Table 13. Struktur Paket → Isi, Keterkaitan, Dependensi
| Paket | Keterkaitan | Dependensi Inti |
|---|---|---|
| com.smiass.domain.asset | agregat Asset, mutasi | domain events |
| com.smiass.domain.user | identity, role, policy | auth upstream (adapter) |
| com.smiass.domain.maintenance | schedule, work order | events dari Asset |
| com.smiass.domain.reporting | report runs, distribution | konsolidasi aset/maintenance |
| com.smiass.domain.compliance | policy, ACL, audit | evidence store |
| com.smiass.domain.notification | alert, receipt | events |
| com.smiass.infrastructure.persistence | repositories, DB | MySQL |
| com.smiass.infrastructure.integration | REST/Events, OHS | regulator, auth |
| com.smiass.application.orchestration | facade, handlers | service layer |

### 6.1 Contoh Kelas & Relasi

Agregrat inti:
- Asset (root), Room, AssetAssignment, AssetMutation; event AssetMoved, ConditionUpdated.
- WorkOrder (root), Technician, Evidence; event WorkOrderStarted/Completed.
- ReportRun (root), ReportBatch, DistributionLog; event ReportGenerated.

Event store interface: append(event), getEvents(aggregateId), replay(aggregateId). Repositori: AssetRepository, MaintenanceRepository, ReportRepository. Mapper/DTO: request/response, ACL translator untuk KIB/KIR.

Table 14. Kelas Domain → Tanggung Jawab, Invarian, Event Published/Consumed
| Kelas Domain | Tanggung Jawab | Invarian | Event |
|---|---|---|---|
| Asset | identitas & kondisi | unik kode+register; ada room aktif | AssetMoved, ConditionUpdated |
| Room | lokasi & penanggung jawab | kondisi tercatat | RoomUpdated |
| AssetAssignment | penugasan aset | hanya satu aktif | AssetAssigned/Unassigned |
| AssetMutation | histori mutasi | irreversible; bukti | AssetEntered/Exited/Transferred |
| WorkOrder | siklus kerja | status valid (Planned→InProgress→Done) | WorkOrderStarted/Completed |
| Technician | petugas | kompetensi tercatat | TechnicianAssigned |
| Evidence | bukti pekerjaan | terkait aset & WO | EvidenceAttached |
| ReportRun | generasi laporan | periode valid | ReportGenerated |
| DistributionLog | bukti distribusi | tembusan tercatat | LogCreated |

## 7. Adaptasi Konteks Indonesia & Kepatuhan Regulasi

Regulasi utama:
- Permendikbud 67/2015 (Inventarisasi dan Pelaporan BMN): scope, frekuensi, alur pelaporan, jenis laporan (LBKP, LBP-W, LBPE1, LBP).[^5]
- Permendikbud 45/2016 (Retensi Arsip): kebijakan retensi bukti dan dokumen.[^6]

Implikasi desain:
- ACL terhadap sistem regulator: mapping KIB/KIR/SIM-BMN ke model SMIAS, isolasi format upstream.
- Event sourcing untuk audit: jejak perubahan aset, mutasi, work order, distribusi laporan.
- Retensi: kebijakan arsip aktif/inaktif; archival procedure pada event store.

![ACL Compliance terhadap sistem regulator eksternal](images/smias/compliance_acl_diagram.png)

Gambar ACL menunjukkan translator per формат regulator yang di-maintain oleh Compliance, sehingga perubahan upstream tidak mengganggu domain SMIAS. Evidence store menyimpan bukti (foto, dokumen KIB/KIR, DistributionLog) yang ditahan sesuai kebijakan retensi.

Table 15. Matrix Kepatuhan: Regulasi → Artefak → Due Date → Bukti → Konsumen
| Regulasi | Artefak | Due Date | Bukti | Konsumen |
|---|---|---|---|---|
| Permendikbud 67/2015 | Laporan Hasil Inventarisasi | ≤ 2 bulan setelah inventarisasi | laporan + lampiran | Sekjen (melalui Eselon I) |
| Permendikbud 67/2015 | LBKP (semester/tahunan) | periodik | DistributionLog | UPPB-W/E1; KPKNL |
| Permendikbud 67/2015 | LBP (Menteri) | ≤ 1 bulan setelah diterima | laporan final | Menteri Keuangan |
| Permendikbud 45/2016 | Retensi Arsip aktif/inaktif | sesuai jadwal | bukti retensi | Auditor |
| ACL SIM-BMN/BMD | Mapping data aset | berkelanjutan | translator docs | Compliance |

### 7.1 ACL: Mapping Regulator → SMIAS

Contoh mapping KIB/KIR ke entitas SMIAS memastikan konsistensi data lintas формат. Compliance mengelola translator (ACL) dan versioning kontrak.

Table 16. ACL Mapping (contoh)
| Field Regulator | Field SMIAS | Transformasi | Catatan |
|---|---|---|---|
| KIB-B: Merk/Type | Asset.Merk | direct | alfanumerik |
| KIB-B: Nomor Mesin | Asset.EngineNumber | direct | applicable only to mechanical |
| KIR: Ruang_ID | Room.ID | direct | referential integrity |
| KIB-C: Kondisi Bangunan | Asset.Condition | enum mapping | Baik/Rusak Ringan/Sedang/Berat |
| SIM-BMN: Harga Perolehan | Asset.AcquisitionPrice | direct | IDR decimal |

## 8. Offline-First Indicators, Event Sourcing & Sinkronisasi

Indikator offline-first yang perlu terlihat di diagram:
- Service Worker, local queue, background sync, cache-aside, precompute/materialized views untuk read-heavy.
- Event schema dengan idempotency key untuk mencegah duplikasi saat replikasi.
- Idempotency di endpoint sync; conflict resolution berbasis timestamp/event version; backoff/retry saat gangguan jaringan.

![Diagram alur penjadwalan pemeliharaan (event-driven offline)](images/smias/maintenance_scheduling_diagram.png)

Gambar di atas memperlihatkan bagaimana event ConditionUpdated memicu work order even saat perangkat offline, dan saat online evento di-post ke server untuk konsistensi. Event sourcing menyediakan replay untuk pemulihan state.

Table 17. Strategi Caching: Data → Strategi → Invalidasi → Risiko Stale
| Data | Strategi | Invalidasi | Risiko Stale |
|---|---|---|---|
| Daftar Aset | cache-aside | TTL + event invalidation | rendah-sedang |
| List Ruang | cache-aside | TTL | rendah |
| Laporan Periodik | precompute/materialized | rebuild per periode | sedang (rebuild overhead) |
| Jadwal Opname | network-first + fallback | event update | rendah |
| Notifikasi | push + local inbox | mark read | rendah |

EDA ringan yang dipilih membatasi kompleksitas broker di tahap awal, namun tetap memberikan decoupling untuk sinkronisasi yang andal dan auditability tinggi.[^7][^11][^14]

## 9. Operasionalisasi: Pemeliharaan, Monitoring & Resiliensi

Konsep resiliensi untuk sekolah:
- Redundansi minimal: primary DB dengan warm standby, backup terjadwal, dan recovery procedure proporsional biaya.
- Disaster Recovery (DR): pilot light/warm standby; RTO/RPO disesuaikan prioritas sekolah.
- Observability ringan: health checks, queue length, sinkron latency, error rates; alert sederhana yang mudah dikelola tim kecil.
- Governance: Dokumentasi ADR, kontrak API/event versioning, kualitas kode (coverage, kompleksitas siklomatik).

Table 18. Pemetaan SLO → Metrik → Tooling → Ambang Alert
| SLO | Metrik | Tooling | Ambang Alert |
|---|---|---|---|
| Uptime | availability (%) | health checks | < 99.5% |
| Sinkronisasi | success rate (%) | queue metrics | < 99% |
| Respons | P95 response (ms) | APM ringan | > 500 ms |
| Laporan | waktu generate (s) | job metrics | > 2 s |
| DB здоровье | replication lag (s) | DB monitor | > 5 s |

## 10. Lampiran: Glosarium, Notasi Mermaid & Legenda

Glosarium ringkas:
- DDD: Domain-Driven Design; model domain untuk menyelaraskan bisnis dan kode.
- ADD: Attribute-Driven Design; metode iteratif desain arsitektur berbasis atribut kualitas.
- EDA: Event-Driven Architecture; arsitektur berbasis produksi/konsumsi event.
- CQRS: Command Query Responsibility Segregation; pemisahan write dan read.
- ACL: Anti-Corruption Layer; lapisan translator untuk isolir format upstream.
- KIB/KIR: Kartu Inventaris Barang (A–F) dan Kartu Inventaris Ruangan.
- LBKP/LBP: Laporan Barang Kuasa Pengguna dan Laporan Barang Pengguna (regulator).
- Event Sourcing: penyimpanan state sebagai sequence event untuk replay/audit.

Legenda ikon offline-first untuk Mermaid (dijadikan bagian dari template diagram):
- [SW] service worker
- [Q] offline queue
- [SYNC↗]/[SYNC↘] outbound/inbound sync
- [IDEM] idempotency key
- [CACHE] cache-aside
- [PRECOMP] materialized view

![Contoh layout KIB-A (Tanah)](images/smias/kib_a_sample.png)

![Contoh layout KIB-B (Peralatan & Mesin)](images/smias/kib_b_sample.png)

![Contoh layout KIB-C (Gedung & Bangunan)](images/smias/kib_c_sample.png)

Kib A–F dan KIR menjadi acuan ACL untuk mapping field regulator ke model internal SMIAS. Translasi ini menjaga чистоту model domain serta memudahkan adaptasi bila формат regulator berubah.

---

## Penutup: Integrasi Naratif, Bukti, dan Tindakan Lanjut

Visualisasi C4 Model SMIAS ini menyatukan kebutuhan operasional sekolah Indonesia ke dalam arsitektur yang pragmatis: Modular Monolith dengan EDA ringan, offline-first, dan kepatuhan yang dapat ditunjukkan. Level 1–4 telah menunjukkan pengguna, sistem eksternal, container, komponen, dan struktur kode yang mendukung auditability, maintainability, dan resiliensi dengan biaya operasi rendah.

Masih diperlukan session workshop untuk mengisi kesenjangan informasi (API regulator, target NFR, skala aset, struktur organisasi sekolah, konfirmasi BMD vs BMN, RKS/RKAS, dan rencana multi-sekolah).Langkah validasi POC (ukur respons, sinkronisasi, laporan) dan observability ringan akan memastikan keputusan arsitektur tetap berbasis bukti, selaras dengan tujuan sekolah, dan siap audit.

---

## References

[^1]: SEI Attribute-Driven Design (ADD) Method Collection. https://www.sei.cmu.edu/library/attribute-driven-design-method-collection/
[^2]: Microsoft Learn - Architecture Decision Record (ADR). https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record
[^3]: Red Hat - 14 Software Architecture Patterns. https://www.redhat.com/en/blog/14-software-architecture-patterns
[^4]: ThoughtWorks - When (modular) monolith is the better way to build software. https://www.thoughtworks.com/en-us/insights/blog/microservices/modular-monolith-better-way-build-software
[^5]: Permendikbud No. 67 Tahun 2015 tentang Inventarisasi dan Pelaporan Barang Milik Negara. https://sma.dikdasmen.go.id/data/files/Permendikbud%20Nomor%2067%20Tahun%202015%20Tentang%20Inventarisasi%20dan%20Pelaporan%20Barang.pdf
[^6]: Permendikbud No. 45 Tahun 2016 tentang Jadwal Retensi Arsip. https://peraturan.bpk.go.id/Download/218963/Salinan_Permendikbud%20Nomor%2045%20Tahun%202016.pdf
[^7]: Microservices.io - Event Sourcing Pattern. https://microservices.io/patterns/data/event-sourcing.html
[^8]: Microsoft Learn - Event-Driven Architecture Style. https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven
[^9]: DDD Crew - Context Mapping. https://github.com/ddd-crew/context-mapping
[^10]: UNESCO - Unleashing innovation: digital transformation in education (Indonesia). https://www.unesco.org/en/articles/unleashing-innovation-embracing-digital-transformation-education-indonesia
[^11]: AWS - Database Caching Strategies Using Redis: Caching Patterns. https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html
[^12]: Martin Fowler - Linking Modular Architecture to Development Teams. https://martinfowler.com/articles/linking-modular-arch.html
[^13]: Roshan Cloud Architect - Microservices to Modular Monolith (Pragmatic Approach). https://roshancloudarchitect.me/microservices-to-modular-monolith-a-pragmatic-approach-to-simplifying-complex-systems-4f23722b87c0
[^14]: Confluent - Event-Driven Architecture: A Complete Introduction. https://www.confluent.io/learn/event-driven-architecture/# SMIAS C4 Model Visualization Documentation

## Executive Summary

Sistem Manajemen Informasi Aset Sekolah (SMIAS) menggunakan arsitektur **Modular Monolith** dengan **6 Bounded Contexts** yang dioptimalkan untuk sekolah-sekolah Indonesia dengan kebutuhan offline-first capabilities. Dokumentasi ini menyajikan visualisasi C4 Model lengkap dari Level 1-4 menggunakan Mermaid diagrams untuk memberikan pemahaman komprehensif tentang arsitektur sistem.

## Table of Contents

1. [C4 Model Overview](#c4-model-overview)
2. [Level 1 - System Context](#level-1---system-context)
3. [Level 2 - Container Diagram](#level-2---container-diagram)
4. [Level 3 - Component Diagrams](#level-3---component-diagrams)
5. [Level 4 - Code Structure](#level-4---code-structure)
6. [Technical Implementation](#technical-implementation)
7. [Indonesian Context Adaptations](#indonesian-context-adaptations)
8. [Compliance & Security](#compliance--security)

---

## C4 Model Overview

The C4 Model SMIAS menggunakan modular monolith architecture dengan 6 bounded contexts yang telah dirancang khusus untuk kebutuhan sekolah Indonesia:

- **AssetManagement Context**: Pengelolaan aset sekolah
- **UserAccess Context**: Autentikasi dan otorisasi
- **MaintenanceScheduling Context**: Penjadwalan pemeliharaan
- **Reporting Context**: Pelaporan BMN dan BOS
- **Compliance Context**: Kepatuhan regulasi Indonesia
- **Notification Context**: Sistem notifikasi dan alert

---

## Level 1 - System Context

### C4 Level 1 - System Context Diagram

**Mermaid Code:**
```mermaid
graph TB
    %% System Context Diagram - Level 1
    subgraph SMIAS["SMIAS System"]
        BE[Spring Boot Backend]
        FE[React PWA Frontend]
        DB[(MySQL Database)]
        ES[(Event Store)]
    end
    
    subgraph Users["Pengguna SMIAS"]
        AS[Administrator Sekolah]
        IT[Staff IT]
        G[Guru]
        PK[Petugas Keuangan]
        PM[Staff Pemeliharaan]
        S[Siswa]
        OT[Orang Tua]
        AU[Auditor Pemerintah]
        AD[Administrator Sistem]
    end
    
    subgraph External["Sistem Eksternal"]
        GOV[Government APIs<br/>SIM-BMN, DJKN, KPKNL]
        BOS[BOS System]
        COM[Compliance Systems<br/>Permendikbud, UU PDP]
        AUTH[Authentication Systems]
    end
    
    %% User interactions
    AS --> FE
    IT --> FE
    G --> FE
    PK --> FE
    PM --> FE
    S --> FE
    OT --> FE
    AU --> FE
    AD --> FE
    
    %% Offline indicators
    FE -.->|Offline Queue| BE
    FE -.->|Background Sync| BE
    
    %% System relationships
    FE --> BE
    BE --> DB
    BE --> ES
    
    %% External integrations
    BE --> GOV
    BE --> BOS
    BE --> COM
    BE --> AUTH
    
    %% Compliance indicators
    COM -.->|Validation Rules| BE
    COM -.->|Audit Requirements| ES
    
    style SMIAS fill:#e1f5fe
    style FE fill:#fff3e0
    style BE fill:#f3e5f5
    style DB fill:#e8f5e8
    style ES fill:#fff8e1
    style External fill:#ffebee
```

![C4 Level 1 - System Context Diagram](images/smias/c4_level1_context.png)

### System Overview

**Users & Roles:**
- **Administrator Sekolah**: Sistem administrasi utama, akses penuh semua fitur
- **Staff IT**: Pengelolaan infrastruktur dan integrasi sistem
- **Guru**: Akses read-only untuk aset kelas dan pelaporan
- **Petugas Keuangan**: Akses khusus untuk aspek finansial dan BOS
- **Staff Pemeliharaan**: Manajemen maintenance dan work orders
- **Siswa/Orang Tua**: Akses terbatas untuk informasi aset tertentu
- **Auditor Pemerintah**: Akses read-only untuk audit compliance
- **Administrator Sistem**: Konfigurasi keamanan dan user management

**External Systems:**
- **Government APIs**: SIM-BMN, DJKN, KPKNL untuk integrasi pemerintah
- **BOS System**: Sistem Bantuan Operasional Sekolah
- **Compliance Systems**: Permendikbud regulations dan UU PDP
- **Authentication Systems**: Single Sign-On untuk integrasi

**Offline-First Features:**
- Service Worker untuk caching offline
- IndexedDB untuk penyimpanan lokal
- Background sync untuk sinkronisasi otomatis
- Command queue untuk operasi offline

---

## Level 2 - Container Diagram

### C4 Level 2 - Container Diagram

**Mermaid Code:**
```mermaid
graph TB
    %% Container Diagram - Level 2
    subgraph User["User Layer"]
        Browser[Web Browser<br/>with Service Worker]
        Mobile[Mobile Devices]
        Desktop[Desktop Apps]
    end
    
    subgraph PWA["React PWA Frontend"]
        SW[Service Worker<br/>Offline Caching]
        UI[User Interface<br/>Asset Management]
        Queue[Offline Queue<br/>IndexedDB]
        Sync[Background Sync]
        
        UI -.->|Cache Data| SW
        Queue -.->|Sync Commands| Sync
        Sync -.->|Network Requests| BE
    end
    
    subgraph Backend["Spring Boot Backend<br/>Modular Monolith"]
        subgraph BC["Bounded Contexts"]
            AM[AssetManagement Context]
            UA[UserAccess Context]
            MS[MaintenanceScheduling Context]
            RP[Reporting Context]
            CP[Compliance Context]
            NO[Notification Context]
        end
        
        EH[Event Handler]
        API[REST API Gateway]
        
        API --> AM
        API --> UA
        API --> MS
        API --> RP
        API --> CP
        API --> NO
        
        AM --> EH
        MS --> EH
        RP --> EH
    end
    
    subgraph Data["Data Layer"]
        subgraph MySQL["MySQL 8.0"]
            AT[Asset Tables]
            UT[User Tables]
            MT[Maintenance Tables]
            RT[Reporting Tables]
        end
        
        subgraph EventStore["Event Store"]
            ES[event_store Table]
            Archive[Archive Events]
        end
    end
    
    subgraph External["External Systems"]
        GOV[Government APIs<br/>SIM-BMN, DJKN, KPKNL]
        BOS[BOS System]
        AUTH[Authentication Service]
    end
    
    %% Relationships
    Browser --> PWA
    Mobile --> PWA
    Desktop --> PWA
    
    PWA --> Backend
    
    AM --> AT
    UA --> UT
    MS --> MT
    RP --> RT
    
    EH --> ES
    AM --> AT
    CP --> RT
    
    Backend --> External
    Backend --> AUTH
    
    %% Offline indicators
    SW -.->|Cache Assets| AT
    Queue -.->|Store Events| ES
    
    style PWA fill:#fff3e0
    style Backend fill:#f3e5f5
    style Data fill:#e8f5e8
    style SW fill:#fff9c4
    style Queue fill:#fff9c4
    style Sync fill:#fff9c4
    style ES fill:#fff8e1
```

![C4 Level 2 - Container Diagram](images/smias/c4_level2_container.png)

### Container Architecture

**React PWA Frontend:**
- **Service Worker**: Gestão offline caching dan background sync
- **UI Components**: Interface pengguna modular per bounded context
- **Offline Queue**: IndexedDB untuk operasi offline
- **Background Sync**: Otomatis sinkronisasi saat online

**Spring Boot Backend (Modular Monolith):**
- **6 Bounded Contexts**: Terpisah namun terintegrasi
- **Event Handler**: Gestão domain events dan event sourcing
- **REST API Gateway**: Single entry point untuk semua servicios
- **Event-Driven Architecture**: Komunikasi antar contexts melalui events

**MySQL 8.0 Database:**
- **Asset Tables**: Core asset management data
- **User Tables**: Identity dan authorization data
- **Maintenance Tables**: Scheduling dan work order data
- **Reporting Tables**: Generated reports dan audit trails

**Event Store:**
- **event_store Table**: Domain events untuk event sourcing
- **Archive Events**: Historical events untuk compliance
- **Audit Trail**: Complete auditability dan compliance

---

## Level 3 - Component Diagrams

### Frontend Components

**Mermaid Code:**
```mermaid
graph TB
    %% Component Diagram - Level 3 (Frontend)
    subgraph PWA["React PWA Frontend Components"]
        subgraph UI["UI Components"]
            AMUI[Asset Management UI<br/>AssetList, AssetForm, AssetDetails]
            UMUI[User Management UI<br/>LoginForm, UserList, RoleConfig]
            MSUI[Maintenance Scheduling UI<br/>ScheduleForm, WorkOrderList]
            RPUI[Reporting UI<br/>ReportWizard, ExportTools]
            CPUI[Compliance UI<br/>Checklist, EvidenceUpload]
            NOUI[Notification UI<br/>AlertCenter, Inbox]
        end
        
        subgraph SW["Service Worker Components"]
            CacheM[Cache Manager<br/>Asset Cache, Static Resources]
            QueueM[Queue Manager<br/>Offline Command Queue]
            SyncM[Sync Manager<br/>Background Sync Handler]
        end
        
        subgraph Store["State Management"]
            LocalStore[Local Store<br/>IndexedDB Operations]
            CacheStore[Cache Store<br/>Response Caching]
            QueueStore[Queue Store<br/>Pending Commands]
        end
        
        subgraph API["API Layer"]
            APIClient[API Client<br/>HTTP Requests]
            AuthClient[Auth Client<br/>Token Management]
            EventClient[Event Client<br/>Event Handling]
        end
    end
    
    %% Component relationships
    AMUI --> APIClient
    UMUI --> AuthClient
    MSUI --> APIClient
    RPUI --> APIClient
    CPUI --> EventClient
    NOUI --> EventClient
    
    APIClient --> CacheM
    AuthClient --> CacheM
    EventClient --> QueueM
    
    CacheM --> CacheStore
    QueueM --> QueueStore
    SW --> LocalStore
    
    %% Offline indicators
    CacheM -.->|Cache Strategy| CacheStore
    QueueM -.->|Offline Storage| QueueStore
    
    style UI fill:#e3f2fd
    style SW fill:#fff9c4
    style Store fill:#f1f8e9
    style API fill:#fce4ec
    style CacheM fill:#fff9c4
    style QueueM fill:#fff9c4
    style SyncM fill:#fff9c4
```

![Frontend Components](images/smias/c4_level3_frontend_components.png)

### Backend Components

**Mermaid Code:**
```mermaid
graph TB
    %% Backend Components - Level 3
    subgraph Backend["Spring Boot Backend Components"]
        subgraph Web["Web Layer"]
            Controller[REST Controllers<br/>AssetController, UserController<br/>MaintenanceController, ReportController]
            Security[Security Layer<br/>JWT Auth, RBAC Filter]
        end
        
        subgraph Service["Business Logic Layer"]
            subgraph Services["Domain Services"]
                AssetService[AssetService<br/>CRUD Assets, Mutations]
                UserService[UserService<br/>Authentication, Authorization]
                MaintenanceService[MaintenanceService<br/>Scheduling, Work Orders]
                ReportingService[ReportingService<br/>Report Generation, Export]
                ComplianceService[ComplianceService<br/>Validation, ACL Mapping]
                NotificationService[NotificationService<br/>Alerts, Notifications]
            end
            
            EventHandler[Event Handler<br/>Domain Events Processing]
        end
        
        subgraph Persistence["Persistence Layer"]
            subgraph Repositories["Repository Layer"]
                AssetRepo[AssetRepository<br/>JPA Repositories]
                UserRepo[UserRepository<br/>Identity Management]
                MaintenanceRepo[MaintenanceRepository<br/>Scheduling Data]
                ReportRepo[ReportRepository<br/>Report Storage]
            end
            
            Database[Database Access<br/>MySQL Connection Pool]
        end
        
        subgraph Integration["Integration Layer"]
            EventStore[Event Store<br/>Event Sourcing Operations]
            ExternalAPI[External API Client<br/>Government APIs, BOS]
            AuthProvider[Auth Provider<br/>External Authentication]
        end
    end
    
    %% Component relationships
    Controller --> Security
    Controller --> AssetService
    Controller --> UserService
    Controller --> MaintenanceService
    Controller --> ReportingService
    Controller --> ComplianceService
    Controller --> NotificationService
    
    AssetService --> AssetRepo
    UserService --> UserRepo
    MaintenanceService --> MaintenanceRepo
    ReportingService --> ReportRepo
    
    AssetService --> EventHandler
    MaintenanceService --> EventHandler
    ReportingService --> EventHandler
    
    AssetRepo --> Database
    UserRepo --> Database
    MaintenanceRepo --> Database
    ReportRepo --> Database
    
    EventHandler --> EventStore
    ComplianceService --> ExternalAPI
    UserService --> AuthProvider
    
    %% Event Flow
    AssetService -.->|Publish Events| EventHandler
    MaintenanceService -.->|Publish Events| EventHandler
    EventHandler -.->|Store Events| EventStore
    
    style Web fill:#e8eaf6
    style Service fill:#f3e5f5
    style Persistence fill:#e8f5e8
    style Integration fill:#fff3e0
    style EventHandler fill:#fff8e1
```

![Backend Components](images/smias/c4_level3_backend_components.png)

### Database Components

**Mermaid Code:**
```mermaid
graph TB
    %% Database Components - Level 3
    subgraph Database["MySQL Database Components"]
        subgraph Core["Core Tables"]
            subgraph AssetTables["Asset Management Tables"]
                Assets[assets<br/>id, name, category, status<br/>location_id, purchase_date<br/>purchase_price]
                Rooms[rooms<br/>id, name, condition<br/>responsible_person]
                Assignments[asset_assignments<br/>asset_id, room_id, period<br/>active, assigned_date]
                Mutations[asset_mutations<br/>id, asset_id, type<br/>from_room, to_room<br/>mutation_date, reason]
                Categories[asset_categories<br/>id, name, description<br/>parent_category]
            end
            
            subgraph UserTables["User Management Tables"]
                Users[users<br/>id, email, name<br/>status, created_at]
                Roles[roles<br/>id, name, description<br/>permissions]
                UserRoles[user_roles<br/>user_id, role_id<br/>assigned_date, scope]
                Permissions[permissions<br/>id, resource, action<br/>description]
                UserSessions[user_sessions<br/>user_id, token<br/>created_at, expires_at]
            end
            
            subgraph MaintenanceTables["Maintenance Tables"]
                Schedules[maintenance_schedules<br/>id, asset_id, type<br/>scheduled_date, technician<br/>status]
                WorkOrders[work_orders<br/>id, schedule_id, asset_id<br/>status, priority<br/>started_at, completed_at]
                Technicians[technicians<br/>id, name, skills<br/>contact_info]
                Evidence[maintenance_evidence<br/>id, work_order_id<br/>photo_path, notes<br/>timestamp]
            end
            
            subgraph ReportingTables["Reporting Tables"]
                ReportRuns[report_runs<br/>id, type, period<br/>status, created_at<br/>generated_by]
                ReportBatches[report_batches<br/>id, run_id, content<br/>attachment_path]
                Distributions[distribution_logs<br/>id, report_id, recipient<br/>sent_at, status]
            end
        end
        
        subgraph EventStore["Event Sourcing"]
            EventStore[event_store<br/>event_id, aggregate_id<br/>event_type, event_data JSON<br/>event_version, timestamp<br/>created_by]
            EventArchive[event_store_archive<br/>Archived Events<br/>for compliance]
        end
        
        subgraph Compliance["Compliance Tables"]
            Policies[compliance_policies<br/>id, name, rules<br/>effective_date]
            Checklists[compliance_checklists<br/>id, policy_id, items<br/>completed, evidence]
            AuditTrails[audit_trails<br/>id, entity_type, entity_id<br/>action, timestamp<br/>user_id, details]
            RetentionPolicies[retention_policies<br/>id, entity_type<br/>retention_period]
        end
        
        subgraph Notification["Notification Tables"]
            Notifications[notifications<br/>id, recipient, type<br/>content, sent_at<br/>status]
            Templates[notification_templates<br/>id, type, subject<br/>content, variables]
            Receipts[delivery_receipts<br/>id, notification_id<br/>recipient, timestamp<br/>confirmation]
        end
    end
    
    %% Relationships
    Assets --> Rooms
    Assets --> Categories
    Assets --> Assignments
    Assets --> Mutations
    
    Users --> UserRoles
    Roles --> UserRoles
    Roles --> Permissions
    
    Assets --> Schedules
    Schedules --> WorkOrders
    WorkOrders --> Evidence
    WorkOrders --> Technicians
    
    ReportRuns --> ReportBatches
    ReportRuns --> Distributions
    
    Assets -.->|Generate Events| EventStore
    WorkOrders -.->|Generate Events| EventStore
    ReportRuns -.->|Generate Events| EventStore
    
    Policies --> Checklists
    Checklists --> AuditTrails
    
    Notifications --> Templates
    Notifications --> Receipts
    
    %% Compliance flow
    AuditTrails -.->|Retention Policy| RetentionPolicies
    EventStore -.->|Retention Policy| EventArchive
    
    style Core fill:#e8f5e8
    style AssetTables fill:#e3f2fd
    style UserTables fill:#f3e5f5
    style MaintenanceTables fill:#fff3e0
    style ReportingTables fill:#f1f8e9
    style EventStore fill:#fff8e1
    style Compliance fill:#ffebee
    style Notification fill:#fce4ec
```

![Database Components](images/smias/c4_level3_database_components.png)

---

## Level 4 - Code Structure

### Package Organization & SOLID Implementation

**Mermaid Code:**
```mermaid
graph TB
    %% Code Structure - Level 4 (Package Organization)
    subgraph ComSMIAS["com.smiass"]
        subgraph Domain["domain"]
            subgraph AssetDomain["asset"]
                Asset[Asset.java<br/>Aggregate Root<br/>SRP Implementation]
                AssetId[AssetId.java<br/>Value Object]
                AssetCategory[AssetCategory.java<br/>Enum]
                AssetStatus[AssetStatus.java<br/>Enum]
                AssetCondition[AssetCondition.java<br/>Enum]
                Room[Room.java<br/>Entity]
                AssetMutation[AssetMutation.java<br/>Value Object]
            end
            
            subgraph UserDomain["user"]
                User[User.java<br/>Identity Aggregate]
                Role[Role.java<br/>Permission Entity]
                Permission[Permission.java<br/>Permission Entity]
                UserRole[UserRole.java<br/>Association Entity]
            end
            
            subgraph MaintenanceDomain["maintenance"]
                MaintenanceSchedule[MaintenanceSchedule.java<br/>Schedule Aggregate]
                WorkOrder[WorkOrder.java<br/>Work Order Aggregate]
                Technician[Technician.java<br/>Technician Entity]
                WorkOrderStatus[WorkOrderStatus.java<br/>Enum]
                MaintenanceType[MaintenanceType.java<br/>Enum]
            end
            
            subgraph ReportingDomain["reporting"]
                ReportRun[ReportRun.java<br/>Report Aggregate]
                ReportType[ReportType.java<br/>Enum]
                ReportStatus[ReportStatus.java<br/>Enum]
                DistributionLog[DistributionLog.java<br/>Entity]
            end
            
            subgraph ComplianceDomain["compliance"]
                CompliancePolicy[CompliancePolicy.java<br/>Policy Entity]
                ComplianceChecklist[ComplianceChecklist.java<br/>Checklist Entity]
                AuditTrail[AuditTrail.java<br/>Audit Entity]
                RetentionPolicy[RetentionPolicy.java<br/>Policy Entity]
            end
            
            subgraph NotificationDomain["notification"]
                NotificationRequest[NotificationRequest.java<br/>Request Entity]
                NotificationType[NotificationType.java<br/>Enum]
                DeliveryReceipt[DeliveryReceipt.java<br/>Receipt Entity]
            end
        end
        
        subgraph Application["application"]
            AssetService[AssetService.java<br/>Business Logic<br/>SRP Implementation]
            UserService[UserService.java<br/>Authentication/Authorization]
            MaintenanceService[MaintenanceService.java<br/>Scheduling Logic]
            ReportingService[ReportingService.java<br/>Report Generation]
            ComplianceService[ComplianceService.java<br/>Validation Logic]
            NotificationService[NotificationService.java<br/>Notification Handling]
            EventHandler[EventHandler.java<br/>Domain Events]
        end
        
        subgraph Infrastructure["infrastructure"]
            subgraph Persistence["persistence"]
                AssetRepository[AssetRepository.java<br/>JPA Repository Interface]
                UserRepository[UserRepository.java<br/>JPA Repository Interface]
                MaintenanceRepository[MaintenanceRepository.java<br/>JPA Repository Interface]
                ReportRepository[ReportRepository.java<br/>JPA Repository Interface]
                EventRepository[EventRepository.java<br/>Event Store Interface]
            end
            
            subgraph Integration["integration"]
                GovernmentAPIClient[GovernmentAPIClient.java<br/>External API Client]
                BOSSystemClient[BOSSystemClient.java<br/>BOS Integration]
                AuthProvider[AuthProvider.java<br/>Authentication Adapter]
            end
            
            DatabaseConfig[DatabaseConfig.java<br/>MySQL Configuration]
        end
        
        WebController[WebController.java<br/>REST Controller Layer]
        SecurityConfig[SecurityConfig.java<br/>Security Configuration]
    end
    
    %% SOLID Implementation indicators
    AssetService -.->|Implements| SRP[Single Responsibility Principle]
    EventHandler -.->|Implements| DIP[Dependency Inversion Principle]
    AssetRepository -.->|Abstraction| ISP[Interface Segregation Principle]
    Asset -.->|Extensible| OCP[Open/Closed Principle]
    WorkOrder -.->|Substitutable| LSP[Liskov Substitution Principle]
    
    style Domain fill:#e3f2fd
    style Application fill:#f3e5f5
    style Infrastructure fill:#e8f5e8
    style SRP fill:#fff9c4
    style DIP fill:#fff9c4
    style ISP fill:#fff9c4
    style OCP fill:#fff9c4
    style LSP fill:#fff9c4
```

![Package Organization](images/smias/c4_level4_code_structure_packages.png)

### Class Relationships & SOLID Implementation

**Mermaid Code:**
```mermaid
graph TB
    %% Class Relationships - Level 4
    subgraph Classes["Core Class Relationships & SOLID Implementation"]
        subgraph Aggregates["Domain Aggregates"]
            Asset[Asset<br/>Aggregate Root<br/>Invariant: unique asset ID<br/>Methods: mutate(), conditionUpdate()]
            WorkOrder[WorkOrder<br/>Aggregate Root<br/>States: Planned→InProgress→Done]
            ReportRun[ReportRun<br/>Aggregate Root<br/>Methods: generate(), distribute()]
        end
        
        subgraph Services["Business Services"]
            AssetService[AssetService<br/>SRP: Asset business logic only<br/>DIP: depends on abstractions]
            MaintenanceService[MaintenanceService<br/>OCP: extensible per asset type]
            AssetHandler[EquipmentAssetHandler<br/>Implements AssetCategoryHandler]
        end
        
        subgraph Repositories["Repository Abstractions"]
            AssetRepository[AssetRepository<br/>Interface - ISP Principle]
            MaintenanceRepository[MaintenanceRepository<br/>Interface - ISP Principle]
            EventRepository[EventRepository<br/>Event Store Interface]
        end
        
        subgraph Events["Domain Events"]
            AssetCreatedEvent[AssetCreatedEvent<br/>Domain Event]
            ConditionUpdatedEvent[ConditionUpdatedEvent<br/>Domain Event]
            WorkOrderCompletedEvent[WorkOrderCompletedEvent<br/>Domain Event]
        end
        
        subgraph Interfaces["SOLID Interfaces"]
            AssetCategoryHandler[AssetCategoryHandler<br/>OCP: open for extension<br/>Methods: getSupportedCategory(), processAsset()]
            NotificationService[NotificationService<br/>DIP: abstraction layer]
        end
        
        subgraph Configuration["Configuration Classes"]
            SpringConfig[SpringConfig.java<br/>Dependency Injection<br/>Inversion of Control]
            SecurityConfig[SecurityConfig.java<br/>RBAC Configuration]
        end
    end
    
    %% Relationships
    AssetService --> Asset
    AssetService -.->|Depends on| AssetRepository
    AssetService -.->|Publishes| AssetCreatedEvent
    AssetService -.->|Publishes| ConditionUpdatedEvent
    
    MaintenanceService --> WorkOrder
    MaintenanceService -.->|Depends on| MaintenanceRepository
    MaintenanceService -.->|Publishes| WorkOrderCompletedEvent
    
    AssetHandler --> Asset
    AssetHandler -.->|Implements| AssetCategoryHandler
    AssetCategoryHandler -.->|Used by| AssetService
    
    EventRepository -.->|Handles| AssetCreatedEvent
    EventRepository -.->|Handles| ConditionUpdatedEvent
    EventRepository -.->|Handles| WorkOrderCompletedEvent
    
    SpringConfig -.->|Injects| AssetService
    SpringConfig -.->|Injects| MaintenanceService
    SpringConfig -.->|Injects| AssetRepository
    SpringConfig -.->|Injects| MaintenanceRepository
    
    %% SOLID Indicators
    AssetService -.->|Single Responsibility| SRP
    AssetCategoryHandler -.->|Open/Closed| OCP
    AssetRepository -.->|Interface Segregation| ISP
    SpringConfig -.->|Dependency Inversion| DIP
    AssetHandler -.->|Liskov Substitution| LSP
    
    style Aggregates fill:#e3f2fd
    style Services fill:#f3e5f5
    style Repositories fill:#e8f5e8
    style Events fill:#fff8e1
    style Interfaces fill:#fff3e0
    style Configuration fill:#fce4ec
    style SRP fill:#fff9c4
    style OCP fill:#fff9c4
    style ISP fill:#fff9c4
    style DIP fill:#fff9c4
    style LSP fill:#fff9c4
```

![Class Relationships](images/smias/c4_level4_class_relationships.png)

---

## Technical Implementation

### Frontend Technical Stack

```javascript
// React PWA Configuration
{
  "dependencies": {
    "react": "^18.2.0",
    "react-router-dom": "^6.8.0",
    "workbox-precaching": "^6.5.4",
    "workbox-routing": "^6.5.4",
    "workbox-strategies": "^6.5.4",
    "dexie": "^3.2.4",
    "react-query": "^3.39.0"
  }
}

// Service Worker Strategy
- Cache-First: Static assets (CSS, JS, images)
// Network-First: Dynamic data dengan fallback cache
// Background Sync: Offline actions (asset updates, work orders)
// IndexedDB: Local data storage
```

### Backend Technical Stack

```java
// Spring Boot Dependencies
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-batch'
    implementation 'org.flywaydb:flyway-core'
    implementation 'mysql:mysql-connector-java:8.0.33'
    implementation 'org.springframework.boot:spring-boot-starter-quartz'
}

// Application Properties
spring.datasource.url=jdbc:mysql://localhost:3306/smias
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
```

### Database Schema

```sql
-- Event Store for Offline Synchronization
CREATE TABLE event_store (
    event_id CHAR(36) PRIMARY KEY,
    aggregate_id CHAR(36) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_data JSON NOT NULL,
    event_version INT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by CHAR(36)
);

-- Core Asset Management
CREATE TABLE assets (
    id CHAR(36) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category ENUM('EQUIPMENT', 'FURNITURE', 'BOOKS', 'IT_ASSETS', 'LAB_EQUIPMENT'),
    status ENUM('ACTIVE', 'INACTIVE', 'MAINTENANCE', 'DISPOSED'),
    location_id CHAR(36),
    purchase_date DATE,
    purchase_price DECIMAL(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- User Management
CREATE TABLE users (
    id CHAR(36) PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    status ENUM('ACTIVE', 'INACTIVE', 'SUSPENDED'),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## Indonesian Context Adaptations

### Offline-First Strategy

SMIAS dirancang khusus untuk kondisi infrastruktur IT sekolah Indonesia yang sering terbatas:

**Offline Capabilities:**
- **Service Worker**: Cache-first strategy untuk static assets
- **IndexedDB**: Local storage untuk data aset dan user operations
- **Background Sync**: Automatic synchronization saat connectivity tersedia
- **Command Queue**: Queue operations yang dilakukan offline

**Indonesian Compliance Features:**
- **BMN Regulations**: Compliance dengan Permendikbud 67/2015
- **BOS System Integration**: Tracking penggunaan dana BOS
- **UU PDP Compliance**: Data protection sesuai regulasi Indonesia
- **Multi-language Support**: Bahasa Indonesia sebagai primary language

### Event Sourcing Implementation

```java
@Component
public class AssetEventStore {
    private final Map<UUID, List<Event>> eventStore = new ConcurrentHashMap<>();
    
    public void appendEvent(UUID aggregateId, Event event) {
        eventStore.computeIfAbsent(aggregateId, k -> new ArrayList<>())
                  .add(event);
    }
    
    public List<Event> getEvents(UUID aggregateId) {
        return eventStore.getOrDefault(aggregateId, Collections.emptyList());
    }
}
```

---

## Compliance & Security

### Role-Based Access Control (RBAC)

```yaml
Roles:
  Administrator_Sekolah:
    permissions: [*, asset.*, user.*, report.*, compliance.*, maintenance.*, notification.*]
    constraints: [school_scope]
    
  Staff_IT:
    permissions: [asset.manage, user.manage, system.config, report.view, maintenance.manage]
    constraints: [technical_scope]
    
  Guru:
    permissions: [asset.view, report.view, notification.view]
    constraints: [classroom_scope]
    
  Auditor_Pemerintah:
    permissions: [asset.view, report.view, compliance.view, maintenance.view]
    constraints: [audit_scope, read_only]
```

### Data Protection (UU PDP)

```java
@Component
public class ComplianceEngine {
    public void enforcePersonalDataProtection(UserData userData) {
        validateConsent(userData);
        implementDataEncryption(userData);
        enableAuditTrail(userData);
        setupDataRetentionPolicy(userData);
    }
}
```

### Audit Trail

All user actions dan system events dicatat untuk compliance dengan regulations Indonesia:

- **User Actions**: Login, data modifications, report generation
- **System Events**: Asset mutations, maintenance activities
- **Compliance Events**: Report submissions, audit activities
- **Retention Policy**: Data retention sesuai Permendikbud 45/2016

---

## Summary

C4 Model SMIAS menunjukkan implementasi arsitektur **Modular Monolith** dengan **6 Bounded Contexts** yang dioptimalkan untuk sekolah Indonesia:

### Key Features:
1. **Offline-First Architecture**: Designed untuk konektivitas terbatas
2. **Indonesian Compliance**: BMN, BOS, UU PDP integration
3. **Event-Driven Design**: Event sourcing untuk auditability
4. **Modular Architecture**: 6 bounded contexts yang terpisah
5. **Security**: RBAC dan data protection compliance

### Benefits:
- **Offline Productivity**: Schools dapat beroperasi tanpa koneksi internet
- **Audit Ready**: Complete audit trail untuk compliance
- **Scalable**: Modular design untuk future expansion
- **Cost Effective**: Simple architecture untuk small teams
- **Regulatory Compliance**: Built-in compliance dengan regulasi Indonesia

### Technology Stack:
- **Frontend**: React 18+ PWA dengan Service Workers
- **Backend**: Spring Boot Modular Monolith
- **Database**: MySQL 8.0 dengan Event Store
- **Integration**: Government APIs, BOS System
- **Security**: JWT Authentication, RBAC
- **Compliance**: BMN, UU PDP, BOS regulations