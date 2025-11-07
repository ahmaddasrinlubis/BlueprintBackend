# Blueprint Laporan: Analisis Pola Arsitektur untuk SMIAS (Sekolah Manajemen Informasi Aset) Menggunakan ADD dan Matriks Keputusan

## Ringkasan Eksekutif

Laporan ini menetapkan rekomendasi arsitektur untuk Sistem Manajemen Informasi Aset Sekolah (SMIAS) yang selaras dengan kondisi nyata sekolah di Indonesia: infrastruktur TI terbatas, konektivitas tidak stabil, tenaga pendukung yang lean, dan constraint biaya operasional yang ketat. Tujuan utama adalah memastikan SMIAS dapat beroperasi secara offline-first, menjaga data tetap aman, dan mudah dikelola oleh tim kecil.

Keputusan utama yang disarankan adalah mengadopsi Modular Monolith sebagai foundation arsitektur, dilengkapi dengan event-driven integration yang ringan untuk sinkronisasi multi-perangkat dan offline queue. Modular Monolith mengurangi kompleksitas operasional sekaligus mempertahankan modularitas domain melalui bounded contexts, sehingga perubahan dapat dilakukan cepat tanpa biaya orkestrasi microservice yang tinggi. Pendekatan ini memulai dengan distribusi terkontrol di modul, bukan komunitas layanan, dan menyediakan jalur evolusi bertahap ke layanan-layanan yang siap dipisah (extractable modules) di masa depan ketika memang ada kebutuhan dan kesiapan organisasi.[^14][^4]

Integrasi event-driven (EDA) dipertahankan seminimal mungkin, difokuskan pada antrian offline, outbound synchronization, dan opsi event sourcing/CQRS (Command Query Responsibility Segregation) pada modul kritikal yang butuh auditability tinggi atau pemisahan read/write. EDA meningkatkan decoupling, resilien terhadap gangguan jaringan, dan memfasilitasi replikasi state lintas perangkat melalui eventual consistency.[^22][^23][^20]

Rasional pemilihan pola lain:
- Layered Architecture memberikan struktur jelas per layer namun terlalu modularization-driven bagi kebutuhan change cadence tinggi dan offline-first di SMIAS; lebih cocok sebagai gaya internal Modular Monolith.
- Microservices membawa skalabilitas dan isolasi kegagalan, tetapi biaya DevOps, observabilitas, dan governance 이벤트/broker terlalu tinggi untuk tim kecil dan konteks sekolah; adopsi ini ditunda hingga ada pemicu yang kuat (misal domínio sudah besar dan tim berlipat ganda).[^10][^11][^13]

Quality attributes yang diprioritaskan: Availability (redundancy, failover), Performance (caching dan precomputation), Security (encryption at-rest/in-transit, RBAC), Maintainability & Modifiability (modular boundaries, clear APIs). Taktik tersebut dirinci dengan mekanisme implementasi, trade-off, dan metrik pengukuran.

Deliverable utama laporan ini mencakup: rancangan ADD 10 langkah applied to SMIAS, matriks keputusan arsitektur, dan trade-off analysis antara kompleksitas dan manfaat. Semua keputusan didokumentasikan menggunakan ADR (Architecture Decision Records), sehingga jejak rational mudah ditelusuri oleh pemangku kepentingan.[^6][^25]

Catatan informasi yang belum lengkap dan akan mempengaruhi细化 rancangan: data stakeholde spesifik, estimasi beban pengguna/sekolah, detail kepatuhan regulasi pelajar, skala TI sekolah, preferensi cloud/on-prem, dan kematangan DevOps. Rekomendasi levou În lanjutan dilakukan setelah parameter ini diisi.

## Latar Belakang Konteks SMIAS dan Kondisi Sekolah di Indonesia

SMIAS предполагается untuk beroperasi dalam lingkungan di mana sekolah sering menghadapi keterbatasan perangkat, jaringan yang fluktuatif, dan kemampuan digital yang beragam di kalangan tenaga pendidik dan petugas TU. Dalam konteks ini, offline-first bukan sekadar fitur tambahan, melainkan karakteristik inti. Data aset harus tetap dapat disiapkan, dimutakhirkan, dan dikonsolidasikan meskipun perangkat tidak tersambung ke internet. Kekuatan desain terlihat pada bagaimana sistem meminimalkan ketergantungan real-time, memperlakukan sinkronisasi sebagai proses yang eventually consistent, dan menyediakan cara yang aman serta hemat bandwith untuk tetap produktif.

UNICEF mengangkat lanskap digital pembelajaran Indonesia yang penuh tantangan: keterbatasan akses perangkat dan internet, kesenjangan literasi digital, serta tantangan pemantauan kinerja belajar jarak jauh. Kondisi ini memperkuat kebutuhan solusi yang bekerja baik saat offline, ringan, dan aman bagi data siswa/aset.[^35] Di sisi lain, Bank Dunia menegaskan pentingnya kesiapan EdTech, termasuk kelayakan solusi terhadap kemampuan bayar sekolah/orang tua yang rendah dan orientasi pada dampak pendidikan. Keterbatasan ini menuntun ke solusi yang cost-effective,easy-to-operate, dan scalable secara wajar tanpa membebani operasional.[^37]

Implikasinya pada arsitektur:
- Operability ringan dengan meminimalkan komponen yang harus dijalankan terus-menerus.
- Ketahanan terhadap gangguan jaringan melalui local-first data store dan outbound sync.
- Kompleksitas rendah untuk maintenance dan perubahan cepat oleh tim kecil.
- Keamanan data yang memadai dengan kontrol yang proporsional terhadap biaya.

Konteks kebijakan nasional tentang transformasi digital pendidikan serta revitalisasi infrastruktur sekolah menegaskan pentingnya sistem yang resilient namun sederhana dalam pengelolaan.[^34][^36][^38] SMIAS harus selaras dengan prioritas kebijakan ini, namun mengambil pendekatan pragmatis agar manfaat teknologi dapat segera terasa di lapangan.

## Kebutuhan Fungsional dan Non-Fungsional SMIAS (ASRs)

Architecturally Significant Requirements (ASRs) memandu desain. Untuk SMIAS, fungsional inti mencakup: inventarisasi aset (device,meja,kursi,buku), mutasi (masuk/keluar/pindah lokasi), maintenance, mutasi peminjam/pengembalian, pelaporan periodik, dan integrasi dengan sistem lain. Non-fungsional (quality attributes) meliputi: availability, performance, security, modifiability, usability, interoperability, manageability, dan monitorability.

Kualitas-kualitas tersebut harus diterjemahkan ke skenario yang terukur agar keputusan arsitektural dapat dievaluasi. Checklist ASRs berikut menjadi baseline hingga stakeholder memberikan detail spesifik.

Tabel 1. Checklist ASRs SMIAS (Fungsional, Non-Fungsional, Konstrain, Stakeholder)
| Kategori | Item | Deskripsi | Status |
|---|---|---|---|
| Fungsional | Inventarisasi Aset | Tambah, ubah, hapus, dan kategorisasi aset | Baseline |
| Fungsional | Mutasi & Pindah Lokasi | Catat beweging aset antar ruang/gedung | Baseline |
| Fungsional | Peminjaman & Pengembalian | Role-based borrowing tracking | Baseline |
| Fungsional | Maintenance | Jadwal servis, Riwayat perbaikan | Baseline |
| Fungsional | Pelaporan | Rekap periodik, Export/import data | Baseline |
| Fungsional | Integrasi | Sinkronisasi dengan sistem lain (misal SI ) | Baseline |
| Non-Fungsional | Availability | Operasi tetap berjalan saat offline | Baseline |
| Non-Fungsional | Performance | Response cepat; caching untuk data umum | Baseline |
| Non-Fungsional | Security | Enkripsi data, RBAC, audit trail | Baseline |
| Non-Fungsional | Modifiability | Perubahan cepat per bounded context | Baseline |
| Non-Fungsional | Usability | UX sederhana untuk sekolah | Baseline |
| Non-Fungsional | Interoperability | Integrasi ringan dengan sistem sekoläh | Baseline |
| Non-Fungsional | Manageability | Konfigurasi mudah, low-ops | Baseline |
| Non-Fungsional | Monitorability | Logging, health checks | Baseline |
| Konstrain | Anggaran Terbatas | Minimal CAPEX/OPEX | Baseline |
| Konstrain | Tim Kecil | Operability harus sederhana | Baseline |
| Konstrain | Jaringan Tidak Stabil | Offline-first mandatory | Baseline |
| Stakeholder | Kepala Sekolah | Persetujuan prioritas, data pelaporan | Diverifikasi |
| Stakeholder | Petugas TU | Operasional harian, data entry | Diverifikasi |
| Stakeholder | Guru | Penggunaan aset kelas | Diverifikasi |
| Stakeholder | Pengelola IT Sekolah | Operasional dan integrasi | Diverifikasi |
| Stakeholder | Vendor/Integrator | Integrasi, pelatihan | Diverifikasi |

Kualitas sistem harus diturunkan dari standard dan praktik umum. Klasifikasi kualitas dan taktik untuk achievemenya menjadi acuan desain.[^16][^17] Skenario kualitas akan ditambahkan setelah workshop dengan stakeholder (QAW).

## Metodologi: Attribute-Driven Design (ADD) 10 Langkah

Attribute-Driven Design (ADD) memusatkan proses arsitektur pada kualitas atribut dan kontekstual requirements, meminimalkan bias menuju solusi tertentu terlalu dini. Prinsipnya: capture design inputs dulu, baru eksekusi iteratif dengan meninjau kembali di setiap iterasi.[^1][^2][^3][^4]

Inputs desain mencakup tujuan proyek, use cases, quality attribute scenarios, constraints, concerns, dan deskripsi arsitektur saat ini (bila ada). Iterasi dilakukan ringan, menghasilkan dokumentasi yang jelas, ADR untuk keputusan besar, dan bukti validasi (POC metrics) bila perlu. Tujuan akhir bukan arsitektur “terbaik” secara abstrak, melainkan arsitektur yang paling sesuai dengan kualitas yang diinginkan dan konteks organisasi.[^5][^6][^25]

Tabel 2. Pemetaan Input Desain ADD (Tujuan, Use Cases, QAS, Constraints, Concerns) ke Artefak
| Input Desain | Artefak yang Dihasilkan | Tujuan |
|---|---|---|
| Tujuan & Scope | Dokumen Arsitektur (Arsitektur Dasar) | Menyelaraskan ekspektasi dan batasan |
| Use Cases | Diagram C4 (Context/Container/Component) | Memvalidasi flows dengan skenario |
| Quality Attribute Scenarios (QAS) | Matriks Taktik & Target Metrik | Mengukur pencapaian kualitas |
| Constraints | Checklist Kebijakan & Teknologi | Memaksa keputusan desain tertentu |
| Concerns | Risk Register & Risk Analysis | Mengidentifikasi risiko arsitektural |
| Current State Architecture | Gap Analysis | Menentukan jalur migrasi/modernisasi |
| Prioritization (Opsional) | Roadmap Iteratif | Fokus pada area bernilai tinggi awal |

Evaluasi alternatif menggunakan ATAM (Architecture Tradeoff Analysis Method) untuk memastikan keputusan arsitektural tidak merusak atribut kualitas lain dan mengidentifikasi sensitivitas serta titik trade-off yang perlu dikelola.[^26][^28]

### Aplikasi 10 Langkah ADD pada SMIAS (Applied Iteration Planning)

Langkah 0–1: Capture & review design inputs. Menetapkan iteration goal berdasarkan prioritas kualitas dan risiko; untuk SMIAS, kualitas inti adalah offline-first availability, modifiability untuk change cadence tinggi, dan security untuk data sensitif.

Langkah 2–3: Pilih elemen yang akan diperhalus. Fokus awal pada container-level (aplikasi dan local DB), kemudian modul inti domain inventarisasi dan peminjaman.

Langkah 4–6: Pilih konsep desain yang memenuhi drivers. Konsep utama:
- Modular Monolith dengan bounded contexts jelas per domain (Inventarisasi, Peminjaman, Maintenance).
- Event-driven integration yang ringan (antrian sinkronisasi offline dan outbound sync).
- Taktik kualitas: cache-aside untuk read-heavy flows; encryption at-rest/in-transit; redundancy/failover minimal untuk database dan storage.

Langkah 7–9: Verifikasi dan refine; dokumentasikan arsitektur dan interface; iterasi kembali untuk modul lain. Konsep ini membantu menjaga sistem tetap mudah dikelola tim kecil, sekaligus siap bertransformasi ke layanan yang siap dipisah tanpa membebani biaya orkestrasi lebih awal.[^4]

## Evaluasi Pola Arsitektur: Layered vs Modular Monolith vs Microservices

Perbandingan ini mempertimbangkan dampak terhadap maintainability, performance, availability, operability, dan biaya untuk sekolah.

Tabel 3. Perbandingan Layered, Modular Monolith, Microservices pada Konteks SMIAS
| Kriteria | Layered | Modular Monolith | Microservices |
|---|---|---|---|
| Maintainability | Baik dengan disiplin layer; risiko “big ball of mud” bila tidak disiplin | Sangat baik dengan bounded contexts; modularitas tinggi | Baik antar layanan, namun kompleksitas orkestrasi tinggi |
| Performance | Konsisten dalam satu proses | Baik; optimasi lokal per modul | Tidak pasti; overhead jaringan antar layanan |
| Availability | Bergantung pada monolithic instance | Baik; modul crash terisolasi di level proses | Sangat baik; isolasi kegagalan antar layanan |
| Operability | Rendah; deployment tunggal | Rendah–sedang; deployment tunggal, modular | Tinggi; DevOps maturity dibutuhkan |
| Biaya (CAPEX/OPEX) | Rendah | Rendah–sedang | Tinggi (infrastruktur, tooling, observabilitas) |
| Offline-first Dukungan | Layak dengan local DB | Sangat cocok; local-first + outbound sync | Layak, tapi sinkronisasi broker dan orkestrasi kompleks |
| Skalabilitas | Vertikal (scale-up) | Vertikal; ekstraksi modul später | Alami (scale-out) per layanan |
| Team Size Fit | small | small–medium | medium–large, with strong DevOps |
| Evolusi Domain | Terbatas; sulit dipisah | Extensible; modul siap diekstraksi | Cocok ketika domain besar dan tim terpisah |

Layered Architecture menempatkan Presentasi, Aplikasi/Aplikasi Bisnis, dan Data dalam pemisahan horizontal. Ia Favored untuk kejelasan arsitektural internal, tetapi tidak menyelesaikan kebutuhan domain modularity yang kuat untuk change cadence tinggi dan offline-first di SMIAS. Layered lebih efektif sebagai gaya internal di dalam Modular Monolith, bukan sebagai arsitektur menyeluruh.[^12]

Modular Monolith mengkombinasikan monologue deployment simplicity dengan modularitas kuat. Modul diorganisir sebagai bounded contexts, memungkinkan perubahan cepat dan pengurangan biaya operasional tim kecil. Rekomendasi ini selaras dengan bukti bahwa modular monolith sering menjadi pilihan tepat sebelum organisasi mencapai skala yang memerlukan microservices.[^14][^40][^41][^44]

Microservices memberikan isolamento, skalabilitas independently, dan elastisitas, tetapi menuntut kompleksitas komunikasi, governance API, observabilitas, dan operasional maturity yang besar. Untuk SMIAS dengan constrain tim kecil dan infrastruktur sekolah, biaya dan kompleksitas terlalu tinggi; adopsi ditunda hingga domain dan tim benar-benar tumbuh.[^10][^11][^13]

## Arsitektur Berorientasi Kejadian (Event-Driven) untuk Sinkronisasi Offline

Event-driven architecture (EDA) memodelkan sistem sebagai producer-consumer events, mengurangi coupling dan mengandalkan eventual consistency. Pada SMIAS, EDA memberi nilai nyata pada:
- Offline command queue: perubahan offline dikemas sebagai commands/events, antri secara lokal, dan di-posting saat online. Hal ini mempertahankan UX yang responsif dan mengurangi kegagalan sinkronisasi.[^20][^22][^23]
- Decoupling sinkronisasi: modul tidak perlu saling menunggu; event aliran melalui broker ringan (misalgue local queue + server queue) memisahkan写入 dan pembacaan, termasuk opsi CQRS untuk modul kritikal.[^22][^23][^45]
- Replaying dan audit: event sourcing menyimpan serangkaian state changes, memungkinkan replay untuk pemulihan state atau audit trail yang kuat (berguna untuk inventarisasi dan mutasi yang harus ditelusuri).[^21][^45]

EDA bukan berarti harus jatuh ke kompleksitas tinggi. Untuk sekolah, gunakan minimal viable eventing: local queue untuk offline commands, outbound sync ke server, inbound updates terapkan ke cache/DB. Pengenalan broker penuh seperti Kafka dapat ditunda hingga kebutuhan real-time, throughput tinggi, atau replay multi-subscriber menjadi krusial.[^22][^23]

Tabel 4. Pemetaan Masalah Offline ke Solusi EDA
| Masalah Offline | Solusi EDA | Rasional |
|---|---|---|
| Update saat offline | Command Queue (local-first) + outbound sync | Mempertahankan UX, antri perubahan secara aman |
| Inkonsistensi saat online | Event propagation + idempotency | Minim konflik; konsistensi eventually |
| Audit perubahan | Event Sourcing (audit log) | Rekonstruksi state; telusur penuh |
| Read-heavy queries | Materialized views (CQRS) | Performa read meningkat tanpa membebani write path |

## Taktik Kualitas Atribut: Caching untuk Performance, Redundancy untuk Availability, Enkripsi untuk Security

Kualitas atribut dicapai melalui taktik desain yang selaras dengan penggunaan. Tabel berikut merangkum taktik inti untuk SMIAS.

Tabel 5. Matriks Taktik Kualitas Atribut vs. Mekanisme Implementasi vs. Trade-off vs. Metrik
| Atribut | Taktik | Mekanisme Implementasi | Trade-off | Metrik Target |
|---|---|---|---|---|
| Performance | Cache-aside (lazy loading) | Cache read-heavy data (contoh: daftar aset) | Stale data risk; perlu invalidation | P95 response < 300 ms untuk query aset |
| Performance | Write-through | Cache di-write bareng DB untuk data sering dibaca | Latensi tulis meningkat | P95 response < 500 ms untuk просмотр item |
| Performance | Precomputation | Materialized views untuk pelaporan | view rebuild overhead | Report generation < 2 s |
| Availability | Redundancy & failover | Primary + secondary DB; hot/warm standby | Biaya compute/ops meningkat | Uptime ≥ 99.5% |
| Availability | Offline-first & queue | Local DB + outbound sync saat online | Eventual consistency | Sinkronisasi sukses ≥ 99% |
| Security | Encryption at-rest/in-transit | TLS; enkripsi DB/file | Overhead CPU, key management | 100% data sensitif terenkripsi |
| Security | RBAC & least privilege | Role terbatas untuk Petugas TU, Admin | menambah friction user | Akses sesuai role 100% |
| Modifiability | Bounded contexts & APIs | Clear module interfaces; contract tests | awal，需要 desain domain | Lead time perubahan < 3 hari untuk modul kecil |

Cache-aside dipilih karena kesederhanaan dan efektivitas untuk read-heavy flows, sementara write-through membantu konsistensi cache untuk data kritikal. Praktik terbaik caching dari AWS menjadi acuan untuk invalidation dan governance cache.[^29][^30] Redundancy dan strategi DR diظفين secara proporsional: untuk sekolah, pilot light atau warm standby sering menjadi kompromi biaya-ketersediaan yang合理.[^31][^33] Enkripsi dan kontrol akses wajib untuk melindungi data aset dan informasi pelaku sekolah, dengan audit trail yang memadai.[^32]

## Matriks Keputusan Arsitektur dan Trade-off Analysis

Matriks keputusan memperbandingkan opsi arsitektur terhadap kriteria yang diprioritaskan berdasarkan konteks sekolah.

Tabel 6. Matriks Keputusan Arsitektur
| Kriteria | Bobot | Layered | Modular Monolith | Microservices |
|---|---:|---:|---:|---:|
| Offline-first compatibility | 0.20 | 0.70 | 0.95 | 0.85 |
| Biaya operasional | 0.20 | 0.90 | 0.85 | 0.40 |
| Operability (kesederhanaan) | 0.15 | 0.80 | 0.80 | 0.40 |
| Modifiability (DDD-friendly) | 0.15 | 0.70 | 0.90 | 0.85 |
| Skalabilitas | 0.10 | 0.60 | 0.70 | 0.90 |
| Kesiapan integrasi (EDA ringan) | 0.10 | 0.60 | 0.80 | 0.90 |
| Tim kecil | 0.10 | 0.85 | 0.85 | 0.40 |
| Skor Tertimbang | 1.00 | 0.76 | 0.86 | 0.64 |

Interpretasi: Modular Monolith memberikan skor tertinggi untuk konteks SMIAS, mengungguli microservices pada biaya/operability dan melampaui layered pada modifiability/offline compatibility. Microservices unggul pada skalabilitas tetapi mahal untuk tim kecil. Layered masih kompetitif untuk kesederhanaan, tetapi tidak memberi modularitas domain yang kuat.[^8][^26][^28]

Sensitivity dan titik trade-off:
- Cache invalidation vs konsistensi: pengaturan TTL dan strategi invalidasi memengaruhi performa vs akurasi data.
- Eventual consistency vs kebutuhan audit: event sourcing membantu audit, tetapi menambah kompleksitas dibanding CR serta membutuhkan kebijakan retensi.
- Offline replay vs panjang antrian: replay panjang dapat menambah latensi sinkronisasi; butuh backoff dan scheduling untuk tidak mengganggu UX.
- Redundansi vs biaya: ketersediaan tinggi memerlukan compute/ops tambahan; keseimbangan perlu diberikan sesuai prioritas sekolah.

Risiko arsitektural yang perlu dimitigasi: kompleksitas sinkronisasi (antisipiasi konflik dan idempotensi), data staleness (cache governance), dan beban operasional broker (keep eventing minimal hingga kebutuhan meningkat). Mitigasi meliputi POC untuk mengukur throughput sinkronisasi, monitoring queue length, dan penalties pada latensi sinkronisasi.

## Rekomendasi Arsitektur Target untuk SMIAS

Rancangan target memadukan Modular Monolith dan EDA ringan. Sistem memiliki aplikasi server tunggal dan local DB di perangkat (misalnya SQLite/IndexedDB) dengan offline command queue. Pada modul kritikal (Inventarisasi, Peminjaman), materialisasi view digunakan untuk read performance, dan audit trail disediakan melalui event log di server.

Garis besar container dan responsibilities:
- Aplikasi Server (Modular Monolith): modul Inventarisasi, Peminjaman, Maintenance, Pelaporan, dan Integrasi. Setiap modul adalah bounded context dengan API kontrak internal.
- Local DB pada perangkat: menyimpan state offline, cache, dan antrian commands.
- Sync Engine: outbound/inbound synchronization, idempotency handling, backoff and retry, dan cache invalidation.
- Event Bus (ringan): outbound events untuk integrasi dengan sistem lain; tidak harus broker berat di tahap awal.
- Observability: logging, metrics, health checks ringan untuk monitor queue length, latency sinkronisasi, dan error rates.

Tabel 7. Pemetaan Modul SMIAS ke Bounded Contexts dan API
| Modul | Bounded Context | API/Operasi Inti | Catatan |
|---|---|---|---|
| Inventarisasi | Asset Catalog | Add/Update/Delete Asset, Lookup | Cache-aside untuk lookup |
| Peminjaman | Lending | Create/Return Loan, Find Overdue | Materialized views untuk“人 belum mengembalikan” |
| Maintenance | Service | Schedule Service, Log Repairs | Audit via event log |
| Pelaporan | Reporting | Generate Reports, Export/Import | Precomputation untuk laporan |
| Integrasi | Integration Hub | Push/Pull events, Sync ops | EDA ringan outbound sync |

Integrasi dan interoperability dirancang agar sederhana: outbound sync ke sistem sekoläh memanfaatkan format ringan dan kontrak API yang jelas. Ketika skala dan kebutuhan tumbuh, modul yang paling “panas” dapat diekstraksi menjadi layanan independent tanpa mengganti keseluruhan arsitektur. Evolusi bertahap ini mengikuti anjuran pragmatic untuk memilih modular monolith sebagai titik awal sebelum microservices benar-benar diperlukan.[^14][^4][^22]

Dokumentasi keputusan menggunakan ADR memastikan setiap perubahan struktur, taktik kualitas, atau integrasi memiliki rational yang eksplisit dan dapat ditelusuri oleh stakeholder.[^6][^25]

## Rencana Implementasi, Validasi, dan Operasionalisasi

Rencana iteratif ADD memastikan nilai cepat, risiko terkendali, dan keputusan berbasis bukti. Setiap iterasi memproduksi increment yang dapat diukur, serta pembaruan dokumentasi.

Tabel 8. Roadmap Iteratif (Fase, Tujuan, Artefak, Kriteria Sukses)
| Fase | Tujuan | Artefak | Kriteria Sukses |
|---|---|---|---|
| Iterasi 1 | Desain baseline Modular Monolith + offline queue | C4 Context/Container, ADR-001 | P95 response < 300 ms untuk lookup aset; offline create/update berhasil 100% |
| Iterasi 2 | Integrasi EDA ringan + cache-aside | ADR-002, cache policy | Sinkronisasi sukses ≥ 99%; P95 response < 500 ms untuk просмотр item |
| Iterasi 3 | Audit trail (event sourcing) + CQRS | ADR-003, event schema | Rekonstruksi state dari event sukses; laporan < 2 s |
| Iterasi 4 | Redundancy & DR | ADR-004, DR plan | Uptime ≥ 99.5%; RTO ≤ 4 jam; RPO ≤ 1 jam |
| Iterasi 5 | Observabilitas & governance | SLO, dashboards | Queue length, latency sinkronisasi terpantau; alert berjalan |
| Iterasi 6 | Optimasi & scale-out (opsional) | Roadmap ekstraksi modul | Lead time perubahan < 3 hari; throughput sinkronisasi ≥ target |

Validasi menggunakan POC metrics: response time, offline sync success rate, error rates, dan throughput sinkronisasi. Evaluasi trade-offs melalui ATAM memastikan keputusan tidak mengorbankan kualitas lain dan mengidentifikasi titik sensitivitas.[^26] Observabilitas mencakup health checks, metrics (queue length, latency sinkronisasi), dan alert yang dikaitkan dengan SLO. Pelatihan dan perubahan organisasi difokuskan pada operasional ringan dan penjelasan boundary modul bagi tim sekolah.

## Lampiran: Sumber, Template, dan Glosarium

ADR template (ringkas):
- Konteks: latar belakang keputusan dan pemangku kepentingan.
- Keputusan: alternatif yang dipertimbangkan dan pilihan final.
- Rationale: alasan mengapa pilihan ini terbaik untuk konteks SMIAS.
- Konsekuensi: dampak pada kualitas atribut, operasi, dan biaya.
- Status: tentative/accepted/superseded.
- Referensi: sumber terkait.

Skema event dan kontrak API contoh:
- Event: AssetCreated, AssetUpdated, LoanCreated, LoanReturned, MaintenanceScheduled, ReportGenerated.
- Idempotency key: untuk mencegah duplikasi saat sinkronisasi ulang.
- API contract: endpoint untuk sinkronisasi outbound/inbound dengan parameter minimal.

Glosarium:
- ADD (Attribute-Driven Design): metode iteratif untuk merancang arsitektur berbasis kualitas atribut.
- ASR (Architecturally Significant Requirements): kebutuhan fungsional/non-fungsional yang memandu arsitektur.
- CQRS (Command Query Responsibility Segregation): pemisahan jalur perintah dan query untuk optimasi read/write.
- EDA (Event-Driven Architecture): arsitektur berbasis produksi/konsumsi event untuk menurunkan coupling.
- Modular Monolith: satu deployable dengan modularitas kuat per bounded context.
- Event Sourcing: penyimpanan state sebagai sequence event untuk replay/audit.
- Cache-aside: caching dengan lazy loading; read perifirst, invalidasi diperlukan.
- Idempotency: properti operasi yang hasilnya sama meski dijalankan berkali-kali.

Penutup
Rekomendasi ini memprioritaskan kesederhanaan, biaya rendah, dan nilai cepat untuk sekolah Indonesia. Modular Monolith memberi landasan yang aman untuk berkembang, sementara EDA ringan menjawab kebutuhan sinkronisasi offline dan interoperabilitas. Langkah validasi dan ADR memperkuat keputusan berbasis bukti dan menjaga arsitektur tetap selaras dengan kualitas yang diinginkan. Informasi yang belum lengkap (misalnya regulasi spesifik, skala beban, dan preferensi cloud/on-prem) akan ditindaklanjuti dalam workshop dengan stakeholder agar细化 rancangan, namun fondasi yang diusulkan sudah cukup untuk memulai implementasi yang berdampak.

## References

[^1]: SEI Attribute-Driven Design (ADD) Method Collection. https://www.sei.cmu.edu/library/attribute-driven-design-method-collection/
[^2]: Attribute-Driven Design (ADD) Version 2.0 (DTIC). https://apps.dtic.mil/sti/tr/pdf/ADA460414.pdf
[^3]: Attribute-Driven Design (ADD) - Wikipedia. https://en.wikipedia.org/wiki/Attribute-driven_design
[^4]: Declan Bright, “Attribute Driven Design in Software Architecture.” https://declanbright.com/software-architecture-attribute-driven-design/
[^5]: A Practical Example of Applying ADD (SEI). https://www.sei.cmu.edu/documents/781/2007_005_001_14867.pdf
[^6]: Microsoft Learn - Architecture Decision Record (ADR). https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record
[^8]: Sameer Paradkar, “A Step-Wise Guide to Architectural Decisions.” https://medium.com/oolooroo/a-step-wise-guide-to-architectural-decisions-ee7304871a71
[^10]: IBM - Monolithic vs Microservices. https://www.ibm.com/think/topics/monolithic-vs-microservices
[^11]: AWS - Monolithic vs Microservices. https://aws.amazon.com/compare/the-difference-between-monolithic-and-microservices-architecture/
[^12]: Red Hat - 14 Software Architecture Patterns. https://www.redhat.com/en/blog/14-software-architecture-patterns
[^13]: MDPI - From Monolithic Systems to Microservices: A Comparative Study. https://www.mdpi.com/2076-3417/10/17/5797
[^14]: ThoughtWorks - When (modular) monolith is the better way to build software. https://www.thoughtworks.com/en-us/insights/blog/microservices/modular-monolith-better-way-build-software
[^16]: SEI - Quality Attributes. https://www.sei.cmu.edu/documents/1142/1995_005_001_16427.pdf
[^17]: Wikipedia - List of system quality attributes. https://en.wikipedia.org/wiki/List_of_system_quality_attributes
[^20]: IBM Developer - Advantages of the event-driven architecture. https://developer.ibm.com/articles/advantages-of-an-event-driven-architecture/
[^21]: Microservices.io - Event Sourcing Pattern. https://microservices.io/patterns/data/event-sourcing.html
[^22]: Microsoft Learn - Event-Driven Architecture Style. https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven
[^23]: Confluent - Event-Driven Architecture: A Complete Introduction. https://www.confluent.io/learn/event-driven-architecture/
[^29]: AWS - Database Caching Strategies Using Redis: Caching Patterns. https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html
[^30]: AWS - Caching Best Practices. https://aws.amazon.com/caching/best-practices/
[^31]: Microsoft Learn - Architecture Strategies for Designing for Redundancy. https://learn.microsoft.com/en-us/azure/well-architected/reliability/redundancy
[^32]: Microsoft Learn - Business continuity, high availability, disaster recovery. https://learn.microsoft.com/en-us/azure/reliability/concept-business-continuity-high-availability-disaster-recovery
[^33]: AWS - Disaster Recovery Options in the Cloud. https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html
[^34]: UNESCO - Unleashing innovation: digital transformation in education (Indonesia). https://www.unesco.org/en/articles/unleashing-innovation-embracing-digital-transformation-education-indonesia
[^35]: UNICEF - Digital Learning Landscape in Indonesia (PDF). https://www.unicef.org/indonesia/media/8766/file/DigitalLearningLandscapeinIndonesia.pdf
[^36]: Asia News Network - Infrastructure, tech upgrades in Indonesia’s education reform. https://asianews.network/infrastructure-tech-upgrades-mark-first-year-of-indonesias-education-reform/
[^37]: World Bank - EdTech in Indonesia: Ready for Take-off (PDF). https://documents1.worldbank.org/curated/en/535881589465343528/pdf/EdTech-in-Indonesia-Ready-for-Take-off.pdf
[^38]: Kearney - Digital transformation for equitable, high-quality education. https://www.kearney.com/industry/public-sector/article/-/insights/unleashing-a-digital-transformation-for-equitable-high-quality-education
[^40]: Martin Fowler - Linking Modular Architecture to Development Teams. https://martinfowler.com/articles/linking-modular-arch.html
[^41]: Roshan Cloud Architect - Microservices to Modular Monolith (Pragmatic Approach). https://roshancloudarchitect.me/microservices-to-modular-monolith-a-pragmatic-approach-to-simplifying-complex-systems-4f23722b87c0
[^44]: Pretius - Modular monolith vs microservices. https://pretius.com/blog/modular-software-architecture
[^45]: Upsolver - CQRS, Event Sourcing Patterns and Database Architecture. https://www.upsolver.com/blog/cqrs-event-sourcing-build-database-architecture