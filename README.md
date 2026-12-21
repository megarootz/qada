# Penjejak Qada Solat

Aplikasi web percuma untuk mengira dan menjejak solat fardu yang perlu diqada, dalam Bahasa Melayu.

- Kira jumlah qada dari tarikh baligh hingga tarikh mula solat konsisten (termasuk anggaran haid/nifas untuk wanita)
- Kalendar qada, kemajuan setiap waktu, sejarah 14 hari dan rentetan harian
- Lafaz niat qada bagi setiap waktu
- Data disimpan dalam peranti pengguna; sandaran melalui fail, salin teks atau Google Drive (pilihan)
- Boleh dipasang sebagai app (PWA) dan dibuka tanpa internet

Tiada pelayan atau pangkalan data. Semua fail statik.

## Struktur

| Fail | Kegunaan |
|---|---|
| `index.html` | Aplikasi (HTML, CSS, JS dalam satu fail) |
| `privasi.html` | Dasar privasi |
| `manifest.webmanifest`, `sw.js` | PWA dan mod tanpa internet |
| `icon*.png`, `icon.svg`, `apple-touch-icon.png` | Ikon |
| `CARA-MUAT-NAIK.txt` | Panduan hosting |
| `PANDUAN-GOOGLE-DRIVE.txt` | Panduan menghidupkan sandaran Google Drive |

## Hosting dengan GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.

## Kemas kini

Setiap kali `index.html` diubah, naikkan versi `CACHE` dalam `sw.js` (contoh `qada-solat-v2`) supaya pengguna mendapat versi terbaru.

## Penafian

Alat bantu kiraan sahaja. Rujuk ustaz atau pejabat agama untuk panduan hukum qada.
