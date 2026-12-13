# Matriks Uji Extractor SociaLoad v6.4

Tanggal: 2026-12-13. Batasan uji: APK **tidak** dijalankan/diinstal; tidak ada login/kredensial; hanya endpoint publik dengan tautan contoh publik yang aman, satu permintaan per endpoint, berhenti bila diblokir.

Legenda status:
- **Live** = endpoint benar-benar dipanggil dalam tindak lanjut ini dan hasilnya dicatat.
- **Statis** = terverifikasi dari string/metode di APK, belum dipanggil.
- **Belum teruji** = tidak ada uji live yang aman dilakukan dari lingkungan ini; alasan + rencana uji dicantumkan.

## Hasil per platform

| Platform | Jalur extractor (dari APK) | Status | Bukti / alasan | Rencana uji lanjutan |
|---|---|---|---|---|
| X | `api.fxtwitter.com/status/<id>`, cadangan `api.vxtwitter.com/status/<id>` | **Live (metadata)** | 2026-12-13 endpoint FxTwitter dipanggil untuk post publik bersejarah @jack status 20; balas `code: 200` dengan teks, penulis, dan metadata. Post contoh hanya teks (`media: {}`), jadi **ekstraksi video/foto/MP3 belum teruji live**. | Uji di perangkat/emulator dengan post publik milik sendiri yang berisi video dan foto; verifikasi varian kualitas + audio. |
| Update aplikasi | `api.github.com/repos/lostxyon/sociaload/releases/latest` | **Live** | 2026-12-13 endpoint mengembalikan rilis v6.4, aset `sociaload.apk` 517.920 byte, digest SHA-256 cocok dengan APK yang diaudit. | Uji alur unduh+pasang update di perangkat uji, termasuk perilaku bila digest tidak cocok. |
| TikTok | Halaman TikTok dibuka langsung ("Mengambil halaman TikTok"); tidak ada endpoint pihak ketiga di string APK | Statis; live **belum teruji** | Tanpa menjalankan APK, meniru pengambilan halaman TikTok dari lingkungan ini rawan bot-check dan tidak mewakili perilaku aplikasi; tidak ada tautan uji milik tim yang disediakan. | Sediakan 1 video + 1 slideshow foto publik milik tim; uji MP4/MP3/Foto di perangkat, catat resolusi & watermark. |
| Instagram | `kkinstagram.com/p|reel/<shortcode>`, `kkclip.com/p|reel/<shortcode>` | Statis; live **belum teruji** | Tidak ada shortcode uji yang jelas boleh dikirim ke layanan pihak ketiga; mengirim post acak orang lain ke resolver pihak ketiga tidak dibenarkan untuk sekadar uji. | Pakai post/reel/carousel publik akun milik tim; uji video, foto (carousel: cek hanya gambar pertama?), dan audio `.m4a`. |
| YouTube | POST `youtube.com/youtubei/v1/player` dengan beberapa profil klien; thumbnail `i.ytimg.com` | Statis; live **belum teruji** | Extractor memakai emulasi klien YouTube dari dalam aplikasi; menirunya di luar APK tidak aman/mewakili. Kandidat tautan uji berlisensi bebas sudah diidentifikasi: "Big Buck Bunny" Blender Foundation (CC BY), `youtube.com/watch?v=aqz-KE-bpKQ`. | Uji di perangkat dengan tautan CC di atas: varian MP4, audio format asli, perilaku bot-check per jaringan. |
| Facebook | `mbasic.facebook.com`, `facebook.com/plugins/video.php`, embed/watch/reel, user-agent crawler | Statis; live **belum teruji** | Teks di aplikasi sendiri mengakui Facebook sering tetap meminta login; tidak ada tautan reel/video publik milik tim untuk diuji tanpa login. | Sediakan video/reel publik milik tim; uji jalur embed vs mbasic, catat kapan login wall muncul. |
| Pinterest | `widgets.pinterest.com/v3/pidgets/pins/info/?pin_ids=<id>` | Statis; live **belum teruji** | Endpoint widget publik tanpa kunci, tetapi tidak ada ID pin milik tim/berizin jelas yang disediakan untuk uji; pin acak dari pencarian tidak dipakai. | Sediakan 1 pin foto + 1 pin video milik tim; verifikasi resolusi original dan jalur MP4 pin video. |
| TeraBox | `teraboxmate.com/api/resolve` (kuota publik ±5/hari/IP, `?pwd=` untuk tautan berkode) | Statis; live **belum teruji** | Tidak ada tautan berbagi publik milik tim; menghabiskan kuota harian IP bersama untuk tautan tak dikenal tidak dibenarkan. | Buat tautan berbagi publik + berkode dari berkas uji milik tim; uji kuota, kode salah, dan berkas besar/multipart. |

## Matriks format (klaim aplikasi vs status verifikasi)

| Format | Klaim dari teks aplikasi/README | Status |
|---|---|---|
| MP4 video | TikTok, Instagram, YouTube, Facebook, Pinterest (pin video), X, TeraBox | Statis; belum ada unduhan media live dalam tindak lanjut ini |
| Foto | Instagram, TikTok slideshow, Pinterest original, X, TeraBox; carousel IG mungkin gambar pertama saja | Statis |
| "MP3" | IG/Facebook/TikTok = `.m4a` AAC; YouTube = format audio asli; X/TeraBox mengikuti sumber | Statis; penamaan perlu diluruskan (lihat rencana remediasi) |
| Pratinjau sebelum unduh | Ada | Statis |
| Auto-update GitHub | Cek saat buka + berkala, unduh lalu pasang dengan izin unknown apps | Endpoint live terverifikasi; alur pasang belum teruji |

## Kesimpulan uji

Yang benar-benar terverifikasi live hari ini: metadata X lewat FxTwitter dan endpoint update GitHub. Sisanya adalah verifikasi statis yang kuat (endpoint, metode extractor, dan pesan kesalahan per platform ada di APK) tetapi **bukan** bukti extractor masih bekerja terhadap platform hari ini. Uji perangkat dengan tautan milik tim adalah langkah berikutnya yang tidak bisa digantikan dari lingkungan ini.

## Pembaruan 2026-12-13 — uji tautan publik umum (arahan Kepala Staf)

Batasan sama: satu permintaan per endpoint, tanpa login/kredensial, tanpa mengunduh media, berhenti bila diblokir. APK tetap tidak dijalankan, jadi hasil di bawah adalah uji jalur endpoint dari luar aplikasi, bukan bukti perilaku di perangkat.

| Platform | Contoh publik | Hasil |
|---|---|---|
| X | Post publik status 2130781068730970470 via FxTwitter | **Live (metadata media)**: HTTP 200, `code: 200`, `media.videos` berisi 1 video. Varian kualitas/unduhan belum diuji. |
| Pinterest | Pin publik 787285578645119736 via widget `v3/pidgets/pins/info` | **Live (metadata foto)**: HTTP 200, `status: success`, data memuat `images` termasuk `orig`. Pin video belum diuji. |
| YouTube | "Big Buck Bunny" CC `aqz-KE-bpKQ`, thumbnail `i.ytimg.com` | **Live sebagian**: HEAD thumbnail HTTP 200 `image/jpeg`. Extractor player (`youtubei/v1/player`) belum diuji. |
| TikTok | Video publik @nbcchicago 7623927089581788430, halaman langsung | **Belum teruji (terhalang)**: HTTP 200 tetapi halaman memuat penanda captcha/login dan tanpa `og:video`; tidak mewakili perilaku aplikasi di perangkat. |
| Instagram | Post publik @nasa `C1eR8xJuH_y` via `kkinstagram.com/p/...` | **Belum teruji (inconclusive)**: redirect ke `kkclip.com/open/ig/...` halaman "Open in App" tanpa `og:image`/`og:video` dari lingkungan ini; jalur di dalam aplikasi mungkin berbeda. |
| Facebook | Video publik NASA 10155497958441772 via `plugins/video.php` | **Belum teruji (inconclusive)**: HTTP 200 tetapi judul generik dan penanda login; metadata video tidak terverifikasi. |
| TeraBox | — | **Belum teruji**: tidak ada tautan berbagi publik yang aman; kuota resolver tidak dipakai untuk tautan tak dikenal. |

Kesimpulan pembaruan: yang kini terverifikasi live adalah metadata X (termasuk keberadaan video), metadata foto Pinterest, thumbnail YouTube, dan endpoint update GitHub (sebelumnya). TikTok, Instagram, Facebook, TeraBox, extractor player YouTube, dan semua unduhan media/format masih menunggu uji perangkat/emulator.
