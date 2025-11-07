# Blueprint Laporan: Kepatuhan Regulasi Sektor Pendidikan Indonesia 2025 untuk Sistem Manajemen Aset Sekolah

## Ringkasan Eksekutif

Sistem manajemen aset sekolah pada 2025 beroperasi di persilangan empatKerangka regulasi inti: perlindungan data pribadi (Undang-Undang No. 27 Tahun 2022 tentang Pelindungan Data Pribadi/UU PDP), tata kelola pelaporan keuangan secara gouvernemental (GASB 34), petunjuk teknis pengelolaan dana Bantuan Operasional Satuan Pendidikan (Permendikdasmen No. 8/2025), dan Ketentuan ministreI keuangan terkait penyaluran dan pelaporan (PMK 22/2025). UU PDP memandatkan dasar hukum pemrosesan, hak subjek data, dan jaminan kerahasiaan; GASB 34 menuntut model laporan pemerintah-wide berbasis akrual dan fund accounting untuk entitas pendidikan; Permendikdasmen 8/2025 menegaskan kewajiban realisasi data melalui Aplikasi Dapodik (data cutting-off 31 Agustus) sebagai syarat sah penerima BOSP; sementara PMK 22/2025 membakukan mekanisme penyaluran dan pelaporan tunjangan guru triwulanan dengan kewajiban aplikasi, data supplier, pemotongan pajak dan jaminan kesehatan, serta verifikasi副部长级 anggaran. Implikasi praktis bagi sistem manajemen aset sekolah meliputi: integrasi identifier resmi (NPSN/NISN), audit trail end-to-end, kontrol akses berbasis peran (RBAC), konservasi bukti pelaporan triwulan, serta dokumentasi kebijakan Data Protection Impact Assessment (DPIA) dan Records of Processing Activities (ROPA) sesuai UU PDP[^1][^2][^3].

Kebijakan BOS 2025 menuntut implementasi yang nyata dalam modul sistem: seharusnya memetakan alur dari syarat kelayakan (NPSN terdata di Dapodik, rekonsiliasi data per 31 Agustus), Governance honor dengan batasan 20–40%, dan penyajian indikator alokasi madrasah Rp4 triliun—yang pada saat ini masih membutuhkan konfirmasi lintas fontes resmi mengenai basis perhitungannya. Karena juknis BOSP 2025 secara eksplisit mengaitkan besaran alokasi PAUD pada jumlah peserta didik ber-NISN, sistem harus memastikan integritasdata Dapodik dan ketepatan waktu pemutakhiran[^2][^10][^11][^15].

Nilai strategis bagi sekolah/administrasi daerah adalah peningkatan akuntabilitas dan transparansi pengelolaan aset serta dana BOS melalui jejak digital yang lengkap, perdaganforder taat lintas sistem (Dapodik, RKAS, BOSP Salur), serta keselarasan periodisasi pelaporan triwulan dengan kebutuhan audit (PMK 22/2025). Laporan ini memetakan seluruh regulasi menjadi spesifikasi teknis, kontrol, dan jadwal implementasi yang dapat langsung diturunkan menjadi arsitektur sistem, kebijakan operasional, dan desain proses audit internal sekolah.

## Metodologi dan Ruang Lingkup

Analisis ini mensintesis: (i) UU PDP No. 27/2022 sebagai payung hukum pelindungan data pribadi[^1]; (ii) Permendikdasmen No. 8/2025 mengenai Petunjuk Teknis Pengelolaan Dana BOSP yang mewajibkan penggunaan Dapodik dan identitas satuan/peserta didik[^2]; (iii) KMK/PMK No. 22/2025 yang menetapkan tata cara penyaluran dan pelaporan tunjangan guru, termasuk jadwal triwulan dan struktur laporan tahunan[^3]; serta (iv) ringkasan eksekutif GASB 34 yang menjadi rujukan global model pelaporan gouvernemental untuk adaptasi lokal[^4]. Pendekatan verifikasi adalah cross-referencing antar dokumen resmi dan panduan operasional yang released oleh kementerian terkait.

Batasan исследования: beberapa ketentuan teknis spesifik—misalnya batasan honor 20–40% dan alokasi Rp4 triliun untuk madrasah—tidak seluruhnya tercantum dalam juknis BOSP 2025 yang tersedia di konteks; oleh karena itu,{item-item} tersebut dicantumkan sebagai informasi yang membutuhkan konfirmasi pada sumber peraturanfinal atau SE terkait.Standar teknis perangkat keras, konektivitas, dan fingerprinting asset tidak diatur eksplisit dalam dokumen program BOSP; implementasi sistem kemudian mengacu pada praktik Governanceserta kontrol internal yang memadai.

## Kerangka Regulasi 2025 dan Implikasi Sistem

UU PDP mengatur asas, hak subjek data, dan kewajiban pengendali/prosesor data. Prinsip confidentiality, legal certainty, dan accountability membawa konsekuensi desain sistem:-basis pemrosesan yang terdokumentasi,jejak audit, kebijakan retensi/pemusnahan, serta mekanisme akses/koreksi oleh subjek data. GASB 34 menuntut pelaporan pemerintah-wide berbasis akrual, fund accounting, dan pengungkapan aset infrastruktur—relevan untuk neraca aset tetap sekolah, depresiasi, dan pelimpahan data ke laporan keuangan pemerintah. Permendikdasmen 8/2025 menegaskan kewajiban data sekolah melalui Dapodik (NPSN, NISN, cutting-off 31 Agustus) sebagai prasyarat alokasi; konteks ini memaksa sistem manajemen asetsekolah untuk mengikat identitas aset dengan identitas satuan pendidikan dan peserta didik pada used cases tertentu (misalnya peruntukan aset pembelajaran berbasis NISN). PMK 22/2025 menuntut periodisasi triwulan, struktur supplier data guru, serta aplikasi ministerial sebagai media operasional penyaluran—mengharuskan sistem memiliki modul pelaporan tunjangan, retur, danverifikasi APHG.

Untuk memperjelas lintas regulasi, matriks berikut merangkum implikasi desain:

| Regulasi | topiK | exigências | Modul Sistem | Kontrol/KPI |
|---|---|---|---|---|
| UU PDP | Privasi data | Dasar pemrosesan; hak akses/koreksi/hapus; retensi; DPIA/ROPA | Privacy & Governance; Security | Kebijakan retensi; SLA akses subjek; Audit trail akses[^1] |
| GASB 34 | Pelaporan keuangan | Government-wide accrual; fund accounting; infrastruktur aset | General Ledger; Fixed Assets; Reporting | Neraca aset; depresiasi; penjabaran fund[^4] |
| Permendikdasmen 8/2025 | BOSP/Dapodik | NPSN, NISN; cut-off 31 Agustus; RKAS | Master Data; Dapodik Sync | Sinkronisasi terjadwal; validasi identitas; bukti cut-off[^2] |
| PMK 22/2025 | Penyaluran TPG | Triwulan; supplier data; aplikasi; pajak & kesehatan | Disbursement & Reporting | Laporan triwulan; retur; keterlacakan bukti pembayaran[^3] |

## UU PDP No. 27/2022: Kepatuhan Privasi Data untuk Sistem Aset Sekolah

UU PDP mengkategorikan data pribadi menjadi spesifik (kesehatan, biometrik, genetika, catatan kejahatan, data anak, data keuangan pribadi) dan umum (identitas dasar seperti nama, jenis kelamin, kewarganegaraan, agama, status perkawinan, serta data kombinasi untuk identifikasi). Data peserta didik (misalnya NISN) dan data tenaga kependidikan termasuk data pribadi yang harus diproses secara sah, terbatas tujuan, dan dijamin kerahasiaannya. Hak subjek mencakup akses dan salinan, perbaikan, penghapusan/pemusnahan, penarikan persetujuan, serta keberatan atas keputusan berbasisautomated processing/profiling. Kewajiban pengendali/prosesor meliputi legal basis pemrosesan, proteksi dari pihak tidak berhak/pemrosesan tidak sah, dan pertanggungjawaban seimbang antar pihak[^1].

Untuk sistem manajemen aset, relevansinya muncul pada modul user management (karyawan, petugas verifikasi), asset registers (data pribadi terkait penggunaan/pemeliharaan), dan audit logs (riwayat akses/pengubahan). Data anak dan data spesifik lain yang mungkin ada dalam konteks sekolah (misalnya data kesehatan dalam sistem becas atau program姓氏 khusus) memerlukan kontrol усиленний: enkripsi at-rest dan in-transit, segmentasi data sensitif, serta kebijakan retensi terpisah.

Untuk memetakan prinsip ke kontrol teknis, tabel berikut menggariskan carake:

| Prinsip UU PDP | Implikasi Sistem Aset Sekolah | Control | Bukti/Audit |
|---|---|---|---|
| Protection, Confidentiality | Lindungi data pribadi diDb, backup, log | Enkripsi AES-256; TLS; RBAC; masking | Laporan enkripsi; review izin akses[^1] |
| Legal Certainty | Dokumentasi dasar pemrosesan | Privasi kebijakan; consent management | Catatan persetujuan; ROPA |
| Accountability | Jejak perubahan/akses | Immutable audit log | Log tamper-evident |
| Balance, Public Interest | Akses untuk menjamin layanan publik | Policy-based access; dual control | Laporan verifikasi akses |
| Prudence | Mitigasi risiko kebocoran | Data minimization; DLP; backup terenkripsi | Hasil uji restore; DLP alerts |

Di luar kontrol teknis, sekolah perlu menyiapkan dokumentasi compliance: ROPA, DPIA, kebijakan retensi/pemusnahan, dan SOP respon terhadap permintaan subjek data (akses/koreksi/penghapusan). Mekanisme akses/w威胁子 data (Article 7) serta koreksi (Article 6) dapat diimplementasikan melalui portal identitas yang aman, dengan ticket workflow dan SLA penyelesaian.

## GASB 34: Persyaratan Pelaporan Keuangan (Adaptasi untuk Sekolah Indonesia)

GASB 34 menetapkan model pelaporan gouvernemental yang memadukan: (i) government-wide financial statements berbasis akrual untuk menyajikan posisi dan aktivitas pemerintah secara menyeluruh; dan (ii) fund financial statements berbasis modifikasi akrual/kas, yang memisahkan aktivitas menurut tujuan fiskal (fund accounting). Komponen kunci meliputi Management’s Discussion and Analysis (MD&A), pengungkapan aset infrastruktur, dan kewajiban secara material. Bagi sekolah, implikasi terhadap sistem manajemen aset adalah: registry aset tetap yang lengkap (termasuk infrastruktur pembelajaran), kebijakan kapitalisasi dan depresiasi yang konsisten, serta konsolidasi yang taat fund (misalnya BOS, BOP PAUD, BOP Kesetaraan) dalam laporan keuangan unit/layer yang relevan[^4].

Implementasi lokal mengharuskan pemetaan chart of accounts sekolah ke fund reporting dan정부-wide consolidation, serta penyiapan analyticallyad pre закрыт (misalnya laporan depresiasi per kelas aset, mutasi aset, dan penghapusan). Template ringkas di bawah ini memetakan komponen GASB 34 ke sistem:

| Komponen GASB 34 | Modul Sistem | Lapisan Pelaporan |
|---|---|---|
| Government-wide accrual | General Ledger; Consolidation | Neraca, Laporan Aktivitas Pemerintah-wide |
| Fund accounting | Fund Ledger; BOS modules | Laporan Keuangan per Fund (BOS/BOP) |
| MD&A | Reporting & Analytics | Narasi kinerja manajemen |
| Infrastructure assets | Fixed Assets; Depreciation | Pengungkapan aset, kondisi, dan depresiasi[^4] |

## Permendikdasmen No. 8/2025 (Juknis BOSP 2025) — Persyaratan Digitalisasi dan Pelacakan

Juknis BOSP 2025 menegaskan bahwa satuan pendidikan penerima BOSP harus memiliki NPSN terdata di Aplikasi Dapodik dan mengisi/memutakhirkan data secara daring sesuai kondisi riil paling lambat 31 Agustus tahun anggaran sebelumnya. Alokasi BOP PAUD Reguler dihitung berdasarkan satuan biaya per daerah dikalikan jumlah peserta didik yang memiliki NISN pada Dapodik tanggal 31 Agustus. Pengelolaan dana harus memenuhi prinsip fleksibel, efektif, efisien, akuntabel, dan transparan; RKAS menjadi dokumen perencanaan tahunan yang menjadi dasar operasional implementasi. Bagi sekolah, ini berarti sistem manajemen aset harus terhubung atau disinkronkan dengan Dapodik untuk menjaga konsistensi identitas, jumlah peserta didik, dan status penerimaan[^2][^10][^11].

Ringkasan persyaratan penerima BOSP per jenis dana diringkas berikut:

| Jenis Dana | Persyaratan Kunci | Dasar |
|---|---|---|
| BOP PAUD Reguler | NPSN di Dapodik; update paling lambat 31 Agustus; izin penyelenggaraan (bagi sekolah masyarakat); rekening satuan pendidikan; bukan sekolah kerja sama | Permendikdasmen 8/2025 Pasal 5[^2] |
| BOS Reguler | NPSN di Dapodik; update paling lambat 31 Agustus; izin penyelenggaraan (bagi sekolah masyarakat); rekening satuan; bukan sekolah kerja sama; bukan sekolah di bawah kementerian/lembaga lain | Permendikdasmen 8/2025 Pasal 8[^2] |
| BOP Kesetaraan Reguler | NPSN di Dapodik; update paling lambat 31 Agustus; izin penyelenggaraan (bagi sekolah masyarakat); rekening satuan; bukan sekolah kerja sama | Permendikdasmen 8/2025 Pasal 13[^2] |

Kewajiban Sinkronisasi Dapodik:

| Elemen | Field/Identitas | Aksi | Bukti |
|---|---|---|---|
| Satuan Pendidikan | NPSN | Validasi dan sinkronisasi | Tangkapan layar/aporan sinkron Dapodik |
| Peserta Didik | NISN | Validasi jumlah dan konsistensi | Daftar NISN per 31 Agustus |
| Izin Penyelenggaraan | Nomor izin | Verifikasi status | Rekam izin terdata di Dapodik |
| Rekening Satuan | Nama bank, nomor rekening | Rekonsiliasi | Konfirmasi rekening/unit keuangan |

Catatan informasi: beberapa hal spesifik (misalnya alokasi Rp4 triliun untuk madrasah dan batasan honor 20–40%) tidak tercantum sebagai ketentuan eksplisit dalam Juknis BOSP 2025 yang tersedia; sekolah/administrator harus merujuk pada dokumen kebijakanFinal dan SE terkait untuk kepastian hukum.

## PMK 22/2025 — Penyaluran & Pelaporan Dana Alokasi Khusu nonfisik Tunjangan Guru

PMK 22/2025 menetapkan penyaluran tunjangan guru Aparatur Sipil Negara Daerah (ASN Daerah) secara triwulanan dan laporan tahunan sebagai syarat penyaluran semester berikutnya. Penyaluran dilakukan langsung ke rekening guru dengan pengenaan pajak penghasilan Pasal 21, serta pemotongan iuran jaminan kesehatan melalui mekanisme Perhitungan Pihak Ketiga secara terpusat, dengan batas maksimum 1% dari dana tunjangan. Data supplier guru harus disampaikan oleh Kementerian Pendidikan kepada Kementerian Keuangan melalui surat dan aplikasi, memuat minimal NIK, NIP, NUPTK, nama, NPWP, status kepegawaian, pangkat/golongan, masa kerja, serta informasi rekening bank dan KPPN. Verifikasi nilai menyalurkan per provinsi/kabupaten/kota dilakukan oleh DJP; KPA BUN Transfer Khusus melakukan penyaluran melalui aplikasi yang disediakan DJPb dan/atau Kemendikdasmen[^3].

Jadwal triwulan dan prasyarat pelaporan diringkas sebagai berikut:

| Triwulan | Waktu Paling Dini | Prasyarat Laporan |
|---|---|---|
| I | Maret | Laporan tahun sebelumnya (minimum kondisi May untuk semester II) |
| II | Juni | Verifikasi/validasi laporan oleh Kemendikdasmen & DJP |
| III | September | Penyampaian bukti realisasi pembayaran |
| IV | November | Update perubahan data supplier via aplikasi[^3] |

Struktur data supplier guru minimum:

| Kelompok | Field Minimum |
|---|---|
| Identitas | NIK, NIP, NUPTK, nama, NPWP |
| Kepegawaian | Status kepegawaian, pangkat/golongan, masa kerja gol |
| Rekening | Nama pemilik rekening, nomor rekening, kode bank, nama bank, cabang |
| Lokasi/Organisasi | Nama satuan pendidikan, provinsi/kab/kota satuan tugas, wilayah provinces KPPN, kode KPPN |
| Keuangan daerah | NPWP bendahara OPD pendidikan[^3] |

Format tabel laporan tahunan (PMK 22/2025) yang wajib disiapkan daerah:

| Kolom | Deskripsi |
|---|---|
| Jenjang Pendidikan | TK, SD, SMP, SLB, SMA, SMK, Pengawas, Penilik, Pamong |
| Pembayaran per Triwulan | I, II, III, IV (Rp) |
| Carry Over | Saldo akun/จ่าย lanjut |
| Total | Jumlah pembayaran triwulan + carry over |
| Pengembalian | Dana yang dikembalikan |
| Kurang Bayar | Selisih kurang |
| Retur | Transaksi retur |
| Keterangan | Catatanops lainnya |
| Bukti Pembayaran | Lampiran yang disimpan sesuai ketentuan[^3] |

## PMK 67/2024 — Ketentuan Umum Pengelolaan Transfer ke Daerah (Lingkup Pendidikan)

PMK 67/2024 mengatur ketentuan umum transfer ke daerah (termasuk alokasi khusus nonfisik di bidang pendidikan). While the available context contains limited detail, sekolah dan daerah perlu memastikan mekanisme pengelolaan DAK nonfisik, pelaporan, danverifikasi alokasi sesuai kerangka umum PMK ini, serta menyelaraskannya dengan tata kelola BOSP/BOP yang ditetapkan oleh Kemendikdasmen[^13]. Prinsipnya, proses perencanaan, penganggaran, danverifikasi harus selaras lintas kementerian untuk menghindari Discrepancies antara realisasi anggaran pusat dan daerah.

## Standar Kepatuhan Teknologi Pendidikan 2025

Dalam ekosistem digital pendidikan, dua pilar utama muncul: perlindungan anak dan transformasi digital sekolah. peraturan mengenai perlindungan anak dalam sistem elektronik (yang berlaku 2025) menuntut langkah-langkah teknis seperti consent orang tua/wali, age-appropriate design, kontrol konten, serta penandaan khusus data anak. Meanwhile, rencana distribusi interactive flat panels (IFP) ke ratusan ribu sekolah mempertegas pentingnya integrasi perangkat digital ke proses belajar-mengajar—yang secara tidak langsung menuntut sistem manajemen aset untuk mencatat inventarisasi, pemeliharaan, dan daur hidup perangkat tersebut[^14][^17].

Standar akreditasi BAN-S/M juga relevan bagi kualitas proses pendidikan; aunque tidak secara eksplisit teknis IT, standar ini mendorong dokumentasi dan pengendalian mutu yang menyentuh tata kelola data akademik dan asetpendukung pembelajaran. Persyaratan aksesibilitas, keamanan, dan interoperabilitas perlu dirumuskan dalam kebijakan sekolah dan SOP sistem.

Pemetaan standar dan implikasi teknis:

| Standar/Kebijakan | Implikasi Teknis |
|---|---|
| Perlindungan anak di sistem elektronik | Consent ortu/wali; age gating; logging akses; encrypt data anak[^14] |
| Digitalisasi sekolah (IFP) | Inventarisasi perangkat; manutenção schedule; monitoring penggunaan[^17] |
| Akreditasi BAN-S/M | Dokumentasi proses; kontrol mutu; rekam jejak pelaporan |
| Aksesibilitas/Keamanan | UI sederhana; RBAC; audit trail; backup berkala |

## Localisasi Data & Transfer lintas Batas

Berdasarkan analisis 2025, terdapat требование akses otoritas Indonesia terhadap sistem dan data penyedia sistem elektronik untuk tujuan pengawasan dan penegakan hukum. meski UU PDP tidak memandatkan lokalisasi data secara absolute untuk data pribadi, konteks regulasi Indonesia menekankan bahwa transfer data ke luar negeri harus обеспечить perlindungan yang setara dengan standar domestic, además akses otoritas lokal harus tersedia atas sistem yang beroperasi di Indonesia[^5][^6]. Bagi sekolah danSolution vendors, архитектура cloud harus menimbang lokasi data center, kontrak akses otoritas, dan mekanismе safeguards (misalnya pseudonymisasi dan kontrol akses ketat) untuk menjaga kepatuhan.

Skenario arsitektur yang disarankan:

| Skenario | Pro | Contra | Kepatuhan |
|---|---|---|---|
| Data center lokal | Akses otoritas mudah; latensi rendah | BiayaCAPEX/OPEX | Memenuhi akses otoritas; align UU PDP[^5][^6] |
| Cloud regional (ASEAN) | Skalabilitas; DR options | Potensi kompleks akses lintas batas | Perlu penilaian equivalency perlindungan |
| Hybrid | Data sensitif lokal; non-sensitif di cloud | Kompleksitas operasional | Memenuhi kontrol + akses otoritas |

## Matriks Kepatuhan Terpadu 2025 dan Spesifikasi Implementasi Sistem

Matriks di bawah ini merangkum kewajiban utama tiap regulasi menjadi modul sistem, field wajib, kontrol teknis, bukti kepatuhan, dan KPI.

| Regulasi | Kewajiban | Modul Sistem | Field Wajib | Kontrol Teknis | Bukti Kepatuhan | KPI |
|---|---|---|---|---|---|---|
| UU PDP | Hak subjek; legal basis; retensi; DPIA/ROPA | Privacy & Governance | Identitas subjek; dasar pemrosesan; tanggal retensi | Enkripsi; RBAC; audit log; data minimization | ROPA; DPIA; SLA akses/koreksi/hapus | 100% ticket hak subjek terselesaikan ≤SLA[^1] |
| GASB 34 | Government-wide accrual; fund reporting | GL; Fixed Assets; Reporting | Kode fund; kelas aset; depresiasi | Chart of accounts; depreciation engine | Laporan keuangan; pengungkapan infrastruktur | Variance aset ≤1%; ketepatan depresiasi[^4] |
| Permendikdasmen 8/2025 | Dapodik sinkron; cut-off 31 Agustus; RKAS | Master Data; Dapodik Sync | NPSN, NISN, nomor izin; RKAS | Scheduling sync; validasi identitas | Bukti sinkron; laporan cut-off | Sinkronisasi tepat waktu 100%[^2][^10][^11] |
| PMK 22/2025 | Triwulan; supplier data; pajak & kesehatan; aplikasi | Disbursement & Reporting | NIK, NIP, NUPTK, NPWP; rekening; KPPN | Data validation; tax/health deduction module; notification | Laporan triwulan; bukti pembayaran; retur | Kelengkapan data supplier ≥99%[^3] |
| EdTech & Perlindungan Anak | Consent ortu; age gating | Identity & Consent | Tanggal lahir; ortu/wali; consent logs | Age-appropriate design; parental consent | Log consent; age flags | 100% akses anak ber-consent ortu[^14] |
| Localisasi & Akses Otoritas | Akses sistem; equivalency perlindungan | Cloud & Security | Lokasi DC; resguard logs | Access authority clause; encryption | Kontrak cloud; audit akses otoritas | 0 insiden akses tidak sah[^5][^6] |

## Rencana Implementasi & Operasionalisasi Kepatuhan

Tahapan 12 minggu berikut menyeimbangkan lawful basis, desain teknis, dan bukti audit agar sekolah dapat mencapai readiness penuh:

| Minggu | Aktivitas | Owner | Output | Bukti | Referensi |
|---|---|---|---|---|---|
| 1–2 | Gap assessment UU PDP; mapping data; definisi legal basis | DPO/IT | ROPA awal; kebijakan privasi | Dokumen ROPA; kebijakan | UU PDP[^1] |
| 3–4 | Desain audit trail; RBAC; enkripsi; DPIA | IT/Arch | Spesifikasi keamanan; DPIA | Spesifikasi teknis; hasil DPIA | UU PDP[^1] |
| 5–6 | Integrasi Dapodik (NPSN/NISN); jadwal cut-off 31 Agustus | IT/Data | Sinkronisasi & validasi | Log sinkron; laporan cut-off | Permendikdasmen 8/2025[^2][^10][^11] |
| 7–8 | Modul PMK 22/2025 (triwulan, supplier, pajak/kesehatan) | Keuangan/IT | Struktur supplier; laporan triwulan | Template laporan; sampel data | PMK 22/2025[^3] |
| 9 | Implementasi GASB mapping (fund; fixed assets) | Keuangan/IT | Chart of accounts; depreciation | Laporan depresiasi; neraca | GASB 34[^4] |
| 10 | Kebijakan perlindungan anak & consent ortu | DPO/IT | Parental consent SOP; age gating | Log consent; UI audit | Reg. Anak 2025[^14] |
| 11 | Konfigurasi arsitektur cloud/lokalisasi & akses otoritas | IT/Legal | Kontrak; akses clause | Audit akses; penetration test | ITIF; AWS[^5][^6] |
| 12 | UAT kepatuhan; simulasi audit; SOP & pelatihan | Semua | Laporan UAT; SOP final | Bukti UAT; presensi pelatihan | — |

Manajemen perubahan: sekolah perlu menetapkan pelatihan berkala, pemantauan指标 (misalnya sinkronisasi Dapodik tepat waktu, 100% kelengkapan data supplier, SLA hak subjek data), dan proses audit internal yang menguji efektivitas kontrol serta kelengkapan bukti.

## Risiko Kepatuhan, Audit Trail, dan Bukti

Risiko utama berujung pada sanksi administrasi/penal UU PDP, ketidakpatuhan BOSP (pengembalian dana/tunda menyalurkan), serta temuan audit terkait pelaporan keuangan (GASB 34) dan pelaporan tunjangan (PMK 22/2025). Audit trail wajib mencakup: akses data pribadi, perubahan aset/inventaris, rekonsiliasi Dapodik, pelaporan triwulan, danverifikasi pembayaran. Bukti kepatuhan harus tersimpan sesuai standar retensi, terlindungi dari manipulasi, dan mudah diekstrak saat audit.

| Risiko | Regulasi | Dampak | Mitigasi | Owner | Evidensi |
|---|---|---|---|---|---|
| Kebocoran data pribadi | UU PDP | Sanksi admin/penal; reputasi | Enkripsi; RBAC; DLP; DPIA | DPO/IT | Log akses; hasil DPIA[^1] |
| Data Dapodik tidak sinkron | Permendikdasmen 8/2025 | Gagal terima BOSP | Scheduling sync; validasi NPSN/NISN | IT/Data | Laporan cut-off[^2][^10][^11] |
| Laporan tunjangan tidak lengkap | PMK 22/2025 | Penundaan penyaluran | Template standar; verifikasi DJP | Keuangan | Laporan triwulan; bukti bayar[^3] |
| Pelaporan keuangan tidak sesuai GASB | GASB 34 | Opini audit wajar dengan pengecualian | Mapping fund; depreciation engine | Keuangan/IT | Neraca; Catatan atas Laporan Keuangan[^4] |
| Pelanggaran perlindungan anak | Reg. 2025 | Sanksi; keamanan siswa | Parental consent; age gating | DPO/IT | Consent logs; UI audit[^14] |

## Lampiran Teknis

- Template dictionary data Dapodik (NPSN, NISN): definisi, validasi format, dan relasi ke entitas sekolah; mapping field escuelas.
- Template dictionary data supplier guru (PMK 22/2025): NIK, NIP, NUPTK, nama, NPWP, rekening bank, KPPN, dan entitas.
- Contoh struktur laporan triwulan tunjangan: kolom triwulan I–IV, carry over, retur, kurang bayar, total, keterangan; lampiran bukti pembayaran.
- Template kebijakan UU PDP: retensi, pemusnahan, hak subjek (akses/koreksi/hapus), danRPO/DPIA.

## Informasi yang Masih Perlu Diverifikasi

-确认 номенклатура/multi-невонal Keputusan/SE spesifik关于 20–40% honor limitsdalam implementasi BOS/BOSP 2025.
-确认 alokasi Rp4 triliun untuk madrasah dalam perda/SE 2025; dasar kalkulasi dan mekanismenya.
-Especificar статус применения GASB 34 в Indonesia bagi sekolah negeri/swasta; rujukan nasional yang officially mengadopsi/adoptasi.

---

## Referensi

[^1]: UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP) —teks lengkap (ABNR). https://www.abnrlaw.com/lib/files/IND-ENG-UU%2027-2022%20Pelindungan%20Data%20Pribadi%20(ABNR).pdf  
[^2]: Permendikdasmen No. 8 Tahun 2025 — Petunjuk Teknis Pengelolaan Dana BOSP. https://peraturan.bpk.go.id/Download/382901/Permendikdasmen-no-8-tahun-2025.pdf  
[^3]: PMK No. 22 Tahun 2025 — Penyaluran & Pelaporan DAK nonfisik Tunjangan Guru ASN Daerah. https://jdih.kemenkeu.go.id/api/download/b33cb886-f6a8-481a-bd0c-ec76d3287b7b/KMK~22~Tahun~2025.pdf  
[^4]: GASB Statement No. 34 — Basic Financial Statements—and Management’s Discussion and Analysis. https://gasb.org/Page/Document?pdf=GASBS+34.pdf&title=GASB%20STATEMENT%20NO.%2034,%20BASIC%20FINANCIAL%20STATEMENTS%E2%80%94AND%20MANAGEMENT%27S%20DISCUSSION%20AND%20ANALYSIS%E2%80%94FOR%20STATE%20AND%20LOCAL%20GOVERNMENTS  
[^5]: Indonesia’s Data Localization Regulation (ITIF, 2025). https://itif.org/publications/2025/06/09/indonesia-data-localization-regulation/  
[^6]: AWS Indonesia Data Privacy —Overview of PDP Law and data localization. https://aws.amazon.com/compliance/indonesia-data-privacy/  
[^10]: Penggunaan Dana BOSP Reguler TA 2025 sesuai Permendikdasmen No. 8 Tahun 2025 (ARKAS). https://pusatinformasi.arkas.kemendikdasmen.go.id/hc/id/articles/47633963873433-Penggunaan-Dana-BOSP-Reguler-TA-2025-sesuai-Permendikdasmen-No-8-Tahun-2025  
[^11]: SE Sesjen Kemdikdasmen No. 9 Tahun 2025 — tindak lanjut Permendikdasmen No. 8/2025. https://dikbud.tanjabbarkab.go.id/wp-content/uploads/2025/06/SE-SESJEN-KEMENDIKDASMEN-NO-9-TAHUN-2025-CAP.pdf  
[^13]: PMK No. 67 Tahun 2024 — Ketentuan Umum Pengelolaan Transfer ke Daerah. https://peraturan.bpk.go.id/Details/305815/pmk-no-67-tahun-2024  
[^14]: Indonesia sets child protection standards for electronic system providers (2025). https://www.agilegal.id/publication/articles/30752/sets-child-protection-standards-for-electronic-system-providers  
[^15]: Buku II Nota Keuangan APBN TA 2025 — Kementerian Keuangan. https://media.kemenkeu.go.id/getmedia/84501460-c812-45dd-9bc7-25185df35160/Buku-II-Nota-Keuangan-APBN-TA-2025.pdf?ext=.pdf  
[^17]: Indonesia distributes 288,000 panels to boost school digitalization (2025). https://en.antaranews.com/news/387057/indonesia-distributes-288000-panels-to-boost-school-digitalization

--- 

Catatan Penutup: Laporan ini dirancang sebagai panduan implementasi yang operasional dan taat regulasi, dengan tabel dan spesifikasi yang dapat langsung digunakan oleh sekolah, provider sistem manajemen aset, dan administrasi daerah untuk menyiapkan arsitektur sistem, kontrol kepatuhan, serta proses audit yang terstruktur.