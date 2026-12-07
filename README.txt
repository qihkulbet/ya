QIHZZ BITRATE SETTER
====================

CARA PAKAI
1. Ekstrak ZIP ini.
2. Upload seluruh isi folder ke project Vercel sebagai static site, atau import folder ke GitHub lalu hubungkan ke Vercel.
3. Tidak perlu Build Command. Output Directory: . (root).
4. Buka website melalui Chrome Android.
5. Pilih video, atur resolusi/FPS/bitrate, lalu tekan START ENCODING.
6. Tunggu proses selesai dan tekan DOWNLOAD HASIL VIDEO.

CATATAN PENTING
- Website ini menggunakan FFmpeg WebAssembly dari CDN; koneksi internet dibutuhkan saat pertama kali memuat mesin encoding.
- File video diproses di browser perangkat, bukan diunggah ke server.
- Browser Android memiliki batas RAM. Video panjang, 4K, dan 120 FPS dapat gagal atau berjalan sangat lambat.
- Preset FPS/resolusi hanya mengatur output. FPS atau detail yang tidak ada di sumber tidak bisa dipulihkan secara ajaib.
- Versi awal ini memakai H.264 untuk kompatibilitas yang luas.
