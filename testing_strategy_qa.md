# Strategi Pengujian dan Quality Assurance (QA) untuk SMIAS

## 1. Pendahuluan & Lingkup Pengujian SMIAS

Sistem Manajemen Informasi Aset Sekolah (SMIAS) dirancang untuk memenuhi kebutuhan sekolah Indonesia dalam mengelola aset secara tepat, akuntabel, dan siap audit. Dokumen ini menyusun strategi pengujian dan kerangka QA menyeluruh yang memastikan sistem berjalan aman, andal, berkinerja tinggi, dan sesuai regulasi. Strategi dirancang khusus untuk konteks sekolah K-12 Indonesia: perangkat jaringan tidak selalu stabil, sebagian pengguna mengakses melalui perangkat kelas bawah, dan kebutuhan operasional harus tetap terjaga ketika koneksi internet terputus (offline-first). 

SMIAS mengadopsi arsitektur Modular Monolith dengan komponen event-driven, enam bounded context yang dikurasi secara domain-driven, frontend Progressive Web App (PWA) React, basis data MySQL 8.0 dengan tabel event store untuk audit dan sinkronisasi, implementasi kontrol akses berbasis peran dan izin细粒度 (Role-Based Access Control, RBAC), dan pendekatan kepatuhan regulasi sebagai kode (compliance-as-code). Kualitas sistem dievaluasi dengan metodologi PASSME (Performance, Availability, Scalability, Security, Maintainability, Extensibility) serta atribut tambahan seperti Reliability, Resilience, Usability, Monitorability, dan Portability. Pendekatan skenario atribut kualitas dari SEI (Software Engineering Institute) dipakai untuk menerjemahkan kebutuhan non-fungsional menjadi uji yang dapat diverifikasi[^2][^5].

Lingkup pengujian dalam dokumen ini mencakup: unit, integrasi (termasuk API, basis data, dan sinkronisasi offline), kinerja/kapasitas (skala 50–2000 pengguna), keamanan (RBAC, manajemen sesi, enkripsi), offline (service worker, IndexedDB, resolusi konflik), kepatuhan (UU PDP, BOS, KIB/KIR), uji penerimaan pengguna (UAT), CI/CD dengan quality gates, otomasi pengujian PWA, serta metrik dan KPI manajemen aset sekolah. 

Konteks Indonesia menjadi pertimbangan lintas lapis: workflow operasional sekolah (jam masuk dan peak usage), jaringan yang fluktuatif, persyaratan data pribadi dan audit sektor publik, serta kesiapan sumber daya TI sekolah. acceptance criteria disusun agar terukur, dapat diaudit, dan dapat dijalankan secara berulang dalam pipeline kualitas. 


### Tujuan Pengujian dan Kriteria Kelulusan

Tujuan pengujian SMIAS:
- Mencegah cacat (defect) yang berdampak pada integritas data, keamanan, dan kepatuhan.
- Menjamin kualitas atribut non-fungsional (PASSME) sesuai skenario terukur dan target yang disepakati.
- Memastikan pengalaman pengguna Indonesia tetap konsisten, bahkan saat offline, dengan sinkronisasi yang dapat diprediksi.

Kriteria kelulusan tingkat sistem:
- Semua risikoSeverity “Critical/High” berstatus “Closed” dan memenuhi entry/exit criteria uji.
- Cakupan uji fungsional dan non-fungsional memenuhi ambang yang ditetapkan per domain.
- Tidak ada deviasi yang belum diatasi terhadap requirement yang telah disetujui.
- Bukti uji (test evidence), log audit, dan artefak kepatuhan lengkap dan dapat ditelusuri.

Kriteria kelulusan per domain:

Tabel 1. Matriks kriteria kelulusan per domain pengujian
| Domain Uji | Persyaratan Entry | Persyaratan Exit | Bukti yang Diperlukan |
|---|---|---|---|
| Unit | Desain modul SOLID, dependency terisolasi, mock/stub siap | Branch coverage ≥90%, zero flaky test | Laporan coverage, hasil builder lint, unit test artifacts |
| Integrasi | Environ. integral (API, DB, storage), data seed tersedia | 100% skenario API happy + negative path, E2E inti hijau | Collection Postman/Newman, laporan DB integration, E2E traces |
| Kinerja | Baseline environment siap, profil traffic disepakati | P95 <500ms, P99 <2 detik untuk operasi kritis, tidak ada error spike | Grafana/Prometheus, JMeter/k6 laporan, profil resp time |
| Keamanan | Model RBAC final, ambientes uji sad-path | Semua kontrol akses 100% sesuai, audit trail lengkap, tidak ada kebocoran data | Matriks izin-skenario, hasil auth/session scan, security logs |
| Offline | Model event sourcing stabilize, SW/IndexedDB siap | 95%+ fitur inti offline, konflik ≤2% dan resolvable, sinkronisasi deterministik | Hasil Workbox/Dexie, rekaman konflik & resolusi, bukti idempotensi |
| Kepatuhan | Data & role uji represen-tatif, rule kepatuhan siap | Semua kontrol UU PDP terpenuhi, 100% audit trail untuk event relevan | Laporan compliance-as-code, rekonsiliasi KIB/KIR/BOS |
| UAT | Akun роль-aktual, skenario approved | ≥95% success untuk skenario inti; ≥4.5/5 kepuasan | Catatan UAT, survery, evidensi rekaman layar/foto |
| CI/CD | Runner tersedia, konfigurasi gates draft | Semua gates harus lulus untuk build stabil | Log pipeline, artefak publish, laporan degradasi kualitas |

Tujuan, skenario uji, dan critérios penerimaan diikat langsung ke atribut kualitas PASSME dan definisi terukur untuk menghindari interpretasi yang berbeda dan memastikan konsistensi evaluasi[^2].


## 2. Prinsip Desain & Standar Kode untuk Uji (SOLID, Clean Code, Modular Monolith)

Kualitas pengujian berawal dari kualitas desain kode. Prinsip SOLID—Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, dan Dependency Inversion—menciptakan modularitas yang tinggi dan dependensi yang dapat disuntik (injectable). Ini membuat kebutuhan mocking, isolasi uji, dan pemeliharaan suite uji tetap sederhana meskipun sistem bertambah kompleks[^4]. 

- Single Responsibility Principle (SRP) menjaga agar kelas hanya memiliki satu alasan untuk berubah, sehingga test case per kelas fokus pada satu perilaku inti.
- Open/Closed Principle (OCP) memungkinkan perluasan fungsi tanpa memodifikasi kode yang sudah uji (mis. handler per kategori aset), menurunkan risiko regresi.
- Liskov Substitution Principle (LSP) menghindari implementasi yang “menyalahi” kontrak, sehingga perilaku dapat diprediksi dalam uji polimorfik.
- Interface Segregation Principle (ISP) menghasilkan antarmuka kecil spesifik peran, menghindari “fat interface” yang memaksa komponenstub menerima fungsi yang tidak relevan.
- Dependency Inversion Principle (DIP) memisahkan bisnis logika dari detail implementasi, memudahkan substitusi dengan mock/fake untuk uji.

Kombinasi Modular Monolith dan event-driven components menyederhanakan boundary pengujian: antar modul dapat ditest terhadap kontrak antarmuka, sementara event sourcing menyediakan auditability dan determinisme untuk pengujian sinkronisasi. 

Praktik clean code seperti naming yang mengekspresikan maksud, metode kecil, minim komentar (kode的自解释), penanganan exception yang eksplisit, dan preferensi komposisi di atas inheritance, semuanya mempercepat authoring uji dan meningkatkan ketepatan asersi. 

Keterbatasan yang harus kita akui (information gaps):
- Stack backend spesifik (Java/Kotlin/Node.js) dan framework DI/Test double belum 확정; strategi mocking diasumsikan multi-bahasa dengan dukungan library umum (mis. Mockito/Jest/Sinon).
- Pemilihan alat performance testing final belum dikonfirmasi (JMeter, k6, Gatling) serta parameter dev/prod environment.
- Matriks lengkap 9 peran × tindakan belum final; daftar berikut dipakai sebagai baseline uji dan akan diperbaharui saat model izin final.
- Detail kebijakan retensi UU PDP,密钥 manajemen, dan skema enkripsi spesifik (KMS/HSM) menunggu keputusan infrastruktur.
- Kebijakan operasional UAT (jadwal, perangkat nyata, peran sekolah) serta durasi uji beban puncak bergantung pada jam operasional sekolah.
- Spesifikasi penyelesaian konflik event sourcing (strategy final, penandaan versi event) menunggu agreement tim domain.


### Pedoman Desain Testable

- Gunakan anti-corruptions layer antar bounded contexts untuk men獨立kan data model; uji kontrak antarmuka, bukan detail implementasi.
- Terapkan Testcontainers atau in-memory substitutes untuk DB agar transisi antar environment minim drift.
- Eliminasi ketergantungan eksternal pada unit test: pisahkan side effects (I/O, jaringan) dari business logic, bungkus dalam interface; substitusi dengan stub/mock pada uji.

Untuk mengoperasionalkan standard kualitas, gate kualitas berikut diberlakukan sejak dini dalam siklus разработка.

Tabel 2. Quality gate ambang mínima (kode, kompleksitas, coverage)
| Kategori Gate | Ambang Minimum | Rasionalisasi |
|---|---|---|
| Cakupan (unit) | ≥90% total; ≥95% modul kritis | Menjaga deterjen regresi padaSRP dan modul pendapatan/audit |
| Kompleksitas siklomatik | ≤10 per metode | Mengurangi potensi cacat dan memudahkan debugging |
| SonarQube Quality Gate | Lulus “Strict” | Konsistensi hygiene kode dan debt teknikal terkontrol |
| SpotBugs/SAST | Zero blocker/critical | Mencegah kelas bug ber-dampak tinggi |
| Flaky test | <0.5% per run | Stabilitas CI dan kepercayaan hasil uji |
| Lint/Formatter | 100% comply | Konsistensi codebase dan biaya review rendah |


## 3. Strategi Unit Testing (Mocking, Isolasi, Coverage >90%)

Ruang lingkup unit test meliputi service, utility, validator, mapper, dan komponen UI yang berdiri sendiri (hooks, reducers, view models). Konvensi penamaan menggunakan Behavior-Driven Development (BDD) agar gambaran perilaku jelas: modul_keadaan_skenario_hasil. Struktur Arrange–Act–Assert (AAA) konsisten untuk keterbacaan.

Isolasi dependensi dilakukan dengan mock/stub/fake sesuai jenis dependensi. Prinsipnya: dependen eksternal (DB, HTTP, waktu, storage) diganti dengan double yang terkontrol, agar deterministik, cepat, dan tidak rentan flakiness.

Tabel 3. Pemetaan jenis dependensi → double uji
| Jenis Dependensi | Teknik Double | Contoh Implementasi |
|---|---|---|
| Database/repository | In-memory DB, stub repo | Testcontainers untuk MySQL; FakeRepository dengan peta in-memory |
| HTTP eksternal | Mock server, stub | WireMock untuk kontrak API eksternal; stub responspatok |
| Waktu (clock) | Time frozen | Clock.fixed() di Java; jest.useFakeTimers() di JS |
| File system/storage | In-memory FS | Jimfs; MinIO local mode untuk uji integrasi ringan |
| Randomness | Deterministic seed | Seed固定 untuk uji algoritma sampling/ID |

Matriks coverage memastikantarget terpenuhi pada level modul, kelas, dan jalur (branch).

Tabel 4. Matriks target coverage
| Level | Target | Catatan |
|---|---|---|
| Method/Function | ≥95% | Fungsi publik lebih diutamakan |
| Class/Module | ≥90% | Modul pendapatan/audit wajib ≥95% |
| Branch | ≥90% | Khusus conditionals pada flow bisnis |

Kebijakan test maintenance: setiap PR wajib melampirkan dampak perubahan pada unit test dan bukti coverage. Test code review setara ketatnya dengan kode produksi. Flaky test dianggap bloqueг; wajib diperbaiki atau di-quarantined dengan SLA perbaikan.


### Strategi TDD untuk Modul Inti

TDD digunakan pada modul “core domain”: 
- AssetService (bisnis critical path: validasi domain, status, pivot audit).
- SyncEngine (idempotensi, reordering, deduplikasi event).
- ComplianceEngine (konsistensi rule dan audit trail).

Siklus red–green–refactor diikuti disiplin: scenarioekivalen dan boundary value diliput Agar menyingkirkan bug dekat tepi domain (mis. status transisiillegal, konflik versi event).


### 기준 Penerimaan Unit Test

- Semua modul domain inti harus memiliki coverage di atas 90% dan menunjukkan bukti branch coverage.
- Uji regresi wajib ditambahkan saat terjadi defectfix dan harus permanen加入到 suite.
- Hasil builder kualitas kode (lint, SpotBugs, SonarQube) harus lulus sebelum merge.


## 4. Pengujian Integrasi (API, Basis Data, Sinkronisasi Offline)

Pengujian integrasi memastikan kontrak API stabil, basis data mentransaksikan data dengan benar, serta mekanisme offline-first berjalan konsisten lintas kondisi jaringan. Ruang lingkup:
- API: resource aset, identitas, pelaporan, kepatuhan; versi API dan backward compatibility.
- Basis data: transaksi ACID, event store (append, read, replay), konsistensi indeks.
- Sinkronisasi offline: idempotensi, pengurutan event, penanganan duplikat, backoff/retry, resuming transfer.

Tabel 5. Matriks uji API: endpoint × metode × auth × status kode × beban uji
| Endpoint | Method | Role/Scope | Expected Status | Payload/Param | Load Profile |
|---|---|---|---|---|---|
| /api/assets | GET | Guru (classroom_scope) | 200 | filter: category, location | 50–500 RPS, p95 <500ms |
| /api/assets | POST | Staff_IT (technical_scope) | 201 | new asset JSON | 10–100 RPS, p95 <700ms |
| /api/assets/{id} | PATCH | Staff_IT | 200 | partial update | 10–100 RPS |
| /api/reports/kib | GET | Petugas_Keuangan (financial_scope) | 200 | query: period, unit | 5–50 RPS |
| /api/compliance/bos | GET | Auditor_Pemerintah (audit_scope) | 200 | date range | 1–20 RPS |
| /api/auth/login | POST | N/A | 200 | valid credential | 100 login/min |
| /api/auth/login | POST | N/A | 401 | invalid credential | 100 login/min |
| /api/roles | GET | Administrator_Sekolah | 200 | - | 1–10 RPS |

Catatan:Profil beban akan disesuaikan dengan spek environment dan alat uji final (JMeter/k6/Gatling).

Tabel 6. Tabel uji transaksi basis data dan event store
| Transaksi/Event | Ekspektasi | Bukti |
|---|---|---|
| Insert aset | row tersimpan, event AssetCreated appended | EventStore.lastEvent(assetId).type == AssetCreated |
| Update lokasi aset | row terupdate, event AssetLocationUpdated appended | event_data contains new location |
| Check-out aset | status->IN_USE, event AssetCheckedOut dengan actorId | audit trail logged (actorId, timestamp) |
| Rollback simulasi | tidak ada row/event jika gagal commit | event count unchanged, DB consistent |
| Replay event | rekonstruksi state identik | Snapshot diff == 0 |

Kriteria penerimaan integrasi:
- Semua uji kontrak API hijau (happy dan negative path).
- Tidak ada race condition pada event store; lock/optimistic versioning memadai.
- Sinkronisasi offline mencapai ≥99% keberhasilan dalam simulasi kondisi representative.


### Pengujian Kontrak API

Schema validasi, pagination, sorting, dan filtering diuji deterministik. Negative path mencakup parameter hilang/tidak valid, payload تجاوز batas, dan serangantipe input (injection). Backward compatibility diverifikasi pada endpoint kritis; skenario “deprecate field” diuji dengan response dan consumer handling.


### Pengujian Integrasi Database

ACID transactions dinyatakan dalam skenario multi-ubah (mis. update aset + append event + audit log). Integritas foreign key diuji pada boundary kompleks. Proedur arsip event store (>=2 tahun) diverifikasi: data dipindahkan tanpa memengaruhi konsistensi laporan audit yang lebih baru.


### Pengujian Sinkronisasi Offline

Event Sourcing memanfaatkan versi event untuk menangani reorder dan duplikat. Pengujian men탕 untuk pemblokiran konflik dan pemulihan session.

Tabel 7. Skenario konflik sinkronisasi
| Skenario | Kondisi | Ekspektasi | Respons |
|---|---|---|---|
| Last-write-wins | Event，拥有版本相同但ts lebih baru | Record diperbarui | Log info “LWW applied” |
| Versioned merge | Eventверсии berbeda untuk aset sama | Merge field-level, naikkan versi | Log “merged vX->vY” |
| Duplicate event | event_id sama dikirim ulang | Dihindari idempotensi (event_id unique) | Log “duplicate ignored” |
| Reorder | event tiba di luar order versi | Reorder berdasarkan versi | Log “reordered” |
| Conflictксистент | Dua event simultan, field sama | Mark conflict, butuh manual resolution | Log “conflict flagged” |


## 5. Pengujian Kinerja & Skalabilitas (50–2000 pengguna; target P95 <500ms)

SMIAS harus menjaga latensi respons di bawah ambang yang disepakati saat beban normal hingga puncak, serta saat skala pengguna cresce dari 50 ke 2000. Targetатрибут kinerja: P95 <500ms untuk operasi read-only umum, P99 <2 detik untuk query kompleks (filter berat, laporan aggregate). Sistem harus menjaga throughput minimal 1000 permintaan/menit, rasio cache hit ≥85% pada data yang sering diakses, dan konsistensi respons ±10% terhadap baseline saat terjadi autoscaling. 

Metodologi uji kinerja meliputi profil realista termasuk jam puncak sekolah (07:30–09:30 WIB) dan pola beban campuran (browse aset, check-in/out, muat dashboard, generate laporan). Strategi scaling horizontal dan vertikal dievaluasi dengan skenario surge enrollmen dan pertumbuhan data (10K ke 100K aset).

Tabel 8. Rencana profil beban per fase
| Fase | User Load (Concurrent) | Durasi | Kombinasi Use-Case | KPI Utama |
|---|---|---|---|---|
| Baseline | 50–200 | 30–60 mnt | 60% read aset, 20% check-in/out, 20% dashboard | P95 <400ms, error <0.1% |
| Ramp-up | 500 | 45–90 mnt | Mix sama, spike 3× pada read | P95 <500ms, stabil |
| Peak | 1000–2000 | 60–120 mnt | Mix + laporan berat | P99 <2 detik, tidak ada error spike |
| Soak | 500–1000 | 2–4 jam | Mix + soak (memory leak check) | no significant drift |

Kriteria kelulusan uji kinerja:
- P95 tetap di bawah 500ms untuk operasi read-intensive.
- Tidak terjadi error spike, tidak ada bottleneck DB yang menurunkan throughput.
- Autoscaling trigger tepat waktu (≤5 menit) tanpa degradasi bermakna.

Untuk visualisasi tren latensi dan verifikasi ambang, gunakan grafik P95/P99 dan error rate per menit. Skenario dan target disandarkan pada definisi atribut kinerja PASSME[^3][^2].


### Beban Uji Praktis

- Kombinasi use-case operasional: pencarian aset (filter kompleks), check-in/out, loading dashboard multi-widget, dan generasi laporan standar (KIB/KIR/BOS).
- Simulasi surge enrollment pada musim class baru: beban melonjak pada modul registrasi aset dan pelaporan.
- Pertumbuhan volume aset: 10K → 100K aset untuk memastikan indeks dan cache strategy efektif.


## 6. Pengujian Keamanan (RBAC, Manajemen Sesi, Enkripsi Data)

SMIAS menerapkan RBAC细粒度 dengan 9 peran: Administrator Sekolah, Staff IT, Guru, Petugas Keuangan, Staff Pemeliharaan, Siswa, Orang Tua, Auditor Pemerintah, Administrator Sistem. Setiap peran memiliki batasan konteks: school_scope, financial_scope, classroom_scope, audit_scope, technical_scope.ontrol akses dievaluasi dengan matriks izin-skenario; sad-path dan negative test dipakai luas. Manajemen sesi memproteksi terhadap brute force, idle timeout, dan rotasi token. Data encryption at-rest (AES-256) dan in-transit (TLS 1.3) diverifikasi. Audit trail mencatat semua event relevan ( buat/ubah/hapus aset, login, perubahan peran ).

Tabel 9. Matriks peran × izin × scope untuk uji akses
| Peran | Tindakan | Scope | Ekspektasi |
|---|---|---|---|
| Administrator_Sekolah | asset.*, user.*, report.* | school_scope | Allow |
| Staff_IT | asset.manage, user.manage, system.config | technical_scope | Allow |
| Guru | asset.view, report.view, notification.view | classroom_scope | Allow |
| Petugas_Keuangan | asset.view, report.view, report.generate | financial_scope | Allow |
| Auditor_Pemerintah | asset.view, report.view, compliance.view, maintenance.view | audit_scope, read-only | Allow (read-only) |
| Siswa | - | - | Deny pada semua endpoint aset |
| Orang Tua | report.view | child_scope (jika ada) | Allow jika relasivalid |
| Staff_Pemeliharaan | maintenance.manage, asset.view | school_scope | Allow |
| Administrator_Sistem | system.* | platform_scope | Allow (operasional terbatas) |

Catatan: Matriks ini adalah baseline uji; perubahan final akan dimasukkan ke dalam test suite kepatuhan.

Tabel 10. Skenario uji sesi
| Skenario | Stimulus | Ekspektasi |
|---|---|---|
| Brute force | ≥5 percobaan gagal | Account lockout, security event logged, notifikasi admin |
| Idle timeout | Tidak aktif selama threshold | Logout otomatis, token revoked |
| Token rotasi | Refresh token | Pasangan token baru; token lama invalid |
| Concurrent session | Login dari perangkat baru | Sesi lama diakhiri atau dibatasi sesuai policy |
| Session fixation | Upaya paksa session ID | Invalidasi session, CSRF mitigations apply |

Kriteria kelulusan keamanan:
- Semua akses sesuai matriks peran; tidak ada privilege escalation tanpa otorisasi.
- Tidak ada kebocoran data antar scope; anonimisasi/pseudonimisasi berlaku sesuai kebijakan.
- Audit trail mencakup 100% event security-relevant; MTTD insiden ≤5 menit.


### Pengujian Otorisasi (RBAC/PBAC)

Uji dilakukan silang atas role dan scope: akses cross-scope wajib ditolak, uji privilegioescalation dihindari, dan conformity terhadap separation of duties (mis. keuangan vs operasional) dijaga. Negative test memverifikasi bahwa endpoint sensitive menolak user dengan izin yang salah.


### Pengujian Sesi & Ancaman

Uji brute force, token hijacking simulasi, CSRF, dan XSS dilakukan pada environment uji. Audit log diverifikasi telusur (who, what, when), serta konsistensi event logging pada level event store untuk kebutuhan forensik.


## 7. Pengujian Offline-First (Service Worker, IndexedDB, Resolusi Konflik)

SMIAS mengadopsi PWA dengan service worker (Workbox) dan IndexedDB (Dexie) untuk menyimpan data lokal dan melanjutkan operasi ketika offline. Strategi caching: cache-first untuk aset statis; network-first untuk data dinamis dengan fallback; background sync untuk aksi offline (mis. check-out aset). Fokus uji adalah determinisme sinkronisasi, idempotensi, dan penanganan konflik yang dapat diaudit.

Tabel 11. Matriks uji offline
| Fitur | Offline Support | Metrik Kelulusan |
|---|---|---|
| Pencarian aset (cached) | Ya | Waktu operasi lokal ≤2 detik |
| Check-out aset | Ya | Event appended lokal, berhasil sinkron later |
| Update status aset | Ya | Idempoten pada retry; tidak ada duplikat |
| Sinkronisasi | Ya | Keberhasilan ≥99%; konflik ≤2% |
| Resolusi konflik | Ya | Deterministic (LWW/versi/field-merge) |

Tabel 12. Skenario konflik dan resolusi
| Tipe Konflik | Strategi | Bukti Uji |
|---|---|---|
| Perbaikan paralel | Versioned merge | event_version naik, fieldmerged |
| Hapus vs edit | tombstones vs revert | Audit trail alasan perubahan |
| Duplikat event | Idempotency key | event_id uniqueness |

Kriteria kelulusan offline:
- ≥95% fitur inti tersedia offline.
- Sinkronisasi deterministik; keberhasilan ≥99% per attempt.
- Tidak ada data loss; konflik terlacak dan resolvable sesuai aturan.


### Pengujian Service Worker

Caching strategy diverifikasi dalam berbagai kondisi jaringan. Update siklus service worker diuji agar user tidak “stuck” pada versi lama. Background sync dipole-check untuk aksi offline critical (check-out) agar tidak hilang atau duplikat.


### Pengujian IndexedDB

Operasi CRUD diuji untuk konsistensi data lokal. Migrasi skema Dexie/IDB harus backward-compatible. Integritas data lokal saat perangkat reboot danresume ujian dites untuk memastikan tidak ada corruption.


## 8. Pengujian Kepatuhan (UU PDP, KIB/KIR, BOS Tracking)

Kepatuhan terhadap regulasi Indonesia adalah pilar utama QA SMIAS. UU PDP (Undang-Undang Perlindungan Data Pribadi) mengharuskan persetujuan yang sah, enkripsi data, audit trail, dan kebijakan retensi serta hak untuk terlupakan. KIB/KIR menuntut klasifikasi aset, akurasi penilaian, depresiasi, dan laporan yang dapat direkonsiliasi. BOS (Bantuan Operasional Sekolah) mengharuskan pelacakan anggaran, penggunaan, dan pelaporan yang sesuai.

Tabel 13. Mapping kontrol UU PDP ke fitur sistem dan uji
| Kontrol UU PDP | Fitur/Implementasi | Uji |
|---|---|---|
| Consent | Capture consent saat onboarding/role assignment | Consent auditable, tidak bisa diubah tanpa jejak |
| Data encryption | AES-256 at-rest, TLS 1.3 in-transit | Cipher suite valid, data tak dapat dibaca tanpa kunci |
| Audit trail | Event store, log keamanan | 100% event security-relevant terekam |
| Retention | Policy otomatis untuk retensi | Data lewat ambang diarsipkan/dihapus |
| Right to be forgotten | Proses erasure dengan bukti | Record dihapus/anonimkan, audit log mencatat |

Tabel 14. Checklist uji KIB/KIR (akurat, terkini, dapat diaudit)
| Item | Cek Uji | Evidensi |
|---|---|---|
| Klasifikasi aset | Sesuai kategori standar | Laporan klasifikasi |
| Penilaian | Sesuai harga perolehan | Rekonsiliasi faktur |
| Depresiasi | Metode sesuai standar | Perhitungan sesuai policy |
| Status |_ACTIVE/_INACTIVE/MAINTENANCE/DISPOSED | Histori status lengkap |
| Audit trail | Perubahan tercatat | Trace события lengkap |

Tabel 15. Checklist uji BOS tracking (asal-usul anggaran, penggunaan, pelaporan)
| Aspek | Cek Uji | Evidensi |
|---|---|---|
| Sumber dana | Marking BOS-funded asset | Flag pada aset |
| Penggunaan | Pelacakan ke unit/bidang | Laporan penggunaan |
| Pelaporan | Laporan periodik BOS | Export sesuai format |

Kriteria kelulusan kepatuhan:
- 100% kontrol UU PDP terverifikasi dan dapat ditelusuri.
- Akurasi 100% untuk item KIB/KIR; tidak ada selisih tidak wajar.
- Laporan BOS 100% dapat direkonsiliasi terhadap sumber dana dan penggunaan.


### UU PDP Compliance-as-Code

Engine kepatuhan menegakkan consent, encryption, audit, retention secara otomatis. Hak untuk terlupakan (erasure) dieksekusi melalui alur terkontrol dan hasilnya diaudit.serapan uji kepatuhan dipantau lintas versi untuk menghindari drift.


## 9. Skenario User Acceptance Testing (UAT) untuk Sekolah Indonesia

UAT memastikan sistem sesuai workflow nyata di sekolah, menggali aspek usability, offline usability, dan kepuasan pengguna. Persona melibatkan Administrator Sekolah, Staff IT, Guru, Petugas Keuangan, Staff Pemeliharaan, Siswa, Orang Tua, Auditor Pemerintah. Konteks ruang kelas, laboratorium, perpustakaan, dan的空间 terbatas (koneksi 2G/3G) dimodelkan ke dalam skenario uji.

Tabel 16. Matriks UAT: persona × use-case × data × offline/online × kriteria sukses
| Persona | Use-case | Data Uji | Mode | Kriteria Sukses |
|---|---|---|---|---|
| Administrator_Sekolah | Kelola aset, lihat dashboard | 100+ aset, multi-ruang | Online | Task <3 menit; semua widget刷新 <30 detik |
| Staff_IT | Check-in/out, maintenance | 20 aset lab | Offline/online | Offline check-in sukses, sinkron ≤30 detik |
| Guru | Peminjaman aset kelas | 10 item | Offline | Local operation ≤2 detik; tidak ada kehilangan data |
| Petugas_Keuangan | Generate KIB/KIR/BOS | Data triwulan | Online | Laporan akurat, waktu render ≤5 detik |
| Staff_Pemeliharaan | Jadwal perawat | 15 work orders | Online | Semua entri tercatat danalarm tepat |
| Siswa/Orang Tua | Lihat status aset/permintaan | Akun siswa/orang tua | Offline/online | Informasi sesuai scope, tidak ada data cruzada |
| Auditor_Pemerintah | Audit trail & laporan | Random sampling | Online | Audit log lengkap, eksport mudah |

Kriteria kelulusan UAT:
- ≥95% skenario inti berhasil diselesaikan tanpa bantuan eksternal.
- Kepuasan pengguna ≥4.5/5.
- Tidak ada temuan severity Tinggi yang tertunda.


### Metode Pelaksanaan UAT

- Persiapan: ambiente UAT, role assignment sesuai struktur sekolah, data uji yang representatif.
- Moderated testing: fasilitator memantau, pseudonimkan data sensitif.
- Survei pasca-tes mengukur kepuasan dan intent to adopt.


## 10. Continuous Integration (CI) Pipeline dengan Quality Gates

Pipeline kualitas dirancang untuk mencegah masuknya cacat dan penurunan kualitas. Stages: lint → unit → integration → security scan → performance smoke → build artifacts. Setiap stage disertai gate kualitas yang hard-fail build jika dilanggar. Artefak build dipublikasikan dengan pelacakan versi yang jelas.

Tabel 17. Peta stage CI × alat × ambang × kondisi gagal/lulus
| Stage | Alat | Ambang | Fail/Pass |
|---|---|---|---|
| Lint/Format | ESLint, SpotBugs | 100% comply | Fail jika ada violation |
| Unit Test | JUnit/Jest | Coverage ≥90% | Fail jika < ambang |
| Integration | Testcontainers, Postman/Newman | 100% skenario hijau | Fail jika ada gagal |
| Security Scan | SAST/DAST, dependency check | Zero blocker/critical | Fail jika ada temuan tinggi |
| Performance Smoke | k6/JMeter mini | p95 <500ms pada skenario inti | Fail jika exceed |
| Build & Publish | CI runner | Semua gate hijau | Publish hanya jika pass |

Kriteria kelulusan:
- Semua gate lulus tanpa pengecualian.
- Artefak disertai laporan coverage, kualitas kode, hasil uji, dan bukti kepatuhan.


### Konfigurasi Runner & Lingkungan

- Matrix strategi: uji di нескольких environment (dev, staging, production-like) untuk meminimalkan drift.
- Secrets management aman; akses секретов terbatas, rotación terjadwal.
- Hasil scan dan log uji diarsipkan untuk audit.


## 11. Framework Otomasi Pengujian PWA (Selenium/Playwright)

Arsitektur otomasi PWA membedakan三层: Page Object/Screen untuk antarmuka, Test Data untuk payload dan seed, Utilities untuk helper (wait, element, sync). Strategi element selection robustness menggunakan role, aria-label, dan stable locator. Cross-browser matrix mencakup Chromium, Firefox, Safari; iOS/Android PWA diuji melalui browser yang support service worker. Timeouts, retries, dan async-handling mengatasi flakiness. Otomasi terintegrasi dengan CI: headless execution, video/step traces, artifact reporting.

Tabel 18. Matriks PWA/platform × browser × fitur
| Platform | Browser | Fitur Inti |离线 support | Install PWA |
|---|---|---|---|---|
| Desktop | Chromium/Firefox | Login, aset, laporan | Ya | Ya |
| iOS | Safari | Login, aset | Ya | Ya |
| Android | Chrome | Login, aset | Ya | Ya |

Tabel 19. Mapping use-case E2E → skenario otomasi
| Use-case | Skenario | Ekspektasi |
|---|---|---|
| Login RBAC | Login gagal/berhasil per peran | Redirect sesuai role; pesanerror konsisten |
| Kelola aset | Tambah/ubah/hapus aset | Perubahan Tercatat di event store |
| Offline ops | Check-out offline, sinkron | Idempotensi, tidak duplikat |
| Laporan | Generate/export | File akurat, tidak ada данные cruzada |

Kriteria kelulusan otomasi:
- ≥95% skenario E2E inti hijau lintas browser.
- Waktu eksekusi stabil; flakiness <0.5%.


### Manajemen Data Uji & Isolation

- Seed data deterministik per suite; tidak ada ketergantungan order uji.
- Reset state otomatis: bersih data uji, revoke token, stop servis background.


## 12. Metrik & KPI Kualitas untuk Manajemen Aset Sekolah

Metrik teknis (latensi, throughput, error rate, uptime) dan metrik bisnis (akurasi aset, tingkat konflik offline, waktu penyelesaian pelaporan, kepuasan pengguna) dipantau dan ditinjau berkala. TargetPASSME/atribut tambahan menjadi dasar alarm Grafana/Prometheus dan Metrik yang penyimpangan akan memicu investigasi.

Tabel 20. Katalog KPI: definisi, target, pengukuran, sumber data, frekuensi
| KPI | Definisi | Target | Pengukuran | Sumber | Frekuensi |
|---|---|---|---|---|---|
| P95 response time | 95 persentil latensi read | <500ms | APM | Grafana | Harian |
| Error rate | Error per seribu permintaan | <0.5% | Logs/APM | APM | Harian |
| Uptime layanan | Waktu layanan aktif | ≥99% | SLO monitor | SLO/SLI | Bulanan |
| Sync success | Keberhasilan sinkronisasi offline | ≥99% | Sync engine logs | Event store | Harian |
| Conflict rate | Persen perubahan konflik | ≤2% | Sync reports | Event store | Mingguan |
| KIB/KIR akurasi | Keakuratan laporan | 100% | Rekonsiliasi | Compliance | Bulanan |
| BOS reconciliation | Konsistensi penggunaan dana | 100% | Rekonsiliasi | Compliance | Triwulanan |
| User satisfaction | Rating UAT & pasca-go-live | ≥4.5/5 | Survei | UAT | Per rilis |
| Cache hit ratio | Rasio cache hit | ≥85% | APM cache | APM | Harian |

Kriteria kelulusan KPI:
- Semua KPI technical di bawah ambang; tidak ada deviasi besar tanpa mitigasi.
- KPI bisnis (akurasi KIB/KIR, BOS) 100% tercapai.


### Dashboard & Pelaporan

- Dashboard operasional menampilkan latensi, error, throughput, uptime, cache hit, sync success, conflict rate.
- Laporan kepatuhan/export dihasilkan dari data event store dan compliance engine untuk keperluan audit.


## 13. Lampiran: Daftar Ukur Pengujian & Artefak

Lampiran merangkum checklist uji per domain, template test case, daftar alat pendukung uji, contoh konfigurasi, dan inventarisasi bukti uji.

Tabel 21. Checklist uji per domain
| Domain | Checklist Utama |
|---|---|
| Unit | Coverage ≥90%; mock/stub sesuai; BDD naming; zero flaky |
| Integrasi | API contracts; DB ACID; event store append/replay; offline sync |
| Kinerja | Profil beban; P95/P99; throughput; autoscaling; soak test |
| Keamanan | RBAC matrix; sesi/token; enkripsi; audit trail |
| Offline | SW caching; IndexedDB CRUD; conflict resolution |
| Kepatuhan | UU PDP kontrol; KIB/KIR akurasi; BOS tracking |
| UAT | Persona; skenario; hasil; survey |
| CI/CD | Lint/unit/integration/security/perf smoke; gates |
| Otomasi PWA | Cross-browser; E2E use-cases; isolation data |

Tabel 22. Inventarisasi alat uji dan peran
| Alat | Peran | Keterangan |
|---|---|---|
| JUnit/Jest | Unit testing | BDD/AAA, coverage report |
| Testcontainers | Integrasi DB | MySQL 8.0 + event store |
| WireMock | Mock HTTP | Kontrak API eksternal |
| Postman/Newman | API testing | Collections & regression |
| JMeter/k6/Gatling | Performance | Profil beban/stress |
| Selenium/Playwright | E2E PWA | Cross-browser, traces |
| Workbox/Dexie | Offline | Caching, IndexedDB |
| SpotBugs/SonarQube | Code quality | SAST, quality gate |
| Prometheus/Grafana | Observability | APM/KPI dashboard |

Hasil uji, log audit, dan artefak kepatuhan wajib diarsipkan dan dapat ditelusuri untuk keperluan audit sekolah dan regulator.


---

Penutup. Strategi uji ini mengikat arsitektur Modular Monolith event-driven, PWA offline-first, dan kepatuhan regulasi ke dalam praktikQA yang terukur dan dapat dieksekusi. Dengan gate kualitas yang tegas, cakupan uji menyeluruh, dan metrik yang jelas, SMIAS dapat menjaga kinerja, keamanan, dan kepatuhan sekaligus memberi pengalaman pengguna yang andal bagi sekolah-sekolah Indonesia.


## Referensi

[^1]: Asset Management Software For Schools: Top Tools And Key Features. https://blog.invgate.com/asset-management-software-schools
[^2]: Eliciting and Specifying Quality Attribute Requirements (SEI). https://www.sei.cmu.edu/documents/5465/2013_018_101_60984.pdf
[^3]: Software Architecture Methodology. https://magdamiu.com/2021/02/22/software-architecture-methodology/
[^4]: Exploring Design Principles with SOLID: Modularization Benefits. https://medium.com/@ozlembasabakar/exploring-design-principles-with-solid-modularization-benefits-with-kotlin-examples-43a0054b67be
[^5]: List of system quality attributes. https://en.wikipedia.org/wiki/List_of_system_quality_attributes