---
dokumen    : Development Roadmap
proyek     : AbuCom — Sistem Manajemen Terpadu Usaha Percetakan
versi      : 1.0
tanggal    : 2026-06-02
status     : Draft
penyusun   : Principal Technical Project Manager & Development Roadmap Strategist
---

# Development Roadmap — AbuCom

## Riwayat Perubahan Dokumen
| Versi | Tanggal | Perubahan | Oleh |
|:---:|:---:|---|---|
| **1.0** | 2026-06-02 | Pembuatan awal dokumen Development Roadmap berdasarkan data 12 file referensi SDLC. | Principal Technical Project Manager & Development Roadmap Strategist |

---

## 1. Informasi Dokumen
### 1.1. Tujuan Dokumen
Dokumen **Development Roadmap** ini disusun sebagai peta jalan pengembangan komprehensif bagi seluruh tim untuk merencanakan, mengeksekusi, dan mengawal pembangunan proyek perangkat lunak **AbuCom**. Dokumen ini menjadi referensi waktu, prioritas modul, dan alokasi sumber daya agar siklus pengembangan terstruktur, terukur, dan tepat sasaran.

### 1.2. Cakupan Dokumen
Cakupan dokumen ini meliputi:
*   Milestone strategis proyek dan pembagian fase pengembangan (Fase 1 s.d Fase 7).
*   Timeline makro selama 12 bulan (Mei 2026 - Mei 2027) menggunakan Gantt Chart.
*   Prioritas implementasi 10 modul fungsional (MoSCoW) dan dependensinya.
*   Alokasi sumber daya tim pengembang (1 Junior Programmer dan 6 AI Model).
*   Manajemen risiko jadwal, indikator keberhasilan (KPI), dan strategi manajemen perubahan.

### 1.3. Posisi Dokumen dalam Siklus SDLC
Dalam siklus hidup pengembangan perangkat lunak (SDLC) AbuCom, dokumen Development Roadmap bertindak sebagai dokumen manajerial lintas fase yang menjadi panduan utama dari awal hingga pasca Go-Live.

```text
+-------------------------------------------------------+
|                 Seluruh Fase SDLC                     |
|  (Planning, Analysis, Design, Implementasi, Testing,  |
|               Deployment, Maintenance)                |
+-------------------------------------------------------+
                           |
                           v
+=======================================================+
|     Development Roadmap [DOKUMEN INI]                 | <-- PETA JALAN
+=======================================================+
```

### 1.4. Hubungan dengan Dokumen SDLC Lainnya (Input & Output)
| Input (Acuan Primer) | Output (Penerima Manfaat) |
|---|---|
| 1. `narasi.txt` (R-01) | Seluruh fase pelaksanaan proyek (Fase 1-7) |
| 2. `01_project_charter.md` (R-02) | Tim Pengembang AI dan Junior Programmer |
| 3. `02_feasibility_study.md` (R-03) | Pemilik Usaha untuk tracking progres |
| 4. `04_tech_stack_decision.md` (R-04) | |
| 5. `05_innovation_proposal.md` (R-05) | |
| 6. `02_software_requirements.md` (R-06) | |
| 7. `03_system_architecture.md` (R-07) | |
| 8. `03_module_structure.md` (R-08) | |
| 9. `04_git_workflow.md` (R-09) | |
| 10. `01_test_plan.md` (R-10) | |
| 11. `01_deployment_guide.md` (R-11) | |
| 12. `01_maintenance_guide.md` (R-12) | |

### 1.5. Audiens Target
*   **Junior Programmer (Alfatih / Pemilik Usaha)**: Sebagai panduan harian untuk mengelola prioritas pengerjaan dan mengetahui delegasi kerja.
*   **Tim Pengembang AI (Model 1-6)**: Sebagai navigasi instruksi berjenjang dari sistem arsitektur hingga QA agar dapat membangun modul dengan sinkron dan terarah.
*   **Stakeholder Bisnis**: Untuk melakukan pelacakan status proyek (*project tracking*) dan kesiapan operasional (*go-live readiness*).

### 1.6. Definisi, Akronim, dan Singkatan
*   **SDLC**: *Software Development Life Cycle* (Siklus hidup pengembangan perangkat lunak).
*   **Gantt Chart**: Diagram batang yang memvisualisasikan jadwal proyek.
*   **Sprint**: Iterasi pengembangan singkat (2 mingguan) dalam metodologi Agile.
*   **Backlog**: Daftar prioritas fitur atau tugas yang harus dikerjakan.
*   **Critical Path**: Jalur kegiatan proyek yang menentukan total waktu terpendek untuk menyelesaikan proyek.
*   **MoSCoW**: Metode penentuan prioritas (*Must have, Should have, Could have, Won't have*).
*   **Hypercare**: Periode dukungan intensif pasca rilis (Go-Live).
*   **KPI**: *Key Performance Indicator* (Indikator kinerja utama).

---

## 2. Ringkasan Eksekutif Roadmap (Executive Summary)

### 2.1. Visi Proyek
Membangun sistem informasi Point of Sale (POS) dan manajemen operasional terpadu berbasis terminal CLI murni yang *offline*, presisi tinggi, dan dirancang khusus untuk mengeliminasi fraud staf serta selisih kas pada usaha percetakan ritel UMKM AbuCom.

### 2.2. Durasi Total Proyek
Durasi keseluruhan proyek adalah **12 Bulan**, dimulai pada **20 Mei 2026** hingga estimasi Go-Live pada **20 Mei 2027**.

### 2.3. Jumlah Fase Pengembangan
Proses pengembangan dibagi ke dalam **7 Fase Utama**, meliputi:
1. Perencanaan (Planning)
2. Analisis (Analysis)
3. Desain (Design)
4. Implementasi (Construction) - Berjalan dalam 3 Sprint Agile
5. Pengujian (Testing)
6. Deployment (Peluncuran)
7. Pemeliharaan (Maintenance)

### 2.4. Target Go-Live
Target resmi operasional sistem harian di toko (*Go-Live*) adalah pada akhir **Bulan 12 (Mei 2027)**.

### 2.5. Metodologi Pengembangan (Hybrid Waterfall-Agile)
Sistem ini menggunakan metodologi **Hybrid Waterfall-Agile**. Fase 1 hingga Fase 3 (Perencanaan, Analisis, Desain) menggunakan pendekatan *Waterfall* untuk memastikan fondasi arsitektur dan database solid di awal. Fase 4 dan Fase 5 (Implementasi dan Pengujian) menggunakan pendekatan *Agile Iteratif* dengan durasi siklus **Sprint 2 mingguan**, guna mempercepat umpan balik pengembangan dan meminimalisir risiko kegagalan fungsional. Fase 6 dan Fase 7 kembali ke pola deployment linier (*Waterfall* akhir).

---

## 3. Tim Pengembang dan Alokasi Sumber Daya

### 3.1. Susunan Tim Pengembang (7 Anggota: 1 Junior Programmer + 6 AI Model)

Proyek AbuCom sangat mengandalkan otomatisasi melalui asisten AI mengingat keterbatasan waktu Junior Programmer (Pemilik Usaha). Tim terdiri atas 7 entitas spesialis:

| ID Anggota | Peran / Jabatan Utama | Nama / Entitas Spesialis | Deskripsi Tugas Utama |
|---|---|---|---|
| **A-0** | Junior Programmer & Pemilik | **Alfatih** | Menulis narasi dasar, mereviu desain arsitektur, dan memfinalisasi kebutuhan bisnis. Menjalankan peran operasional fisik. |
| **A-1** | System Strategist & Security Lead | **Claude Opus 4.6 (Thinking)** | Menyusun Project Charter, Business Requirements, Security Design, Test Plan, dan Roadmaps. |
| **A-2** | AI Database Architect | **GPT-OSS 120B** | Merancang Database Schema, ERD, DDL (schema.sql & seed.sql), dan mengurus integritas ACID. |
| **A-3** | UI/UX & CLI Interaction Designer | **Gemini 3.1 Pro (Low-Latency)** | Merancang desain interaksi terminal CLI (`rich` dan `tabulate`), flow menu (M.1-M.10). |
| **A-4** | FP Logic Implementer (Layer 2 & 3) | **Claude Sonnet 4.2** | Menulis logika perhitungan (BOM, HPP, Payroll desimal) menggunakan pure Functional Programming (FP) Python. |
| **A-5** | QA Testing & Coverage Engineer | **GPT-OSS 120B / Claude Sonnet** | Membangun dan menjalankan `pytest`, `coverage.py`, integrasi test, dan security scan. |
| **A-6** | DevOps & Deployment Engineer | **Gemini 3.1 Pro (Low-Latency)** | Membangun skrip deployment, environment setup Linux Debian, bash scripts, dan konfigurasi jaringan LAN. |

### 3.2. Matriks Alokasi Tim per Fase

Berikut adalah pembagian peran anggota tim pada masing-masing fase pengembangan:

| Fase Proyek | A-0 (Alfatih/Owner) | A-1 (Claude Opus) | A-2 (GPT DB) | A-3 (Gemini UI) | A-4 (Claude Sonnet) | A-5 (QA Engineer) | A-6 (Gemini DevOps) |
|---|---|---|---|---|---|---|---|
| **1. Perencanaan** | Inisiator Bisnis | Perancang Charter | - | - | - | - | - |
| **2. Analisis** | Penyetuju SRS | Penyusun SRS | Analis Data Master | Analis Interaksi | Analis FP Kebutuhan| - | - |
| **3. Desain** | Penyetuju Desain | Perancang Security| Perancang Skema DB | Perancang Layout CLI| Perancang BOM FP | - | Perancang Topologi |
| **4. Implementasi**| Eksekutor Fisik | Pengawas Modul | Pembuat SQL Wrapper| Pembuat Kode CLI | Programmer Logic Inti| - | Penyiap Runtime |
| **5. Pengujian** | Pelaksana UAT | Pereviu Tes | Uji ACID Database | Uji Navigasi CLI | Perbaikan Bug FP | Eksekutor Pytest | - |
| **6. Deployment** | Eksekutor Pemasangan| Koordinator Rilis | - | - | - | Pereviu Rilis | Eksekutor Deployment|
| **7. Maintenance** | Administrator Lokal | Analis Insiden | Pemulih Database | - | Pembuat Patch Kode | Tester Regresi | Pengelola Backup |

### 3.3. Kapasitas dan Ketersediaan Tim
*   **Junior Programmer (A-0)**: Ketersediaan sangat terbatas (rentan *burnout*) karena harus menangani operasional harian toko cetak. Berperan utama sebagai pembuat keputusan (*decision maker*) dan reviewer.
*   **Tim AI Model (A-1 s.d A-6)**: Ketersediaan penuh 24/7 dan ditugaskan mengerjakan beban *heavy-lifting* seperti penulisan spesifikasi teknis, skema DDL SQL, logika komputasi fungsional Python, boilerplate kode, hingga unit testing.

### 3.4. Strategi Kolaborasi dan Koordinasi Antar-Tim AI
*   Delegasi tugas mengacu sepenuhnya pada **file issue (*.md)** yang berisi spesifikasi input dan output tegas.
*   AI Model sekunder diwajibkan membaca log ringkasan checkpoint sebelum mulai memproduksi baris kode agar memiliki pemahaman lintasan percakapan sebelumnya.
*   Integrasi kode dilakukan di cabang Git repositori secara lokal (`git workflow`), dan setiap modul wajib melalui fase evaluasi QA (A-5) sebelum digabung (`merge`) ke branch `main`.

---

## 4. Peta Jalan Pengembangan Makro (High-Level Roadmap)

### 4.1. Diagram Timeline Visual Roadmap (Mermaid Gantt Chart)

```mermaid
gantt
    title AbuCom Development Roadmap Makro (12 Bulan)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %y

    section "Waterfall: Planning & Design"
    "Fase 1: Perencanaan & Inisiasi"    :done, f1, 2026-05-20, 30d
    "Fase 2: Analisis Kebutuhan"        :done, f2, after f1, 30d
    "Fase 3: Desain Sistem & DB"        :done, f3, after f2, 60d

    section "Agile: Implementation"
    "Sprint I: Fondasi Dasar"           :active, s1, 2026-09-17, 60d
    "Sprint II: Logika Bisnis Inti"     :s2, after s1, 90d
    "Sprint III: Integrasi Lanjutan"    :s3, after s2, 30d

    section "Waterfall: QA & Deployment"
    "Fase 5: Pengujian (Testing)"       :t1, after s3, 30d
    "Fase 6: Deployment & Go-Live"      :d1, after t1, 30d

    section "Maintenance"
    "Fase 7: Pemeliharaan & Hypercare"  :m1, after d1, 60d
```

### 4.2. Ringkasan 8 Milestone Strategis

| No | Fase / Milestone | Durasi | Target Selesai | Status | Keterangan |
|---|---|---|---|---|---|
| 1 | **Charter Disetujui** | 1 Bulan | Bulan 1 | Selesai | Dokumen Perencanaan (Fase 1) |
| 2 | **SRS Final** | 1 Bulan | Bulan 2 | Selesai | Dokumen Analisis (Fase 2) |
| 3 | **Desain Sistem Selesai** | 2 Bulan | Bulan 4 | Selesai | Dokumen Arsitektur & Database (Fase 3) |
| 4 | **Fase Fondasi Selesai** | 2 Bulan | Bulan 6 | Aktif | Implementasi Sprint I (M.7, M.9, M.10) |
| 5 | **Fase MVP Selesai** | 3 Bulan | Bulan 9 | Belum | Implementasi Sprint II (M.1, M.2, M.4) |
| 6 | **Development Code Freeze** | 1 Bulan | Bulan 10 | Belum | Implementasi Sprint III (M.3, M.5, M.6, M.8) |
| 7 | **UAT Sign-off** | 1 Bulan | Bulan 11 | Belum | Pengujian & Verifikasi (Fase 5) |
| 8 | **Peluncuran (Go-Live)** | 1 Bulan | Bulan 12 | Belum | Deployment Produksi (Fase 6) |

### 4.3. Fase Waterfall (Fase 1-3: Perencanaan, Analisis, Desain)
Fokus pada penyiapan blue-print dokumentasi sistem, spesifikasi, serta batasan teknologi (SSoT) secara sekuensial. Tahapan ini wajib solid karena akan menjadi referensi statis untuk sisa proyek.

### 4.4. Fase Agile/Iteratif (Fase 4-5: Implementasi & Testing)
Pembangunan baris kode modul `M.1` hingga `M.10` dijalankan dalam iterasi *Sprint* (durasi 2 mingguan). Setiap Sprint wajib menghasilkan kode Python yang lolos standardisasi (*PEP8, FP Purity*) dan diakhiri dengan otomatisasi pengujian `pytest`.

### 4.5. Fase Waterfall Akhir (Fase 6: Deployment & Go-Live)
Pemasangan server Linux Debian, jaringan LAN luring, instalasi dependensi Python Windows, serta *smoke testing* operasional fisik di konter kasir toko. Berjalan satu arah dan linier.

### 4.6. Fase Pasca Go-Live (Fase 7: Maintenance & Hypercare)
Pemantauan dan pemeliharaan stabil setelah peluncuran, mencakup penanganan bug instan, *backup* harian otomatis, dan operasional *shift* kasir normal.

---

## 5. Rincian Fase Pengembangan (Detail Per Fase)

### 5.1. Fase 1 — Perencanaan & Inisiasi (Bulan 1)
#### 5.1.1. Tujuan Fase
Menyelaraskan ekspektasi bisnis, menentukan ruang lingkup makro, dan menyiapkan sumber daya AI agar selaras dengan target UMKM AbuCom.
#### 5.1.2. Deliverables
*   `docs/sdlc/01_planning/01_project_charter.md`
*   `docs/sdlc/01_planning/02_feasibility_study.md`
*   `docs/sdlc/01_planning/04_tech_stack_decision.md`
*   `docs/sdlc/01_planning/05_innovation_proposal.md`
#### 5.1.3. Aktivitas Utama
- [x] Mendefinisikan visi, tujuan SMART, dan manfaat proyek.
- [x] Mengalokasikan struktur 7 tim pengembang dan menugaskan persona AI.
- [x] Memutuskan teknologi (Python 3.14.2+, MySQL 8.4 LTS, FP, CLI luring).
- [x] Mengidentifikasi potensi inovasi operasional (N-3.1 s.d N-3.12).
#### 5.1.4. Alokasi Tim
Utama: Alfatih (A-0), Claude Opus (A-1).
#### 5.1.5. Entry Criteria
Dokumen narasi dasar pemilik toko telah diterima.
#### 5.1.6. Exit Criteria
Seluruh dokumen Perencanaan disetujui formal oleh Pemilik Usaha.
#### 5.1.7. Status: [Selesai]

### 5.2. Fase 2 — Analisis Kebutuhan (Bulan 2)
#### 5.2.1. Tujuan Fase
Menerjemahkan *Project Charter* ke dalam rincian fungsional sistem (40+ kebutuhan fitur) dan matriks otorisasi pengguna.
#### 5.2.2. Deliverables
*   `docs/sdlc/02_analysis/02_software_requirements.md` (SRS)
*   `docs/sdlc/02_analysis/06_access_control_matrix.md` (ACM)
#### 5.2.3. Aktivitas Utama
- [x] Memetakan 10 modul ke dalam fungsionalitas CRUD secara rinci.
- [x] Mendefinisikan RBAC dengan 8 peran internal toko.
- [x] Menyusun persyaratan performa, portabilitas, dan keamanan non-fungsional.
#### 5.2.4. Alokasi Tim
Utama: Claude Opus (A-1), GPT DB (A-2), Gemini UI (A-3), Claude Sonnet (A-4).
#### 5.2.5. Entry Criteria
Fase 1 (Perencanaan) telah selesai dan disetujui mutlak.
#### 5.2.6. Exit Criteria
SRS dan ACM ditandatangani. Matriks 10 Modul terkunci.
#### 5.2.7. Status: [Selesai]

### 5.3. Fase 3 — Desain Sistem & Database (Bulan 3-4)
#### 5.3.1. Tujuan Fase
Menghasilkan rancangan cetak biru (blue-print) arsitektur sistem 4-layer, keamanan, database, interaksi CLI, dan perhitungan BOM desimal.
#### 5.3.2. Deliverables
*   `docs/sdlc/03_design/01_database_schema.sql` & `03_system_architecture.md`
*   `docs/sdlc/03_design/04_cli_interaction_flow.md`
*   `docs/sdlc/03_design/05_bom_hpp_design.md` & `06_security_design.md`
#### 5.3.3. Aktivitas Utama
- [x] Perancangan DDL (28 tabel MySQL InnoDB) dan seeding data.
- [x] Pembuatan aturan FP Murni, komputasi `Decimal`, integrasi `bcrypt` & `JWT`.
- [x] Desain panel CLI berbasis pustaka `rich` dan `tabulate`.
#### 5.3.4. Alokasi Tim
Utama: GPT DB (A-2), Gemini UI (A-3), Claude Sonnet (A-4), Claude Opus (A-1).
#### 5.3.5. Entry Criteria
SRS dan ACM telah terkunci tanpa perubahan lanjutan.
#### 5.3.6. Exit Criteria
Skema DDL (`schema.sql`) bebas error saat dieksekusi di DBMS MySQL.
#### 5.3.7. Status: [Selesai]

### 5.4. Fase 4a — Implementasi Sprint I: Fondasi & Infrastruktur (Bulan 5-6)
#### 5.4.1. Tujuan Sprint I
Menyelesaikan pembuatan struktur lapisan dasar aplikasi (middleware, konfigurasi runtime, dan layer database) untuk mendukung modul fungsional di sprint selanjutnya.
#### 5.4.2. Backlog Sprint I
*   **M.10** (Konfigurasi Sistem Runtime)
*   **M.9** (Skalabilitas Multi-Cabang / Core DB Wrapper)
*   **M.7** (Keamanan, Audit Trail & Hak Akses) - Autentikasi JWT, Bcrypt, RBAC, Rate Limiting.
#### 5.4.3. Deliverables
*   Folder `config/`, `middleware/`, `db/`, dan fungsi dasar file log.
*   Skrip migrasi dasar database berjalan di Python.
#### 5.4.4. Alokasi Tim Sprint I
Utama: Claude Sonnet (A-4), GPT DB (A-2), Gemini DevOps (A-6).
#### 5.4.5. Entry Criteria
Standar pengkodean (`01_coding_standard.md`) disahkan.
#### 5.4.6. Exit Criteria
Login CLI CLI berjalan sukses terkoneksi ke DB lokal. RBAC memblokir akses invalid.
#### 5.4.7. Sprint Review & Retrospective
Validasi bersama pemilik apakah mekanisme rate-limiting dan bypass UUID kasir aman digunakan.
#### 5.4.8. Status: [Sedang Berjalan]

### 5.5. Fase 4b — Implementasi Sprint II: Logika Bisnis Inti (Bulan 7-9)
#### 5.5.1. Tujuan Sprint II
Membangun Minimum Viable Product (MVP) operasional penjualan dan manajemen inventaris.
#### 5.5.2. Backlog Sprint II
*   **M.1** (Manajemen Transaksi & Kebijakan Harga)
*   **M.2** (Inventaris, BOM & Stock Opname) - Kalkulasi desimal prioritas tertinggi.
*   **M.4** (SDM, Penggajian & Poin Karyawan) - Smart payroll dan komisi poin.
#### 5.5.3. Deliverables
*   Modul logika bisnis M.1, M.2, M.4 (`logic/`) dan antarmuka interaksinya (`cli/`).
*   Injeksi FP Murni pada kalkulasi `Decimal`.
#### 5.5.4. Alokasi Tim Sprint II
Utama: Claude Sonnet (A-4), Gemini UI (A-3).
#### 5.5.5. Entry Criteria
M.7 (Keamanan) berjalan sukses, sesi valid.
#### 5.5.6. Exit Criteria
HPP produk kustom desimal dihitung presisi, shift kasir bisa diserahterimakan, slip gaji terhitung.
#### 5.5.7. Sprint Review & Retrospective
Simulasi perbandingan perhitungan manual vs komputasi M.2 & M.4.
#### 5.5.8. Status: [Belum Dimulai]

### 5.6. Fase 4c — Implementasi Sprint III: Integrasi Lanjutan & Dukungan (Bulan 10)
#### 5.6.1. Tujuan Sprint III
Menyelesaikan modul periferal dan mengunci penulisan baris kode baru (Code Freeze).
#### 5.6.2. Backlog Sprint III
*   **M.3** (Layanan Keuangan Digital & PPOB)
*   **M.5** (Sistem Antrian & Pelacakan Desain)
*   **M.6** (Administrasi Pinjaman, Aset & Pengeluaran)
*   **M.8** (Pembatalan, Retur & CRM Pelanggan) - Enkripsi Fernet UU PDP.
#### 5.6.3. Deliverables
*   Modul kode M.3, M.5, M.6, M.8. Aplikasi *feature complete*.
#### 5.6.4. Alokasi Tim Sprint III
Utama: Claude Sonnet (A-4), Gemini UI (A-3), Claude Opus (A-1).
#### 5.6.5. Entry Criteria
Modul M.1 dan M.2 MVP berfungsi 100% tanpa celah finansial.
#### 5.6.6. Exit Criteria
Seluruh 10 modul aplikasi aktif di CLI. *Development Code Freeze* dideklarasikan.
#### 5.6.7. Sprint Review & Retrospective
Inspeksi final fungsionalitas lintas modul (Integration Review).
#### 5.6.8. Status: [Belum Dimulai]

### 5.7. Fase 5 — Pengujian & Quality Assurance (Bulan 11)
#### 5.7.1. Tujuan Fase
Membuktikan stabilitas, keamanan, dan akurasi perangkat lunak AbuCom CLI terhadap 44 kasus uji (Test Cases) pada Test Plan sebelum sistem dipasang di percetakan riil.
#### 5.7.2. Strategi Pengujian
*   **Unit Testing** untuk fungsi logika keuangan murni FP.
*   **Integration Testing** (Transaksional ACID DB).
*   **UAT (User Acceptance Testing)** oleh Pemilik Toko (Black-Box).
#### 5.7.3. Deliverables
*   `tests/` suite (pytest).
*   Laporan cakupan `coverage.py`.
*   Dokumen UAT Sign-off.
#### 5.7.4. Alokasi Tim
Utama: QA Engineer (A-5), Junior Programmer / Alfatih (A-0).
#### 5.7.5. Entry Criteria
Fase implementasi kode M.1 s.d M.10 telah dinyatakan *Code Freeze*.
#### 5.7.6. Exit Criteria
Lolos UAT, persetujuan tertulis Pemilik untuk naik produksi.
#### 5.7.7. Standar Kualitas
*   Cakupan (Coverage) $\ge 90\%$.
*   $0$ Bug berstatus Critical atau Major.
#### 5.7.8. Status: [Belum Dimulai]

### 5.8. Fase 6 — Deployment & Go-Live (Bulan 12)
#### 5.8.1. Tujuan Fase
Instalasi akhir sistem AbuCom ke dalam lingkungan operasional produksi nyata secara offline LAN.
#### 5.8.2. Aktivitas Deployment
*   Setup Mini PC Server Debian 12 (MySQL 8.4 LTS, ufw, static IP).
*   Setup PC Kasir Windows 11 (Python 3.14.2, printer thermal, venv luring).
*   Konfigurasi Jaringan (Router MikroTik, Switch Hub Cat6).
#### 5.8.3. Program Pelatihan Staf
Pelatihan kasir dan kepala percetakan selama 3 hari simulasi operasi dummy.
#### 5.8.4. Deliverables
*   Lingkungan produksi berjalan.
*   Log Audit operasional nyata aktif.
#### 5.8.5. Alokasi Tim
Utama: Alfatih (A-0), Gemini DevOps (A-6).
#### 5.8.6. Entry Criteria
Dokumen UAT Sign-Off dari Fase 5 ditandatangani. Hardware PC & Router terbeli secara fisik.
#### 5.8.7. Exit Criteria
Sistem dapat memproses dan mencetak transaksi kasir pertama kali di operasional toko (*Go-Live*).
#### 5.8.8. Status: [Belum Dimulai]

### 5.9. Fase 7 — Pemeliharaan & Hypercare (Pasca Bulan 12)
#### 5.9.1. Tujuan Fase
Mengawal dan memelihara sistem pasca rilis produksi untuk menangani bug tak terduga (*hotfixes*) serta rutinitas pencadangan data operasional.
#### 5.9.2. Durasi Hypercare
1-2 Minggu pertama pasca Go-Live dengan dukungan respons instan tingkat 1 (SLA < 1 Jam).
#### 5.9.3. SOP Pemeliharaan Rutin
Dijalankan sesuai panduan pada `01_maintenance_guide.md` (Harian, Mingguan, Bulanan, dst).
#### 5.9.4. Prosedur Penanganan Bug Pasca Go-Live
Pendekatan Git Branching `hotfix/` atau `patch/`, pembaruan ke sandbox staging, Smoke Testing, lalu merge ke `main`.
#### 5.9.5. Alokasi Tim
Utama: Alfatih (A-0), Seluruh AI Model secara *On-Call* via Git Issues.
#### 5.9.6. Status: [Belum Dimulai]

---

## 6. Prioritas dan Urutan Pengembangan Modul

### 6.1. Matriks Prioritas 10 Modul Fungsional (MoSCoW)

| Kategori Prioritas | Modul Fungsional Utama |
|---|---|
| **Must Have** (Fondasi Wajib)<br/>*(Fase 4a: Sprint I)* | <ul><li>**M.10** (Konfigurasi Sistem)</li><li>**M.9** (Skalabilitas Multi-Cabang)</li><li>**M.7** (Keamanan, Audit, RBAC)</li></ul> |
| **Should Have** (Inti Bisnis)<br/>*(Fase 4b: Sprint II)* | <ul><li>**M.1** (Manajemen Transaksi Kasir)</li><li>**M.2** (Inventaris & BOM Desimal)</li><li>**M.4** (SDM, Smart Payroll & Poin)</li></ul> |
| **Could Have** (Nilai Tambah)<br/>*(Fase 4c: Sprint III)* | <ul><li>**M.6** (Administrasi Keuangan Laba/Rugi)</li><li>**M.5** (Antrian & Pelacakan Desain)</li><li>**M.8** (Pembatalan, Retur & CRM)</li><li>**M.3** (Layanan Keuangan PPOB)</li></ul> |
| **Won't Have** (Versi Mendatang) | <ul><li>Integrasi Gateway WhatsApp Real-Time (Internet)</li><li>Aplikasi Web/Mobile Owner</li></ul> |

### 6.2. Pemetaan Modul ke Fase Implementasi

| Modul (ID) | Fase & Sprint | Alokasi Tim Inti | Fokus Target Pengembangan |
|---|---|---|---|
| M.7, M.9, M.10 | Fase 4a (Sprint I) | A-4, A-2, A-6 | Middleware, DB Wrapper, Env Config |
| M.1, M.2, M.4 | Fase 4b (Sprint II) | A-4, A-3 | Kalkulasi BOM desimal, Kasir terminal, Absensi |
| M.3, M.5, M.6, M.8 | Fase 4c (Sprint III) | A-4, A-3, A-1 | Finansial laba rugi, CRM Fernet, PPOB tracker |

### 6.3. Diagram Dependensi Antar-Modul (Mermaid)

```mermaid
flowchart TD
    %% Base Layer (Sprint I)
    M10[M.10 Configs] --> M9[M.9 Cabang DB]
    M9 --> M7[M.7 Security RBAC]
    
    %% Core Business Layer (Sprint II)
    M7 --> M2[M.2 Inventaris & BOM]
    M7 --> M4[M.4 SDM & Payroll]
    M2 --> M1[M.1 Transaksi Kasir]
    
    %% Support Layer (Sprint III)
    M1 --> M5[M.5 Antrian Desain]
    M1 --> M6[M.6 Pinjaman & Laba Rugi]
    M4 --> M6
    M2 --> M6
    M1 --> M8[M.8 Retur & CRM]
    M7 --> M3[M.3 PPOB & Jasa]
```

### 6.4. Justifikasi Urutan Prioritas Modul
*   **Sprint I didahulukan** karena Modul M.7, M.9, M.10 merupakan pondasi keamanan (JWT, RBAC) dan database `cabang_id`. Seluruh transaksi kasir (`M.1`) akan ditolak sistem jika RBAC belum terpasang.
*   **Sprint II difokuskan** pada penyelesaian Modul BOM Desimal (`M.2`) yang menjadi pusat *critical path* matematika program AbuCom, dilanjutkan pembuatan antarmuka transaksionalnya (`M.1`).
*   **Sprint III difokuskan** untuk pelaporan (*reporting*) Laba Rugi (`M.6`) yang mana 100% datanya bergantung pada input data penjualan (`M.1`) dan penggajian (`M.4`) yang telah ada sebelumnya.

### 6.5. Integrasi Fitur Rekomendasi Inovasi ke Roadmap
Berdasarkan dokumen Proposal Inovasi (R-05), prioritas fitur terdistribusi sebagai berikut:
*   **N-3.1 (Akurasi BOM Desimal)**: Sprint II (M.2)
*   **N-3.3 (Smart Payroll Dinamis)**: Sprint II (M.4)
*   **N-3.5 (E-Wallet Comparator)**: Sprint III (M.3)
*   **N-3.9 (Audit Transaksi Batal via Sandi)**: Sprint I (M.7)

---

## 7. Jalur Kritis dan Dependensi (Critical Path & Dependencies)

### 7.1. Identifikasi Jalur Kritis Proyek
Terdapat dua fase yang menjadi *bottleneck* (jalur kritis) dan berpotensi memundurkan timeline 12 bulan secara destruktif:
1.  **Fase 3 (Desain Database)**: Kesalahan relasi DDL pada skema basis data di awal akan mewajibkan perombakan ulang (re-engineering) seluruh query SQL Python di Fase 4.
2.  **Fase 4b (Validasi Komputasi BOM M.2)**: Kegagalan mengimplementasikan FP Python presisi tinggi (`Decimal(15,4)`) akan menggagalkan modul M.1 (Kasir) dan M.6 (Keuangan).

### 7.2. Diagram Dependensi Antar-Fase (Mermaid)

```mermaid
flowchart LR
    F1[Fase 1: Plan] --> F2[Fase 2: Analisis]
    F2 --> F3[Fase 3: DB Design]
    
    %% Critical Path Line
    F3 == Jalur Kritis ==> F4A[Fase 4a: Sprint I]
    F4A == Jalur Kritis ==> F4B[Fase 4b: Sprint II]
    
    F4B --> F4C[Fase 4c: Sprint III]
    F4C --> F5[Fase 5: Testing]
    
    F5 == Kritis: Pass UAT ==> F6[Fase 6: Deployment]
    F6 --> F7[Fase 7: Maintenance]
```

### 7.3. Faktor Penghambat Potensial (Bottlenecks)
1.  **Burnout Pemilik Usaha**: Keterbatasan waktu luang A-0 (Alfatih) akibat harus tetap melayani operasional harian konter percetakan.
2.  **Paradigma Murni FP**: Pengembang Junior Python umumnya terbiasa menggunakan OOP/Kelas, sehingga belajar arsitektur FP tanpa efek samping akan memakan kurva waktu lebih lambat di Fase 4.
3.  **Migrasi Data Awal Excel**: Kesulitan mengekspor 1.000+ data barang dagangan ritel ke format murni `.csv` UTF-8 secara manual.

### 7.4. Strategi Penanganan Jalur Kritis
*   **Delegasi Maksimal ke AI**: Hampir 90% pengerjaan kode *heavy-lifting* diserahkan pada Model AI (A-1 s.d A-6), A-0 murni bertindak sebagai pengawas eksekusi (*review*) dan promotor rilis lokal.
*   **Penyediaan Boilerplate Kode**: Meminta Claude Sonnet (A-4) merilis struktur dasar HOF (Higher Order Function) dan wrapper DB pada awal Sprint I untuk dijadikan templat oleh model sekunder lainnya.
*   **Buffering Waktu**: Menyediakan cadangan deviasi keterlambatan selama 1 bulan pada Fase 4.

---

## 8. Manajemen Risiko Timeline

### 8.1. Risk Register Terkait Jadwal

| No | Risk ID | Risiko (Dampak pada Jadwal) | Probabilitas | Dampak | Risk Score | Rencana Mitigasi | Rencana Kontingensi |
|---|---|---|---|---|---|---|---|
| 1 | `RSK-T-01` | **Keterlambatan Penulisan FP Kode (A-0 sibuk)** | Sedang | Tinggi | 15 (High) | Mendelegasikan seluruh 10 modul murni pada asisten AI (A-4). | Menunda modul M.3 & M.8 (Sprint III) ke Rilis versi 1.1 jika deadline bulan 10 terlewat. |
| 2 | `RSK-T-02` | **Gagal Lolos Pengujian (QA pytest gagal total)** | Rendah | Tinggi | 12 (High) | Penulisan modul dibarengi implementasi Unit Testing TDD (`pytest`) secara simultan. | Perpanjang durasi Fase 5 selama 2 minggu dengan mereduksi waktu Fase 6 pelatihan staf. |
| 3 | `RSK-T-03` | **Hardware Server Belum Terbeli (Go-Live Tertunda)** | Rendah | Ekstrem | 15 (High) | Menyusun budget pembelian sejak Fase 3 (Bulan 4). | Jalankan operasional sementara database menumpang di PC Desktop Kasir Windows (Dual-role) selama 1 bulan. |

### 8.2. Analisis Sensitivitas Jadwal (3 Skenario)
*   **Skenario Best Case (Cepat: 8 Bulan)**: Tim AI mampu menggenerasi kode CLI dan logika FP jauh lebih cepat dari kalkulasi. Eksekusi mulus tanpa refaktor mayor.
*   **Skenario Base Case (Normal: 12 Bulan)**: Proyek berjalan linier sesuai Gantt Chart roadmap, kendala teknis dan revisi berada dalam ambang batas toleransi *buffer* sprint.
*   **Skenario Worst Case (Terlambat: 19 Bulan)**: Kegagalan fatal arsitektur FP mengharuskan perombakan dari awal di pertengahan Fase 4b, ditambah keterbatasan energi Pemilik Toko.

### 8.3. Rencana Kontingensi Jadwal
Jika di akhir Sprint II (Bulan 9) progres masih berada di bawah 60%, maka **Modul M.3, M.5, dan M.8** pada Sprint III akan dipotong paksa dan dipindah ke rilis proyek versi selanjutnya (Versi 1.1). Tim murni memfokuskan sisa waktu untuk penstabilan MVP Transaksi (M.1) dan Persediaan (M.2) agar bisa digunakan oleh kasir pada Bulan 12.

### 8.4. Buffer Waktu dan Cadangan Darurat
Penjadwalan pada Fase 3 dan Fase 4 telah diberikan suntikan waktu (*Time Buffering*) kurang lebih **15%**. Sprint III pada Bulan 10 sengaja dialokasikan sebagai Sprint cadangan untuk penyerapan sisa bug dari sprint sebelumnya.

---

## 9. Indikator Keberhasilan Per Fase (Key Performance Indicators)

### 9.1. KPI Fase Perencanaan & Analisis
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Perencanaan | Persetujuan Dokumen Charter | 100% | Tanda tangan *Sign-off* (A-0) |
| Analisis | Kelengkapan SRS dan ACM | 100% Modul | Validasi checklist 40+ Fitur |

### 9.2. KPI Fase Desain
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Desain | Integritas Skema Database | 100% Valid | Bebas warning/error saat import `schema.sql` di console MySQL |

### 9.3. KPI Fase Implementasi (Per Sprint)
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Sprint I | Middleware & Setup Validasi | 100% | Autentikasi dan DB Wrapper sukses berjalan |
| Sprint II | Fitur MVP Beroperasi | 100% | Transaksi M.1 tersimpan dengan HPP M.2 akurat |
| Sprint III | Fitur Lengkap Beroperasi | 100% | 10 modul tampil di CLI |

### 9.4. KPI Fase Testing
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Pengujian | Code Coverage | $\ge 90\%$ | Output dari pustaka `coverage.py` |
| Pengujian | Bug Tingkat Critical/Major | $0$ Kasus | Review laporan di Bug Tracker |
| Pengujian | Persetujuan Produksi (UAT) | 100% | Tanda tangan UAT Sign-off Pemilik |

### 9.5. KPI Fase Deployment & Go-Live
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Peluncuran | Sukses Operasi Transaksi | $\ge 10$ | Pengamatan manual Laporan Transaksi Shift Hari ke-1 |

### 9.6. KPI Fase Maintenance
| Fase | KPI | Target | Metode Pengukuran |
|---|---|---|---|
| Pemeliharaan | Backup Sukses Terenkripsi | 100% | Restorasi ZIP manual berkala sukses di Sandbox |

---

## 10. Strategi Manajemen Perubahan (Change Management)

### 10.1. Prosedur Perubahan Ruang Lingkup (Scope Change Request)
Jika Pemilik (A-0) ingin menambahkan fitur baru di luar SRS (seperti integrasi scanner *Barcode* eksternal), maka Pemilik wajib membuka Issue/Permintaan baru (*Change Request*) ke A-1 (System Strategist). Penambahan fitur dilarang disusupkan diam-diam (*Scope Creep*) di tengah berlangsungnya fase implementasi.

### 10.2. Dampak Perubahan terhadap Roadmap
Setiap penambahan fitur dianalisis dampaknya terhadap Timeline dan Database. Jika menambah beban komputasi di atas 10%, fitur tersebut ditolak di versi saat ini, dan ditambahkan paksa ke **Backlog Pengembangan Versi 1.1** (Di luar roadmap 12 bulan ini).

### 10.3. Proses Eskalasi dan Persetujuan Perubahan
Pemilik Usaha AbuCom bertindak sebagai otorisator absolut (*Accountable*). Tidak ada satu baris kode inovasi AI (sehebat apa pun itu) yang boleh digabungkan ke cabang repositori `main` jika belum ada verifikasi *Sign-off* luring (*offline approval*) oleh Pemilik.

---

## 11. Catatan dan Rekomendasi Tambahan

### 11.1. Rekomendasi untuk Optimasi Timeline
Bila budget proyek di pertengahan jalan memungkinkan, percepatan 2-3 minggu (*Schedule Crashing*) dapat diraih dengan membeli hardware Server dan PC Kasir lebih awal pada Bulan 8, sehingga *Deployment Sandbox* dapat diuji beriringan dengan penyusunan kode M.3 (Sprint III).

### 11.2. Catatan Khusus untuk Junior Programmer
Sadarilah kapasitas beban kerja fisik (*Burnout Alert*). Utamakan penggunaan AI Code Generator untuk menulis unit test dan modul CRUD berulang. Jangan membuang waktu memodifikasi tampilan estetika warna terminal (`rich`) sebelum logika bisnis BOM desimal berjalan presisi 100%.

### 11.3. Catatan Khusus untuk Tim AI Model
AI Developer (A-2, A-3, A-4, A-6) **DIWAJIBKAN MUTLAK** selalu membaca `01_coding_standard.md`, `04_tech_stack_decision.md`, dan rincian arsitektur 4-layer secara sekuensial sebelum menghasilkan *Python Code Snippets*. **Larangan keras menggunakan Class/OOP pada kode layer logika bisnis!**

### 11.4. Panduan Pembacaan Dokumen Ini
Dokumen roadmap ini adalah *Living Document*. Tabel Bab 5 (Fase) harus terus diperbarui metadatanya (dari Status `[Belum Dimulai]` menjadi `[Sedang Berjalan]` atau `[Selesai]`) secara berkala di repositori Markdown GitHub/Lokal.

---

## 12. Referensi Dokumen

| No | Nama File | Lokasi Path Relatif | Keterangan |
|---|---|---|---|
| 1 | `narasi.txt` | `docs/sdlc/narasi.txt` | Konteks bisnis toko, prioritas AI, ekspektasi owners. |
| 2 | `01_project_charter.md` | `docs/sdlc/01_planning/01_project_charter.md` | Milestone, tim developer (Anggota 1-6), dan anggaran proyek. |
| 3 | `02_feasibility_study.md` | `docs/sdlc/01_planning/02_feasibility_study.md` | Analisis sensitivitas jadwal dan kelayakan implementasi. |
| 4 | `04_tech_stack_decision.md` | `docs/sdlc/01_planning/04_tech_stack_decision.md` | SSoT infrastruktur bahasa Python 3.14.2+ dan FP. |
| 5 | `05_innovation_proposal.md` | `docs/sdlc/01_planning/05_innovation_proposal.md` | Prioritas modul inovatif penghemat biaya & waktu. |
| 6 | `02_software_requirements.md`| `docs/sdlc/02_analysis/02_software_requirements.md` | Penjabaran SRS fungsi CRUD atas 10 modul sistem AbuCom. |
| 7 | `03_system_architecture.md` | `docs/sdlc/03_design/03_system_architecture.md` | Desain lapisan 4-layer fungsional dan topologi offline. |
| 8 | `03_module_structure.md` | `docs/sdlc/04_implementation/03_module_structure.md` | Distribusi *file tree structure* per modul Python. |
| 9 | `04_git_workflow.md` | `docs/sdlc/04_implementation/04_git_workflow.md` | Skema siklus iteratif Git dan durasi standar sprint. |
| 10| `01_test_plan.md` | `docs/sdlc/05_testing/01_test_plan.md` | Acuan standar lolos uji UAT (0 Bug Critical). |
| 11| `01_deployment_guide.md` | `docs/sdlc/06_deployment/01_deployment_guide.md` | Rencana rilis server Linux luring dan durasi waktu. |
| 12| `01_maintenance_guide.md` | `docs/sdlc/07_maintenance/01_maintenance_guide.md` | SOP keberlanjutan pasca-rilis Go-Live dan backup recovery. |

---

## Glosarium

*   **Agile**: Metodologi pengembangan perangkat lunak dinamis, adaptif, dan iteratif.
*   **Backlog**: Daftar panjang pekerjaan (fitur) teknis yang terorganisasi dan menunggu dikerjakan pada siklus sprint berikutnya.
*   **Critical Path**: Rangkaian aktivitas proyek yang durasinya paling panjang dan tidak dapat ditunda tanpa memundurkan tanggal Go-Live keseluruhan proyek.
*   **Gantt Chart**: Grafik jadwal berbentuk bilah batang (bar-chart) horizontal yang mengilustrasikan penjadwalan proyek berdasarkan waktu.
*   **Go-Live**: Titik perilisan (deployment) produk di mana pengguna akhir (staf kasir nyata) mulai menggunakan sistem secara harian.
*   **Hypercare**: Masa pendampingan ekstra (*support level tinggi*) selama beberapa hari/minggu persis setelah *Go-Live* untuk mengantisipasi potensi insiden kegagalan mendadak.
*   **KPI (Key Performance Indicator)**: Ukuran metrik standar matematis yang bisa dikuantifikasi untuk menilai tingkat kemajuan atau keberhasilan penyelesaian suatu fase proyek.
*   **MoSCoW Method**: Teknik penentuan prioritas manajemen kebutuhan berjenjang atas fitur (*Must have*, *Should have*, *Could have*, dan *Won't have*).
*   **Sprint**: Jendela periode waktu (*time-box*) singkat dengan durasi konstan (biasanya 2-4 minggu) di mana sejumlah fitur sistem diselesaikan hingga level *shippable*.
*   **UAT (User Acceptance Testing)**: Uji kelayakan aplikasi secara fungsional (*black-box*) oleh pengguna asli bisnis (Pemilik/Kepala Percetakan) sebelum peluncuran produksi disetujui.
*   **Waterfall**: Metodologi pembangunan aplikasi secara konvensional, linear, dan kaku (*sekuensial*) menuruni alur tanpa berbalik ke tahapan atas secara instan.
