<p align="center"><img src="logo.png" alt="Plandra" width="220"></p>

# Plandra

Planner harian, mingguan, dan bulanan berbahasa Indonesia, oleh **PH Labs**. Data tersimpan di perangkat, tanpa akun dan tanpa server.

## Fitur
- Beranda dengan tugas hari ini, progres, dan target harian
- Kalender Harian, Mingguan, dan Bulanan (hari tanpa tugas tidak ditampilkan)
- Tanggal merah Indonesia: 2026 dan 2027 sesuai SKB 3 Menteri, 2028 sampai 2037 berupa perkiraan
- Tugas berulang, sub-tugas, catatan, prioritas, kategori buatan sendiri
- Ringkasan, lencana, 49 tema tampilan, tema warna, dan warna pilihan sendiri
- Pengingat notifikasi (di aplikasi Android)
- Cadangan data lewat ekspor dan impor

## Isi folder
| Berkas | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi |
| `manifest.webmanifest`, `sw.js` | Agar bisa dipasang dari browser dan jalan tanpa internet |
| `icon-192.png`, `icon-512.png`, `logo.png` | Ikon dan logo |
| `icon-1024.png`, `icon-bg.png` | Bahan ikon untuk APK |
| `package.json`, `capacitor.config.json` | Pengaturan pembungkus Android (Capacitor) |
| `android.yml` | Resep pembuat APK otomatis di GitHub (lihat langkah B) |
| `LICENSE` | Lisensi PH Labs |

---

## A. Menayangkan sebagai web (GitHub Pages)
1. Buat repositori baru, misalnya `plandra`.
2. **Add file > Upload files**, unggah semua berkas (kecuali `android.yml`, yang dipakai di langkah B), lalu **Commit changes**.
3. **Settings > Pages**: Branch `main`, folder `/ (root)`, **Save**.
4. Alamatnya: `https://NAMA-GITHUB-KAMU.github.io/plandra/`

## B. Membuat APK otomatis di GitHub
Dengan cara ini GitHub yang membangun APK-nya (gratis untuk repositori publik), dan pengingat notifikasi aktif.

1. Pastikan semua berkas sudah diunggah ke repositori (langkah A.2), termasuk `package.json`, `capacitor.config.json`, `icon-1024.png`, dan `icon-bg.png`.
2. Buat berkas resep. Di halaman repositori pilih **Add file > Create new file**. Pada kolom nama, ketik persis:
   `.github/workflows/android.yml`
   (mengetik tanda `/` otomatis membuat folder). Buka berkas `android.yml` dari paket ini, salin seluruh isinya ke kotak isi, lalu **Commit changes**.
3. Buka tab **Actions**. Pilih **Bangun APK Plandra**, lalu **Run workflow**. Tunggu sekitar 5 sampai 10 menit sampai ada tanda centang hijau.
4. Buka proses yang selesai itu. Di bagian **Artifacts** unduh `plandra-apk` (berupa zip), ekstrak, dan ambil `app-debug.apk`.
5. Pasang `app-debug.apk` di HP Android (izinkan pemasangan dari sumber ini jika diminta). Saat pertama dibuka, izinkan notifikasi.

Setiap kali berkas diubah dan di-commit, GitHub membangun APK baru otomatis.

**Jika proses gagal (tanda silang merah):** buka proses itu, klik langkah yang bertanda merah, lalu salin pesan error-nya. Pesan itu cukup untuk memperbaikinya.

Catatan APK:
- Ini APK *debug*: cocok untuk dipakai sendiri atau dibagikan langsung, belum untuk Google Play.
- Untuk Google Play dibutuhkan APK/AAB bertanda tangan. Simpan kunci (keystore) dan kata sandinya di **Settings > Secrets** GitHub, jangan di repositori.
- Data tersimpan per aplikasi. Data dari versi web tidak ikut pindah, gunakan **Atur > Cadangan dan info** (ekspor lalu impor).

## C. Pengingat notifikasi
- Atur di **Atur > Umum > Pengingat tugas** (tepat waktu sampai 1 jam sebelumnya).
- Hanya tugas yang punya jam yang diingatkan. Pengingat dijadwalkan 30 hari ke depan setiap aplikasi dibuka.
- Gunakan tombol uji notifikasi di pengaturan jika ingin memastikan berfungsi.
- Jika pengingat telat, buka pengaturan HP dan izinkan Plandra mengabaikan penghemat baterai.

## Tanggal merah
Tanggal merah ada di objek `HL` dalam `index.html`. Data 2028 dan seterusnya adalah perkiraan hitungan (ditandai "perkiraan") dan bisa meleset satu hari atau lebih dari penetapan pemerintah. Setelah SKB tahun berikutnya terbit, ganti barisnya dengan format `hl(TAHUN,'BB-HH=Nama|...',1)` untuk libur nasional dan `...,2)` untuk cuti bersama.

## Keamanan dan privasi
- Data berada di penyimpanan lokal perangkat, tanpa enkripsi. Jangan menyimpan kata sandi atau nomor identitas.
- Teks pengguna di-escape sebelum ditampilkan, dan data impor divalidasi.
- Satu-satunya permintaan jaringan adalah font dari Google Fonts.
- Jangan menaruh keystore atau kunci rahasia di repositori. Aktifkan verifikasi dua langkah di akun GitHub.

## Lisensi
Hak Cipta © 2026 PH Labs. Seluruh hak dilindungi. Lihat berkas `LICENSE`.
