# Laporan Audit Statis SociaLoad v6.4

Tanggal audit: 13 Desember 2026. Metode: inspeksi statis APK rilis publik tanpa menjalankan/menginstal APK, plus uji live terbatas ke endpoint publik (lihat [MATRIKS-UJI-EXTRACTOR.md](MATRIKS-UJI-EXTRACTOR.md)).

## Identitas berkas

- Aset rilis: `sociaload.apk`, 517.920 byte, rilis v6.4 (12 Des 2026) di `lostxyon/SociaLoad`.
- SHA-256: `e47b0cd3cbc497acf43ad60acac885fa572ee3463386405f3621c1a80f012134` (cocok digest GitHub).
- Package: `com.ruangnada.downloader`; versionCode 52; versionName `6.4-sociaload`.
- minSdk 24 (Android 7.0), targetSdk 34 (Android 14), compileSdk 34.
- Repositori publik saat audit hanya berisi `README.md`; tidak ada source code publik, jadi audit ini berbasis APK, bukan source.

## Sertifikat signing

Diekstrak dari `META-INF/DEBUG.RSA` di dalam APK:

- Subject/Issuer (self-signed): `C=ID, O=RuangNada, CN=Downloader`
- Serial: `75934B3A0642F84F`
- Masa berlaku: 11 Des 2026 s.d. 28 Apr 2054
- Kunci: RSA 2048 bit, SHA256withRSA
- Fingerprint SHA-256: `8C:31:46:9B:78:3A:6E:8B:64:61:4E:66:CA:F2:1E:86:BC:55:96:C4:4F:F5:B2:BA:0A:E3:6B:38:30:F5:F1:A9`
- Fingerprint SHA-1: `9E:C2:22:25:B3:B4:80:DC:02:89:51:12:66:69:56:C6:B0:6F:E6:7A`

Nama berkas `DEBUG.RSA` menunjukkan signing config debug, tetapi sertifikatnya **bukan** sertifikat debug standar Android — ini sertifikat self-signed khusus RuangNada. Keputusan pemilik (13 Des 2026): kunci yang sama diteruskan sebagai release key resmi, sehingga jalur update instalasi yang ada tidak putus. Lihat [RENCANA-REMEDIASI.md](RENCANA-REMEDIASI.md).

## Izin

- `INTERNET`, `ACCESS_NETWORK_STATE` — wajar untuk pengunduh.
- `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC` — unduhan latar dengan notifikasi progres.
- `RECEIVE_BOOT_COMPLETED` — justifikasi resminya belum diumumkan.
- `WRITE_EXTERNAL_STORAGE` dengan `maxSdkVersion=28` — hanya Android lama, sudah dibatasi.
- `REQUEST_INSTALL_PACKAGES` — auto-update dari GitHub Releases; izin sensitif "install unknown apps". Integritas APK update bertumpu pada HTTPS GitHub; belum ada bukti verifikasi checksum/tanda tangan di dalam aplikasi dari inspeksi statis.

## Komponen

- `MainActivity` exported, launcher + target share `ACTION_SEND` text/plain.
- `BrowserActivity`, `MediaPreviewActivity` tidak exported.
- `ApkFileProvider` tidak exported, `grantUriPermissions=true`.
- `DownloadService`, `ToolService` foreground service dataSync, tidak exported.
- `UpdateCheckJobService` exported dengan `BIND_JOB_SERVICE` (pola standar JobService).

## Jaringan

- `usesCleartextTraffic=true` — temuan prioritas. Semua endpoint extractor/update yang ditemukan memakai HTTPS. Cleartext global membuka peluang downgrade/MITM untuk URL media langsung http dan redirect.
- Endpoint/layanan pihak ketiga dirinci di [PRIVACY_POLICY.md](../PRIVACY_POLICY.md).
- Ada endpoint Google Forms `formResponse` di APK; tujuannya belum diumumkan resmi.

## Lain-lain

- Label "MP3" untuk Instagram/Facebook/TikTok sebenarnya `.m4a` AAC; audio YouTube bisa format asli.
- Carousel foto Instagram dari sumber publik mungkin hanya mengambil gambar pertama.
- Pemindaian kata kunci string tidak menemukan bukti SDK analitik/iklan/crash-reporting; ini bukan jaminan ketiadaan.
