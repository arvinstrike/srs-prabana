# Template SRS Maintenance — LaTeX

Template LaTeX modular untuk dokumen Software Requirement Specification (SRS) sistem maintenance. Menghasilkan PDF struktural via pdfLaTeX.

## Menggunakan Template Ini

### Membuat dokumen baru

Repo ini dikonfigurasi sebagai **GitHub Template Repository**. Untuk setiap dokumen SRS baru:

1. Klik tombol **"Use this template"** → **"Create a new repository"** di GitHub.
2. Repo baru akan berisi semua file template dengan history yang bersih.
3. Jangan gunakan branch — setiap dokumen SRS adalah project independen dengan repo-nya sendiri.

Alternatif tanpa GitHub:

```bash
git clone <url-template> nama-project-baru
cd nama-project-baru
rm -rf .git
git init && git add . && git commit -m "init: from srs-latex-template"
```

### Mengupdate dari template (repo dokumen yang sudah ada)

Tidak ada sinkronisasi otomatis. Jika template diperbarui dan perubahan perlu diterapkan ke repo dokumen yang sudah berjalan:

```bash
# Tambahkan template sebagai remote (sekali saja)
git remote add template <url-template>

# Ambil perubahan dari template
git fetch template

# Terapkan hanya file yang diinginkan (konten src/*.tex tidak akan tertimpa)
git checkout template/master -- .gitignore README.md
```

> Untuk dokumen yang sudah berjalan, update template umumnya tidak wajib. Pastikan setiap **dokumen baru** selalu dibuat dari versi template terbaru.

## Struktur Direktori

```
├── main.tex              # Entry point — kompilasi dari sini
├── README.md             # Panduan ini
├── docs/
│   └── CONTRACT.md       # Checklist validasi per fase
├── src/
│   ├── bab0-kerangka.tex # Pra-bab: Kerangka Konseptual
│   ├── bab1.tex          # Bab 1: Pendahuluan
│   ├── bab2.tex          # Bab 2: Deskripsi Umum
│   ├── bab3.tex          # Bab 3: Desain Arsitektur Aplikasi
│   ├── bab4.tex          # Bab 4: Desain Basis Data
│   ├── bab5.tex          # Bab 5: Desain Antarmuka
│   └── bab6.tex          # Bab 6: Rekomendasi
└── assets/
    ├── pdf/              # Dokumen PDF referensi
    └── pics/             # Gambar dan diagram untuk \includegraphics
```

## Prasyarat

Pastikan salah satu distribusi LaTeX berikut sudah terinstall:

| Distribusi | Platform | Perintah instalasi |
|------------|----------|--------------------|
| **TeX Live** | Linux | `sudo apt install texlive-full` |
| **TeX Live** | Arch Linux | `sudo pacman -S texlive-most` |
| **MiKTeX** | Windows | [miktex.org/download](https://miktex.org/download) |
| **MacTeX** | macOS | `brew install --cask mactex` |

Verifikasi instalasi:

```bash
pdflatex --version
```

## Kompilasi

Semua perintah dijalankan dari **direktori root project** (lokasi file `main.tex`).

### Kompilasi sekali

Menghasilkan PDF, namun daftar isi, daftar gambar, dan daftar tabel mungkin belum lengkap:

```bash
pdflatex main.tex
```

### Kompilasi dua kali (direkomendasikan)

Dua kali kompilasi diperlukan agar referensi internal (ToC, LoF, LoT, hyperlink) terbuild dengan benar:

```bash
pdflatex main.tex && pdflatex main.tex
```

### Kompilasi otomatis dengan latexmk

`latexmk` mendeteksi secara otomatis berapa kali kompilasi diperlukan:

```bash
# Kompilasi
latexmk -pdf main.tex

# Kompilasi ulang hanya jika ada perubahan
latexmk -pdf -pvc main.tex

# Bersihkan semua file build
latexmk -C
```

### Membersihkan file build

```bash
# Menggunakan latexmk
latexmk -C

# Manual (Linux/macOS)
rm -f main.aux main.log main.out main.toc main.lof main.lot main.fls *.synctex.gz
```

Jika kompilasi berhasil, file `main.pdf` akan terbuat di direktori root project.

## Cara Mengisi Placeholder

Template ini menggunakan placeholder eksplisit yang perlu diganti sebelum dokumen final.

**Placeholder utama:**

| Placeholder | Keterangan | Contoh |
|-------------|------------|--------|
| `[Nama Aplikasi]` | Nama sistem yang didokumentasikan | SIRANGGA |
| `[output isi disini]` | Output dari prompt AI untuk bagian tersebut | Teks hasil konsultasi AI |
| `[Nama Halaman]` | Nama halaman antarmuka | Dashboard Utama |

**Langkah pengisian:**
1. Buka file `.tex` di direktori `src/` yang sesuai dengan bab yang akan diisi.
2. Cari teks placeholder (misalnya `[Nama Aplikasi]`).
3. Ganti dengan konten yang sesuai.
4. Kompilasi ulang dengan `pdflatex main.tex`.
5. Satu perubahan di satu file `.tex` tidak mempengaruhi bab lain.

**Tips:** Gunakan pencarian teks (`Ctrl+F` atau `grep`) untuk menemukan semua placeholder yang belum diisi.

## Menambahkan Gambar

1. Simpan gambar (PNG, JPG, atau PDF) ke direktori `assets/pics/`.
2. Di file `.tex`, gunakan: `\includegraphics[width=\textwidth]{nama-file}` (tanpa ekstensi, tanpa path).
3. Kompilasi ulang.

## Troubleshooting

### Package tidak ditemukan

Jika muncul error `! LaTeX Error: File 'xxx.sty' not found`, install package yang kurang:

```bash
# TeX Live (Linux)
sudo apt install texlive-lang-other   # untuk babel bahasa Indonesia
sudo apt install texlive-latex-extra  # untuk booktabs, longtable, tocloft, dll.

# Atau install semua sekaligus
sudo apt install texlive-full
```

### Error encoding

Pastikan file `.tex` tersimpan dalam encoding **UTF-8**. Template ini menggunakan `\usepackage[utf8]{inputenc}`.

### Hyperref conflict

Package `hyperref` harus selalu dimuat **terakhir**. Jangan tambahkan package baru setelah baris `\usepackage[hidelinks]{hyperref}` di `main.tex`.

### Daftar isi tidak muncul / tidak lengkap

Kompilasi ulang dua kali:

```bash
pdflatex main.tex && pdflatex main.tex
```

## Checklist Validasi

Sebelum mengeksekusi setiap fase, periksa `docs/CONTRACT.md` untuk memastikan semua elemen wajib tersedia.
