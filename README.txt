RiLearn v1.0 — Learn Better. Grow Further.

ISI PAKET
- index.html: aplikasi RiLearn
- manifest.webmanifest: identitas PWA
- sw.js: cache/offline service worker
- icon.svg, icon-192.png, icon-512.png: ikon aplikasi

FITUR
1. Dashboard ringkasan tugas, catatan, dan fokus.
2. Tugas: tambah, tandai selesai, hapus, filter.
3. Jadwal: tambah jadwal per hari dan waktu.
4. Catatan: tambah dan hapus catatan.
5. Focus Mode: timer fokus 25 menit dan istirahat 5 menit.
6. Statistik sederhana.
7. Dark/light mode.
8. Ekspor dan impor cadangan JSON.
9. Penyimpanan lokal browser dan cache dasar offline.

PENTING
- Data tersimpan di browser/perangkat yang digunakan. Belum ada akun atau sinkronisasi cloud.
- Ekspor cadangan secara berkala. Menghapus data browser dapat menghapus data RiLearn.
- Timer berjalan selama halaman aktif; jika browser/HP menghentikan tab di latar belakang, timer dapat tertunda.
- Untuk instalasi PWA dan offline, hosting harus HTTPS (misalnya GitHub Pages).

CARA PUBLIKASI DENGAN HP ANDROID
1. Ekstrak ZIP di aplikasi pengelola file.
2. Buat repository GitHub baru, misalnya rilearn.
3. Upload SEMUA ISI folder ini ke root repository (bukan ZIP-nya dan bukan folder pembungkus).
4. Buka repository > Settings > Pages.
5. Pada Build and deployment pilih Deploy from a branch.
6. Pilih branch main dan folder /(root), lalu Save.
7. Tunggu proses selesai. Buka URL GitHub Pages yang muncul.
8. Di Chrome Android pilih menu ⋮ > Install app atau Add to Home screen.

UJI COBA
- Tambahkan satu tugas, satu jadwal, dan satu catatan.
- Tandai tugas selesai dan periksa statistik.
- Ekspor data, lalu coba impor file cadangan.
- Buka ulang aplikasi untuk memastikan data masih ada.
- Uji offline setelah aplikasi pernah dibuka online.

Versi: 1.0.0
