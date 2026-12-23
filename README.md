# TikTok LIVE Studio Rust

Aplikasi live streaming TikTok untuk Windows yang ringan, portable, dan native — host **Rust + WebView2** dengan engine resmi **TikTok LIVE Studio 1.41.2** yang dijalankan headless lewat bridge Node.

> **Proyek independen.** Tidak berafiliasi dengan TikTok atau ByteDance Ltd. "TikTok" dan "TikTok LIVE Studio" adalah merek dagang pemiliknya masing-masing.
> Repositori ini hanya berisi **dokumentasi dan distribusi build (Releases)**. Source code tidak dipublikasikan.

---

## Download & Install

1. Buka tab **[Releases](../../releases/latest)**.
2. Unduh **`TikTok-Live-Studio-Rust-v1.7.5-portable.zip`** (±22 MB — **tanpa engine TikTok**).
3. Ekstrak ZIP ke folder yang bisa ditulis (misal `D://TikTok-Live-Studio`), jangan jalankan langsung dari dalam ZIP.
4. Jalankan **`TikTok-Live-Studio.exe`** — atau klik dua kali **`Start-TikTok-Live-Studio.cmd`** (melewati peringatan SmartScreen dan otomatis membuka blokir file).
5. **Pertama kali jalan:** muncul popup **TikTok LIVE Engine Setup** otomatis. Pilih salah satu:
   - **Download v1.41.2** — aplikasi mengunduh engine resmi **TikTok LIVE Studio 1.41.2** langsung dari server resmi TikTok, memverifikasi MD5 + tanda tangan digital, mengekstrak schema MediaSDK, lalu memasangnya ke `.runtime` dan langsung menyambung; atau
   - **Sudah punya TikTok LIVE Studio ori?** Klik **Copy from installed TikTok LIVE Studio** bila terdeteksi otomatis, atau arahkan sendiri foldernya: klik **Browse… / Pilih folder…** (atau tempel path-nya, misal `D:\TikTok LIVE Studio` atau `D:\TikTok LIVE Studio\1.41.2`) lalu klik **Check → Copy from installed TikTok LIVE Studio**. Berkas disalin ke `.runtime`, **tanpa unduh ulang**.
   Opsi pakai folder lokal ini juga tersedia kapan saja di **Settings → Engine**.

### Muncul "Windows protected your PC" (SmartScreen)?
Build ini belum ditandatangani dengan sertifikat code-signing berbayar, jadi Windows SmartScreen bisa menampilkan peringatan saat pertama kali menjalankan exe hasil unduhan. Ini normal dan bukan virus — pilih salah satu cara:
- **Cara tercepat:** jalankan lewat **`Start-TikTok-Live-Studio.cmd`** (script ini menghapus tanda "downloaded from the Internet" di semua file lalu membuka aplikasi).
- **Atau** klik **More info → Run anyway** pada dialog SmartScreen (cukup sekali).
- **Atau sebelum ekstrak:** klik kanan ZIP → **Properties** → centang **Unblock** → **OK**, lalu ekstrak ulang.

Engine resmi TikTok sengaja **tidak disertakan** di paket rilis agar ZIP kecil dan setiap pengguna mengambil engine langsung dari sumber resminya.

Tidak ada installer. Semua data (login, scene, pengaturan, log) disimpan di folder `.userdata` di sebelah exe, jadi folder bisa dipindah/di-backup sesuka hati.

### Kebutuhan sistem
- Windows 10 / 11 64-bit
- WebView2 Runtime (sudah terpasang di Windows 11 dan sebagian besar Windows 10)
- Koneksi internet untuk login & LIVE
- Akun TikTok yang memenuhi syarat LIVE

---

## Fitur Utama

- **Go LIVE langsung ke akun TikTok** — buat room asli lewat engine, upload cover (file / screenshot / avatar), judul, topik, dan game picker (1500+ game + custom).
- **Preview real-time 60 fps** — frame MediaSDK diambil lewat shared texture D3D11 dan di-stream ke UI.
- **Scene & layout fleksibel** — banyak scene, layer sumber (kamera, layar, game, media, gambar, browser, teks, countdown, poll, HP), drag/resize/rotate/duplicate/lock, transisi GPU (fade/slide/swipe).
- **Teks & overlay** — 12 preset teks, gradient, background, outline, letter-spacing, live preview, ukuran PNG mengikuti aspek kotak (tidak gepeng).
- **Dual Canvas** — kanvas landscape + portrait berdampingan; setiap sumber punya ukuran/posisi sendiri per kanvas; sumber layar/kamera dipakai bersama sehingga konten tetap sinkron dan tidak stretch.
- **Floating LIVE Chat & LIVE Performance** — jendela ringkas selalu-di-atas di kanan layar; chat otomatis muncul saat LIVE bila Studio tertimpa aplikasi lain (misal game). Ada tombol pin untuk melepas selalu-di-atas. Jendela utama tidak pernah dipaksa di atas.
- **Tray & safe mode** — tutup jendela saat LIVE tidak mematikan stream; aplikasi sembunyi ke tray dan bisa dibuka lagi. Keluar dari tray diblok saat LIVE.
- **Soundboard** — 12 pad bawaan + **pad custom** (upload MP3/WAV/OGG/M4A/FLAC), hotkey per pad bisa satu tombol atau kombinasi, bisa dihapus/di-reset.
- **Teks penyambutan join** — banner otomatis di stream saat penonton bergabung, template `{user}`, durasi & posisi bisa diatur, opsi kirim ke chat TikTok (dibatasi 1 per 5 detik).
- **Mobile to PC (scrcpy)** — layar atau kamera HP Android masuk ke scene sebagai sumber window, otomatis ditambahkan ke scene, kontrol resolusi/FPS/bitrate.
- **Audio mixer simpel** — 3 kartu global (Mikrofon, Audio PC, Monitor/headphone) + channel tambahan, noise suppression, level meter.
- **Hotkey aplikasi** — 9 aksi inti bisa dikustomisasi di Settings, deteksi duplikat, reset ke default.
- **Tools LIVE** — Goal, Countdown, Poll (vote dari chat), dan pengaturan teks penyambutan.
- **Encoder otomatis** — deteksi GPU (AMD H264_AMF, NVIDIA H264_NVENC_EX, Intel H264_QSV).
- **Engine updater resmi** — cek & unduh update TikTok LIVE Studio dari dalam aplikasi.
- **Bahasa** — Bahasa Indonesia & English.
- **Donasi** — tombol hati di sidebar (di atas Settings) membuka sociabuzz.com/gian201103.
- **Anti layar hitam** — Settings → Engine → *Display / render mode*: pilih software rendering bila UI hitam di laptop GPU hybrid; aplikasi juga pulih otomatis saat WebView2 crash.

---

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md) untuk daftar lengkap fitur dan perbaikan bug.

## Kritik & Saran

Silakan buka **Issues** di repositori ini untuk melaporkan bug atau memberi saran fitur. Sertakan versi aplikasi, potongan `host.log` bila relevan, dan langkah reproduksi.

## Lisensi & Atribusi

- Kode aplikasi: **GPL-3.0-only** — lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
- Engine **TikTok LIVE Studio 1.41.2** di dalam paket adalah milik TikTok/ByteDance Ltd. dan tidak dilisensikan di bawah GPL proyek ini.
- **scrcpy** (Android screen copy) — Apache License 2.0.
- Proyek ini tidak menyertakan source code; paket rilis disediakan apa adanya untuk penggunaan pribadi.
