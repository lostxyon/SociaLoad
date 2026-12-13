# Kebijakan Privasi SociaLoad

Terakhir diperbarui: 13 Desember 2026
Berlaku untuk: aplikasi Android SociaLoad (`com.ruangnada.downloader`)

## Ringkasan

SociaLoad adalah pengunduh media untuk konten publik. Aplikasi tidak meminta kamu membuat akun dan tidak meminta kata sandi platform mana pun. Untuk mengambil media, aplikasi harus mengirim tautan yang kamu tempel ke layanan yang bisa membaca tautan tersebut. Sebagian layanan itu dioperasikan pihak ketiga, bukan oleh kami. Halaman ini menjelaskan ke mana tautanmu pergi.

## Data yang diproses

- **Tautan yang kamu tempel/bagikan ke aplikasi**, termasuk ID post/video di dalamnya.
- **Alamat IP dan user-agent** perangkatmu, yang secara teknis terlihat oleh setiap server yang dihubungi aplikasi.
- **Kode berbagi TeraBox**, bila kamu memasukkannya untuk tautan berkode — kode ini ikut dikirim ke layanan resolver TeraBox (lihat di bawah). Jangan masukkan kode untuk berkas yang tidak ingin kamu buka lewat layanan pihak ketiga.
- **Berkas hasil unduhan** disimpan di perangkatmu; kami tidak menerima salinannya.

Kami tidak mengoperasikan server sendiri untuk fitur unduhan.

> Catatan transparansi: ada endpoint Google Forms di dalam aplikasi v6.4 yang tujuannya belum diumumkan secara resmi. Sampai pengumuman itu ada, pengguna yang keberatan sebaiknya tidak memakai fitur umpan balik/laporan di dalam aplikasi. Halaman ini akan diperbarui begitu tujuannya dikonfirmasi. Keberadaan analitik/crash reporting dari dependensi aplikasi juga belum diumumkan; halaman ini tidak mengklaim ketiadaannya.

## Layanan pihak ketiga per platform

| Platform | Tujuan tautanmu | Operator |
|---|---|---|
| X | `api.fxtwitter.com`, `api.vxtwitter.com` (ID post dikirim untuk mengambil metadata/media post publik) | FxTwitter/FxEmbed dan VxTwitter (pihak ketiga) |
| Instagram | `kkinstagram.com`, `kkclip.com` (shortcode post/reel dikirim) | KKInstagram/KKClip (pihak ketiga) |
| TeraBox | `teraboxmate.com/api/resolve` (tautan berbagi, dan kode bila diisi; kuota publik ±5/hari/IP) | TeraBoxMate (pihak ketiga) |
| Pinterest | `widgets.pinterest.com` (ID pin dikirim) | Pinterest |
| Facebook | `mbasic.facebook.com` dan endpoint embed Facebook (tautan video/reel dikirim) | Meta |
| YouTube | endpoint player YouTube `youtubei` dan `i.ytimg.com` untuk thumbnail (ID video dikirim) | Google |
| TikTok | halaman TikTok itu sendiri (tautan video/foto dibuka langsung) | TikTok |
| Cek update | `api.github.com/repos/lostxyon/sociaload/releases/latest` saat aplikasi dibuka dan berkala di latar belakang | GitHub |
| Belum diumumkan | Endpoint Google Forms (`docs.google.com/forms/.../formResponse`) ada di aplikasi; fitur pemakainya dan data yang dikirim belum diumumkan resmi | Google |

Setiap layanan di atas menerima data sesuai kebijakan privasi mereka masing-masing, dan dapat mencatat alamat IP serta tautan yang diminta. Kami tidak mengendalikan pencatatan tersebut.

## Izin aplikasi dan alasannya

- **Internet & status jaringan**: mengambil media dan cek update.
- **Notifikasi & foreground service**: menampilkan progres unduhan yang berjalan di latar belakang.
- **Instal paket** (`REQUEST_INSTALL_PACKAGES`): memasang update SociaLoad yang diunduh dari GitHub Releases, hanya setelah kamu memberi izin "install unknown apps" dan menyetujui pemasangan.
- **Penyimpanan (Android 9 ke bawah saja)**: menyimpan hasil unduhan di perangkat lama.
- **Mulai saat boot** (`RECEIVE_BOOT_COMPLETED`): justifikasi resminya belum diumumkan.

## Keamanan

- Unduhan update diambil dari GitHub Releases lewat HTTPS. Apakah aplikasi memverifikasi checksum/tanda tangan APK update sebelum memasang belum diumumkan; verifikasi manual tersedia lewat checksum dan fingerprint di bawah.
- SHA-256 `sociaload.apk` v6.4: `e47b0cd3cbc497acf43ad60acac885fa572ee3463386405f3621c1a80f012134`
- Fingerprint SHA-256 sertifikat penandatangan resmi: `8C:31:46:9B:78:3A:6E:8B:64:61:4E:66:CA:F2:1E:86:BC:55:96:C4:4F:F5:B2:BA:0A:E3:6B:38:30:F5:F1:A9`

## Konten dan hak cipta

SociaLoad hanya memproses konten publik. Gunakan hanya untuk media yang kamu punya hak menyimpannya, dan hormati hak cipta serta ketentuan layanan platform sumber. SociaLoad tidak berafiliasi dengan TikTok, Instagram, YouTube, Facebook, Pinterest, X, atau TeraBox.

## Perubahan kebijakan

Perubahan material akan diumumkan di catatan rilis repositori resmi sebelum berlaku.

## Kontak

Kontak resmi belum diumumkan. Sampai ada pengumuman, gunakan issue tracker repositori ini untuk pertanyaan privasi — jangan sertakan data pribadi atau tautan privat di issue publik.
