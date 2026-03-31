# Requirements: SRS Maintenance Sirangga — LaTeX Template

**Defined:** 2026-03-09
**Core Value:** Template LaTeX modular yang menghasilkan dokumen SRS identik secara struktural dengan Word asli, mudah diisi ulang untuk aplikasi lain.

## v1 Requirements

### Infrastructure

- [x] **INFRA-01**: Struktur direktori terbuat: `/src`, `/assets/pdf`, `/assets/pics`
- [x] **INFRA-02**: `main.tex` sebagai entry point yang mengompilasi seluruh bab via `\input`
- [x] **INFRA-03**: `README.md` berisi panduan penggunaan dan perintah kompilasi
- [x] **INFRA-04**: Checklist kontrak per bab tersedia sebagai validation gate sebelum eksekusi

### Front Matter

- [x] **FRONT-01**: Cover page menampilkan judul "Software Requirement Specification (SRS)", nama aplikasi, dan identitas institusi
- [x] **FRONT-02**: Halaman Sejarah Dokumen berisi tabel Pembuatan Dokumen (Versi, Tanggal, Dibuat Oleh, Nama File) dan tabel Perubahan Dokumen
- [x] **FRONT-03**: Daftar Isi (ToC) ter-generate otomatis dari heading LaTeX dengan nomor halaman
- [x] **FRONT-04**: Daftar Gambar dan Daftar Tabel ter-generate otomatis dari `\caption`

### Pra-Bab: Kerangka Konseptual

- [x] **PKKS-01**: Sub-bab A — Definisi Konseptual dengan tabel prompt AI dan placeholder `[output isi disini]`
- [x] **PKKS-02**: Sub-bab B — Dasar Hukum dan Regulasi dengan tabel prompt dan daftar regulasi placeholder
- [x] **PKKS-03**: Sub-bab C — Klasifikasi `[Nama Aplikasi]` dalam Hierarki Sistem dengan tabel klasifikasi dan tabel prompt
- [x] **PKKS-04**: Sub-bab D — Representasi Hierarki dengan instruksi PlantUML (heading level 4 dipertahankan)

### Bab 1: Pendahuluan

- [x] **BAB1-01**: 1.1 Latar Belakang — placeholder teks naratif
- [x] **BAB1-02**: 1.2 Maksud dan Tujuan — placeholder teks naratif
- [x] **BAB1-03**: 1.3 Ruang Lingkup — placeholder teks naratif
- [x] **BAB1-04**: 1.4 Definisi, Akronim dan Singkatan — tabel 2 kolom (Istilah/Akronim/Singkatan, Definisi)
- [x] **BAB1-05**: 1.5 Referensi — daftar referensi placeholder

### Bab 2: Deskripsi Umum

- [x] **BAB2-01**: 2.1 Fungsi Aplikasi — tabel atau daftar fungsi utama placeholder
- [x] **BAB2-02**: 2.2 Karakteristik Pengguna — tabel pengguna dan karakteristiknya
- [x] **BAB2-03**: 2.3 Batasan — daftar batasan sistem placeholder
- [x] **BAB2-04**: 2.4 Asumsi dan Ketergantungan — daftar asumsi placeholder

### Bab 3: Desain Arsitektur Aplikasi

- [x] **BAB3-01**: 3.1 Perspektif Aplikasi — placeholder teks dan gambar arsitektur
- [x] **BAB3-02**: 3.2 Model Arsitektur Aplikasi — placeholder dengan instruksi PlantUML Monolith/MVC
- [x] **BAB3-03**: 3.3 Arsitektur Jaringan — placeholder gambar jaringan dan instruksi PlantUML
- [x] **BAB3-04**: 3.4 Teknologi Digunakan — tabel teknologi (stack, versi, keterangan)
- [x] **BAB3-05**: 3.5 Aktor — tabel atau daftar aktor sistem
- [ ] **BAB3-06**: 3.6.1 Flow Chart — template per proses bisnis dengan instruksi PlantUML
- [ ] **BAB3-07**: 3.6.2 Use Case Diagram — template dengan instruksi PlantUML dan keterangan
- [ ] **BAB3-08**: 3.6.3 Class Diagram — template dengan instruksi PlantUML dan keterangan
- [ ] **BAB3-09**: 3.6.4 Activity Diagram — template per prosedur dengan instruksi PlantUML
- [ ] **BAB3-10**: 3.6.5 Sequence Diagram — template per prosedur dengan instruksi PlantUML

### Bab 4: Desain Basis Data

- [x] **BAB4-01**: 4.1 Model Arsitektur Data — placeholder diagram ERD dan penjelasan
- [x] **BAB4-02**: 4.2 Entitas Data Berdasarkan Proses Bisnis — tabel atau daftar entitas placeholder

### Bab 5: Desain Antarmuka

- [x] **BAB5-01**: 5.1 Template halaman antarmuka — template repeatable per halaman `[Nama Halaman]` dengan placeholder gambar

### Bab 6: Rekomendasi

- [x] **BAB6-01**: 6.1 Rekomendasi Teknis — daftar rekomendasi teknis placeholder
- [x] **BAB6-02**: 6.2 Rekomendasi Non Teknis — daftar rekomendasi non-teknis placeholder

## v2 Requirements

### Enhancements

- **V2-01**: CI/CD build pipeline (GitHub Actions atau Makefile) untuk kompilasi otomatis ke PDF
- **V2-02**: LaTeX package `.sty` kustom untuk gaya institusi yang reusable lintas dokumen
- **V2-03**: PlantUML integration script untuk render diagram ke `/assets/pics` otomatis

## Out of Scope

| Feature | Reason |
|---------|--------|
| Pixel-perfect terhadap Word | Fidelitas struktural sudah cukup, font/margin exact tidak diperlukan |
| Pengisian konten aktual | Template saja, bukan dokumen final berisi teks lengkap |
| Render diagram PlantUML | Gambar disimpan di /assets, bukan di-generate otomatis |
| Mobile/web rendering | Hanya PDF via XeLaTeX |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| INFRA-01 | Phase 1 | Complete |
| INFRA-02 | Phase 1 | Complete |
| INFRA-03 | Phase 1 | Complete |
| INFRA-04 | Phase 1 | Complete |
| FRONT-01 | Phase 2 | Complete |
| FRONT-02 | Phase 2 | Complete |
| FRONT-03 | Phase 2 | Complete |
| FRONT-04 | Phase 2 | Complete |
| PKKS-01 | Phase 2 | Complete |
| PKKS-02 | Phase 2 | Complete |
| PKKS-03 | Phase 2 | Complete |
| PKKS-04 | Phase 2 | Complete |
| BAB1-01 | Phase 3 | Complete |
| BAB1-02 | Phase 3 | Complete |
| BAB1-03 | Phase 3 | Complete |
| BAB1-04 | Phase 3 | Complete |
| BAB1-05 | Phase 3 | Complete |
| BAB2-01 | Phase 3 | Complete |
| BAB2-02 | Phase 3 | Complete |
| BAB2-03 | Phase 3 | Complete |
| BAB2-04 | Phase 3 | Complete |
| BAB3-01 | Phase 4 | Complete |
| BAB3-02 | Phase 4 | Complete |
| BAB3-03 | Phase 4 | Complete |
| BAB3-04 | Phase 4 | Complete |
| BAB3-05 | Phase 4 | Complete |
| BAB3-06 | Phase 4 | Complete |
| BAB3-07 | Phase 4 | Complete |
| BAB3-08 | Phase 4 | Complete |
| BAB3-09 | Phase 4 | Complete |
| BAB3-10 | Phase 4 | Complete |
| BAB4-01 | Phase 4 | Complete |
| BAB4-02 | Phase 4 | Complete |
| BAB5-01 | Phase 4 | Complete |
| BAB6-01 | Phase 4 | Complete |
| BAB6-02 | Phase 4 | Complete |

**Coverage:**
- v1 requirements: 35 total
- Mapped to phases: 35
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-09*
*Last updated: 2026-03-10 after Phase 2 completion (FRONT-01 s/d PKKS-04 selesai — visual verification approved)*
