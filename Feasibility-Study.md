# Feasibility Study — Sistem Manajemen Usaha Percetakan "AbuCom"

## Metadata Dokumen

| Atribut              | Detail                                                    |
| -------------------- | --------------------------------------------------------- |
| **Versi**            | 1.1.0                                                     |
| **Status**           | [done]                                                    |
| **Tanggal Dibuat**   | 2026-05-11                                                |
| **Tanggal Direvisi** | 2026-05-11                                                |
| **Disusun Oleh**     | Senior Business Analyst & Enterprise Architect (AI Review)|

---

## 1. Executive Summary

Dokumen ini menyajikan evaluasi kelayakan menyeluruh terhadap proyek **AbuCom — Sistem Manajemen Usaha Percetakan Terpadu**, sebuah aplikasi berbasis CLI (Command Line Interface) menggunakan bahasa Python dengan paradigma *Functional Programming*. Sistem ini dirancang untuk mengotomatisasi seluruh operasional usaha percetakan UMKM ke dalam satu platform terpusat.

Evaluasi dilakukan terhadap lima dimensi kelayakan: **teknis, operasional, ekonomi/finansial, jadwal, dan risiko**. Berdasarkan analisis yang dilakukan, berikut adalah ringkasan temuan:

- **Kelayakan Teknis**: **Layak.** Seluruh teknologi yang dibutuhkan (Python 3.14.2, MySQL, library open-source) tersedia secara gratis dan matang. Tim pengembang terdiri dari satu Junior Programmer yang dibantu oleh enam agen AI dengan spesialisasi berbeda, yang secara kolektif mampu menangani kompleksitas 20 modul fungsional.
- **Kelayakan Operasional**: **Layak dengan catatan.** Sistem secara langsung menjawab permasalahan kritis yang dialami pemilik usaha (beban kerja berlebihan, pencatatan manual, data berserakan). Namun, adopsi CLI oleh karyawan non-teknis memerlukan panduan pengguna yang komprehensif.
- **Kelayakan Ekonomi**: **Layak.** Dengan estimasi biaya pengembangan langsung sangat minim (Rp 0 — Rp 500.000) yang dialokasikan untuk kebutuhan infrastruktur lokal minor, investasi yang diperlukan sangat kecil dibandingkan manfaat efisiensi waktu, pengurangan human error, dan peningkatan akurasi data.
- **Kelayakan Jadwal**: **Layak dengan mitigasi.** Timeline 12 bulan yang ditetapkan dinilai realistis melalui pendekatan pengembangan bertahap (modul inti pada 6 bulan pertama). Manajemen yang disiplin diperlukan untuk mengelola kompleksitas 20 modul.
- **Risiko**: Teridentifikasi 6 risiko tingkat tinggi, namun seluruh mitigasi telah dirancang untuk masing-masing risiko tersebut.

**Rekomendasi: GO** — Proyek layak dilanjutkan ke fase berikutnya dalam siklus SDLC dengan memperhatikan strategi mitigasi risiko yang telah diidentifikasi.

---

## 2. Project Background & Objective

### 2.1 Latar Belakang

Pemilik usaha merupakan pelaku UMKM di bidang layanan jasa percetakan yang mengelola dan menjalankan seluruh operasional secara mandiri. Usaha ini memiliki lima lini layanan utama:

1. **Produk Percetakan** — cetak stempel flash, cetak foto, buku yasin, undangan pernikahan, baliho, fotocopy, pengetikan, print data, cetak stiker, nama dada, dan percetakan kustom lainnya.
2. **Penjualan Alat Tulis Kantor (Retail)** — kertas HVS, kertas foto, kertas undangan, tinta, pulpen, hekter, map, lakban, pensil, dan perlengkapan kantor lainnya.
3. **Layanan Digital & PPOB** — pulsa handphone, token listrik, paket data, dan pembayaran tagihan listrik.
4. **Jasa Keuangan** — transfer uang antar bank dan tarik tunai melalui berbagai akun digital (Agen Bank Mandiri, Dana, Gopay, LinkAja, ShopeePay, OVO).
5. **Jasa Teknis** — perbaikan printer dan instalasi ulang sistem operasi komputer/laptop.

Seluruh pencatatan operasional saat ini dilakukan secara manual menggunakan Microsoft Excel dengan data yang tersebar di berbagai file. Kondisi ini menimbulkan permasalahan kritis berupa beban kerja berlebihan, pencatatan tidak akurat (terutama pada pengurangan stok dan HPP), data berserakan, serta tekanan mental (stres dan burnout) pada pemilik.

### 2.2 Tujuan Proyek

| No. | Tujuan                                                                                         |
| --- | ---------------------------------------------------------------------------------------------- |
| 1   | Mengotomatisasi seluruh proses operasional usaha percetakan ke dalam satu aplikasi terpadu.    |
| 2   | Menghasilkan laporan keuangan dan pergerakan stok yang akurat secara otomatis.                 |
| 3   | Mendukung pengelolaan multi-karyawan (7 posisi) dengan sistem SDM, penggajian, dan insentif.   |
| 4   | Menyediakan analisis profitabilitas (laba/rugi) per layanan untuk pengambilan keputusan.       |
| 5   | Mempersiapkan arsitektur berskala besar (Multi-Branch Ready) untuk masa depan.                 |

---

## 3. Technical Feasibility

### 3.1 Ketersediaan Teknologi

| Komponen               | Teknologi              | Ketersediaan | Keterangan                                                                 |
| ---------------------- | ---------------------- | ------------ | -------------------------------------------------------------------------- |
| Bahasa Pemrograman     | Python 3.14.2+         | ✅ Tersedia   | Open-source, dukungan komunitas luas, ekosistem stabil.                    |
| Paradigma              | Functional Programming | ✅ Tersedia   | Pendekatan deklaratif yang meminimalisir efek samping (side effects).      |
| Database               | MySQL                  | ✅ Tersedia   | Open-source, stabil, mampu menangani relasi data yang kompleks.            |
| Library Integrasi      | mysql-connector-python | ✅ Tersedia   | Konektor resmi database.                                                   |
| Environment Variable   | python-dotenv          | ✅ Tersedia   | Manajemen konfigurasi yang aman.                                           |
| Keamanan & Kriptografi | bcrypt, pyjwt          | ✅ Tersedia   | Standar industri untuk hashing password dan manajemen token otentikasi.    |
| Antarmuka              | CLI/Console            | ✅ Tersedia   | Mengurangi kompleksitas antarmuka grafis pada fase awal proyek.            |

### 3.2 Ketersediaan Infrastruktur

Sistem dirancang untuk berjalan pada infrastruktur *on-premise* yang sudah dimiliki:
- **Sistem Operasi**: Linux Debian 12 Bookworm dan Windows 11.
- **Perangkat Keras**: Komputer/laptop *existing* dipastikan kompatibel untuk menjalankan Python dan MySQL server lokal.
- **Deployment**: Deployment bersifat lokal. Tidak diperlukan biaya server *cloud*.

### 3.3 Kapabilitas Tim Pengembang

Kapasitas tim pengembang sangat unik dan memadai, terdiri dari 1 pengembang manusia dan 6 agen kecerdasan buatan:

| No. | Anggota                           | Peran Utama                          |
| --- | --------------------------------- | ------------------------------------ |
| 0   | Junior Programmer (Pemilik Usaha) | Koordinator proyek & implementasi dasar |
| 1   | Gemini 3.1 Pro (High)             | Arsitektur kompleks & logika berat   |
| 2   | Gemini 3.1 Pro (Low)              | Pengerjaan rutin & dokumentasi       |
| 3   | Gemini 3 Flash                    | Review cepat & debugging ringan      |
| 4   | Claude Sonnet 4.6 (Thinking)      | Deep coding & refactoring            |
| 5   | Claude Opus 4.6 (Thinking)        | Strategi sistem & keamanan           |
| 6   | GPT-OSS 120B (Medium)             | Pembuatan boilerplate & data dummy   |

### 3.4 Kesimpulan Kelayakan Teknis

**LAYAK.** Seluruh teknologi yang diusulkan berstatus open-source dan stabil, menghilangkan risiko lisensi. Infrastruktur yang ada telah memenuhi spesifikasi minimum. Arsitektur aplikasi berbasis CLI dan penggunaan tim pengembang terdistribusi (AI) meminimalkan hambatan teknis yang berarti.

---

## 4. Operational Feasibility

### 4.1 Penyelesaian Masalah Bisnis

| Masalah Saat Ini                             | Solusi yang Ditawarkan oleh Sistem                                                          |
| -------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Beban operasional pada satu orang            | Otomatisasi HPP, stok, pelaporan, dan manajemen SDM terpadu.                                |
| Pencatatan Excel rawan *human error*         | Validasi integritas data pada *database* pusat serta manajemen *Audit Trail*.               |
| Tidak ada pelacakan status pesanan pelanggan | Sistem *Job Tracking* (Antri → Proses Desain → Produksi → Selesai → Diambil).               |
| Perbedaan uang fisik dan stok di lapangan    | Modul khusus untuk *Stock Opname* dan Rekonsiliasi Kas harian.                              |
| Perhitungan pemakaian bahan baku tidak presisi| Penghitungan stok berbasis dimensi/volume dan sistem HPP berbasis BOM (*Bill of Materials*).|

### 4.2 Kemudahan Adopsi oleh End-User

Sistem dirancang untuk digunakan oleh 7 peran: Pemilik, Pramuniaga, Kasir, Desainer, Bagian Produksi Cetak, Staf Fotocopy & Print, dan Bagian Gudang. 

**Tantangan Adopsi:**
- Penggunaan antarmuka **CLI (Command Line Interface)** memerlukan adaptasi yang tinggi bagi karyawan non-teknis dibandingkan antarmuka grafis (GUI).
- **Mitigasi:** Struktur navigasi berbasis menu angka/huruf yang konsisten, validasi input yang ketat (mencegah aplikasi *crash*), serta penyusunan panduan operasional pengguna (*User Manual*) yang sangat komprehensif.

### 4.3 Kesimpulan Kelayakan Operasional

**LAYAK DENGAN CATATAN.** Aplikasi secara langsung memecahkan isu operasional inti. Tantangan utamanya terletak pada kurva pembelajaran CLI bagi karyawan baru. Rencana rekrutmen karyawan sejalan dengan ketersediaan fitur manajemen SDM, hak akses (*Role-Based Access Control*), dan insentif pada aplikasi ini.

---

## 5. Economic / Financial Feasibility

### 5.1 Estimasi Biaya (Cost Analysis)

Pengembangan perangkat lunak ini memiliki struktur biaya yang sangat menguntungkan karena minimnya pengeluaran eksternal:

| Kategori Biaya                       | Estimasi               | Keterangan                                                         |
| ------------------------------------ | ---------------------- | ------------------------------------------------------------------ |
| Lisensi Perangkat Lunak              | Rp 0                   | Menggunakan tumpukan teknologi *open-source*.                      |
| Biaya Infrastruktur Server           | Rp 0                   | Deployment lokal pada perangkat *existing*.                        |
| Biaya Tenaga Kerja (Programmer)      | Rp 0                   | Dilakukan mandiri dengan bantuan asisten AI.                       |
| Biaya Infrastruktur Minor/Cadangan   | Rp 500.000             | Anggaran tak terduga untuk kebutuhan jaringan/kabel lokal.         |
| *Opportunity Cost* Waktu Pemilik     | Rp 5.000.000 / bulan   | Waktu manajerial yang dialokasikan pemilik untuk fase *development*|

**Total Biaya Langsung (*Direct Cost*): Maksimal Rp 500.000.**

### 5.2 Estimasi Manfaat (Benefit Analysis)

Berdasarkan analisis nilai keekonomian yang dihasilkan dari efisiensi operasional, estimasi keuntungan setiap bulannya mencakup:

| Sumber Manfaat Keuangan                                | Estimasi Nilai Bulanan |
| ------------------------------------------------------ | ---------------------- |
| Penghematan Waktu (Setara gaji operasional 1 orang)    | Rp 3.000.000           |
| Pencegahan Kerugian Akibat Selisih Stok & Salah Catat  | Rp 1.500.000           |
| Peningkatan Kapasitas Layanan Pelanggan (Kecepatan)    | Rp 2.000.000           |
| **Total Estimasi Manfaat per Bulan**                   | **Rp 6.500.000**       |

### 5.3 Analisis Kelayakan

Dengan biaya pengembangan langsung yang hampir nol, Return on Investment (ROI) proyek ini akan tercapai sejak bulan pertama aplikasi digunakan di lingkungan produksi (*Go-Live*). *Opportunity cost* waktu pemilik terbayarkan penuh oleh peningkatan kualitas hidup, penurunan tingkat stres, dan efisiensi operasional jangka panjang.

### 5.4 Kesimpulan Kelayakan Ekonomi

**LAYAK.** Proyek ini memiliki profil risiko finansial yang sangat rendah dengan potensi pengembalian nilai yang signifikan.

---

## 6. Schedule Feasibility

### 6.1 Rencana Garis Waktu (*Timeline*)

Total durasi pengembangan diestimasi memakan waktu **12 bulan**, dibagi menjadi tahapan berikut:

| Fase SDLC (Waterfall)                  | Periode        | Durasi   | Target Utama                                                    |
| -------------------------------------- | -------------- | -------- | --------------------------------------------------------------- |
| **1. Planning & Analysis**             | Bulan 1 — 2    | 2 bulan  | Dokumen perencanaan lengkap, spesifikasi kebutuhan sistem.      |
| **2. Design**                          | Bulan 3        | 1 bulan  | Arsitektur *database*, *flowchart* CLI, dan dokumentasi desain. |
| **3. Implementation (Modul Inti)**     | Bulan 4 — 7    | 4 bulan  | Percetakan, Retail ATK, Stok & HPP Dasar, Keuangan Utama.       |
| **4. Implementation (Modul Lanjutan)** | Bulan 8 — 10   | 3 bulan  | SDM & Penggajian, PPOB, *Job Tracking*, Pinjaman, Keamanan.     |
| **5. Testing & UAT**                   | Bulan 11       | 1 bulan  | Pengujian integrasi menyeluruh dan penerimaan pengguna akhir.   |
| **6. Deployment & Stabilisasi**        | Bulan 12       | 1 bulan  | *Live production*, migrasi data Excel ke MySQL, stabilisasi.    |

### 6.2 Evaluasi Jadwal

**Faktor Pendukung:** Penggunaan tim berbasis AI yang tersedia 24/7 dapat memangkas waktu pengembangan (*coding*) secara drastis dibandingkan kecepatan manusia. Pendekatan rilis prioritas untuk modul inti mengamankan penyelesaian target operasional dasar di bulan ke-7.

**Faktor Risiko:** Lingkup 20 modul fungsional sangat masif. Mengelola dependensi antar-modul dan melakukan pengujian komprehensif pada bulan ke-11 akan sangat menantang.

### 6.3 Kesimpulan Kelayakan Jadwal

**LAYAK DENGAN MITIGASI.** Timeline 12 bulan dinyatakan realistis dengan satu syarat mutlak: manajemen *scope creep* yang ketat (perubahan kebutuhan harus ditolak jika melewati kapasitas) dan pengujian tidak boleh menumpuk di bulan ke-11, melainkan dilakukan paralel setiap penyelesaian modul (*Continuous Testing*).

---

## 7. Risk and Mitigation Strategy

Terdapat risiko-risiko utama yang harus dikelola agar tidak menggagalkan implementasi sistem:

| No. | Identifikasi Risiko                                                                          | Probabilitas | Dampak     | Level      | Rencana Mitigasi                                                                                                            |
| --- | -------------------------------------------------------------------------------------------- | ------------ | ---------- | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| R1  | **Kompleksitas Lingkup (Scope):** Cakupan 20+ modul melebihi kapasitas eksekusi waktu normal. | Sedang       | Tinggi     | **Kritis** | Disiplin pada pengerjaan fase Modul Inti (Bulan 4-7) sebelum menyentuh Modul Lanjutan. Tolak penambahan fitur baru (*scope creep*). |
| R2  | **Migrasi Data Kotor:** Data Excel yang tidak terstruktur menyebabkan database awal cacat.     | Tinggi       | Sedang     | **Tinggi** | Disediakan modul *Input Data Awal* untuk memastikan data diverifikasi secara manual sebelum disimpan ke *database* MySQL.    |
| R3  | **Hambatan Adopsi Pengguna:** Karyawan menolak menggunakan sistem berbasis CLI.                | Sedang       | Sedang     | **Sedang** | Antarmuka harus dibuat sangat intuitif, menggunakan navigasi konvensional, dan disediakan panduan *User Manual* yang lengkap. |
| R4  | **Kegagalan Keamanan Data Sensitif:** Akses tidak sah ke data tabungan/pinjaman pemilik.       | Rendah       | Tinggi     | **Tinggi** | Implementasi autentikasi ketat berbasis JWT dan *Role-Based Access Control* (RBAC) yang memisahkan hak *Owner* dan Karyawan. |
| R5  | **Ketergantungan *Single Point of Failure*:** Kebutuhan bisnis hanya ada di kepala pemilik.    | Tinggi       | Sedang     | **Tinggi** | Dokumentasi solid pada *Project Charter* dan *Feasibility Study* ini sebagai pedoman referensi statis yang tak bisa diubah sepihak. |
| R6  | **Kalkulasi Stok Dimensi Gagal:** Kompleksitas menghitung pemakaian bahan baku berukuran.      | Sedang       | Tinggi     | **Tinggi** | Prioritaskan pengembangan algoritma *Bill of Materials* (BOM) multi-satuan di awal untuk validasi matematika sebelum diintegrasikan. |

---

## 8. Conclusion & Recommendation (Go / No-Go)

### 8.1 Ringkasan Evaluasi

| Dimensi Kelayakan      | Kesimpulan               |
| ---------------------- | ------------------------ |
| Kelayakan Teknis       | ✅ **Layak**              |
| Kelayakan Operasional  | ✅ **Layak (dg catatan)** |
| Kelayakan Ekonomi      | ✅ **Layak**              |
| Kelayakan Jadwal       | ✅ **Layak (dg mitigasi)**|
| Risiko                 | ⚠️ **Terkelola**          |

### 8.2 Keputusan Eksekutif

## **🟢 GO — Proyek Layak Dilanjutkan**

Berdasarkan analisis kelayakan yang ketat terhadap kelima dimensi, pengembangan proyek **AbuCom — Sistem Manajemen Usaha Percetakan Terpadu** dinyatakan secara resmi **LAYAK** untuk segera dilanjutkan ke fase berikutnya dalam metodologi SDLC (*Requirements Analysis & Design*).

**Argumentasi Utama Persetujuan:**
Sistem ini terbukti esensial dan mendesak untuk menyelamatkan operasional usaha dari keruntuhan sistem manual (*burnout* pemilik, *human error*, ketidakakuratan finansial). Tingkat investasi finansial yang diperlukan untuk eksekusi proyek ini nyaris tidak ada, sedangkan potensi tingkat pengembalian (*Return on Investment*) baik berupa penghematan waktu maupun pencegahan kebocoran kas sangat tinggi. Penerapan sistem modular secara bertahap memberikan jaminan keamanan atas jadwal yang telah ditargetkan.

---

## Referensi Dokumen

- `docs/sdlc/narasi.txt`
- `docs/sdlc/01_planning/01_project_charter.md`
