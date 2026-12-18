# 3D Stargazer Lily Bouquet

Upload `index.html` ke root repositori GitHub, lalu aktifkan GitHub Pages melalui
Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Musik
Pemutar musik menggunakan audio Google Drive yang ditentukan di dalam `index.html`.
Tekan tombol piringan hitam untuk memutar atau menjeda musik. Browser biasanya
memerlukan interaksi pengguna sebelum audio dapat dimulai.

Jika musik tidak terdengar, periksa apakah file Drive benar-benar merupakan audio
yang didukung browser (misalnya MP3), dapat diakses sebagai file audio langsung,
dan tidak diarahkan ke halaman pratinjau Google Drive. Kode ini tidak lagi memainkan
musik sintetis cadangan; jika audio Drive gagal dimuat, tombol akan kembali ke kondisi
berhenti agar tidak terdengar musik lain.
