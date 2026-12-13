# Rencana Remediasi Prioritas SociaLoad

Urutan prioritas: (1) signing release key, (2) cleartext traffic, (3) transparansi layanan pihak ketiga, ditambah temuan turunan audit v6.4.

## 1. Signing release key — keputusan diambil

Fakta: APK v6.4 ditandatangani sertifikat self-signed `C=ID, O=RuangNada, CN=Downloader` (fingerprint SHA-256 `8C:31:46:9B:78:3A:6E:8B:64:61:4E:66:CA:F2:1E:86:BC:55:96:C4:4F:F5:B2:BA:0A:E3:6B:38:30:F5:F1:A9`, dibuat 11 Des 2026) dari berkas `META-INF/DEBUG.RSA`. Sertifikatnya bukan debug standar Android.

**Keputusan pemilik, 13 Desember 2026: kunci yang sama diteruskan sebagai release key resmi.** Keuntungan: update instalasi yang ada tidak putus (Android menolak update beda tanda tangan). Fingerprint di atas adalah fingerprint resmi untuk verifikasi.

Tindak lanjut pengelola kunci:
- [ ] Buat signing config `release` eksplisit menunjuk keystore yang sama (jangan lagi lewat konfigurasi debug).
- [ ] Pastikan kata sandi keystore/kunci bukan bawaan dan tidak pernah dikomit ke repo; ganti bila masih bawaan.
- [ ] Cadangan terenkripsi di dua lokasi terpisah; batasi siapa yang memegang keystore. Keystore adalah kredensial — jangan pernah dikirim lewat chat/Discord.
- [ ] Aktifkan APK Signing Scheme v2+v3; matikan v1 (JAR signing) bila pengujian minSdk memungkinkan.
- [ ] Catat fingerprint sertifikat di setiap catatan rilis.

Opsi yang tidak diambil: kunci baru (memaksa uninstall+instal ulang pengguna lama) dan rotasi skema v3 (belum teruji di jalur sideload, Android 7–8 tidak tercakup) — hanya dipertimbangkan bila kunci terindikasi bocor/hilang.

## 2. Cleartext traffic

Fakta: `usesCleartextTraffic=true`; semua endpoint extractor/update di APK adalah HTTPS.

- [ ] Set `android:usesCleartextTraffic="false"`.
- [ ] `network_security_config` melarang cleartext global; pengecualian domain sesempit mungkin bila URL media http harus didukung, atau tolak URL http dengan pesan jelas / naikkan ke https.
- [ ] Uji regresi CDN tiap platform (redirect https→http), thumbnail, auto-update.
- [ ] Certificate pinning hanya untuk endpoint update GitHub bila dipertimbangkan; jangan pin CDN platform.

## 3. Transparansi layanan pihak ketiga

- [x] Privacy policy diterbitkan di repo ini, termasuk pengungkapan jujur hal yang belum diumumkan (endpoint Google Forms, analitik, kontak).
- [ ] Konfirmasi dan umumkan tujuan endpoint Google Forms, ada/tidaknya analitik/crash reporting, justifikasi `RECEIVE_BOOT_COMPLETED`, dan kontak resmi; perbarui privacy policy.
- [ ] Di aplikasi: pemberitahuan singkat pertama kali platform pihak ketiga dipakai, tautan ke privacy policy.
- [ ] README: tabel platform → layanan yang dihubungi.
- [ ] TeraBox: peringatkan sebelum kode berbagi dikirim ke resolver pihak ketiga.

## 4. Integritas auto-update

- [ ] Verifikasi SHA-256 APK update terhadap digest GitHub API sebelum instalasi; batalkan bila tidak cocok.
- [ ] Tampilkan versi, ukuran, fingerprint sertifikat pada dialog update.

## 5. Kejujuran label format

- [ ] "MP3" → "Audio (.m4a)" untuk IG/Facebook/TikTok, "Audio (format asli)" untuk YouTube, atau konversi MP3 sungguhan.

## 6. Transparansi rilis

- [ ] Setiap rilis: changelog manusiawi, berkas `.sha256`, fingerprint sertifikat, screenshot, contoh tautan per platform, known limitations, templat laporan bug.
- [ ] Pertimbangkan menaikkan minSdk dari 24, atau tuliskan alasan mempertahankannya.
- [ ] Matriks uji extractor di perangkat dengan tautan milik tim sebelum setiap rilis; catat tanggal uji per platform.
