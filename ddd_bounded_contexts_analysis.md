# Analisis DDD dan Bounded Contexts untuk SMIAS (Konteks Pendidikan Indonesia)

## Ringkasan Eksekutif

SMIAS (School Management Information Asset System) dirancang untuk menjawab kebutuhan tertib, transparan, dan akuntabel dalam pengelolaan aset satuan pendidikan, dengan rujukan inti pada ketentuan inventarisasi dan pelaporan Barang Milik Negara (BMN) di lingkungan Kementerian Pendidikan dan Kebudayaan. Berdasarkan analisis Domain-Driven Design (DDD), core domain SMIAS adalah Manajemen Aset Sekolah, yang didukung enam bounded contexts: AssetManagement, UserAccess, MaintenanceScheduling, Reporting, Compliance, dan Notification. Enam konteks ini bersama-sama menyatukan业务流程 dari perencanaan, pencatatan, inventarisasi, pemakaian dan pemeliharaan, sampai pelaporan serta audit.

Temuan kunci:
- Core domain yang benar menghasilkan bahasa ubiquitous yang konsisten dan model yang “bersih” di setiap bounded context, meminimalkan pollusi model dan ambiguity istilah (misalnya “Barang”, “Aset”, “Lokasi”, “Ruang”, “Kondisi”).
- Penataan enam bounded contexts menuntut pemisahan yang jelas antar konsep dan kontrak (published language), termasuk peran Compliance sebagai主场 penjaga kepatuhan dan Anti-Corruption Layer (ACL) terhadap sistem regulator eksternal.
- Relasi antar konteks memanfaatkan context mapping patterns yang sudah teruji, seperti Open Host Service (OHS) untuk pelaporan ke ekosistem regulator, Conformist untuk integrasi ke layanan autentikasi umum, dan Customer-Supplier untuk联络sinkronisasi jadualopname fisik tahunan dan periodisasi pelaporan BMN.
- ACL dibutuhkan ketika SMIAS berinteraksi dengan format/form legacy regulator (SIM-BMN, KIB A–F, KIR), mapped ke terminologi internal SMIAS sehingga integritas model terjaga dan dampak perubahan upstream dapat diisolasi.
- Integrasi synchronously (REST/OpenAPI) untuk transaksi dan otorisasi, serta asynchronously (events) untuk notifikasi dan pembaruan status pemeliharaan, mengoptimalkan performa, modifiability, dan resilience.

Nilai strategis bagi sekolah:
- Kepatuhan yang dapat ditunjukkan (traceability dari bukti fisik ke laporan resmi: LBKP/LBKPT dan turunan LBP).
- Pengurangan risiko audit melalui bukti yang lengkap, jejak audit yang rapi, dan kontrol periodisasi opname fisik sesuai Permendikbud 67/2015.
- Peningkatan efisiensi operasional pengelolaan aset dan pemeliharaan, didukung pelaporan yang tepat waktu dan dapat diaudit.

![Diagram Konteks SMIAS (C4 Level 1)](images/smias/context_diagram.png)

Gambar di atas memposisikan SMIAS terhadap lingkungan sekolah dan regulator: Sumber daya sekolah (guru, staff, operator), sistem government (DJKN, KPKNL, Kanwil DJKN, Kementerian Keuangan), serta layanan notifikasi. Diagram ini menegaskan batas sistem dan titik integrasi, menandai jalur OHS (pelaporan), Conformist (autentikasi), dan ACL (SIM-BMN/BMD dan KIB/KIR).

---

## Konteks Pendidikan Indonesia dan Landasan Regulasi

Pengelolaan aset sekolah berada dalam kerangka Sistem Pendidikan Nasional, dengan UU No. 20/2003 memberikan amanah generale mengenai penyelengaraan pendidikan dan tanggung jawab pemerintah serta satuan pendidikan. Di область aset, ketentuan teknis dan operasional secara spesifik diatur melalui regulasi BMN dan barang milik daerah, serta juknis administratifyang melekat pada satuan pendidikan.

Peraturan Menteri Pendidikan dan Kebudayaan Nomor 67 Tahun 2015 определяет tata cara inventarisasi dan pelaporan BMN, включая scope, tim, frekuensi, alur pelaporan, dan jenis laporan (LBKP, turunan LBP). Além disso, Permendikbud No. 46/2015 memberikan рамку administrative units dan tugas unit kerja, yang secara praktik berkaitan dengan pengelolaan dokumen dan informasi, которыми menjadi фон для unit penatausahaan di sekolah. Pada уровне daerah, Perda и Permendagri menyediakan pedoman penatausahaan barang milik daerah (BMD), sementara penelitian akademik (Nugroho, 2014) menyajikan модели data KIB A–F dan KIR yang lazim digunakan sekolah.

Untuk memastikan konsistensi pemahaman, tabel berikut merangkum hierarki regulasi dan relevansinya terhadap SMIAS:

To mengilustrasikan esto, Tabel 1 merangkum hierarki regulasi dan relevansi operasional SMIAS.

| Tingkat Regulasi | документ | Ruang Lingkup | Relevansi untuk SMIAS |
|---|---|---|---|
| Undang-Undang | UU No. 20/2003 (Sisdiknas) | Dasar, fungsi, tujuan, Penyelenggaraan pendidikan | Memberi mandat generale pengelolaan pendidikan termasuk tata kelola aset yang mendukung proses belajar |
| Peraturan Pemerintah | PP No. 27/2014 (Pengelolaan BMN/Daerah) | Pengelolaan BMN/BMD | Menentukan rujukan penatausahaan, inventarisasi, dan pelaporan aset negara/daerah |
| Peraturan Menteri | Permendikbud 67/2015 (Inventarisasi & Pelaporan BMN) | Tim, frekuensi, alur pelaporan, jenis laporan | Aturan inti operasional SMIAS untuk opname fisik, periodisasi laporan, unit penatausahaan |
| Peraturan Menteri | Permendikbud 46/2015 (Tugas Unit Kerja) | Administrasi, data dan informasi | Menjamin dukungan administratifyang rapi untuk pencatatan dan pelaporan |
| Peraturan Daerah/Permendagri | Perda/ Permendagri (BMD) | Penatausahaan BMD | Alternatif konteks jika школа dikelola daerah atau pemanfaatan BMD |
| Juknis/Praktik | Modul Kepala Sekolah Pembelajar M08 | Perencanaan, pengadaan, inventarisasi, penggunaan, pemeliharaan, penghapusan | Panduan operasional harian sekolah yang harus ditumpangi SMIAS |
| Praktik Teknis | Nugroho (2014) — Sistem Manajemen Aset Sekolah | Form KIB A–F, KIR, ERD, DFD | Model data dan proses inventarisasi yang menjadi basis desain SMIAS |

![Extrait lampiran Permendikbud 45/2016 (retensi arsip) — konteks pengelolaan dokumen](.pdf_temp/viewrange_chunk_2_6_10_1762374723/images/oj4x9o.jpg)

Gambar lampiran retensi arsip menegaskan pentingnya pengelolaan dokumen dan bukti kepatuhan sebagai bagian dari sistem informasi. Untuk SMIAS, ini означает хранилище bukti fisik, daftar barang, и dokumen КИБ/KIR harus retain sesuai pengaturan agar siap audit dan penyusunan laporan.

Tabel 2 menjelaskan ringkasan jenis pelaporan BMN:

| Jenis Laporan | singkatan | definisi | periodisasi | alur singkat |
|---|---|---|---|---|
| Laporan Barang Kuasa Pengguna | LBKP | Posisi dan mutasi BMN di kuasa pengguna | Semesteran/Tahunan | UPKPB → UPPB-W → UPPB-E1 → UPPB; tembusan KPKNL/Kanwil DJKN |
| Laporan Barang Kuasa Pengguna Semesteran | LBKPS | Same as LBKP (semester) | Semesteran | UPKPB submit ke unit wilayah/ pusat |
| Laporan Barang Kuasa Pengguna Tahunan | LBKPT | Same as LBKP (tahunan) | Tahunan | UPKPB submit ke unit wilayah/ pusat |
| Laporan Barang Pengguna Wilayah | LBP-W | Posisi dan mutasi wilayah | Semesteran/Tahunan | UPPB-W kompilasi dari LBKPS; tembusan Kanwil DJKN |
| Laporan Barang Pengguna Eselon I | LBPE1 | Posisi dan mutasi eselon I | Semesteran/Tahunan | UPPB-E1 kompilasi; submit ke UPPB |
| Laporan Barang Pengguna | LBP | Laporan final pengguna barang (Menteri) | Tahunan | Sekjen atas nama Menteri submit ke Menteri Keuangan |

Tabel 3 berikut memetakan jenjang pelaporan dan tenggat waktu berdasarkan Permendikbud 67/2015:

| Tingkat Unit | Артефакт | Tenggat | Кeterangan |
|---|---|---|---|
| Tim Inventarisasi (Satuan Kerja) | Laporan Hasil Inventarisasi | ≤ 2 bulan setelah selesai inventarisasi | Submit ke Sekjen melalui Kepala Biro Keuangan, berjenjang через unit Eselon I |
| UPKPB | LBKPS, LBKPT | Sesuai periodisasi | Tembusan ke KPKNL |
| UPPB-W | LBPWS, LBPWT | Sesuai periodisasi | Tembusan ke Kanwil DJKN |
| UPPB-E1 | LBPES, LBPET | Sesuai periodisasi | Submit ke UPPB |
| UPPB (Pengguna Barang) | LBP | Tahunan | Sekjen submit ke Menteri Keuangan 1 bulan после diterima |

Kewajiban biaya inventarisasi dan pelaporan dibebankan на DIPA satuan kerja, menjadikan ASR (Architecturally Significant Requirements) SMIAS: konsistensi data, auditability, dan ketepatan waktu sebagai kualitas utama yang harus dipenuhi oleh desain arsitektur dan model domain.[^3][^2]

---

## Core Domain Identification dan Subdomain SMIAS

Permendikbud 67/2015 menegaskan bahwa inventarisasi meliputi seluruh BMN yang berada под penguasaan satuan kerja, termasuk tanah, peralatan dan mesin, gedung dan bangunan, jalan/irigasi/jaringan, aset tetap lainnya, konstruksi dalam pengerjaan, aset bersejarah, aset tetap dalam renovasi, и persediaan. Dari ketentuan ini, SMIAS mengkristalkan core domain Manajemen Aset Sekolah sebagai beban utama, dengan subdomains поддержки yang也很重要 untuk operasional harian dan pelaporan.

Subdomain:
- Penatausahaan & Inventarisasi: Pembukuan ke DBP/DBKP, KIB A–F, KIR, kodefikasi, opname fisik dan sensus.
- Uso & Utilization: Penugasan aset ke ruang/penanggung jawab, tingkat penggunaan, dan optimasi.
- Pemeliharaan: Jadwal,_WORK_ORDER_, hasil opname, dan tindak lanjut.
- Laporan Kepatuhan: LBKP, LBP-W, LBPE1, LBP, turunan semester/tahunan.
- Audit & Bukti: Retensi dokumen, jejak audit, keterlacakan data aset ke laporan.
- Akses & Notifikasi: Otorisasi peran, alert tenggat pelaporan, dan info opname.

Kriteria klasifikasi subdomain mengikuti DDD strategic design: некоторые subdomain adalah core (membentuk keunggulan kompetitif sekolah dalam tata kelola dan pelaporan), некоторые menjadi supporting (misalnya notifikasi), dan generic (autentikasi/otorisasi). Pemisahan ini penting agar bahasa ubiquitous tetap чист dalam setiap bounded context, mengurangi Polluted Model dan Big Ball of Mud.[^1][^9]

To memandu decisi strategis, Tabel 4 memetakan subdomain terhadap karakteristik:

| Subdomain | Тип (Core/Supporting/Generic) | Alasan | импакт pada kualitas arsitektur |
|---|---|---|---|
| Penatausahaan & Inventarisasi | Core | Basis compliance dan pelaporan BMN; menentukan integritas data | Membutuhkan model kaya (rich model) dan konsistensi identitas aset |
| Uso & Utilization | Core | Mengukur efektivitas aset dan perencanaan penggantian | Butuh event sourcing untuk perhitungan utilization dan histori |
| Pemeliharaan | Core | Kontinyuitas layanan pendidikan; keterkaitan dengan kondisi aset | Integrasi event-driven dengan penjadwalan yang dapat diaudit |
| Laporan Kepatuhan | Core | Menghasilkan LBKP/LBP tepat waktu dan akurat | Publikasi kontrak (published language) untuk OHS regulator |
| Audit & Bukti | Core | Kesiapan audit, jejak audit, retensi dokumen | Observability tinggi: audit trails, archival policy |
| Akses & Notifikasi | Supporting/Generic | Stabil sebagai layanan umum; dukungan operasional | Memanfaatkan Conformist/OHS; hindari Shared Kernel yang cenderung beracun |

---

## Strategi DDD: Pemetaan Subdomain ke Bounded Contexts

SMIAS mengadopsi enam bounded contexts:

1. AssetManagement — model dan operaciones aset sekolah (identitas aset, KIB A–F, KIR, lokasi/ruang, kondisi, mutasi).
2. UserAccess — identifikasi, autentikasi, dan autorisasi (peran: Kepala Sekolah, Bendahara, Operator, Tim Inventarisasi, Verifikator).
3. MaintenanceScheduling — penjadwalan opname/pemeliharaan, статус kerja, dan tindak lanjut.
4. Reporting — kompilasi dan publikasi laporan BMN (LBKP, LBP-W, LBPE1, LBP) sesuai format resmi.
5. Compliance — penjaga aturan, kontrak data, dan ACL terhadap sistem regulator (SIM-BMN/BMD).
6. Notification — layanan alerta, pengingat tenggat pelaporan, dan koordinasi opname fisik.

Alasan pemisahan:
- Stabilitas dan volatility: UserAccess dan Notification cenderung stabil (generic services), sedangkan AssetManagement, MaintenanceScheduling, dan Reporting lebih volatile (harus быстро evolving mengikuti kebutuhan sekolah dan regulasi). Compliance tetap sebagai主场 penjaga aturan.
- Bahasa ubiquitous: Setiap konteks mempunyai dialek yang konsisten. Contoh, “Kondisi” di AssetManagement merujuk состояние fisik/keadaan aset, sementara “Status” di MaintenanceScheduling merujuk этап work order. Jika disatukan, kedua istilah mudah bercampur dan污染 model.
- Kontrak integrasi: Published Language untuk pelaporan; OHS untuk pelaporan regulator; Conformist untuk autentikasi; ACL untuk SIM-BMN/BMD. Pemisahan ini meminimalkan distributed monolith dan mengurangiketergantungan berantai.[^9][^10]

Tabel 5 memetakan subdomain ke bounded context:

| Subdomain | Bounded Context | Тип Relasi | Catatan Integrasi |
|---|---|---|---|
| Penatausahaan & Inventarisasi | AssetManagement | Partnership | Share data aset via internal API/event |
| Uso & Utilization | AssetManagement | Partnership | Agregasi utilization dari penugasan aset |
| Pemeliharaan | MaintenanceScheduling | Customer-Supplier | Aset memahami kondisi dan histórico работы |
| Laporan Kepatuhan | Reporting | OHS + Published Language | Ekspor laporan ke regulator; konsolidasi data |
| Audit & Bukti | Compliance | Partnership | Audit trails, archival policy, evidence store |
| Akses & Notifikasi | UserAccess/Notification | Conformist/OHS | Gunakan auth upstream; notifikasi generic upstream |

---

## Bounded Contexts SMIAS (Analisis Mendalam)

Untuk setiap konteks, berikut definitions, bounded objectives, bahasa ubiquitous, model domain, invariants, dan output contracts. Visual diagram di setiap sub-bagian memperlihatkan entitas inti dan aliran событий/данных.

### AssetManagement Context

Tujuan: Mengelola siklus hidup aset dari pengadaan, pencatatan, inventarisasi, mutasi, sampai penghapusan. Meng惠州 model kaya, termasuk identifikasi aset (ID unik), KIB A–F, KIR, Ruang/Lokasi, Kondisi (Baik, Rusak Ringan, Rusak Sedang, Rusak Berat), dan Status Mutasi (masuk, mutasi, keluar). Invarian bisnis: setiap aset harus memiliki kode/register unik, keterkaitan dengan Ruang, serta histori mutasi yang lengkap. Operasional membutuhkan точность data karena akan menjadi sumber laporan BMN dan audit.

Bahasa ubiquitous inti:
- Barang, Aset, Inventaris, KIB A–F, KIR, Ruang, Lokasi, Kondisi, Mutasi, Harga Perolehan, Asal Usul, Dokumen.

Domain model (entitas kunci):
- Asset (ID unik, Nama/Jenis, Kode Barang, Nomor Register, Merk/Type, Bahan, Tahun Pembelian, Asal Usul, Harga Perolehan, Kondisi, Lokasi, Status Mutasi).
- Room (Ruang_ID, Nama Ruang, Kondisi, Penanggung Jawab).
- Location (Alamat/Letak).
- AssetCondition (enum: Baik/Rusak Ringan/Rusak Sedang/Rusak Berat).
- AssetAssignment (Penugasan aset ke ruang/penanggung jawab).
- AssetMutation (event: masuk/keluar/mutasi, dengan dokumen pendukung).
- Codification (kodefikasi barang sesuai kelompok).
- Procurement (detail pengadaan: sumber dana, поставщик, dokumen).
- Disposal (penghapusan: alasan, proses, dokumen).

Terhadap desain, penelitian Nugroho (2014) memberi rujukan praktik KIB A–F dan KIR, termasuk ERD yangربط kategori, sub-kategori, mesin, dan ruang. SMIAS memanfaatkan model ini sebagai referensi teknis awal, namun mengembangkannya menjadi aggregate Asset dengan boundary yang jelas, menjaga konsistensi identitas aset, dan menghindari god objects.[^11]

![Diagram entitas inti AssetManagement](images/smias/asset_mgmt_diagram.png)

Gambar di atas menunjukkan aggregate Asset sebagai root, dengan associations ke Room, Mutation, dan Codification. Catalysted by invariant “setiap mutasi harus berdampak pada posisi terakhir dan audit trail,” setiap perubahan	status memunculkan событие domain AssetMoved atau ConditionUpdated yang dapat dipakai downstream (MaintenanceScheduling, Reporting).

Contoh invariant:
- Uniqueness: Kode Barang + Nomor Register harus unik sekolah.
- Integrity: Setiap Asset memiliki paling sedikit satu AssetAssignment aktif.
- History: Mutasi tidak dapat dihapus; hanya dapat di-annotate sebagai “void” dengan alasan.

### UserAccess Context

Tujuan: Mengelola identitas, autentikasi, dan autorisasi dengan роль: Kepala Sekolah (пенангунг jawab umum), Bendahara (penganggung jawab keuangan aset), Operator (peng录入 данных), Tim Inventarisasi (pelaksanaan opname), Verifikator (validasi hasil inventarisasi). Serviços meliputi login, peran, izin, dan audit akses. Pola integrasi upstream menggunakan Conformist terhadap layanan autentikasi umum atau OHS yang publishes kontrak login API.

Bahasa ubiquitous:
- User, Role, Permission, Session, Access Policy, Password/Token.

Model domain:
- Identity (ID, Nama, Email, Status).
- Role (nama peran, scope izin).
- Permission (aksi yang diperbolehkan pada ресурс).
- AccessPolicy (kombinasi role → resource → actions).
- AuditAccess (jejak login, perubahan kebijakan, akses data sensitif).

![Diagram peran dan izin UserAccess](images/smias/user_access_diagram.png)

Peran dan izin diikat dalam AccessPolicy yang dapat diaudit. Untuk menghindari Polluted Model, UserAccess tidak memaksa propietary fields ke downstream; sebagai gantinya, downstream mendefinisikan Adapter/ACL saat membutuhkan data identitas upstream, menghemat чистоту model.

### MaintenanceScheduling Context

Tujuan: Menjadwalkan dan mengelola opname fisik (minimum 5 tahun sekali untuk BMN; tahunan untuk persediaan dan konstruksi dalam pengerjaan), serta tindak lanjut pemeliharaan. Модель domain berorientasi pada Jadwal, WoРкОрдер, Status, Petugas/Teknisi, Evidence Foto/Dokumentasi, dan Due Date.

Integrasi:
- Downstream dari AssetManagement untuk mendapat daftar aset, kondisi terakhir, dan histori mutasi.
- Event-driven: AssetConditionUpdated men-trigger WoРкОрдер baru atau penjadwalan inspeksi.
- Sinkronisasi tenggat dengan Compliance (due date pelaporan), dan notifikasi ke Notification context.

Model domain:
- MaintenanceSchedule (Rencana opname/pemeliharaan: scope aset, jadwal, petugas).
- WorkOrder (ID, aset terkait, jenis pekerjaan, prioritas, Status: Planned/In Progress/Done).
- Technician (Petugas/Teknisi yang ditugaskan).
- Evidence (Foto, laporan,零件更换).
- SLA/Due Date (batas waktu penyelesaian dan pelaporan).

![Diagram alur penjadwalan pemeliharaan](images/smias/maintenance_scheduling_diagram.png)

Dengan arsitektur event-driven, perubahan kondisi aset memicu penjadwalan pemeliharaan secara otomatis. Jalur hijau di gambar menandakan integrasi event dari AssetManagement; jalur biru menunjukkan pelaporan status kembali ke Reporting/Compliance.

### Reporting Context

Tujuan: Menghasilkan laporan BMN resmi: LBKP (Kuasa Pengguna), LBP-W (Wilayah), LBPE1 (Eselon I), LBP (Pengguna Barang), termasuk turunan semesteran/tahunan. Reporting menyediakan konsolidasi data dari AssetManagement dan MaintenanceScheduling, menjamin формат, akurasi, dan ketepatan waktu sesuai Permendikbud 67/2015.

Published Language:
- Laporan memiliki skema resmi; Контракт (OpenAPI) di-publish untuk konsumsi regulator via OHS.

Aggregates:
- ReportRun (eksekusi geração laporan: periode, jenis laporan, status).
- ReportBatch (kumpulan artefak laporan: isi data, lampiran).
- DistributionLog (catatan distribusi: dikirim ke UPPB-W, UPPB-E1, UPPB; tembusan KPKNL/Kanwil DJKN).

![Diagram flow pelaporan BMN](images/smias/reporting_flow_diagram.png)

Flow di atas menempatkan Reporting sebagai OHS yang menstandardisasi контракт, sehingga perubahan upstream tidak langsung mengganggu consumidor regulator. DistributionLog menutup环路 dengan bukti distribusi dan penerimaan.

Tabel 6 memetakan jenis laporan terhadap sumber data:

| Jenis Laporan | Sumber Data (Asset/Maintenance/Compliance) | Periodisasi | Konsumen |
|---|---|---|---|
| LBKPS/LBKPT | Asset (DBP/DBKP), Maintenance (opname results), Compliance (verifikasi) | Semesteran/Tahunan | UPPB-W, UPPB-E1, UPPB; tembusan KPKNL |
| LBPWS/LBPWT | Agregasi wilayah dari LBKPS | Semesteran/Tahunan | UPPB-E1, UPPB; tembusan Kanwil DJKN |
| LBPES/LBPET | Agregasi eselon I dari LBPW | Semesteran/Tahunan | UPPB |
| LBP | Konsolidasi akhir (Menteri) | Tahunan | Menteri Keuangan (melalui Sekjen) |

### Compliance Context

Tujuan: Menjaga kepatuhan terhadap Permendikbud 67/2015, termasuk periodisasi pelaporan, ア-на-двух-bulanсрок pelaporan hasil inventarisasi dari tim ke Sekjen, dan tenggat 1 bulan untuk Submit laporan Kementerian ke Menteri Keuangan. Compliance juga mendefinisikan invariants: единый идентификатор aset, akurasi KIB/KIR, dan retensi dokumen sesuai Permendikbud 45/2016 tentang Jadwal Retensi Arsip. Además, Compliance mengelola ACL terhadap SIM-BMN/BMD/KIB/KIR, harmonizing upstream formats dengan model internal SMIAS.

Artifacts:
- Policy (aturan main).
- Checklist (kelengkapan bukti).
- AuditTrail (jejak audit end-to-end).
- RetentionPolicy (retensi dokumen aktif/inaktif).
- ComplianceReport (laporan pengaman untuk audit internal).

![ACL Compliance terhadap sistem regulator eksternal](images/smias/compliance_acl_diagram.png)

ACL memastikan format regulator (KIB, SIM-BMN) di транслировать ke kontrak internal SMIAS tanpa mencemari domain. Misalnya, КИБ-B fields seperti nomor pabrik/rangka/mesin/polisi/BPKB дипаetakan ke Asset attributes; mapping dikontrol Compliance agar perubahan формат upstream tidak mengharuskan refactor menyeluruh di AssetManagement.[^3][^4]

Tabel 7 ACL mapping contoh SIM-BMN/KIB → SMIAS:

| Field Regulator | Konsep SMIAS | Тип Transformasi | Примечания |
|---|---|---|---|
| KIB-B: Nomor Pabrik | Asset.Merk | Direct map | Validasi alfanumerik |
| KIB-B: Nomor Rangka | Asset.ChassisNumber | Direct map | Nullability: dapat kosong untuk non-kendaraan |
| KIB-B: Nomor Mesin | Asset.EngineNumber | Direct map | Nullability: applicable only to mechanical assets |
| KIB-B: Nomor Polisi | Asset.LicensePlate | Direct map | Format车牌: alfanumerik + spasi |
| KIB-B: BPKB | Asset.BPKB | Direct map | Bukti kepemilikan kendaraan |
| KIR: Ruang_ID | Room.ID | Direct map | Referential integrity ke Room |
| KIB-C: Kondisi Bangunan | Asset.Condition | Enum mapping | Baik/Rusak Ringan/Sedang/Berat |

### Notification Context

Tujuan: Mengirimkan alertas dan pengingat tenggat pelaporan, opname fisik tahunan, dan status work order. Notification menjadi konsumen событий dari konteks lain (Compliance, MaintenanceScheduling, Reporting) dan menyediakan kontrak upstream via OHS untuk pengumuman generik.

Domain model:
- NotificationRequest (who/what/when/channel).
- Template (isi pesan standar).
- Channel (Email/SMS/In-App).
- DeliveryReceipt (bukti pengiriman).

Pola integrasi:
- Event-driven dari Compliance (due date approaching), MaintenanceScheduling (SLA hampir vencido), Reporting (laporan berhasil dibuat/terdistribusi).
- OHS untuk broadcast informasi kepada komunitas sekolah.

![Diagram peristiwa notifikasi](images/smias/notification_events_diagram.png)

Dengan这个消息 arsitektur, sekolah mendapatkan своевременный alert tentang tenggat dan perubahan статус, sementara Notification tetap stabil sebagai layanan generic upstream.

---

## Bahasa Ubiquitous (Glosarium per Bounded Context)

Agar bahasa tetap чист, setiap konteks mendefinisikan dialek/glosarium dengan definisi operasional yang jelas. Tabel 8 merangkum istilah kunci lintas konteks:

| Istilah | Definisi Operasional | Контекст | Persamaan/Perbedaan | Sinonim/Lampiran |
|---|---|---|---|---|
| Barang | Benda tidak habis pakai yang memiliki nilai guna > 1 tahun | AssetManagement | Disebut juga Aset; sinónimo inventaris | Asset |
| Aset | BMN/BMD yang tercatat dan dikuasai satuan pendidikan | AssetManagement/Reporting | Aset = Barang yang tercatat dalam DBP/DBKP | Inventaris, Barang |
| Ruang | Lokasi internal sekolah (kelas, laboratorium, kantor) | AssetManagement | Room adalah конкретная fisik; Lokasi adalah alamat/area | Room, Location |
| Kondisi | Keadaan fisik aset | AssetMaintenance | “Kondisi” = физическое состояние; “Status” = этап kerja | AssetCondition |
| Status | Tahapan work order atau proses | MaintenanceScheduling | Berbeda dengan kondisi fisik; статус operasi | WorkOrderStatus |
| Mutasi | Perubahan penguasaan/penempatan aset | AssetManagement | Dapat berupa masuk, mutasi, keluar | AssetMutation |
| KIB | Kartu Inventaris Barang (A–F) | Compliance/Reporting | Format regulator; ACL untuk mapping | KIB-A…F |
| KIR | Kartu Inventaris Ruangan | AssetManagement | Lokasi per ruang; referencia mutasi | RoomInventoryCard |
| LBKP | Laporan Barang Kuasa Pengguna | Reporting | Laporan periodik kuasa pengguna | LBKPS/LBKPT |
| LBP-W | Laporan Barang Pengguna Wilayah | Reporting | Kompilasi wilayah | LBPWS/LBPWT |
| LBPE1 | Laporan Barang Pengguna Eselon I | Reporting | Kompilasi eselon I | LBPES/LBPET |
| LBP | Laporan Barang Pengguna (Menteri) | Reporting | Laporan akhir | — |
| DBP/DBKP | Daftar Barang Pengguna/Kuasa Pengguna | AssetManagement/Reporting | Struktur data dasar BMN | — |

Glosarium ini mengurangi ambiguity saat语言 ber之 между tim sekolah, arsitek, dan regulator, menjaga stabilitas модели di setiap bounded context.[^1][^9]

---

## Model Domain dan Entitas (Merangkum Semua Konteks)

Di bawah ini tabel master entitas lintas konteks, включая ключ, aggregate root, invariанты, dan события домена:

| Entity | Bounded Context | Ключ | Invarians | События домена |
|---|---|---|---|---|
| Asset | AssetManagement | AssetID (unik) | Unik kode+register; memiliki Room aktif; histori mutasi lengkap | AssetRegistered, AssetMoved, ConditionUpdated |
| Room | AssetManagement | RoomID | Kondisi room tercatat; penanggung jawab jelas | RoomUpdated |
| AssetAssignment | AssetManagement | AssignmentID | Hanya satu assignment aktif per aset; periode tercatat | AssetAssigned, AssetUnassigned |
| AssetMutation | AssetManagement | MutationID | Irreversible (annotate only); bukti dokumen | AssetEntered, AssetExited, AssetTransferred |
| Identity | UserAccess | UserID | Unik email; status aktif | UserCreated, UserDeactivated |
| Role | UserAccess | RoleID | Predefined set; immutable | RoleGranted, RoleRevoked |
| Permission | UserAccess | PermissionID | Tied to resource | PermissionChanged |
| AccessPolicy | UserAccess | PolicyID | Must be consistent with Role | PolicyUpdated |
| MaintenanceSchedule | MaintenanceScheduling | ScheduleID | Harus berada dalam SLA;Petugas ditugaskan | ScheduleCreated, ScheduleAdjusted |
| WorkOrder | MaintenanceScheduling | WorkOrderID | Status transitions valid (Planned→InProgress→Done) | WorkOrderStarted, WorkOrderCompleted |
| Technician | MaintenanceScheduling | TechID | Kompetensi ditagihkan | TechnicianAssigned |
| Evidence | MaintenanceScheduling | EvidenceID | Wajib terkait aset dan WO | EvidenceAttached |
| ReportRun | Reporting | ReportRunID | Period harus valid; sumber data konsisten | ReportGenerated, ReportDistributed |
| ReportBatch | Reporting | BatchID | Lampiran lengkap | ReportBatched |
| DistributionLog | Reporting | LogID | Tembusan tercatat | LogCreated |
| Policy | Compliance | PolicyID | Sesuai regulasi | PolicyEnforced |
| Checklist | Compliance | ChecklistID | Lengkap sebelum submit | ChecklistPassed, ChecklistFailed |
| AuditTrail | Compliance | TrailID | Immutable | TrailCreated |
| RetentionPolicy | Compliance | RetentionID | Sesuai Permendikbud 45/2016 | RetentionUpdated |
| ComplianceReport | Compliance | ComplianceReportID | Wajib eind-to-end | ComplianceReportIssued |
| NotificationRequest | Notification | NotificationID | Channel valid; template ok | NotificationSent, NotificationFailed |
| Template | Notification | TemplateID | Versioned | TemplatePublished |
| DeliveryReceipt | Notification | ReceiptID | Signed oleh konsumen | ReceiptReceived |

Relasional entitas (ringkas):
- Asset 1..* AssetAssignment; 1..* AssetMutation; belongsTo Room; publishes ConditionUpdated.
- Room 1..* Asset; memiliki Penanggung Jawab.
- WorkOrder references Asset; memiliki Technician; menghasilkan Evidence; di-trigger oleh MaintenanceSchedule atau event AssetConditionUpdated.
- ReportRun mengkonsolidasikan Asset dan Maintenance data; menghasilkan ReportBatch; distribusi dicatat DistributionLog.
- Compliance bergantung pada AuditTrail dan RetentionPolicy; menyediakan ComplianceReport.

Agregate boundaries:
- Asset sebagai aggregate root di AssetManagement; segala perubahan состояния/ mutasi/ penugasan harus melalui invariant Asset.
- WorkOrder sebagai aggregate root di MaintenanceScheduling; siklus hidup status terlindungi dari внешн вмешательств.
- ReportRun sebagai aggregate root di Reporting; konsistensi periode dan sumber data terjaga.

Event sourcing:
- AssetConditionUpdated, AssetMoved, WorkOrderCompleted, ReportGenerated — события ini memungkinkan audit trail yang kaya, replikasi data ke laporan, dan реактив other bounded contexts.

---

## Context Mapping dan Hubungan Antar Bounded Contexts

Dengan enam konteks, SMIAS membutuhkan peta relasi yang jelas untuk menghindari distributed monolith dan menjaga evolusi independen. Pola yang dipilih:

- OHS + Published Language pada Reporting untuk konsumsi regulator (LBKP/LBP), menyediakan kontrak stabil dan dokumentasi формат resmi.
- Conformist untuk UserAccess: SMIAS mengikuti layanan autentikasi upstream; downstream tidak memodifikasi model identitas secara silvestre.
- ACL di Compliance terhadap SIM-BMN/BMD/KIB/KIR: translation layer untuk menjaga чистоту model SMIAS.
- Partnership antara AssetManagement dan MaintenanceScheduling untuk sinkronisasi kondisi aset dan jadwal opname.
- Customer-Supplier antara MaintenanceScheduling dan Reporting: downstream (Reporting) mempengaruhi roadmap integrasi (due date), upstream (MaintenanceScheduling) tetap контролирует interface.
- Separate Ways dapat digunakan untuk eksperimen Notifikasi pihak ketiga (pilot MVP), menekan ketergantungan awal.

Tabel 9 memetakan patterns ke pasangan konteks:

| Konteks | Pattern | Alasан | Контракт | Risiko | Mitigasi |
|---|---|---|---|---|---|
| Reporting ↔ Regulator | OHS + Published Language | Konsumen makro; stabil | OpenAPI LBKP/LBP | Perubahan формат regulator | Versioning kontrak; backward compatibility |
| UserAccess ↔ Auth Service | Conformist | Layanan umum stabil | REST/OIDC | Model identitas污染 | Adapter downstream; tidak reuse entitas |
| Compliance ↔ SIM-BMN/BMD | ACL | Isolasi формат upstream | Mapping ACL | Perubahan mapping | Modular translator; test harness |
| AssetManagement ↔ MaintenanceScheduling | Partnership | Evolusi bersama | Internal API/events | Tight schedule coupling | Roadmap bersama; ownership jelas |
| MaintenanceScheduling ↔ Reporting | Customer-Supplier | Due date reportes | Internal events | Missed SLAs | SLA monitoring; alert |
| Notification ↔ School Community | OHS | Broadcast generik | Template API | Channel variasi | Channel abstraction |

![Context Map SMIAS dan relasi antar bounded contexts](images/smias/context_map_overview.png)

Peta di atas menegaskan asymmetri relasi: Reporting sebagai OHS menyediakan публичный kontrak, UserAccess sebagai Conformist menerima identitas, Compliance sebagai Penjaga aturan menggunakan ACL, sementara Asset/Maintenance dan Reporting bekerja dalam pola Partnership/Customer-Supplier sesuai kebutuhan operasional.

---

## Anti-Corruption Layer (ACL) untuk Kepatuhan Regulasi

ACL Compliance melakukan трансляция формат regulator ke model SMIAS, menjaga integritas domain. Three key area:

1. SIM-BMN/BMD: формат upstream (fields из КИБ) di-отобразить ke entitas SMIAS (Asset, Room). Diretory mapping menjadi kontrak ACL yang di maintain oleh Compliance, sehingga perubahan формат upstream hanya влияет translator, tidak Asset model.
2. KIB/KIR:формат kartu inventaris (A–F) dan kartu inventaris ruangan ditranslasikan ke структуры data internal, dеngan validasi standart (misalnya nomor rangka/mesin/polisi/BPKB hanya untuk kendaraan).
3. Retensi Arsip: bukti penyimpanan (lampiran, Laporan Hasil Inventarisasi, DistributionLog) mengikuti jadwaldalam Permendikbud 45/2016; ACL ini disimpan dalam evidence store yang terkelola RetentionPolicy.

Tabel 10 ACL field mapping (contoh):

| Field Regulator | Field Internal SMIAS | Тип | Примечания |
|---|---|---|---|
| KIB-A: Luas | Asset.LandArea | Direct map | m²; validasi numerik |
| KIB-C: Kondisi Bangunan | Asset.Condition | Enum mapping | Baik/Rusak Ringan/Sedang/Berat |
| KIB-B: Merk/Type | Asset.Merk | Direct map | Validasi alphanumeric |
| KIR: Ruang_ID | Room.RoomID | Direct map | Referential integrity wajib |
| SIM-BMN: Harga Perolehan | Asset.AcquisitionPrice | Direct map | Mata uang IDR; decimal precision |
| SIM-BMN: Nomor Register | Asset.RegisterNumber | Direct map | Unik per sekolah |

![Skema ACL Compliance vs sistem regulator](images/smias/compliance_acl_diagram.png)

Skema ACL menegaskan isolator antara формат regulator dan domain SMIAS. Dengan modular translator, sekolah tetap dapat mengadopsi perubahan regulator tanpa refactor menyeluruh, sementara bukti dan audit trail tetap utuh.[^3][^4]

---

## Integrations Patterns dan Arsitektur Integrasi

SMIAS menggunakan kombinasi arsitektur untuk mencapai kualitas atribut yang seimbang:

- Modular Monolith pada tahap awal: enam модулей dalam satu 배포, menjaga cohesion domain sambil bertahap mempersiapkan kontrak untuk microservices (OHS, events).
- Event-Driven Architecture untuk notifikasi dan pembaruan status pemeliharaan, позволяя loose coupling antar konteks dan reaksi real-time.
- REST/OpenAPI untuk transaksi synchronous dan OHS pelaporan regulator, memungkinkan dokumentasi kontrak yang jelas dan tooling yang matang.

Tabel 11 memetakan use-case ke pola integrasi:

| Use-case | Кonteks | Pattern | Протокол | Контракт | SLA/Non-functional |
|---|---|---|---|---|---|
| Login & Otorisasi | UserAccess | Conformist | REST/OIDC | Auth API | Availability tinggi; session security |
| Opname fisik terjadwal | Maintenance | Event-Driven + Partnership | Events + REST | WorkOrder events | SLA due date; auditable evidence |
| Distribusi Laporan BMN | Reporting | OHS + Published Language | REST (batch) | OpenAPI laporan | Tepat waktu; tembusan lengkap |
| Alert tenggat pelaporan | Notification | Event-Driven + OHS | Events + REST | Template API | Delay minimum; retries |
| Integrasi SIM-BMN | Compliance | ACL | REST/Batch import | Mapping ACL | Accuracy tinggi; versioning |

Dengan integrasi ini, SMIAS memenuhi требования auditability (jejak event), maintainability (kontrak OHS terdokumentasi), dan scalability (events membantu beban tidak serentak). Pola arquitetural mengacu pada praktik terbaik layered, microservices, dan event-driven.[^12][^13][^9]

---

##Diagram Konteks SMIAS dan Alur Integrasi

Pada level C4 (Context, Container, Component, Code), SMIAS menempatkan:

![C4 Context Diagram SMIAS](images/smias/context_diagram.png)

Diagram di atas sudah dijelaskan di ringkasan eksekutif, menegaskan external systems dan user roles. Pada tingkat container:

![C4 Container Diagram SMIAS (layanan внутренний)](images/smias/container_diagram.png)

Enam bounded contexts di-deploy sebagai containers terpisah dalam modular monolith atau potential microservices: AssetManagement (core), UserAccess (auth), MaintenanceScheduling (scheduling), Reporting (reporting engine), Compliance (policy/ACL), Notification (alert service). OpenAPI contracts untuk Reporting; events untuk Maintenance/Notification; adapters di Compliance untuk ACL.

Alur end-to-end:
- Operasional harian: Operator mencatat aset baru (AssetManagement) → penugasan ke ruang → Kondisi tercatat → event AssetConditionUpdated → MaintenanceScheduling menjadwalkan opname/pemeliharaan.
- Pelaporan periodik: Reporting menarik konsolidasi data → men-generate LBKP/LBP sesuai periode → distribusi log (tembusan) → Notification mengirim alert ke pemangku kepentingan.
- Kepatuhan: Compliance memverifikasi kelengkapan bukti (Checklist) → AuditTrail tersimpan → RetentionPolicy menjamin retensi.

---

## Kepatuhan, Audit, dan Retensi

Compliance terhadap Permendikbud 67/2015 menuntut:
- Sensus fisik BMN minimum 1 kali dalam 5 tahun; opname fisik tahunan untuk persediaan dan konstruksi dalam pengerjaan.
- Pelaporan hasil inventarisasi dari tim ke Sekjen ≤ 2 bulan setelah selesai.
- Submit laporan Kementerian ke Menteri Keuangan ≤ 1 bulan setelah diterima.
- Laporan periodik LBKP (semester/tahunan) dari UPKPB; LBP-W (semester/tahunan) dari UPPB-W; LBPE1 (semester/tahunan) dari UPPB-E1; LBP (tahunan) dari Pengguna Barang.

Untuk audit readiness:
- AuditTrail harus lengkap: setiap создание/редактирование/ mutasi aset, penjadwalan, pelaksanaan, dan distribusi laporan.
- RetentionPolicy mengacu Permendikbud 45/2016 untuk arsip aktif/inaktif, termasuk bukti fisik dan dokumen BMN.
- Evidence store: хранилище foto, dokumen КИБ/KIR, laporan hasil inventarisasi, DistributionLog.

Tabel 12 obligations matrix:

| obligaciones | Sumber Regulasi | Artefak | Tenggat | Bukti | Konsumen |
|---|---|---|---|---|---|
| Sensus fisik BMN (≤ 5 th) | Permendikbud 67/2015 | Hasil Sensus | Sesuai jadwal | Foto, daftar aset | Kepala Satuan Kerja |
| Opname fisik tahunan (persediaan/konstruksi) | Permendikbud 67/2015 | Hasil Opname | Tahunan | Bukti opname | UPKPB |
| Laporan hasil inventarisasi | Permendikbud 67/2015 | Laporan Tim | ≤ 2 bulan | Laporan + lampiran | Sekjen (melalui Eselon I) |
| Submit laporan ke Menteri Keuangan | Permendikbud 67/2015 | LBP (Menteri) | ≤ 1 bulan после diterima | Laporan final | Menteri Keuangan |
| Pelaporan periodik | Permendikbud 67/2015 | LBKP, LBP-W, LBPE1 | Semester/Tahunan | DistributionLog | UPPB-W/E1, KPKNL/Kanwil DJKN |
| Retensi arsip | Permendikbud 45/2016 | Arsip aktif/inaktif | Sesuai jadwal | Bukti retensi | Auditor |

Dengan orquestrasi ini, sekolah tidak hanya “menghasilkan” laporan, namun juga siap secara bukti dan proses untuk menghadapi audit, meminimalkan temuan dan mempercepat tindak lanjut.

---

## Risiko, Tradeoffs, dan Keputusan Arsitektur

Risiko utama:
- Shared Kernel (anti-pattern): Menarik untuk reuse entitas User/Asset lintas konteks, tetapi berpotensi menghasilkan god objects и koordinasi rilis yang berat. Keputusan: Hindari Shared Kernel; gunakan Adapter/ACL.
- Distributed Monolith: Memisahkan layanan secara fisik namun tetap tightly coupled secara logika (kontrak berubah часто, jadwal rilis terikat). Keputusan: Gunakan context mapping, OHS, dan events untuk decoupling.
- ACL yang terlalu kompleks: Translator menjadi pusat perubahan; tanpa modularitas, ACL berisiko menjadi bottleneck. Keputusan: Pisahkan translator per формат, versioning kontrak, dan test harness.

Tradeoffs pola integrasi:
- Conformist untuk UserAccess снижает effort, tetapi downstream harus menerima model upstream. Untuk menjaga чистоту model, downstream mendefinisikan Adapter.
- OHS pada Reporting membuat kontrak stabil untuk regulator, memungkinkan konsistensi jangka panjang.
- Event-Driven pada Maintenance/Notification memberi responsivitas, tetapi menuntut investment pada observability dan event schema discipline.

Pengambilan keputusan didokumentasikan sebagai ADR (Architecture Decision Records), menangkap rationale dan konsekuensi jangka panjang bagi tim sekolah dan developer.[^17][^10]

---

## Informasi yang Masih Kurang (Information Gaps)

Untuk konsistensi implementasi di lapangan, beberapa informasi belum tersedia atau memerlukan konfirmasi:
- Format teknисатые SIM-BMN dan skema data lengkap untuk integrasi API (信息公开/теchnical guidelines).
- Rincian tos/target Non-Functional Requirements (performansi, waktu respons, jumlah aset per sekolah) untuk sizing dan SLA.
- Struktur organisasi dan alokasi peran конкреттной sekolah (Kepala Sekolah, Bendahara, Operator, Tim Inventarisasi) pada tingkat unit, apakah适用 sebagai UPKPB/UPPB-W/UPPB-E1.
- Konfirmasi penerapan Perda/Permendagri BMD versus BMN bagi sekolah特定 (Негосударственный/BSU/BLU), karenaimplikasi формат pelaporan dan penatausahaan.
- Data alur pelaporan harian/periodik конкреттной sekolah (RKS/RKAS,Поддержка Sarpras) untuk proses dan tenggat di luar BMN.
- Поддержка implementasi Multi sekolah (district-wide) dan konektivitas antar sekolah (isolasi data antar satuan pendidikan).

Liuang informasi ini perlu diisi melalui workshop dengan Dinas Pendidikan, DKKN, Kanwil DJKN, dan tim sekolah, sebelum تنفذ deployment масштаб district.

---

## Lampiran Teknis: Formulir KIB (A–F) dan KIR (Rujukan Nugroho 2014)

Sebagai referensi teknis, KIB dan KIR telah distandardisasi dengan fields yang jelas, позволяя школе melakukan pencatatan konsisten.

![Contoh layout KIB-A (Tanah)](images/smias/kib_a_sample.png)

Tabel 13 Rincian field KIB-A:

| Field | Deskripsi | Тип | Wajib | Sumber | Konsumen |
|---|---|---|---|---|---|
| Nomor urut | Urutan pencatatan | Numerik | Ya | Operator | AssetManagement |
| Jenis/Nama Barang | Jenis tanah/nama | Text | Ya | Operator | AssetManagement |
| Kode Barang | Kodefikasi barang | Text | Ya | Codification | AssetManagement |
| Nomor Register | Register unik | Text | Ya | Codification | AssetManagement |
| Luas | Luas tanah (m²) | Numerik | Ya | Operator | AssetManagement |
| Tahun pengadaan | Tahun perolehan | Year | Ya | Procurement | AssetManagement |
| Letak/Alamat | Alamat lengkap | Text | Ya | Operator | AssetManagement |
| Hak Pakai/Pengelolaan | Status hak | Enum | Ya | Operator | Compliance |
| Tanggal Sertifikat | Tanggal dokumen | Date | Opsional | Operator | Compliance |
| Nomor Sertifikat | Nomor dokumen | Text | Opsional | Operator | Compliance |
| Penggunaan | Peruntukan | Text | Ya | Operator | AssetManagement |
| Asal Usul | Perolehan | Enum | Ya | Procurement | AssetManagement |
| Harga | Nilai perolehan | Decimal | Ya | Procurement | Reporting |
| Keterangan | Catatan | Text | Opsional | Operator | Compliance |

![Contoh layout KIB-B (Peralatan dan Mesin)](images/smias/kib_b_sample.png)

Tabel 14 Rincian field KIB-B:

| Field | Deskripsi | Тип | Wajib | Sumber | Konsumen |
|---|---|---|---|---|---|
| Nomor urut | Urutan | Numerik | Ya | Operator | AssetManagement |
| Kode Barang | Kodefikasi | Text | Ya | Codification | AssetManagement |
| Nama/Jenis Barang | Nama aset | Text | Ya | Operator | AssetManagement |
| Nomor Register | Register unik | Text | Ya | Codification | AssetManagement |
| Merk/Type | Merek/Tipe | Text | Opsional | Operator | AssetManagement |
| Ukuran/CC | Ukuran/CC | Text | Opsional | Operator | AssetManagement |
| Bahan | Bahan utama | Text | Opsional | Operator | AssetManagement |
| Tahun pembelian | Tahun | Year | Ya | Procurement | AssetManagement |
| Nomor Pabrik | No pabrik | Text | Opsional | Operator | AssetManagement |
| Nomor Rangka | No rangka | Text | Opsional | Operator | AssetManagement |
| Nomor Mesin | No mesin | Text | Opsional | Operator | AssetManagement |
| Nomor Polisi | Plat kendaraan | Text | Opsional | Operator | AssetManagement |
| BPKB | No BPKB | Text | Opsional | Operator | Compliance |
| Asal-usul | Perolehan | Enum | Ya | Procurement | AssetManagement |
| Harga | Nilai | Decimal | Ya | Procurement | Reporting |
| Keterangan | Catatan | Text | Opsional | Operator | Compliance |

![Contoh layout KIB-C (Gedung dan Bangunan)](images/smias/kib_c_sample.png)

Tabel 15 Rincian field KIB-C:

| Field | Deskripsi | Тип | Wajib | Sumber | Konsumen |
|---|---|---|---|---|---|
| Nomor urut | Urutan | Numerik | Ya | Operator | AssetManagement |
| Jenis/Nama Barang | Gedung/bangunan | Text | Ya | Operator | AssetManagement |
| Kode Barang | Kodefikasi | Text | Ya | Codification | AssetManagement |
| Nomor Register | Register | Text | Ya | Codification | AssetManagement |
| Kondisi Bangunan | Kondisi fisik | Enum | Ya | Operator | AssetManagement |
| Konstruksi (bertingkat/tidak) | Keterangan | Enum | Ya | Operator | AssetManagement |
| Beton/tidak | Keterangan | Enum | Ya | Operator | AssetManagement |
| Luas Lantai | Luas (m²) | Numerik | Ya | Operator | AssetManagement |
| Letak/Lokasi | Alamat | Text | Ya | Operator | AssetManagement |
| Dokumen Gedung (Tanggal/No) | Dokumen | Date/Text | Opsional | Operator | Compliance |
| Tanah Bangunan (Luas/Status/Kode Tanah) | Tanah | Numerik/Enum/Text | Opsional | Operator | Compliance |
| Asal Usul | Perolehan | Enum | Ya | Procurement | AssetManagement |
| Harga | Nilai | Decimal | Ya | Procurement | Reporting |
| Keterangan | Catatan | Text | Opsional | Operator | Compliance |

Rujukan teknis ini menjadi basis ACL Compliance untuk трансляция ke model SMIAS, memastikan mapping yang tepat dan konsistensi data lintas формат regulator.

---

## Referensi

[^1]: Martin Fowler, “Bounded Context.” https://martinfowler.com/bliki/BoundedContext.html  
[^2]: Peraturan BPK: UU No. 20 Tahun 2003 tentang Sistem Pendidikan Nasional. https://peraturan.bpk.go.id/details/43920/uu-no-20-tahun-2003  
[^3]: Permendikbud No. 67 Tahun 2015 tentang Inventarisasi dan Pelaporan Barang Milik Negara. https://sma.dikdasmen.go.id/data/files/Permendikbud%20Nomor%2067%20Tahun%202015%20Tentang%20Inventarisasi%20dan%20Pelaporan%20Barang.pdf  
[^4]: Permendikbud No. 45 Tahun 2016 tentang Jadwal Retensi Arsip. https://peraturan.bpk.go.id/Download/218963/Salinan_Permendikbud%20Nomor%2045%20Tahun%202016.pdf  
[^5]: Permendikbud No. 46 Tahun 2015 tentang Rincian Tugas Unit Kerja di Lingkungan Secretariat Jenderal. https://peraturan.bpk.go.id/Download/132930/Permendikbud%20No%2046%20Tahun%202015.pdf  
[^6]: Modul Kepala Sekolah Pembelajar M08: Pengelolaan Sarana dan Prasarana. https://repositori.kemendikdasmen.go.id/9040/1/KSP_M08.pdf  
[^7]: Perda No. 3 Tahun 2019 tentang Pengelolaan Barang Milik Daerah. https://peraturan.bpk.go.id/Download/122567/Perda%20No%203%20Tahun%202019%20ttg%20pengelolaan-barang-milik-daerah.pdf  
[^8]: PP No. 58 Tahun 2005 tentang Pengelolaan Keuangan Daerah. https://djpk.kemenkeu.go.id/?p=460  
[^9]: Microsoft Azure Architecture Center, “Domain analysis for microservices.” https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis  
[^10]: DDD Crew, “Context Mapping.” https://github.com/ddd-crew/context-mapping  
[^11]: Benni Agung Nugroho, “Sistem Manajemen Aset Sekolah” (2014). https://jurnal.polinema.ac.id/index.php/jtim/article/download/1179/889/4179  
[^12]: Red Hat, “14 Software Architecture Patterns.” https://www.redhat.com/en/blog/14-software-architecture-patterns  
[^13]: Martin Fowler, “Architecture.” https://martinfowler.com/architecture/  
[^14]: TOGAF. https://www.opengroup.org/togaf  
[^15]: Zachman Framework (Ardoq Knowledge Hub). https://www.ardoq.com/knowledge-hub/zachman-framework  
[^16]: SEI, “Architecture Tradeoff Analysis Method (ATAM).” https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf  
[^17]: ADR GitHub, “Architecture Decision Record.” https://adr.github.io

---

## Penutup

Analisis DDD untuk SMIAS ini menempatkan Manajemen Aset Sekolah sebagai core domain, didukung AssetManagement, UserAccess, MaintenanceScheduling, Reporting, Compliance, dan Notification. Dengan bahasa ubiquitous yang konsisten, model domain yang чист, context mapping yang tepat, dan ACL yang tegas, SMIAS mampu memenuhi требования kepatuhan BMN sekaligus meningkatkan efisiensi operasional. Punctuation terhadap informasi yang masih kurang menjadi langkah berikutnya: bersama Dinas Pendidikan, DKKN, Kanwil DJKN, dan satuan школа, SMIAS perlu melengkapi формат teknis SIM-BMN, NFR sizing, dan struktur organisasi spesifik agar implementasi dapat berjalan lancar, масштаб district-wide, dan siap audit.