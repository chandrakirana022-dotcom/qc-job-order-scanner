QC JOB ORDER SCANNER V1.0

Isi:
- index.html: aplikasi utama
- manifest.webmanifest: identitas PWA
- sw.js: cache aplikasi agar halaman utama bisa dibuka kembali

PENTING:
1. Aplikasi PWA harus dibuka melalui HTTPS agar bisa dipasang dan service worker aktif.
2. Cara mudah: unggah isi folder ini ke GitHub Pages atau layanan hosting statis HTTPS.
3. Buka alamat HTTPS tersebut di Chrome Android, menu ⋮ > Tambahkan ke layar utama / Install app.
4. OCR memakai Tesseract.js dari CDN. Internet diperlukan saat pertama kali memuat pustaka OCR.
5. Hasil OCR harus diperiksa manual, khususnya kode item, No. JO, dan No. IO.
6. Riwayat disimpan lokal di browser perangkat dan dapat hilang jika data situs/browser dihapus.

Versi awal ini dibuat sebagai prototipe sederhana. Untuk akurasi lebih baik, foto dokumen harus terang, fokus, tidak miring, dan bagian header tidak tertutup.
