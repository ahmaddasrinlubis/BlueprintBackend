# Blueprint Laporan: Analisis Persyaratan Sistem Manajemen Inventaris Aset Sekolah (SMIAS) untuk Sekolah K–12 di Indonesia

## Ringkasan Eksekutif

Sekolah K–12 di Indonesia menghadapi tantangan pengelolaan inventaris aset yang makin beragam—mencakup peralatan, furnitur, buku, aset teknologi informasi (TI), dan peralatan laboratorium—dalam kerangka school-based management (SBM) yang menekankan akuntabilitas lokal di bawah kebijakan nasional. Tujuan laporan ini adalah merumuskan analisis persyaratan end-to-end untuk Sistem Manajemen Inventaris Aset Sekolah (SMIAS) yang purpose-built untuk konteks Indonesia. SMIAS dimaksudkan untuk: (1) memperkuat kontrol operasional harian atas aset di tingkat sekolah, (2) menghasilkan pelaporan yang taat untuk pengawasan pemerintah, khususnya program Bantuan Operasional Sekolah (BOS) dan register aset, serta (3) siap audit, dapat dioperasikan secara offline-first, dan dilokalisasi penuh untuk Bahasa Indonesia, format tanggal/waktu Indonesia, dan mata uang IDR.

Laporan ini menjawab pertanyaan kunci: kelas aset dan taksonominya; operasi Create, Read, Update, Delete (CRUD) dan model data; pelacakan siklus hidup dan audit trail; penjadwalan pemeliharaan; persyaratan pelaporan KIB/KIR dan keterlacakan BOS; rancangan kontrol akses berbasis peran (RBAC) beserta segregasi tugas; analisis stakeholder untuk 9 peran dan matriks RACI; kebutuhan non-fungsional; pemetaan kepatuhan; integrasi data; strategi offline-first; penanganan insiden; serta roadmap implementasi dan kriteria penerimaan.

Secara regulasi, mandat BOS dan siklus pelaporan triwulanan membentuk ritme operasional yang harus ditopang sistem, mulai dari perencanaan (RKAS), pengadaan, pencatatan aset, hingga pertanggungjawaban untuk mengakses penyaluran berikutnya[^1][^2][^3]. Kesiapan audit dan bukti dimaksud dipandang sebagai atribut inti sistem, seiring praktik audit dan kualitas kontrol yang ditekankan dalam ekosistem pengawasan[^6]. Pada level sekolah, kepemimpinan dan SBM memandu tata kelola, partisipasi pemangku kepentingan, dan lokasi pertanggungjawaban yang harus dihormati oleh desain sistem[^4][^5].

Berdasarkan hal tersebut, laporan ini menyusun blue-print fungsional, non-fungsional, tata kelola, dan implementasi yang operasional—disertai matriks kepatuhan, contoh formulir (baseline KIB/KIR), dan tabel proses—untuk memastikan SMIAS tidak hanya patuh dan siap audit, tetapi juga berguna dan mudah diadopsi oleh sekolah.

---

## Konteks Regulasi dan Kebijakan

Kerangka regulasi nasional membentuk akuntabilitas pengelolaan aset, transparansi keuangan, dan keselamatan fasilitas. Di puncak, UU No. 20/2003 tentang Sistem Pendidikan Nasional memberi prinsip pembiayaan pendidikan—equity, adequacy, dan sustainability—serta peran pemerintah dan masyarakat dalam pendanaan dan pengawasan[^7]. Ini membentuk ekspektasi bahwa sekolah harus mengelola aset secara hati-hati, dengan catatan yang transparan dan bertanggung jawab kepada otoritas lokal dan masyarakat.

Permendikdasmen No. 8/2025 mengatur penerima dana, besaran allocatie, pencairan, penggunaan, pengelolaan, serta pemantauan dan evaluasi BOS. Permen ini menambatkan pedoman teknis dan ekspektasi kepatuhan yang harus diikuti sekolah dalam merencanakan dan menggunakan dana BOS, yang sentral dalam siklus akuisisi aset[^8]. Operasionalnya, sekolah wajib menyampaikan laporan akuntabilitas BOS secara triwulanan; akses terhadap pencairan berikutnya mengandalkan ketepatan waktu提交 laporan tersebut, yang di dalamnya memuat rincian pengeluaran dan bukti penduking[^1][^3]. Dokumenpendukung program BOS menekankan pelatihan, perencanaan dan penganggaran, serta pengelolaan keuangan di tingkat sekolah. Maksud program ini adalah memperbaiki lingkungan belajar melalui penggunaan hibah yang fleksibel namun akuntabel, dengan kewajiban sekolah menjaga catatan yang jelas, kontrol internal, dan pelaporan transparan sesuai pedoman program[^2][^9].

Praktik transparansi aset dan audit di Indonesia meluasbeyond laporan keuangan rutin. Laporan negara UNODC tentang sistem deklarasi pendapatan dan aset menekankan pentingnya unit audit internal dan kekuasaan verifikasi, bahwa sekolah harus siap terhadap verifikasi dan pemeriksaan atas deklarasi dan catatan yang terkait aset[^10]. Dokumen peer review BPK menetapkan kriteria penjaminan dan kontrol kualitas yang relevan bagi ekosistem audit tempat audit aset sekolah dapat berlangsung[^11]. Elemen-elemen ini mendorong desain sistem yang anticipate audit trail yang kuat, capture bukti, dan keterlacakan dari akuisisi sampai disposal.

Reformasi SBM memberi konteks tata kelola: kepala sekolah dan komite sekolah terlibat dalam pengambilan keputusan, pengawasan, dan akuntabilitas, dengan mekanisme partisipasi pemangku kepentingan dalam perencanaan, termasuk penyiapan dana BOS RKAS. Studi tentang partisipasi pemangku kepentingan dalam perencanaan BOS RKAS dan pengambilan keputusan SBM menawarkan wawasan praktis tentang peran administrator, petugas keuangan, komite, dan anggota masyarakat, serta distribusi tanggung jawab yang harus dihormati oleh SMIAS[^12][^5].

Untuk memetakan regulasi ke fitur sistem, tabel berikut menyajikan matriks kepatuhan:

### Tabel 1. Matriks regulasi ke fitur SMIAS

| Regulasi/Kebijakan | Persyaratan Kepatuhan | Pemetaan Fitur SMIAS |
|---|---|---|
| UU No. 20/2003 (Sistem Pendidikan Nasional) | Keadilan, kecukupan, dan keberlanjutan pendidikan; transparansi pengelolaan aset | Registry aset dengan sumber pembiayaan, justifikasi akuisisi yang dikaitkan tujuan pendidikan; ringkasan publik untuk transparansi[^7] |
| Permendikdasmen No. 8/2025 | Penerima, allocatie, pencairan, penggunaan, pengelolaan, M&E BOS | Kaitkan dana BOS ke akuisisi; integrasi perencanaan RKAS; ekspor pelaporan siklus pencairan; manajemen bukti dan dokumentasi[^8] |
| Pedoman Program BOS | Akuntabilitas triwulanan; perencanaan dan penganggaran; manajemen keuangan | Laporan triwulanan dan template ekspor; penandaan transaksi BOS; audit trail atas pengeluaran; kontrol internal persetujuan[^2] |
| Akuntabilitas BOS (SMERU/UNESCO) | Submit laporan 3 bulan terakhir untuk akses pencairan berikutnya | Kalender pelaporan yang diselaraskan dengan quarter BOS; pengingat; capture bukti submit (status, waktu, pemberi persetujuan)[^1][^9] |
| Praktik Deklarasi Aset UNODC | Verifikasi audit internal; siap terhadap pemeriksaan deklarasi aset | Log audit yang immutable; penanganan insiden; repositori bukti; persetujuan berbasis peran dan segregasi tugas[^10] |
| Peer Review BPK | penjaminan kualitas audit dan kriteria kontrol | Ekspor siap audit; checks kelengkapan audit trail; fitur analisis varians; rekonsiliasi antara catatan aset dan keuangan[^11] |
| Partisipasi SBM dan BOS RKAS | Keterlibatan pemangku kepentingan dalam perencanaan dan pengawasan | Izin berbasis peran untuk peran komite dan keuangan; alur kerja RACI; kontrol visibilitas ringkasan publik[^12][^5] |

Matriks ini menegaskan bahwa fitur sistem harus dirancang untuk memenuhi tuntutan pelaporan, auditabilitas, dan tata kelola yang ditetapkan oleh ekosistem regulasi. Arsitektur kepatuhan bukan komponen tambahan; ia tertanam dalam struktur data, alur kerja, dan ekspor sehingga kesiapan audit menjadi sifat intrinsik pengelolaan aset sekolah.

Informasi kesenjangan dan asumsi:
- Struktur dan format kolom resmi KIB/KIR dapat bervariasi per distrito; laporan ini propose model baseline umum sembari memungkinkan penyesuaian template lokal.
- Spesifikasi integrasi formal sistem pendidikan (contoh: endpoint dan model data) tidak disediakan; penyelarasan dijelaskan secara konseptual dan dapat diperdalam saat onboarding teknis dengan otoritas lokal.
- Referensi PMK tentang cadence pencairan BOS tidak disertakan; siklus triwulanan diadopsi sesuai pedoman program dan dapat diperbaiki setelah konfirmasi.
- Kebijakan depresiasi aset tidak secara formal dikaitkan dengan standar akuntansi pemerintah Indonesia; depresiasi dapat ditangani sebagai perluasan setelah kebijakan lokal dikonfirmasi.
- Spesifikasi privasi dan keamanan data pribadi siswa/orang tua tidak secara eksplisit dirinci; prinsip RBAC dan minimisasi data diusulkan, dengan penyelarasan terhadap standar perlindungan data nasional saat berlaku.

---

## Taksonomi Inventaris Aset Sekolah Indonesia

Taksonomi yang tepat memungkinkan pelacakan yang konsisten dan pelaporan yang taat. Sekolah Indonesia pada umumnya memiliki kelas aset sebagai berikut:
- Peralatan: perangkat non-TI yang mendukung pengajaran dan operasi (misalnya proyektor, unit audio-visual, mikroskop, instrumen musik).
- Furnitur: perabot kelas dan perpustakaan (misalnya kursi siswa, meja guru, rak), sering tunduk pada standar antropometri untuk keselamatan dan ergonomis.
- Buku dan aset perpustakaan: buku teks, materia referensi, dan media yang dikelola melalui sistem katalog dengan kondisi dan riwayat sirkulasi.
- Aset TI: laptop, tablet, printer, router, switch, dan perangkat jaringan lain, pada umumnya bernilai tinggi dan memerlukan pelacakan lisensi.
- Peralatan laboratorium: kit sains, instrumen pengukur, dan alat khusus, sering safety-critical dan tunduk pada inspeksi berkala.

Atribut inti untuk setiap aset meliputi:
- Identifikasi: nomor inventaris, nomor seri, barcode/QR code, merk, model.
- Kategorisasi: kelas/tipe, tanggal perolehan, umur manfaat, metode depresiasi, sumber pembiayaan (BOS, BOSDK, filantropi, pemerintah).
- Kepemilikan dan tanggung jawab: penanggung jawab (custodian), lokasi (ruang/gedung), unit/area pelajaran, kondisi, dan status (aktif, dalam pemeliharaan, retired).
- Keterkaitan finansial: sumber dana, pusat biaya, nilai perolehan, nilai residu, jadwal depresiasi.
- Keselamatan dan kepatuhan: tanggal jatuh tempo inspeksi, sertifikasi keselamatan (jika ada), riwayat insiden.
- Auditabilitas: timestamp pembuatan dan pembaruan, aktor, alasan perubahan, status persetujuan, dokumen terkait (faktur, bukti Terima).

Standar fasilitas dan infrastruktur untuk keselamatan, pengurangan risiko bencana, dan lingkungan belajar yang sehat sangat penting untuk penempatan aset dan kebijakan pemeliharaan[^6]. Antropometri furnitur merupakan pertimbangan penting untuk kualitas pengadaan dan keselamatan, terutama di sekolah dasar[^13]. Riset pembiayaan pendidikan memberi konteks tentang keragaman pengeluaran yang didanai BOS dan sumber lain, menekankan transparansi dan penyelarasan dengan tujuan pendidikan[^3]. Praktik pemeliharaan fasilitas sekolah dan kerangka inventaris bangunan relevan untuk lokasi aset dan penilaian kondisi, termasuk pendekatan pengumpulan data campuran untuk mendukung audit lapangan[^14][^15].

### Tabel 2. Matriks kategori aset vs atribut

| Kategori Aset | Atribut Utama | Bidang Keuangan/Kepatuhan | Bidang Operasional |
|---|---|---|---|
| Peralatan (non-TI) | Nomor inventaris, seri, merk/model, kelas, kondisi | Nilai perolehan, depresiasi, sumber pembiayaan (BOS/BOSDK), garansi | Lokasi (ruang), penanggung jawab, jatuh tempo pemeliharaan, jatuh tempo inspeksi |
| Furnitur | Tipe (kursi/meja/rak), dimensi (jika standar), materia | Biaya perolehan, sumber pembiayaan, nilai residu | Lokasi, kondisi, catatan ergonomis/keselamatan, status siklus hidup |
| Buku/Perpustakaan | Judul, penulis, ISBN, nomor copy | Sumber pembiayaan, batch pengadaan | Kondisi, riwayat peminjam, tanggal inventaris terakhir |
| Aset TI | Tipe perangkat, seri, alamat MAC, kunci lisensi | Biaya perolehan, amortisasi, sumber pembiayaan | Penanggung jawab, perangkat lunak terpasang, status patch, garansi |
| Peralatan Lab | Tipe item, klasifikasi keselamatan | Status sertifikasi, sumber pembiayaan | Lokasi, inspeksi terakhir, catatan penanganan bahan berbahaya |

Matriks ini menyoroti bahwa bidang pelacakan operasional dibagi lintas kategori, sementara bidang kepatuhan dan keuangan disesuaikan dengan profil regulasi dan risiko kategori. Misalnya, aset TI memerlukan pelacakan lisensi dan prosedur sanitisasi data sebelum disposal, sedangkan peralatan lab harus melacak inspeksi keselamatan dan penanganan bahan berbahaya.

### Tabel 3. Katalog contoh: peralatan laboratorium dan interval pemeliharaan (ilustratif)

| Tipe Peralatan Lab | Profil Risiko/Penggunaan | Interval Pemeliharaan Tipikal | Catatan Inspeksi |
|---|---|---|---|
| Mikroskop (optik) | Frekuensi menengah, presisi | Pembersihan dan kalibrasi triwulanan | Periksa lensa, iluminasi; catat sertifikat kalibrasi |
| Kit pengukuran kimia | Penggunaan variabel, safety-critical | Inspeksi bulanan; cek mendalam semesteran | Verifikasi kedaluwarsa reagen; kepatuhan penyimpanan; ketersediaan APD |
| Alat fisika (mis. meter listrik) | Penggunaan reguler, risiko keselamatan | Inspeksi dwibulanan | Periksa kabel, isolator keselamatan; catat perbaikan apa pun |
| Spesimen dan alat biologi | Frekuensi rendah, biohazard | Inspeksi triwulanan | Pastikan preservasi dan pelabelan; kepatuhan biosefti |

Interval bersifat ilustratif dan perlu diperdalam sekolah berdasarkan pola penggunaan, klasifikasi risiko, dan pedoman modul fasilitas[^6][^14]. Sekolah dapat menyesuaikan interval menurut tipe peralatan dan profil risiko untuk menyeimbangkan biaya dan hasil keselamatan.

---

## Persyaratan Fungsional: Operasi CRUD dan Model Data

SMIAS harus mendukung operasi CRUD yang robust yang menegakkan aturan bisnis, validasi, dan persetujuan, sekaligus menjaga auditabilitas. Entitas inti mencakup Aset, Lokasi, Transaksi (akuisisi, transfer, disposal), PerintahPemeliharaan, Laporan (KIB/KIR, BOS), Pengguna, Peran, Izin, dan LogAudit.

Praktik integritas data:
- Field wajib: nomor inventaris, kelas/tipe, tanggal perolehan, sumber pembiayaan, lokasi, penanggung jawab, kondisi, status, nilai perolehan.
- Validasi: integritas referensial untuk Lokasi dan Pengguna (penanggung jawab), cek numerik untuk nilai perolehan, logika tanggal untuk peristiwa siklus hidup (misalnya tanggal jatuh tempo pemeliharaan harus setelah tanggal perolehan).
- Identifier unik: nomor inventaris unik per aset; barcode/QR code untuk memastikan identifikasi cepat dan pemindaian offline; nomor seri unik bila berlaku.
- Versioning: flag soft-delete untuk aset (status设置为 retired/disposed), hard-delete dinonaktifkan untuk entitas yang diaudit; perubahan disimpan di LogAudit dengan nilai sebelum dan sesudah.

Aturan Bisnis:
- Transisi siklus hidup memerlukan persetujuan berdasarkan peran dan izin; misalnya persetujuan akuisisi oleh Petugas Keuangan dan Administrator Sekolah; persetujuan transfer oleh Administrator; persetujuan disposal oleh Administrator dan Petugas Keuangan, dengan capture bukti.
- Rekonsiliasi dengan catatan keuangan: akuisisi harus dikaitkan dengan bukti pembelian, dan total nilai harus direkonsiliasi dengan catatan pengeluaran BOS bila berlaku.
- Prasyarat untuk tindakan operasional: kondisi dan pemeriksaan pemeliharaan harus mutakhir untuk transfer atau deployment aset; aset dalam pemeliharaan kritis tidak boleh ditransfer.

Penangan error:
- Pesan error yang informatif: field wajib hilang, referensi tidak valid (lokasi tidak ditemukan), prasyarat persetujuan tidak terpenuhi.
- Rollback transaksi: operasi CRUD yang gagal tidak boleh mempertahankan state secara parsial; pastikan atomicity dalam boundary transaksi.
- Capture offline-first: input data lapangan dilanjutkan offline; operasi antri disinkronkan saat konektivitas pulih; konflik ditandai untuk resolusi.

Prinsip RBAC harus tertanam dalam antarmuka dan layanan CRUD, dengan penetapan izin kepada peran (bukan individu), penegakan hak istimewa paling kecil (least privilege) dan segregasi tugas[^16][^17][^18].

### Tabel 4. Operasi CRUD per entitas beserta field wajib dan aturan validasi

| Entitas | Buat | Baca | Perbarui | Hapus |
|---|---|---|---|---|
| Aset | Field: nomor inventaris (unik), kelas/tipe, merk/model, seri, tanggal perolehan, sumber pembiayaan, nilai perolehan, lokasi, penanggung jawab, kondisi, status. Validasi: nomor inventaris unik; referensial lokasi dan penanggung jawab; numerik nilai perolehan; konsistensi tanggal | Query berdasarkan nomor inventaris, lokasi, penanggung jawab, status, sumber pembiayaan, kelas; dukung pagination dan ekspor | Perbarui field: lokasi, penanggung jawab, kondisi, status, catatan, tanggal pemeliharaan; Validasi: aturan transisi siklus hidup; persetujuan diperlukan untuk perubahan sensitif | Soft-delete saja (status=retired/disposed); hard-delete dinonaktifkan; LogAudit wajib |
| Lokasi | Nama, gedung, kode ruang, kapasitas, tujuan | Query berdasarkan gedung, kode ruang, tujuan | Perbarui nama, tujuan; Validasi: integritas referensial (tanpa aset yang mereferensikan lokasi yang dihapus) | Soft-delete saja bila tidak ada aset yang mereferensikan; bila tidak, tandai untuk tinjauan |
| Transaksi (akuisisi/transfer/disposal) | Tipe, ID aset, tanggal, aktor, jumlah (untuk akuisisi/disposal), alasan; persetujuan | Query berdasarkan tipe, rentang tanggal, aset, aktor | Perbarui status (pending/approved/rejected), detail persetujuan; Validasi: persetujuan oleh peran berwenang | Soft-delete diizinkan untuk draft; transaksi yang disetujui immutable |
| PerintahPemeliharaan | ID aset, tipe (preventif/korektif/darurat), tanggal terjadwal, tanggal jatuh tempo, prioritas, status, catatan | Query berdasarkan aset, status, rentang tanggal | Perbarui status, teknisi yang ditugaskan, catatan, tanggal selesai; Validasi: logika tanggal terjadwal; lampiran | Soft-delete saja untuk draft |
| Laporan (KIB/KIR, BOS) | Parameter: periode, kelas aset, filter lokasi; metadata | Hasilkan ekspor, dashboard | Perbarui catatan, status submit; Validasi: cek kelengkapan | Soft-delete untuk draft; bukti submit diawetkan |
| Pengguna/Peran/Izin | Nama peran, deskripsi; set izin | Query peran, izin | Perbarui peran/izin; Validasi: tidak ada izin yang bertentangan untuk segregasi | Soft-delete untuk peran yang tidak digunakan; cegah hapus jika sudah ditetapkan |
| LogAudit | Record immutable perubahan: entitas, aktor, timestamp, sebelum/sesudah | Query berdasarkan entitas, aktor, waktu | Tidak ada (append-only) | Tidak ada (append-only) |

Tabel ini menekankan kebutuhan akan transisi status berbasis persetujuan dan log audit yang immutable. Operasi baca mengutamakan query fleksibel yang mendukung audit dan pelaporan; operasi perbarui dan hapus menegakkan aturan bisnis untuk mencegah hilangnya keterlacakan.

---

## Pelacakan Siklus Hidup dan Riwayat Audit

SMIAS harus mencatat peristiwa siklus hidup dengan cukup detail untuk merekonstruksi riwayat penuh setiap aset, mendukung audit, dan memenuhi kebutuhan pelaporan dan verifikasi BOS. Audit trail bersifat append-only dan mencakup aktor, timestamp, nilai sebelum/sesudah, alasan, dan rantai persetujuan. Repositori bukti menyimpan faktur, foto, surat jalan, hasil inspeksi, dan laporan pemeliharaan.

Peristiwa standar meliputi akuisisi, commissioning, transfer, pemeliharaan, perbaikan, kehilangan/pencurian/kerusakan, disposal, dan decommissioning. Setiap peristiwa dikaitkan dengan persetujuan bertimestamp dan dokumen, memastikan perubahan tidak hanya dicatat tetapi juga diberi otoritas. Kebijakan retensi harus diselaraskan dengan harapan catatan keuangan dan audit Indonesia, memastikan durasi yang memadai untuk audit atau investigasi di masa depan, dengan strategi arsip untuk menjaga kinerja sambil menjaga integritas[^10][^19][^11].

Penangan insiden (kehilangan, pencurian, kerusakan) memerlukan record insiden dengan deskripsi, aktor yang melaporkan, dan bukti (foto, pernyataan saksi). Disposal harus didukung dengan persetujuan dan dokumentasi seperti sertifikat kehancuran atau surat donasi, dengan prosedur lingkungan dan sanitisasi data untuk aset TI. Jalur verifikasi harus memungkinkan dari catatan aset ke catatan keuangan dan laporan BOS, dan sebaliknya, memungkinkan cross-check selama audit atau evaluasi program.

### Tabel 5. Peristiwa siklus hidup dan field wajib dalam log audit

| Peristiwa | Field Wajib | Bukti | Persetujuan |
|---|---|---|---|
| Akuisisi | ID aset, nomor inventaris, tanggal, biaya, sumber pembiayaan, vendor | Faktur, surat jalan, foto | Petugas Keuangan, Administrator Sekolah |
| Commissioning | ID aset, tanggal, lokasi, penanggung jawab | Foto instalasi (jika ada) | Administrator |
| Transfer | ID aset, dari/ke lokasi/penanggung jawab, tanggal, alasan | Formulir transfer | Administrator |
| Pemeliharaan (preventif/korektif) | ID aset, ID perintah, tanggal terjadwal/selesai, teknisi, catatan | Laporan pemeliharaan, checklist | Kepala Pemeliharaan |
| Perbaikan | ID aset, deskripsi masalah, suku cadang yang digunakan, tanggal selesai | Faktur perbaikan/daftar suku cadang | Administrator (untuk biaya) |
| Kehilangan/Pencurian/Kerusakan | ID aset, tanggal insiden, deskripsi, aktor pelapor | Foto, pernyataan saksi, laporan insiden | Administrator; eskalasi bila perlu |
| Disposal | ID aset, metode (jual/kehancuran/donasi), tanggal, hasil/biaya | Sertifikat kehancuran/donasi, bukti pembeli | Administrator, Petugas Keuangan |
| Decommissioning | ID aset, tanggal, alasan | Checklist decommissioning | Administrator |

Struktur ini mendukung verifikasi lintas sumber, ekspektasi kunci di lingkungan di mana deklarasi aset dan audit internal memerlukan bukti kuat dan persetujuan yang dapat ditelusuri[^10][^19]. Ini juga selaras dengan kriteria kualitas audit yang menekankan kelengkapan, keakuratan, dan ketepatan waktu catatan[^11].

---

## Penjadwalan Pemeliharaan dan Manajemen Work Order

Pemeliharaan adalah kebutuhan operasional inti dan imperative keselamatan. SMIAS harus mendukung pemeliharaan preventif, korektif, dan darurat, dengan work order yang mencakup penjadwalan, prioritisasi, pencatatan biaya, sertifikat selesai, dan metrik kinerja. Penjadwalan pemeliharaan preventif diinformasikan oleh studi Indonesia tentang perencanaan pemeliharaan bangunan sekolah dan pendekatan pemrograman kendala yang mendukung penjadwalan optimal di bawah keterbatasan sumber daya[^20][^21]. Praktik implementasi di institusi pendidikan Indonesia menekankan kebutuhan routine checks, inspeksi, dan documented maintenance management untuk memastikan fungsi pendidikan didukung[^14]. Survei di Indonesia menekankan pola umum sistem manajemen pemeliharaan fasilitas dan pertimbangan praktis untuk fasilitas di sekolah[^22]. Modul Safe Learning Facilities menyediakan kriteria keselamatan yang selaras kebijakan yang harus dimasukkan dalam jadwal pemeliharaan[^6].

Sekolah harus mengklasifikasikan pemeliharaan menurut tipe aset, intensitas penggunaan, dan profil risiko. Misalnya, aset TI mungkin memerlukan manajemen patch dan backup berkala; peralatan lab menuntut pemeriksaan keselamatan dan pengelolaan reagen; furnitur mungkin memerlukan inspeksi keselamatan berkala.

### Tabel 6. Matriks tipe aset vs kebijakan pemeliharaan

| Tipe Aset | Interval Preventif | Kondisi Pemicu | Peran Responsible | Bukti Diperlukan |
|---|---|---|---|---|
| Aset TI | Update perangkat lunak triwulanan; cek perangkat keras semesteran | Kedaluwarsa garansi; patch kritis; laporan insiden | Staff IT | Log patch; dokumen garansi; cek inventaris |
| Peralatan Lab | Inspeksi bulanan; kalibrasi semesteran | Insiden keselamatan; pengadaan kimia baru | Staff Pemeliharaan | Checklist inspeksi; sertifikat kalibrasi |
| Furnitur | Cek keselamatan dan keausan semesteran | Laporan kerusakan; rekonfigurasi ruang | Staff Pemeliharaan | Foto; penilaian kondisi |
| Peralatan (AV, proyektor) | Pembersihan dan cek triwulanan | Intensitas penggunaan (mis. jadwal acara) | Staff Pemeliharaan | Laporan layanan; suku cadang yang diganti |

Matriks ini mendorong pemeliharaan preventif yang disiplin sekaligus mengizinkan trigger untuk memunculkan tindakan korektif. Persyaratan bukti memastikan setiap tindakan pemeliharaan dapat diaudit dan diverifikasi.

### Tabel 7. Siklus hidup work order (state dan transisi)

| State | Deskripsi | Transisi |
|---|---|---|
| Requested | Kebutuhan pemeliharaan diidentifikasi | → Approved/Rejected |
| Approved | Work order resmi; terjadwal | → Assigned |
| Assigned | Teknisi ditugaskan | → In Progress |
| In Progress | Pemeliharaan berlangsung | → On Hold/Completed |
| On Hold | Menunggu suku cadang/sumber daya | → In Progress/Completed |
| Completed | Pemeliharaan selesai | → Verified |
| Verified | Quality check lulus | → Closed |
| Closed | Dokumentasi final | None |

Dengan memformalisasi siklus hidup, sekolah mendapatkan visibilitas terhadap throughput pemeliharaan, backlog, dan performa SLA. Ini mendukung manajemen risiko dan kepatuhan terhadap standar keselamatan[^20][^6].

---

## Persyaratan Pelaporan: KIB/KIR dan Pelacakan BOS

SMIAS harus menghasilkan register dan laporan inti yang diharapkan dalam pengelolaan aset sekolah Indonesia:

- KIB (Inventaris Barang): register barang yang mencatat nomor inventaris, deskripsi, tanggal perolehan, biaya, sumber pembiayaan, lokasi, penanggung jawab, kondisi, dan status. Ini sering diselaraskan dengan register aset sektor publik.
- KIR (Inventaris Ruang): kartu inventaris tingkat ruang yang mendaftar aset yang terdapat di setiap ruang, berfungsi sebagai mekanisme kontrol untuk verifikasi fisik dan akuntabilitas tingkat ruang[^23].
- Pelacakan BOS: pengeluaran yang dikaitkan dengan BOS harus dapat ditelusuri dari pengadaan ke catatan aset dan dilaporkan pada siklus triwulanaan untuk kelayakan pencairan. Sekolah harus submit laporan akuntabilitas sebelum dana berikutnya dilepas[^1][^2][^3][^9].

Laporan harus mendukung filter menurut kelas, lokasi, dan sumber pembiayaan, menghasilkan format yang dapat diekspor (CSV/PDF), dan menyajikan dashboard yang merangkum kondisi, status pemeliharaan, dan aktivitas akuisisi. Varians antara catatan aset dan catatan keuangan harus dimunculkan untuk rekonsiliasi.

### Tabel 8. Pemetaan field data KIB/KIR ke field sistem

| Laporan | Field | Field Sistem | Catatan |
|---|---|---|---|
| KIB | Nomor inventaris | Asset.inventoryNumber | Identifier unik; dukungan barcode/QR |
| KIB | Deskripsi | Asset.class/type, make/model | Deskriptor yang digabungkan |
| KIB | Tanggal perolehan | Asset.acquisitionDate | Format tanggal dilokalisasi (dd/MM/yyyy) |
| KIB | Biaya | Asset.acquisitionValue | Format mata uang IDR |
| KIB | Sumber pembiayaan | Asset.financingSource | BOS, BOSDK, filantropi, pemerintah |
| KIB | Lokasi | Location.building, Location.room | Field lokasi hierarkis |
| KIB | Penanggung jawab | Asset.custodian | Referensi Pengguna |
| KIB | Kondisi | Asset.condition | Kosakata terkontrol |
| KIB | Status | Asset.status | Aktif, pemeliharaan, retired |
| KIR | Kode ruang | Location.room | Kartu tingkat ruang |
| KIR | Daftar aset | Asset.inventoryNumber, Asset.description | Difilter berdasarkan ruang |
| KIR | Penanggung jawab | Asset.custodian | Orang yang bertanggung jawab saat ini |
| KIR | Ringkasan kondisi | Asset.condition | Agregasi |
| KIR | Tanggal inventaris terakhir | Asset.lastInventoryDate | Untuk siklus audit ruang |

Pemetaan ini mendukung penyesuaian template dan variasi lokal sambil mempertahankan field inti yang diharapkan auditor. Sekolah harus dapat mengekspor kartu tingkat ruang untuk audit fisik dan menyeimbangkan temuan kembali ke sistem.

### Tabel 9.Timeline akuntabilitas BOS vs deliverable pelaporan

| Periode | Deliverable | Status dan Bukti | Catatan |
|---|---|---|---|
| Quarter 1 (Jan–Mar) | Laporan akuntabilitas mencakup akuisisi aset dan pengeluaran; update KIB/KIR | Status submit, timestamp, pemberi persetujuan | Diperlukan untuk akses pencairan Q2[^1][^2] |
| Quarter 2 (Apr–Jun) | Laporan lanjutan; aktivitas pemeliharaan; rekonsiliasi varians | Status submit, rekonsiliasi | Kelanjutan akses dana bergantung pada pelaporan tepat waktu[^1] |
| Quarter 3 (Jul–Sep) | Update progres; dashboard kondisi aset | Status submit | Pemeriksaan periodik memastikan transparansi[^2] |
| Quarter 4 (Oct–Dec) | Ringkasan tahunan; catatan disposal dan decommissioning | Status submit | Selaras dengan perencanaan fiskal tahun следующий[^9] |

Timeline ini memperjelas ekspektasi operasional dan cadence yang harus didukung SMIAS. Status submit dan capture bukti adalah bagian integral dari kesiapan audit dan kepatuhan pencairan[^1][^2][^3][^9][^23].

---

## Manajemen Pengguna dan Persyaratan RBAC

Kontrol Akses Berbasis Peran (Role-Based Access Control, RBAC) menetapkan izin berdasarkan peran, menyederhanakan administrasi dan menegakkan hak istimewa paling kecil. Di sekolah, RBAC harus mendukung segregasi tugas, auditabilitas, dan alur kerja khusus untuk akuisisi, pemeliharaan, dan pelaporan[^16][^17][^18][^5]. Peran-peran berikut didefinisikan:
- Administrator Sekolah: akuntabilitas keseluruhan atas pengelolaan aset dan persetujuan; mengonfigurasi peran dan izin;监督 audit.
- Staff TI: mengelola aset TI (perangkat/lunak), jadwal patch, pelacakan lisensi; izin terbatas untuk aset non-TI.
- Guru: melihat aset yang digunakan atau ditetapkan ke kelas; mengajukan permintaan pemeliharaan; tidak ada izin pembaruan kritis.
- Petugas Keuangan: mengelola keuangan akuisisi, mengaitkan ke pengeluaran BOS, menyetujui disposal, merekonsiliasi catatan; izin kuat pada domain finansial.
- Staff Pemeliharaan: membuat dan menjalankan work order; memperbarui status pemeliharaan dan bukti selesai; pembaruan field aset terbatas beyond pemeliharaan.
- Siswa: akses lihat-saja pada aset yang ditetapkan atau aset kelas; tidak ada izin pembaruan.
- Orang Tua: akses lihat-saja pada aset yang relevan yang didanai filantropi atau peralatan kelas (sesuai kebijakan sekolah); tidak ada izin pembaruan.
- Auditor Pemerintah: akses lihat-saja pada laporan dan log audit; tidak ada izin pembaruan.
- Administrator Sistem: mengelola pengguna dan peran; tidak ada izin pembaruan data aset; dikonfigurasi untuk menjaga segregasi tugas.

### Tabel 10. Matriks RBAC: peran vs izin

| Peran | CRUD Aset | Pemeliharaan | Laporan | Keterkaitan Keuangan | Konfigurasi Admin |
|---|---|---|---|---|---|
| Administrator Sekolah | Buat/Perbarui/Hapus (dengan persetujuan) | Memetujui, menjadwalkan | Hasilkan KIB/KIR, ekspor BOS | Memetujui akuisisi/disposal | Konfigurasi peran, izin |
| Staff TI | Buat/Perbarui aset TI | Menjalankan work order untuk TI | Lihat laporan TI | Tidak ada persetujuan finansial | Tidak ada |
| Guru | Lihat aset kelas; minta pemeliharaan | Minta order | Lihat laporan kelas | Tidak ada | Tidak ada |
| Petugas Keuangan | Memetujui akuisisi; mengaitkan ke BOS | Lihat biaya pemeliharaan | Hasilkan laporan BOS | Buat entri keuangan; rekonsiliasi | Tidak ada |
| Staff Pemeliharaan | Perbarui field pemeliharaan | Buat/jalankan/selesaikan order | Lihat laporan pemeliharaan | Catat biaya suku cadang | Tidak ada |
| Siswa | Lihat aset yang ditetapkan | Tidak ada | Tidak ada | Tidak ada | Tidak ada |
| Orang Tua | Lihat aset kelas/filantropi | Tidak ada | Tidak ada | Tidak ada | Tidak ada |
| Auditor Pemerintah | Lihat-saja log audit | Lihat-saja | Lihat-saja laporan | Lihat-saja keterkaitan keuangan | Tidak ada |
| Administrator Sistem | Tidak ada | Tidak ada | Tidak ada | Tidak ada | Kelola pengguna/peran; konfigurasi audit |

Matriks ini mencontohkan segregasi tugas: persetujuan finansial dipisahkan dari eksekusi pemeliharaan, dan akses audit adalah read-only untuk menjaga independensi[^16][^17][^18]. Perubahan konfigurasi dikendalikan untuk mencegah konflik kepentingan.

---

## Analisis Stakeholder dan Matriks RACI

Pengelolaan aset yang efektif bergantung pada tanggung jawab dan komunikasi yang jelas. Sembilan peran inti untuk adopsi dan kepatuhan sistem: administrator sekolah, staff TI, guru, petugas keuangan, staff pemeliharaan, siswa, orang tua, auditor pemerintah, dan administrator sistem. Kekhawatiran mereka bervariasi, tetapi tema umum meliputi transparansi, usability, pemeliharaan, kesiapan audit, dan privasi.

Profil kepemimpinan sekolah menggambarkan kepala sekolah sebagai pemimpin instruksional yang juga mengelola unit pendidikan, peran yang secara natural meluas ke pengawasan dan akuntabilitas aset[^4]. Studi SBM dan partisipasi BOS RKAS menunjukkan bagaimana pemangku kepentingan—komite, administrator, petugas keuangan, dan masyarakat—terlibat dalam perencanaan dan pengawasan, membentuk tanggung jawab dalam pengelolaan aset dan pelaporan[^12][^5].

Matriks RACI (Responsible, Accountable, Consulted, Informed) memperjelas siapa yang melakukan pekerjaan, siapa yang menyetujui, siapa yang dikonsultasikan, dan siapa yang diinformasikan lintas proses kunci: akuisisi, pemeliharaan, pelaporan, dan audit.

### Tabel 11. Matriks RACI untuk proses kunci

| Proses | Administrator Sekolah | Staff TI | Guru | Petugas Keuangan | Staff Pemeliharaan | Siswa | Orang Tua | Auditor Pemerintah | Administrator Sistem |
|---|---|---|---|---|---|---|---|---|---|
| Akuisisi | A | C | I | R | I | I | I | I | I |
| Pemeliharaan | A | R | C (permintaan) | C (biaya) | R | I | I | I | I |
| Pelaporan (KIB/KIR, BOS) | A | C | I | R | C | I | I | I | I |
| Audit | A | C | I | C | C | I | I | R | I |

Legenda: R = Responsible (melakukan pekerjaan); A = Accountable (menyetujui); C = Consulted (memberikan input); I = Informed (dimintai informasi). Struktur ini selaras dengan praktik kepemimpinan sekolah dan SBM yang mendistribusikan peran di komunitas sekolah sambil menjaga akuntabilitas[^4][^12][^5].

### Tabel 12. Pemetaan kekhawatiran dan persyaratan stakeholder

| Stakeholder | Kekhawatiran | Persyaratan |
|---|---|---|
| Administrator Sekolah | Kepatuhan, kesiapan audit, transparansi, usability | RBAC dengan persetujuan, log audit, ekspor laporan, dashboard |
| Staff TI | Manajemen patch, pelacakan lisensi, keandalan perangkat | Alur kerja spesifik TI, penjadwalan pemeliharaan, riwayat aset |
| Guru | Ketersediaan aset kelas, keselamatan | Permintaan aset mudah, visibilitas jadwal pemeliharaan |
| Petugas Keuangan | Keterkaitan BOS, rekonsiliasi, dokumentasi | Integrasi keuangan, persetujuan, laporan pengeluaran yang dapat diekspor |
| Staff Pemeliharaan | Work order yang jelas, dokumentasi | Siklus work order, capture bukti, metrik kinerja |
| Siswa | Ketersediaan perangkat, kondisi kelas | Visibilitas lihat-saja pada aset yang ditetapkan |
| Orang Tua | Transparansi penggunaan aset, keselamatan | Visibilitas lihat-saja pada aset kelas; pelacakan filantropi |
| Auditor Pemerintah | Auditabilitas, keterverifikasian | Akses lihat-saja pada log dan laporan; bukti yang dapat diekspor |
| Administrator Sistem | Keamanan, konfigurasi peran | Konsol admin dengan audit trail; tidak ada pembaruan aset |

Pemetaan ini memastikan kebutuhan setiap peran tercermin dalam fitur sistem, meningkatkan adopsi dan kepatuhan.

---

## Persyaratan Non-Fungsional: Offline-First, Lokalisasi, Keamanan, dan Keandalan

Persyaratan non-fungsional menentukan apakah sistem bekerja dengan andal di lingkungan sekolah nyata. Sekolah Indonesia sangat beragam dalam konektivitas dan kondisi operasional; oleh karena itu, desain harus resilien di bawah bandwidth rendah dan konektivitas terputus-putus.

Kemampuan offline-first:
- Persistensi lokal dan antrian sinkronisasi: operasi lapangan (misalnya check-in/out aset, pembaruan pemeliharaan, inventaris ruang) dicatat offline dan disinkronkan saat konektivitas kembali.
- Konsistensi eventual: operasi diterapkan secara berurutan; konflik ditandai untuk resolusi berdasarkan aturan bisnis dan persetujuan.
- Integritas audit trail: operasi offline menyertakan aktor, timestamp, ID perangkat; sinkronisasi menjaga log immutable.

Lokalisasi:
- Bahasa: Bahasa Indonesia untuk semua label UI, menu, dan pesan.
- Format tanggal/waktu: dd/MM/yyyy, waktu 24 jam untuk timestamp.
- Mata uang: Format IDR dengan pemisah ribuan dan simbol mata uang.
- Label dan istilah: selaras dengan konteks sekolah Indonesia (misalnya “Ruang” untuk ruang, “Penanggung Jawab” untuk custodian).

Keamanan dan privasi:
- Penegakan RBAC dengan hak istimewa paling kecil; segregasi tugas lintas pembaruan aset, persetujuan, dan keterkaitan finansial.
- Log audit: immutable, append-only dengan identifikasi aktor dan tautan bukti.
- Minimisasi PII: hindari pengumpulan data personal yang tidak perlu; batasi akses pada tampilan siswa/orang tua; patuhi standar privasi nasional saat berlaku.

Kinerja dan skalabilitas:
- UI responsif untuk perangkat murah; sinkronisasi efisien dengan batching dan pembaruan inkremental.
- Pembuatan laporan harus mendukung paging dan tugas latar untuk menghindari pemblokiran.

Keandalan dan maintainability:
- Desain modular dengan pemisahan preocup yang jelas; antarmuka standar untuk layanan aset, pemeliharaan, pelaporan, dan audit.
- Monitoring dan metrik untuk kesehatan sinkronisasi, kelengkapan audit, dan throughput pemeliharaan.

Pedoman desain sistem EdTech menyarankan perhatian pada standar privasi dan keamanan data; prinsip-prinsip ini diintegrasikan ke desain RBAC dan audit, dengan penyelarasan pada standar nasional saat tersedia[^24][^25].

### Tabel 13. Profil lokalisasi

| Elemen | Persyaratan |
|---|---|
| Bahasa | Bahasa Indonesia untuk UI dan laporan |
| Format tanggal | dd/MM/yyyy |
| Format waktu | 24 jam (HH:mm) |
| Mata uang | IDR dengan simbol dan pemisah |
| Label | Istilah selaras dengan konteks sekolah (mis. Ruang, Penanggung Jawab, Inventaris) |

### Tabel 14. Matriks kontrol keamanan

| Kontrol | Tujuan | Catatan Implementasi |
|---|---|---|
| RBAC | Hak istimewa paling kecil, segregasi tugas | Peran memetakan ke izin; perubahan admin diaudit[^16][^17] |
| Log audit immutable | Keterlacakan dan bukti | Append-only; menyertakan nilai sebelum/sesudah, aktor, timestamp |
| Alur kerja persetujuan | Integritas perubahan kritis | Persetujuan multi-langkah untuk akuisisi, transfer, disposal |
| Access logging | Akuntabilitas | Log akses ke laporan dan ekspor sensitif |
| Repositori bukti | Dukungan audit | Tautkan faktur, foto, surat jalan, laporan pemeliharaan ke peristiwa |

Kontrol-kontrol ini anticipate ekspektasi verifikasi dan integritas audit dari referensi UNODC dan BPK, meningkatkan kemampuan sistem bertahan dari pemeriksaan[^10][^11].

---

## Integrasi Data dan Interoperabilitas

Interoperabilitas memastikan catatan aset selaras dengan sistem perencanaan dan keuangan sekolah. Siklus perencanaan BOS (RKAS) berkaitan dengan pengadaan dan catatan aset, dan aliran pelaporan ke kantor pendidikan daerah dan unit keuangan. Dokumen pembiayaan dan governance pendidikan menyoroti bagaimana daerah mengelola pendanaan dan pengawasan, sehingga penting bagi SMIAS untuk mengekspor laporan yang kompatibel dengan sistem lokal[^3]. Analisis pembiayaan pendidikan Bank Dunia menekankan persyaratan pelaporan dan transparansi, memperkuat kebutuhan ekspor terstruktur[^9]. Praktik audit dan sistem kontrol internal, termasuk pertimbangan dari Peraturan Pemerintah No. 60/2008 tentang sistem pengendalian internal, menginformasikan titik integrasi sistem yang mendukung audit dan rekonsiliasi[^26].

Penyelarasan konseptual:
- Sistem pendidikan dan Dapodik: data aset dapat disinkronkan dengan sistem data sekolah untuk mendukung perencanaan dan pengawasan; di mana spesifikasi API resmi tidak tersedia, ekspor harus dirancang untuk ingestion mudah (CSV/JSON) dan validasi manual.
- Sistem keuangan lokal: kaitkan akuisisi aset dengan pengeluaran BOS dan entri perencanaan RKAS; dukung rekonsiliasi lintas sistem.
- Pelaporan daerah: ekspor KIB/KIR dan laporan BOS dalam format yang sesuai untuk submit dan audit.

### Tabel 15. Matriks titik integrasi

| Sistem Eksternal | Data yang Ditukar | Pemicu | Tujuan |
|---|---|---|---|
| Sistem Pendidikan/Dapodik | Jumlah siswa, daftar kelas, data ruang | Sinkronisasi periodik | Selaraskan perencanaan; gunakan aset dalam konteks |
| Sistem Keuangan (Tingkat Sekolah) | Pengeluaran BOS, catatan pengadaan | Peristiwa akuisisi; rekonsiliasi bulanan | Kaitkan akuisisi aset dengan dana dan lacak pengeluaran[^3] |
| Portal Pelaporan Daerah | Ekspor KIB/KIR; laporan akuntabilitas BOS | Submit triwulanan | Kelayakan pencairan; pengawasan[^9][^26] |

Di mana API tidak tersedia atau proprietary, sekolah dapat mengandalkan ekspor standar dan import terkontrol yang diverifikasi oleh administrator. Desain sistem harus menyertakan adapter untuk integrasi masa depan.

---

## Roadmap Implementasi dan Kriteria Penerimaan

Rollout bertahap memastikan sistem diadopsi dengan sukses sambil memenuhi tenggat regulasi. Mengingat akuntabilitas BOS beroperasi pada siklus triwulanan, fitur pelaporan harus diprioritaskan lebih awal untuk menyelaraskan dengan tenggat yang akan datang[^2][^1]. Arsitektur harus mengikuti praktik pengembangan iteratif dan siklus review pemangku kepentingan, membangun kredibilitas melalui validasi berbasis skenario dan kemenangan dini[^27].

Fase:
1. Registry aset dan CRUD: implementasikan pembuatan, pelacakan, dan audit logging inti aset; ekspor KIB/KIR dasar.
2. Work order pemeliharaan: tambahkan penjadwalan preventif/korektif dan manajemen siklus hidup; dashboard pemeliharaan.
3. Dashboard pelaporan dan ekspor BOS: bangun pembuatan laporan triwulan dan pelacakan submit; fitur rekonsiliasi varians.
4. Integrasi dan analitik lanjutan: selaraskan dengan sistem keuangan lokal dan Dapodik; tambahkan analitik performa dan exception.

Pelatihan dan manajemen perubahan sangat penting: administrator, petugas keuangan, staff IT, dan staff pemeliharaan harus menerima pelatihan berbasis peran, dengan panduan cepat dan checklist untuk operasi rutin.

Metrik sukses:
- Kelengkapan laporan: persentase catatan aset dengan field wajib dan bukti terkait terisi.
- Kepatuhan SLA pemeliharaan: persentase perintah pemeliharaan preventif yang diselesaikan dalam interval terjadwal.
- Kesiapan audit: waktu untuk mengumpulkan bukti audit untuk aset dan periode yang dipilih.
- Adopsi pengguna: pengguna aktif menurut peran; berkurangnya effort rekonsiliasi manual.

### Tabel 16. Matriks capability per fase

| Fase | Fitur | Hasil | Kriteria Uji |
|---|---|---|---|
| 1 | Registry aset, CRUD, ekspor KIB/KIR | Kontrol inventaris dasar | Field wajib ditegakkan; ekspor KIB/KIR dihasilkan |
| 2 | Work order, penjadwalan pemeliharaan | Kepatuhan pemeliharaan preventif | Order dijalankan; bukti dicapture; metrik SLA terlihat |
| 3 | Dashboard, ekspor BOS, pelacakan submit | Kepatuhan pelaporan triwulanan | Ekspor BOS lengkap; status submit tercatat |
| 4 | Integrasi, analitik | Rekonsiliasi lintas sistem; pengawasan ditingkatkan | Laporan rekonsiliasi dihasilkan; adapter integrasi fungsional |

### Tabel 17. Checklist kriteria penerimaan

| Area | Kriteria Penerimaan |
|---|---|
| Fungsional | Operasi CRUD menegakkan validasi dan persetujuan; log audit menangkap perubahan; peristiwa siklus hidup tercatat |
| Pelaporan | Ekspor KIB/KIR memuat field wajib; laporan BOS selaras dengan quarter; varians rekonsiliasi dimunculkan |
| Keamanan | RBAC dikonfigurasi; segregasi tugas ditegakkan; perubahan admin diaudit |
| Kinerja | Pembuatan laporan responsif; operasi offline sinkronisasi andal |
| Kepatuhan | Selaras dengan Permendikdasmen No. 8/2025; siklus akuntabilitas BOS didukung; bukti audit trail tersedia |

Evaluasi iteratif dan desain berbasis skenario digunakan untuk memvalidasi arsitektur dan persyaratan, memastikan setiap fase bernilai nyata dan memenuhi tuntutan kepatuhan[^27][^2].

---

## Informasi yang Belum Tersedia (Information Gaps)

- Struktur kolom/formulir resmi KIB/KIR dapat bervariasi lintas daerah; template baseline diusulkan dan dapat disesuaikan.
- Spesifikasi integrasi dengan sistem pendidikan (contoh: endpoint API, model data) tidak tersedia; integrasi dijelaskan konseptual dan dapat dipertegas saat onboarding dengan otoritas daerah.
- Referensi PMK untuk cadence pencairan BOS tidak disertakan; siklus triwulanan diadopsi menurut pedoman program.
- Kebijakan depresiasi aset belum dikaitkan formal ke standar akuntansi pemerintah Indonesia; perluasan akan ditambahkan setelah kebijakan lokal确认.
- Spesifikasi privasi/keamanan data pribadi siswa/orang tua belum tersedia; prinsip RBAC dan minimisasi data diusulkan dan perlu selaras dengan standar perlindungan data nasional.

---

## Lampiran

Glosarium:
- KIB (Inventaris Barang): Register inventaris barang untuk aset yang dimiliki sekolah.
- KIR (Inventaris Ruang): Kartu inventaris ruang yang mendaftar aset yang terdapat di suatu ruang.
- BOS (Bantuan Operasional Sekolah): Dana bantuan operasional sekolah yang diberikan sebagai block grant.
- SBM (School-Based Management): Model tata kelola yang memberikan otonomi pengelolaan kepada sekolah dengan akuntabilitas.
- RBAC (Role-Based Access Control): Metode kontrol akses yang menetapkan izin kepada peran.

Template contoh:
- Template ekspor KIB: memuat nomor inventaris, deskripsi, tanggal perolehan, biaya, sumber pembiayaan, lokasi, penanggung jawab, kondisi, status.
- Template ekspor KIR: kode ruang, nomor inventaris aset, penanggung jawab, ringkasan kondisi, tanggal inventaris terakhir.
- Template laporan BOS: pengeluaran yang dikaitkan dengan aset, dokumentasi pengadaan, catatan rekonsiliasi varians.

Deskripsi proses ilustratif:
- Akuisisi: permintaan → persetujuan (Administrator, Petugas Keuangan) → pembuatan record → penautan bukti → rekonsiliasi dengan keuangan.
- Transfer: permintaan → persetujuan → pembaruan lokasi/penanggung jawab aset → entri log audit.
- Disposal: permintaan → persetujuan → dokumentasi (kehancuran/donasi) → pembaruan status → penautan bukti → entri log audit.
- Pemeliharaan: order preventif terjadwal → eksekusi → bukti selesai → verifikasi → penutupan.

### Tabel 18. Field contoh KIB/KIR (baseline ilustratif)

| Template | Field |
|---|---|
| KIB | Nomor inventaris; Deskripsi; Tanggal perolehan; Biaya; Sumber pembiayaan; Lokasi (Gedung/Ruang); Penanggung jawab; Kondisi; Status |
| KIR | Kode ruang; Nomor inventaris aset; Penanggung jawab; Ringkasan kondisi; Tanggal inventaris terakhir |

### Tabel 19. Swimlane proses (peran vs langkah) untuk akuisisi dan disposal

| Proses | Langkah | Administrator Sekolah | Petugas Keuangan | Staff Pemeliharaan | Staff TI |
|---|---|---|---|---|---|
| Akuisisi | Permintaan | A | R (tautan keuangan) | I | C (jika TI) |
| Akuisisi | Persetujuan | A | A | I | I |
| Akuisisi | Record & Bukti | R | R | I | C |
| Disposal | Permintaan | A | C | I | C (jika TI) |
| Disposal | Persetujuan | A | A | I | I |
| Disposal | Dokumentasi | R | R | C (pembersihan) | C (sanitasi data) |

Swimlane ini menekankan persetujuan dan capture bukti, memastikan disposal terkendali seperti akuisisi. Sekolah dapat menyempurnakan peran berdasarkan kebijakan dan kapasitas lokal.

---

## Referensi

[^1]: SMERU Research Institute. The Use and Usefulness of School Grants: Research from Southeast Asia (BOS Synthesis). https://smeru.or.id/sites/default/files/publication/rr_bos_synthesis_eng_final.pdf  
[^2]: World Bank. Supporting the BOS Program. https://documents1.worldbank.org/curated/en/648361468269096105/pdf/577810REPLACEM10Box353815B01PUBLIC1.pdf  
[^3]: World Bank. Improving Education Financing in Indonesia. https://documents1.worldbank.org/curated/en/991011468254684449/pdf/730500ESW0Whit0ain0report0March2013.pdf  
[^4]: UNESCO/Global Education Monitoring. Indonesia | School leadership - Education Profiles. https://education-profiles.org/eastern-and-south-eastern-asia/indonesia/~school-leadership  
[^5]: RAND Corporation. Transforming Indonesia’s Centralized Education System to School-Based Management. https://www.rand.org/pubs/research_briefs/RB9671.html  
[^6]: Ministry of Education and Culture (SPAB). Module 1 Pillar 1 - Safe Learning Facilities. https://spab.kemendikdasmen.go.id/web/files/Module-1-School-Facilities.pdf  
[^7]: Law No. 20 of 2003 on the National Education System (English translation). https://www.flevin.com/id/lgso/translations/Laws/Law%20No.%2020%20of%202003%20on%20the%20National%20Education%20System%20(BKPM).pdf  
[^8]: Permendikdasmen No. 8 Tahun 2025 (Details). https://peraturan.bpk.go.id/Details/321161/permendikdasmen-no-8-tahun-2025  
[^9]: UNESCO. Improving school financing: the use and usefulness of school grants. https://unesdoc.unesco.org/ark:/48223/pf0000258768  
[^10]: UNODC. Income and Asset Declaration Systems in Indonesia - Country Report. https://www.unodc.org/roseap/uploads/archive/documents/topics/anti-corruption/Indonesia_Asset_declaration_systems_Country_report_revised_TH_1.pdf  
[^11]: Audit Board of the Republic of Indonesia (BPK). Peer Review of the Audit Board of the Republic of Indonesia. https://www.bpk.go.id/assets/files/storage/2022/07/file_storage_1658299895.pdf  
[^12]: EJournal UNIB. Stakeholders’ Participation Analysis in School BOS RKAS Planning. https://ejournal.unib.ac.id/ispaj/article/download/28159/12420/81035  
[^13]: Evaluation of the Indonesian National Standard for Elementary School Furniture Based on Children’s Anthropometry. https://www.researchgate.net/publication/315329167_Evaluation_of_the_Indonesian_National_Standard_for_elementary_school_furniture_based_on_children's_anthropometry  
[^14]: IEOM Society. Implementation of Maintenance Management in Educational Institutions in Indonesia. http://www.ieomsociety.org/singapore2021/papers/219.pdf  
[^15]: SAGE Journals. Mixed-mode building inventory data collection framework: Application to school buildings in Central Sulawesi, Indonesia. https://journals.sagepub.com/doi/abs/10.1177/87552930221110256  
[^16]: Frontegg. What Is Role-Based Access Control (RBAC)? A Complete Guide. https://frontegg.com/guides/rbac  
[^17]: IBM. What Is Role-Based Access Control (RBAC)? https://www.ibm.com/think/topics/rbac  
[^18]: Matec Conferences. Role-based Access Control in Educational Administration System. https://www.matec-conferences.org/articles/matecconf/pdf/2017/53/matecconf_icmite2017_00120.pdf  
[^19]: IRJE. Fixed Asset Management in the Indonesian Government Agencies: A Conceptual Analysis. https://ijecm.co.uk/wp-content/uploads/2017/12/51240.pdf  
[^20]: MDPI Sustainability. Preventive Maintenance Model for National School Buildings in Indonesia. https://www.mdpi.com/2071-1050/13/4/1874  
[^21]: ResearchGate. Preventive Maintenance Model for National School Buildings in Indonesia Using a Constraint Programming Approach. https://www.researchgate.net/publication/349182332_Preventive_Maintenance_Model_for_National_School_Buildings_in_Indonesia_Using_a_Constraint_Programming_Approach  
[^22]: IEOM Society. A Survey of Maintenance Management Systems in Indonesia. http://ieomsociety.org/proceedings/2022istanbul/73.pdf  
[^23]: IJCSNET. Assistance in School Asset Administration Through the Preparation of Room Inventory Cards (KIR). https://ijcsnet.id/index.php/go/article/view/869  
[^24]: World Bank. EdTech in Indonesia - Ready for Take-off. https://documents1.worldbank.org/curated/en/535881589465343528/pdf/EdTech-in-Indonesia-Ready-for-Take-off.pdf  
[^25]: Ministry of Education, Culture, Research and Technology (Indonesia). Indonesia’s K-12 Education Quality Improvement (English). https://repositori.kemdikbud.go.id/30538/1/Indonesias-K-12-Education-Quality-Improvement-English-05122023.pdf  
[^26]: BIRCI. Analysis of the Implementation of Asset Management in the Government Sector (Indonesia). https://www.bircu-journal.com/index.php/birci/article/download/5420/pdf