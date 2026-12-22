# ICD-10 Browser Pro (Volume 3)

Aplikasi web mandiri satu file (`index.html`) untuk menelusuri **ICD-10 Volume 3 (Alphabetical Index)** secara cepat di desktop maupun perangkat mobile tanpa instalasi server[cite: 1].

## Fitur Utama
* **Navigasi Responsif:** Pohon *Contents* (Bab I–XXII, *Instruction Manual*, serta Seksi I–III A–Z) dengan *slide-over drawer* di layar mobile[cite: 1].
* **Pencarian Multi-Kata & Filter Seksi:** Pencarian instan dengan *breadcrumb* jalur induk dan filter per seksi[cite: 1].
* **Panel Tabular WHO:** Metadata bab/blok offline, daftar entri terkait, tombol salin kode, serta referensi WHO ICD-10 Browser (edisi 2016 & 2019)[cite: 1].
* **Favorit, Riwayat & Rujukan Silang:** Menyimpan *bookmarks* dan riwayat di `localStorage`, serta lompatan untuk rujukan `see` / `see also`[cite: 1].
* **Kenyamanan Baca & Ekspor:** Kontrol ukuran font (`A-` / `A+`), *dark mode*, paginasi bertahap, dan ekspor tampilan aktif ke Markdown (`.md`)[cite: 1].

## Struktur Repository
* `index.html` — Aplikasi web lengkap beserta dataset terkompresi (siap untuk GitHub Pages)[cite: 1].

## Cara Menjalankan
* **GitHub Pages:** Aktifkan Pages dari branch `main` (`/ root`) lalu buka URL repository[cite: 1].
* **Lokal:** Buka `index.html` langsung di browser modern (Chrome, Edge, Safari, atau Firefox)[cite: 1].

## Catatan
* Referensi klasifikasi merujuk pada ICD-10; verifikasi akhir koding klinis tetap perlu mengacu pada publikasi resmi yang berlaku[cite: 1, 2].
* Tampilan *embed* (`<iframe>`) ke situs WHO bergantung pada kebijakan keamanan browser/server saat diakses via HTTPS[cite: 1].
