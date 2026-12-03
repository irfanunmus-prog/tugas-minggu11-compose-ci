# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/irfanunmus/tugas-minggu11-compose-ci/actions/workflows/compose-check.yml/badge.svg)

**Nama:** Muhammad Irfan
**NIM:** 202557201062
**Mata kuliah:** Teknologi Open Source

## Deskripsi

Workflow ini secara otomatis memvalidasi sintaks konfigurasi `docker-compose.yml` (stack WordPress + MariaDB) menggunakan perintah `docker compose config -q`. Workflow berjalan setiap kali ada `push` ke branch `main` maupun saat `pull_request` dibuat atau diperbarui.

## Isi repositori

- `.github/workflows/compose-check.yml` : workflow CI
- `docker-compose.yml` : stack WordPress + MariaDB (tugas minggu 10)
- `.env.example` : contoh variabel lingkungan tanpa rahasia asli
- `.gitignore` : mengabaikan `.env`

## Cara kerja workflow

1. **Pemicu (`on`)**: Workflow aktif ketika terjadi event `push` ke branch `main` dan setiap ada `pull_request`.
2. **Job (`validate`)**: Berjalan di mesin runner virtual `ubuntu-latest` yang sudah memiliki Docker Compose terpasang.
3. **Langkah-langkah (`steps`)**:
   - **Checkout (`actions/checkout@v6`)**: Mengunduh kode repositori ke dalam mesin runner.
   - **Siapkan `.env` dari contoh**: Menyalin `.env.example` menjadi `.env` agar variabel lingkungan yang dibutuhkan `docker-compose.yml` terisi tanpa mengekspos kredensial asli di repositori.
   - **Validasi file compose**: Menjalankan `docker compose config -q` untuk memastikan sintaks YAML dan struktur konfigurasi Compose valid tanpa error.

## Bukti

1. Run hijau di tab Actions
   ![Run hijau](bukti/1-run-hijau.png)

2. Pull Request dengan check gagal (merah)
   ![PR merah](bukti/2-pr-merah.png)

3. Badge status di README
   ![Badge](bukti/3-badge.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/irfanunmus-prog/tugas-minggu11-compose-ci/pull/1 

## Kendala dan cara mengatasinya

- **Kendala**: Saat pengujian pada branch `uji-gagal`, indentasi pada baris `image:` di `docker-compose.yml` dikurangi satu spasi sehingga menyebabkan workflow gagal (berwarna merah).
- **Pesan error**: `yaml: line X: mapping values are not allowed in this context` (atau error validasi sintaks YAML pada log step *Validasi file compose*).
- **Cara mengatasi**: Membaca log error pada tab *Checks* di halaman Pull Request untuk menemukan nomor baris yang bermasalah, mengembalikan indentasi 2 spasi yang benar pada `docker-compose.yml`, lalu melakukan `commit` dan `push` ulang ke branch `uji-gagal`.

## Refleksi singkat

Penerapan CI sangat membantu mendeteksi kesalahan sintaks atau konfigurasi file sejak dini sebelum kode digabungkan ke branch utama (`main`). Dengan adanya pengujian otomatis pada setiap Pull Request, risiko error saat deployment dapat diminimalkan dan kualitas repositori tetap terjaga.# tugas-minggu11-compose-ci
