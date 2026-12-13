# Checklist Rilis SociaLoad Berikutnya

## Bloker

- [x] Keputusan signing: pemilik memutuskan 13 Des 2026 kunci yang sama (sertifikat `C=ID, O=RuangNada, CN=Downloader`, fingerprint SHA-256 `8C:31:46:9B:78:3A:6E:8B:64:61:4E:66:CA:F2:1E:86:BC:55:96:C4:4F:F5:B2:BA:0A:E3:6B:38:30:F5:F1:A9`) diteruskan sebagai release key resmi.
- [ ] Signing config `release` eksplisit memakai keystore yang sama; kata sandi bukan bawaan; cadangan terenkripsi dua lokasi. Keystore jangan pernah dikirim lewat chat/Discord.
- [ ] `usesCleartextTraffic=false`, atau network security config per-domain dengan alasan tertulis; regresi CDN tiap platform diuji.
- [ ] Auto-update memverifikasi checksum/tanda tangan APK sebelum instal.
- [ ] Tujuan endpoint Google Forms dikonfirmasi dan diumumkan di privacy policy, atau endpoint dihapus.

## Dokumentasi

- [x] Checksum SHA-256 v6.4 dicantumkan (`e47b0cd3cbc497acf43ad60acac885fa572ee3463386405f3621c1a80f012134`, berkas `checksums/sociaload-v6.4.sha256`).
- [x] Privacy policy diterbitkan, dengan hal yang belum diumumkan dinyatakan jujur.
- [ ] Daftar layanan extractor pihak ketiga di README + aplikasi.
- [ ] Screenshot + contoh tautan per platform di README/rilis.
- [ ] Label audio diluruskan ("MP3" yang sebenarnya `.m4a`/format asli).

## Verifikasi akhir

- [ ] Instal bersih di Android 7 dan Android 14; upgrade dari versi sebelumnya diuji.
- [ ] Matriks uji extractor dijalankan di perangkat dengan tautan milik tim per platform; hasil dicatat terbuka.
- [ ] Kasus tepi: URL tidak valid, konten privat/terhapus, tanpa jaringan, jaringan putus di tengah — pesan kesalahan jelas, tidak crash, bisa retry.
