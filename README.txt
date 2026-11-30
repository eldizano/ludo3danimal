LUDO 3D - WEBSITE MANDIRI

Isi proyek:
- index.html: game lengkap (HTML, CSS, dan JavaScript dalam satu file).

DEPENDENSI EKSTERNAL
- Three.js r128 dari cdnjs.cloudflare.com
- Google Fonts (Baloo 2 dan Bangers)

Game menggunakan Three.js dari CDN, sehingga koneksi internet diperlukan saat bermain.
Tidak ditemukan kebutuhan backend/API server pada source yang diperiksa. Proyek ini dapat di-host sebagai website statis.

DEPLOY KE VERCEL MELALUI GITHUB
1. Ekstrak ZIP ini.
2. Buat repository baru di https://github.com dan unggah index.html serta README.txt ke folder utama repository.
3. Buka https://vercel.com, masuk, lalu pilih Add New -> Project.
4. Hubungkan repository GitHub tersebut.
5. Untuk proyek HTML statis ini, biarkan Framework Preset = Other.
6. Build Command: kosongkan / None.
7. Output Directory: . (titik) atau biarkan pengaturan default jika Vercel mendeteksi file statis.
8. Pilih Deploy.
9. Setelah berhasil, atur nama proyek/domain dari Settings -> Domains. URL gratis akan berbentuk https://nama-proyek.vercel.app selama nama tersebut tersedia.

CATATAN
- Ini adalah proyek siap diunggah, belum berarti sudah di-hosting atau memiliki URL publik.
- Sebaiknya uji hasil deployment di desktop dan ponsel.
