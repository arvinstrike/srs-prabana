# SRS Maintenance Sirangga — LaTeX Template

## What This Is

Template LaTeX modular untuk dokumen SRS (Software Requirement Specification) — migrasi dari Word ke LaTeX dengan 7 file bab terpisah (`/src/babN.tex`) yang di-include oleh `main.tex`. Menghasilkan PDF lengkap via satu perintah pdflatex, siap diisi untuk proyek SRS lain di lingkungan Pusat Teknologi dan Informasi Sekretariat Jenderal DPR RI.

## Core Value

Template LaTeX yang menghasilkan dokumen SRS identik secara struktural dengan Word asli — heading hierarchy, tabel, dan layout terjaga — serta mudah diisi ulang untuk aplikasi lain dengan mengganti placeholder.

## Requirements

### Validated

- ✓ Struktur direktori /src, /assets/pdf, /assets/pics — v1.0
- ✓ main.tex entry point mengompilasi seluruh bab via \input — v1.0
- ✓ README.md panduan penggunaan dan perintah kompilasi — v1.0
- ✓ Checklist kontrak per bab (docs/CONTRACT.md) — v1.0
- ✓ Cover page: judul SRS, \namaAplikasi, identitas institusi — v1.0
- ✓ Halaman Sejarah Dokumen: tabel Pembuatan dan Perubahan — v1.0
- ✓ Daftar Isi, Daftar Gambar, Daftar Tabel otomatis — v1.0
- ✓ Pra-bab Kerangka Konseptual sub-bab A-D dengan tabel prompt AI — v1.0
- ✓ Bab 1 Pendahuluan (1.1-1.5) dengan tabel dan placeholder naratif — v1.0
- ✓ Bab 2 Deskripsi Umum (2.1-2.4) dengan tabel Karakteristik Pengguna — v1.0
- ✓ Bab 3 Arsitektur (3.1-3.6.5) termasuk 5 template diagram PlantUML — v1.0
- ✓ Bab 4 Desain Basis Data (4.1-4.2) dengan ERD placeholder — v1.0
- ✓ Bab 5 Desain Antarmuka: template halaman repeatable — v1.0
- ✓ Bab 6 Rekomendasi Teknis dan Non Teknis — v1.0

### Active

(Defined in next milestone — run /gsd:new-milestone)

### Out of Scope

- Mengisi konten aktual — template, bukan dokumen final
- Pixel-perfect terhadap Word (font, margin exact) — fidelitas struktural saja
- Render diagram PlantUML ke gambar — disimpan di /assets, bukan di-generate otomatis

## Context

- Dokumen sumber: `SRS-Maintenance-sirangga.docx`
- Institusi: Pusat Teknologi dan Informasi, Setjen DPR RI
- Shipped v1.0 dengan 1,465 LOC LaTeX, PDF 339KB
- Engine: pdfLaTeX + inputenc + babel (indonesian)
- Struktur: 7 file bab modular di /src/

## Constraints

- **Engine**: pdfLaTeX — dengan package `inputenc` (UTF-8) dan `babel` (indonesian)
- **Struktur**: Modular per bab (`/src/bab0-kerangka.tex`, `bab1.tex` s/d `bab6.tex`)
- **Reusable**: Placeholder `\namaAplikasi`, `\namaInstitusi` sebagai LaTeX command di KONFIGURASI block
- **Kompilasi**: Dua pass pdflatex dari `main.tex` menghasilkan PDF lengkap dengan ToC/LoF/LoT

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| pdfLaTeX sebagai engine | Standar, kompatibilitas luas; karakter Indonesia (Latin) didukung via inputenc+babel | ✓ Good — babel indonesian berjalan bersih setelah fix provide=* |
| Modular per bab | Maintainable, bisa edit satu bab tanpa ganggu yang lain | ✓ Good — terbukti saat phase 3 & 4 edit bab terpisah |
| Placeholder eksplisit di .tex | Template harus jelas mana yang perlu diisi | ✓ Good — {[output isi disini]} konsisten di semua bab |
| Checklist per bab sebagai kontrak | Verifikasi kelengkapan elemen sebelum eksekusi | ✓ Good — CONTRACT.md digunakan sebagai validation gate |
| \namaAplikasi sebagai command | Satu titik ganti untuk nama aplikasi di seluruh dokumen | ✓ Good — digunakan 70+ kali lintas bab |
| \lipsum sebagai placeholder paragraf | Placeholder teks yang jelas dibedakan dari konten aktual | ✓ Good — konsisten di Bab 1 |
| tabularx \textwidth untuk tabel prompt | Tabel mengisi lebar halaman penuh | ✓ Good — lebih baik dari fixed-width tabular |
| \subsection untuk 3.6.x diagram | Sections diagram adalah anak dari 3.6, bukan saudara | ✓ Good — ToC hierarki benar setelah fix |

---
*Last updated: 2026-03-12 after v1.0 milestone*
