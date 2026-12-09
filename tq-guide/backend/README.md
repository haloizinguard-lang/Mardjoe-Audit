# T&Q 2027 — Aktivasi database internal

GitHub Pages adalah panduan publik dengan penyimpanan perangkat. Jangan pakai halaman GitHub untuk memasukkan informasi pribadi karyawan. Login, penyimpanan bersama dan approval hanya berfungsi setelah deployment Google Apps Script yang benar-benar terotorisasi.

## Setup (pemilik akun Google Workspace)

1. Buka https://script.google.com/ dan buat project baru, misalnya TQ 2027 Internal.
2. Salin isi `backend/Code.gs` ke file Code.gs. Buat file HTML bernama **Index**, salin isi `tq-guide/index.html` dari commit terbaru ke Index.html.
3. Project Settings → Script Properties: tambahkan `TQ_USERS` berisi JSON pemetaan email Workspace resmi (huruf kecil) ke role. Contoh struktur, bukan akun nyata: {"manager@example.com":"manager","lead@example.com":"lead","staff@example.com":"staff"}. Akun pemilik script wajib terdaftar sebagai manager. Jangan menyimpan daftar email/credential di GitHub.
4. Jika database dan folder bukti sudah tersedia, masukkan ID masing-masing sebagai Script Properties `TQ_DB` dan `TQ_FOLDER` (jangan simpan ID atau akun pada repository publik). Database harus memiliki tab `Reports` dan `Monitoring` sesuai skema backend. Jalankan fungsi `setupTQ_` secara manual dari editor dan berikan izin yang diperlukan. Fungsi membuat resource hanya jika properti belum disetel. Verifikasi kedua resource tidak dibagikan publik. Jangan beri akses edit langsung kepada staff.
5. Deploy → New deployment → Web app. Execute as: Me (pemilik script); Who has access: hanya pengguna dalam organisasi Workspace. Jangan deploy anonymous/public. Jika akun pribadi atau kebijakan Workspace tidak mendukung identitas pengguna, hentikan: backend sengaja menolak email yang tidak tersedia. Gunakan solusi autentikasi lain, bukan menghapus pemeriksaan identitas.
6. Uji URL deployment menggunakan masing-masing akun. Lead dan staff hanya bisa submit atas identitas server. Staff melihat laporan sendiri; Lead melihat miliknya dan staff; Manager melihat semua dan dapat review laporan lead/staff. Lead dapat review staff. Lampiran diunduh melalui pemeriksaan server. Rekap monitoring dikirim melalui tombol di Reporting (manual sync, bukan otomatis).
7. Lakukan uji sebelum digunakan: akun tidak terdaftar ditolak; laporan tanpa lampiran ditolak; laporan sah masuk Sheet dan Drive; akses bukti lintas role ditolak; review/komentar tersimpan; refresh menampilkan laporan dan rekap terbaru. Jangan gunakan data asli sampai tes lulus.
8. Gunakan URL Apps Script untuk tim, bukan URL GitHub. Setiap perubahan Index.html/Code.gs berikutnya perlu update deployment. Gunakan profil browser pribadi, karena checklist sementara dan input monitoring masih memakai penyimpanan perangkat. Jangan gunakan komputer bersama untuk informasi sensitif.

Batas lampiran backend: 1–10 file, maksimal total 8 MB; daftar ekstensi dibatasi. Tidak ada akun atau database aktif sampai setup dan deployment dilakukan. Apps Script memiliki kuota dan batas ukuran; pantau ketika volume meningkat. Snapshot rekap dibatasi 45.000 karakter; arsipkan periode lama jika mendekati batas. Tidak ada kredensial dalam repo ini.
