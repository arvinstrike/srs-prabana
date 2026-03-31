# Checklist Kontrak Per Fase

Gunakan dokumen ini sebagai validation gate sebelum mengeksekusi setiap fase.
Tandai item sebagai `- [x]` ketika elemen tersebut sudah ada dan benar di PDF.

---

## Phase 1: Scaffold

### Struktur Direktori (INFRA-01)
- [ ] Direktori `src/` ada di filesystem
- [ ] Direktori `assets/pdf/` ada di filesystem
- [ ] Direktori `assets/pics/` ada di filesystem

### Entry Point (INFRA-02)
- [ ] `main.tex` ada dan berisi `\input{}` untuk semua 7 file bab (bab0-kerangka sampai bab6)
- [ ] `pdflatex main.tex` berjalan tanpa fatal error (exit code 0)

### Dokumentasi (INFRA-03)
- [ ] `README.md` ada dan berisi perintah kompilasi pdflatex
- [ ] README berisi daftar placeholder yang perlu diisi

### Checklist Kontrak (INFRA-04)
- [ ] File `docs/CONTRACT.md` ini ada dengan checklist per fase

---

## Phase 2: Front Matter & Pra-bab

### Cover Page (FRONT-01)
- [ ] Judul "Software Requirement Specification (SRS)" muncul di halaman pertama
- [ ] Placeholder `[Nama Aplikasi]` atau nama aplikasi aktual ada di cover
- [ ] Nama institusi ada di cover

### Sejarah Dokumen (FRONT-02)
- [ ] Tabel "Pembuatan Dokumen" ada dengan kolom: Versi, Tanggal, Dibuat Oleh, Nama File
- [ ] Tabel "Perubahan Dokumen" ada dengan baris placeholder

### Daftar Otomatis (FRONT-03, FRONT-04)
- [ ] Daftar Isi ter-generate otomatis dari heading LaTeX dengan nomor halaman
- [ ] Daftar Gambar ter-generate otomatis dari \caption
- [ ] Daftar Tabel ter-generate otomatis dari \caption

### Pra-bab: Kerangka Konseptual (PKKS-01 sampai PKKS-04)
- [ ] Sub-bab A — Definisi Konseptual: tabel prompt AI + placeholder `[output isi disini]`
- [ ] Sub-bab B — Dasar Hukum dan Regulasi: tabel prompt + daftar regulasi placeholder
- [ ] Sub-bab C — Klasifikasi `[Nama Aplikasi]`: tabel klasifikasi + tabel prompt
- [ ] Sub-bab D — Representasi Hierarki: instruksi PlantUML dengan heading level 4 dipertahankan

---

## Phase 3: Bab 1 & 2

### Bab 1: Pendahuluan (BAB1-01 sampai BAB1-05)
- [ ] 1.1 Latar Belakang: placeholder teks naratif
- [ ] 1.2 Maksud dan Tujuan: placeholder teks naratif
- [ ] 1.3 Ruang Lingkup: placeholder teks naratif
- [ ] 1.4 Definisi, Akronim dan Singkatan: tabel 3 kolom (Singkatan, Arti, Keterangan) dengan baris placeholder
- [ ] 1.5 Referensi: daftar referensi placeholder

### Bab 2: Deskripsi Umum (BAB2-01 sampai BAB2-04)
- [ ] 2.1 Fungsi Aplikasi: tabel atau daftar fungsi utama placeholder
- [ ] 2.2 Karakteristik Pengguna: tabel pengguna dan karakteristiknya
- [ ] 2.3 Batasan: daftar batasan sistem placeholder
- [ ] 2.4 Asumsi dan Ketergantungan: daftar asumsi placeholder

### Navigasi
- [ ] Sub-bab 1.1–1.5 muncul di Daftar Isi dengan nomor halaman yang benar
- [ ] Sub-bab 2.1–2.4 muncul di Daftar Isi dengan nomor halaman yang benar

---

## Phase 4: Bab 3–6

### Bab 3: Desain Arsitektur Aplikasi (BAB3-01 sampai BAB3-10)
- [ ] 3.1 Perspektif Aplikasi: placeholder teks + placeholder gambar arsitektur
- [ ] 3.2 Model Arsitektur: placeholder dengan instruksi PlantUML Monolith/MVC
- [ ] 3.3 Arsitektur Jaringan: placeholder gambar + instruksi PlantUML
- [ ] 3.4 Teknologi Digunakan: tabel (stack, versi, keterangan) dengan baris placeholder
- [ ] 3.5 Aktor: tabel atau daftar aktor sistem dengan placeholder
- [ ] 3.6.1 Flow Chart: template per proses bisnis dengan instruksi PlantUML
- [ ] 3.6.2 Use Case Diagram: template dengan instruksi PlantUML dan keterangan
- [ ] 3.6.3 Class Diagram: template dengan instruksi PlantUML dan keterangan
- [ ] 3.6.4 Activity Diagram: template per prosedur dengan instruksi PlantUML
- [ ] 3.6.5 Sequence Diagram: template per prosedur dengan instruksi PlantUML

### Bab 4: Desain Basis Data (BAB4-01, BAB4-02)
- [ ] 4.1 Model Arsitektur Data: placeholder ERD dan penjelasan
- [ ] 4.2 Entitas Data: tabel atau daftar entitas placeholder

### Bab 5: Desain Antarmuka (BAB5-01)
- [ ] 5.1 Template halaman antarmuka: template repeatable per halaman `[Nama Halaman]` dengan placeholder gambar

### Bab 6: Rekomendasi (BAB6-01, BAB6-02)
- [ ] 6.1 Rekomendasi Teknis: daftar rekomendasi teknis placeholder
- [ ] 6.2 Rekomendasi Non Teknis: daftar rekomendasi non-teknis placeholder

### Integritas Template
- [ ] `pdflatex main.tex` menghasilkan PDF lengkap semua bab tanpa error
- [ ] Mengganti satu placeholder di satu file `.tex` tidak mengubah output bab lain

---

*Dokumen ini diperbarui setiap kali requirement baru ditambahkan ke ROADMAP.md.*
