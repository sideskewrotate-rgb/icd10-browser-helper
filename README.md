# ICD-10 Browser Pro (Volume 3)

Aplikasi penelusuran **ICD-10 Volume 3 (Alphabetical Index)** yang dirancang untuk membaca, mencari, dan menyalin kode diagnosis secara lebih praktis dibanding membuka PDF 845 halaman secara manual.

## Fitur Utama
* **Navigasi 3 Panel & Responsif:** Pohon navigasi *Contents* (Bab I–XXII, *Instruction Manual*, serta Seksi I–III A–Z) dengan *slide-over drawer* di layar mobile.
* **Pencarian Multi-Kata & Filter Seksi:** Pencarian instan berdasarkan istilah atau kode dengan *breadcrumb* jalur induk (*full path*) dan filter per seksi.
* **Panel Tabular List & Referensi WHO:** Menampilkan metadata bab/blok offline, daftar entri terkait, tombol salin 1-klik, serta tautan/iframe WHO ICD-10 Browser (edisi 2016 & 2019).
* **Favorit, Riwayat & Rujukan Silang:** Menyimpan *bookmarks* dan riwayat kode di `localStorage`, serta tautan otomatis untuk rujukan `see` / `see also`.
* **Kenyamanan Baca & Ekspor:** Kontrol ukuran font (`A-` / `A+`), *dark mode*, paginasi dengan *auto-jump*, dan ekspor tampilan aktif ke Markdown (`.md`).

## Varian & Struktur Proyek
* `ICD10_Browser_Pro_Mobile.html` — Versi *single-file* desktop & mobile (siap untuk GitHub Pages sebagai `index.html`).
* `ICD10_Browser_Pro.html` / `ICD10_Browser_Verified.html` / `ICD10_Browser_Siap_Pakai.html` — Varian browser HTML mandiri hasil iterasi.
* `ICD10_Database_App.html` — Varian dengan pemindaian PDF di browser dan penyimpanan IndexedDB.
* Skrip & backend eksperimental (misalnya Flask *split-screen* viewer dengan PDF.js dan `icd_index.json`).

## Cara Menjalankan
* **Statis (GitHub Pages / Lokal):** Buka file HTML di browser modern (Chrome, Edge, Safari, atau Firefox).
* **Backend Python (opsional):** Jalankan server Flask lokal jika memakai `app.py`, PDF sumber, dan `icd_index.json`.

## Catatan
* Data klasifikasi merujuk pada referensi WHO ICD-10; verifikasi akhir koding klinis tetap perlu mengacu pada publikasi resmi yang berlaku.
* Fitur *embed* (`<iframe>`) ke situs WHO dapat bergantung pada kebijakan keamanan browser/server saat diakses via HTTPS.
