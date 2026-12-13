# SociaLoad — Keterbatasan yang Diketahui

- **Hanya konten publik.** Post/video privat, khusus teman, grup tertutup, terbatas usia, atau yang mewajibkan login tidak bisa diunduh. Ini disengaja: SociaLoad tidak meminta akun/kata sandi platform.
- **Extractor rapuh terhadap perubahan platform.** TikTok, Instagram, YouTube, Facebook, Pinterest, X, dan TeraBox dapat mengubah halaman/API-nya sewaktu-waktu; format yang kemarin bekerja bisa gagal hari ini sampai aplikasi diperbarui.
- **Bergantung layanan pihak ketiga.** X (FxTwitter/VxTwitter), Instagram (KKInstagram/KKClip), dan TeraBox (TeraBoxMate) melewati resolver pihak ketiga. Bila layanan itu turun, membatasi, atau berubah, platform terkait ikut gagal. Lihat [kebijakan privasi](../PRIVACY_POLICY.md) untuk data yang dikirim ke sana.
- **Kuota TeraBox.** Resolver publik TeraBox membatasi sekitar 5 permintaan per hari per alamat IP. Tautan berkode membutuhkan kodenya, dan kode itu ikut dikirim ke resolver.
- **Facebook sering meminta login.** Sebagian video/reel tetap ditolak walau publik, tergantung jaringan/IP. Mengganti jaringan kadang membantu.
- **YouTube bisa meminta verifikasi bot.** Aplikasi mencoba beberapa profil klien otomatis; hasil akhirnya bergantung jaringan. Audio YouTube disimpan dalam format aslinya, bukan selalu MP3.
- **Label "MP3" tidak selalu MP3.** Audio dari Instagram/Facebook/TikTok disimpan sebagai `.m4a` (AAC). Pemutar lama yang hanya menerima `.mp3` mungkin perlu konversi.
- **Carousel Instagram**: dari sumber publik, yang terambil mungkin hanya gambar pertama.
- **Resolusi mengikuti sumber.** Sebagian platform hanya memberi satu varian; tidak ada peningkatan resolusi.
- **Android 7.0+.** Perangkat di bawah Android 7 tidak didukung. Instalasi di luar Play Store membutuhkan izin "install unknown apps", termasuk untuk auto-update.
- **Hak cipta & ketentuan platform** adalah tanggung jawab pengguna; unduh hanya media yang kamu punya hak menyimpannya.
