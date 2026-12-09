# T&Q 2027 — Aktivasi internal

GitHub Pages masih merupakan panduan publik, bukan tempat memasukkan data sensitif. Backend Google Apps Script menyediakan login OTP email untuk Gmail biasa dan opsi identitas Workspace. Akses database dan lampiran diperiksa oleh server, bukan berdasarkan pilihan jabatan di frontend.

## Setup pemilik akun
1. Buka https://script.google.com/ → New project. Beri nama TQ 2027 Internal.
2. Salin `backend/Code.gs` ke Code.gs. Buat HTML bernama Index, lalu salin seluruh `tq-guide/index.html` versi terbaru ke Index.html.
3. Project Settings → Script Properties. Atur:
   - `TQ_AUTH_MODE` = `otp` untuk Gmail biasa, atau `workspace` untuk satu domain Google Workspace yang mendukung identitas aktif.
   - `TQ_USERS` = JSON pemetaan email resmi (huruf kecil) ke role, contoh struktur saja: {"manager@example.com":"manager","lead@example.com":"lead","staff@example.com":"staff"}. Daftarkan email pemilik sebagai manager. Jangan simpan email asli, token, maupun secret di GitHub.
   - `TQ_DB` = ID database private yang sudah dibuat.
   - `TQ_FOLDER` = ID folder bukti private yang sudah dibuat.
4. Jalankan `preflightTQ_` melalui editor dan izinkan akses Sheets, Drive dan pengiriman email. Preflight memeriksa pemilik, role, struktur Reports/Monitoring, sharing private dan menyiapkan secret OTP. Jangan membuat database baru jika ID sudah tersedia.
5. Deploy → New deployment → Web app. Execute as: Me (pemilik). Untuk mode OTP, pilih akses pengguna dengan akun Google jika tersedia; jangan gunakan anonymous jika tidak diperlukan. Untuk Workspace, batasi pada organisasi. Halaman login dapat dijangkau pengguna sesuai pengaturan deployment, tetapi semua API data memerlukan identitas yang diotorisasi. Jangan pernah membuka akses Sheet/folder publik.
6. Buka URL deployment. Pada mode OTP, hanya email allowlist menerima kode. Kode berlaku 5 menit, maksimal 5 percobaan, minimal 60 detik antar pengiriman dan 5 pengiriman per hari per akun. Sesi maksimal 6 jam dan dapat berakhir lebih awal jika cache Google kedaluwarsa; logout mencabut token. Jangan membagikan kode.
7. Uji dengan data dummy: email di luar allowlist tidak dapat memperoleh sesi, OTP kedaluwarsa ditolak, token tidak valid ditolak, role staff tidak dapat review, lead hanya review staff, manager dapat review lead/staff. Submit tanpa lampiran ditolak; submit sah masuk Sheet dan Drive; lampiran lintas role ditolak. Cek tombol rekap dan review. Gunakan data karyawan asli hanya setelah tes lulus.
8. Bagikan URL deployment Apps Script kepada tim, bukan URL GitHub. Gunakan profil browser pribadi. Checklist/input monitoring masih tersimpan lokal dan dikirim saat tombol sinkronisasi digunakan; laporan dan approval disimpan server. Update versi deployment bila Index atau Code.gs berubah.

Batas backend: 1–10 lampiran, total 8 MB per laporan; snapshot maksimal 45.000 karakter. Perhatikan kuota MailApp, Apps Script, Drive, dan penyimpanan. Jika akun Google tidak mengizinkan opsi deployment yang diperlukan, jangan menghapus pemeriksaan identitas; gunakan host dengan autentikasi terkelola. Backend belum aktif sampai deployment selesai dan uji penerimaan lulus.
