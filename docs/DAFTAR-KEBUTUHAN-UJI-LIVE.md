# Daftar Kebutuhan Uji Live Extractor SociaLoad v6.4

Tanggal disiapkan: 13 Desember 2026. Status: menunggu tautan uji milik tim dan perangkat/emulator. Yang sudah terverifikasi live baru metadata X lewat FxTwitter dan endpoint update GitHub; platform lain baru terverifikasi statis dari APK (lihat [MATRIKS-UJI-EXTRACTOR.md](MATRIKS-UJI-EXTRACTOR.md)).

## Kebutuhan umum

- [ ] Perangkat Android uji atau emulator yang boleh memasang APK SociaLoad v6.4 (termasuk izin unknown apps untuk uji alur auto-update).
- [ ] Semua tautan uji adalah konten publik milik tim/sendiri atau berlisensi bebas — bukan post acak orang lain, terutama untuk platform yang tautannya dikirim ke resolver pihak ketiga.
- [ ] Catatan hasil per platform: tanggal uji, tautan, format yang dicoba, resolusi/varian, pesan kesalahan bila gagal, versi aplikasi dan Android.
- [ ] Jaringan uji dicatat (Wi-Fi/data seluler), karena bot-check sebagian platform bergantung jaringan/IP.

## Per platform

| Platform | Tautan uji yang dibutuhkan | Yang diverifikasi |
|---|---|---|
| X | 1 post publik milik sendiri berisi video, 1 berisi foto | Ekstraksi video/foto/audio (metadata sudah live), varian kualitas |
| TikTok | 1 video publik + 1 slideshow foto publik milik tim | MP4/audio/foto, resolusi, watermark |
| Instagram | Post/reel/carousel publik akun milik tim | Video, foto (carousel: hanya gambar pertama?), audio `.m4a` |
| YouTube | "Big Buck Bunny" Blender Foundation (CC BY), `youtube.com/watch?v=aqz-KE-bpKQ` | Varian MP4, audio format asli, bot-check per jaringan |
| Facebook | 1 video/reel publik milik tim | Embed vs mbasic, kapan login wall muncul |
| Pinterest | 1 pin foto + 1 pin video milik tim | Resolusi original, MP4 pin video |
| TeraBox | Tautan berbagi publik + berkode dari berkas uji milik tim | Kuota resolver (±5/hari/IP), kode salah, berkas besar/multipart |
| Update aplikasi | Perangkat uji dengan versi lebih lama (atau skenario digest tidak cocok) | Alur unduh + pasang update, perilaku digest tidak cocok |

## Bloker saat ini

- Belum ada tautan uji milik tim per platform (kecuali kandidat YouTube CC di atas).
- Belum ada perangkat/emulator Android untuk menjalankan APK.
