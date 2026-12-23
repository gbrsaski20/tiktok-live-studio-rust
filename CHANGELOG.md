# Changelog

Semua perubahan penting pada TikTok LIVE Studio Rust dicatat di file ini.
Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan [Semantic Versioning](https://semver.org/lang/id/).

## [1.7.5] - 2026-12-23

### Diperbaiki (Bug)
- **Layar hitam (black screen) setelah splash di laptop GPU hybrid (mis. Intel i5 gen 9 + NVIDIA GTX 1650, Windows 11)**: UI sekarang memakai WebView2 dengan akselerasi hardware secara default (sebelumnya dipaksa `--disable-gpu`), dengan `CalculateNativeWinOcclusion` dan throttling background dimatikan supaya Chromium tidak berhenti menggambar saat jendela tertutup jendela lain / sembunyi ke tray.
- **Pemulihan otomatis (watchdog)**: halaman mengirim heartbeat `ui.beat` tiap 2 detik ke host. Jika renderer WebView2 crash / hang (jendela hitam), host mendeteksinya (event `ProcessFailed` + heartbeat hilang), mencatat ke `host.log`, lalu otomatis restart aplikasi sekali dalam mode render alternatif (hardware ↔ software). Tidak ada loop restart.
- **Mode render bisa diatur manual di Settings → Engine**: kartu baru **Display / render mode** menampilkan mode aktif (Hardware/Software), versi WebView2, umur heartbeat terakhir, tombol **Use software rendering / Back to hardware rendering** (simpan preferensi ke `.userdata/ui-software-mode.flag` lalu restart), dan tombol **Restart app**. Bisa juga dipaksa lewat env `TTL_SOFTWARE_UI=1` atau custom args `TTL_WEBVIEW_ARGS`.
- Error JavaScript tak tertangkap (`window.onerror` / `unhandledrejection`) kini dicatat ke `host.log` untuk diagnosis.
- Versi aplikasi dinaikkan ke 1.7.5.

### Diverifikasi
- Ekstrak bersih: start hardware → `ui: page ready`; toggle software di Settings → file flag tertulis → app restart → `ui: render mode=software` → UI tampil normal; kembali ke hardware → flag dihapus → restart → `render mode=hardware`.
- Simulasi crash: renderer WebView2 dimatikan paksa → log `WebView2 process failed kind=renderer-exited` → watchdog mendeteksi heartbeat hilang → otomatis pindah ke software + relaunch → `ui: page ready`.

## [1.7.4] - 2026-12-22

### Ditambahkan (Fitur)
- **Tombol Donasi di sidebar** (ikon hati merah muda, tepat di atas tombol Settings): klik → membuka `https://sociabuzz.com/gian201103` di browser default lewat host native (`host.openExternal`, ShellExecuteW). Tautan GitHub di About juga ikut dibuka lewat helper yang sama sehingga selalu jalan di WebView2.
- **Ikon aplikasi baru**: ikon TikTok pink-putih dengan badge kecil logo custom di kanan bawah. Ikon yang sama dipakai di file `.exe` (Explorer/Properties/shortcut), taskbar & jendela utama (`with_window_icon`), ikon tray (idle & LIVE), serta favicon UI.
- Versi aplikasi dinaikkan ke 1.7.4.

## [1.7.3] - 2026-12-22

### Diperbaiki (Bug)
- **Foto profil selalu sinkron dengan TikTok** (bukan placeholder lama): `auth.getProfile` dan `buildAuthStatus` sekarang mengambil avatar dari endpoint profil resmi (`webcast/game/user/profile/self` → `avatar_large/medium/thumb`, URL foto profil TikTok yang sebenarnya). Sebelumnya avatar jatuh ke `passport/web/account/info.avatar_url` yang isinya gambar placeholder statis (`img/user-avatar-musically/...`) sehingga foto yang tampil di kartu profil / Home / TitleBar / rail bukan foto TikTok. Modal profil juga otomatis refresh data akun tiap kali dibuka, dan gambar avatar punya fallback huruf awal bila URL kedaluwarsa/gagal dimuat.
- **Bisa pakai TikTok LIVE Studio ori tanpa unduh ulang — folder bisa diarahkan manual**: popup *TikTok LIVE Engine Setup* dan **Settings → Engine** kini punya kolom path + tombol **Browse… / Pilih folder…** (dialog folder native Windows) + **Check**. Arahkan ke folder TikTok LIVE Studio (folder versi `...\1.41.2`, folder instalasi `...\TikTok LIVE Studio`, atau folder induknya) → klik **Copy from installed TikTok LIVE Studio** → engine disalin ke `.runtime`, tanpa download ±357 MB. Deteksi otomatis (Program Files / LocalAppData) tetap jalan seperti sebelumnya.
- **Peringatan "Windows protected your PC" (SmartScreen)**: exe sekarang punya resource lengkap — ikon aplikasi, manifest Windows (asInvoker, longPathAware, supportedOS), dan VersionInfo (ProductName/FileDescription/Company/versi 1.7.3) sehingga tampil sebagai aplikasi yang benar di Explorer/Properties. Paket ZIP menyertakan **`Start-TikTok-Live-Studio.cmd`** yang menghapus tanda "downloaded from the Internet" lalu membuka aplikasi tanpa prompt SmartScreen. (Build tetap unsigned — peringatan bisa muncul jika exe dijalankan langsung; klik *More info → Run anyway* atau pakai launcher.)
- Versi aplikasi dinaikkan ke 1.7.3.

### Diverifikasi
- Foto profil: dibandingkan langsung dengan API TikTok memakai sesi login asli — `avatar_large` dari `profile/self` = foto profil TikTok saat ini; `account/info.avatar_url` = placeholder lama. Aplikasi menampilkan foto dari `profile/self`.
- Folder manual: ekstrak ZIP bersih → popup → Browse/paste folder → Check → Copy → `.runtime` terpasang → `bridge ready (version=1.41.2)`.

## [1.7.2] - 2026-12-22

### Ditambahkan (Fitur)
- **Popup `TikTok LIVE Engine Setup` otomatis saat engine belum terpasang** (alur pertama kali jalan, mengikuti TikTok Studio Rust by JiwanDev): tombol **Download v1.41.2** sekali klik, progress bar tahap unduh → verifikasi → ekstrak schema → finalisasi, lalu otomatis menutup saat engine `ready`.
- **Pakai TikTok LIVE Studio yang sudah terpasang**: host mendeteksi instalasi resmi di PC (`engine.detectLocal`) dan popup menawarkan **Salin dari TikTok LIVE Studio terpasang** (`engine.stageLocal` → `ensure_runtime_staged`, tanpa unduh ±357 MB).
- Detail error bisa dibuka/disalin dari popup bila setup gagal.

### Diperbaiki (Bug)
- **Tombol `Update engine` tidak memulai download di instalasi bersih**: sebelumnya klik pertama hanya menampilkan kotak konfirmasi kedua di bawah tombol (sering tidak terlihat), sehingga `engine.updateStart` tidak pernah terpanggil. Sekarang saat engine belum terpasang / tidak sedang LIVE, **satu klik langsung mulai mengunduh engine** (konfirmasi hanya muncul bila sedang LIVE).
- Label tombol diubah menjadi **"Unduh engine"** (ID) / **"Download engine"** (EN) saat engine belum terpasang, dan menampilkan progress download secara langsung.
- **Opsi "Salin dari TikTok LIVE Studio terpasang" gagal di paket rilis**: skrip `bridge/stage_runtime.ps1` sebelumnya tidak ikut masuk ZIP (hanya `bridge/app`). Sekarang seluruh folder `bridge/` disertakan di paket rilis.
- **Skrip staging crash bila environment punya `HTTPS_PROXY` dan `https_proxy` sekaligus**: `Start-Process` di PowerShell 5.1 gagal menyusun environment block anak ("Item has already been added. Key in dictionary: 'HTTPS_PROXY'"). Ekstraktor schema MediaSDK sekarang dijalankan langsung (`& exe args`) sehingga tidak terpengaruh.
- **Ekstraksi schema MediaSDK lebih tahan antivirus**: bila proses ekstraktor gagal sementara dengan `ERROR_ACCESS_DENIED`/sharing violation (exit 5/32/33) saat antivirus/indexer masih memegang file yang baru diunduh, updater mencoba ulang otomatis (hingga 5 kali) dengan jeda singkat.
- **Aktivasi `.runtime` gagal `Access is denied (os error 5)` setelah ekstraksi schema**: helper proses ekstraktor / antivirus masih memegang handle di folder staging sesaat setelah ekstraksi. Rename `.runtime_staging-*` → `.runtime` sekarang dicoba ulang dengan jeda (hingga ±20 detik) dan proses yang masih berjalan dari folder staging dihentikan lebih dulu.
- **Download engine gagal total bila koneksi CDN putus sesaat** (`WinHttpQueryDataAvailable failed` di tengah unduhan): setiap batch range (±12 MB) dan request manifest sekarang di-retry otomatis hingga 5 kali dengan jeda bertahap, tanpa mengulang dari awal.
- Versi aplikasi dinaikkan ke 1.7.2.

### Diverifikasi
- Folder bersih tanpa `.runtime`: popup `TikTok LIVE Engine Setup` → **Download v1.41.2** → unduh 357,5 MB dari server resmi TikTok → verifikasi MD5 + Authenticode → ekstrak schema MediaSDK (42 namespace) → `.runtime` terpasang → aplikasi restart engine otomatis `bridge ready (version=1.41.2)` dan RPC/preview jalan.
- Opsi salin lokal: `bridge/stage_runtime.ps1` dengan sumber TikTok LIVE Studio 1.41.2 terpasang (env berisi `HTTPS_PROXY` + `https_proxy`) → `STAGED_OK` dalam ±9 detik, `mediasdk_proto.json` terbentuk, `.staged_source.json` valid.

## [1.7.1] - 2026-12-21

### Diperbaiki (Bug)
- **Install engine pertama kali gagal di build tanpa `.runtime`** (`Settings → Engine → Update engine`): folder `scripts/extract_mediasdk_proto.js` tidak ikut masuk paket ZIP sehingga proses berhenti di tahap ekstraksi schema MediaSDK setelah download selesai. File helper `scripts/` sekarang disertakan di ZIP rilis.
- **Timeout update engine**: batas waktu tombol Update engine dinaikkan dari 5 menit menjadi 30 menit agar download engine ±357 MB di koneksi lambat tidak dianggap gagal.
- **Versi aplikasi** dinaikkan ke 1.7.1 (About & judul versi).

### Diverifikasi
- Install dari folder bersih (tanpa `.runtime`): download engine resmi 1.41.2 (357,5 MB) → verifikasi Authenticode semua `.exe`/`.dll` → ekstrak schema MediaSDK → `.runtime` terpasang (766 MB) → aplikasi otomatis `bridge ready 1.41.2` dan preview attach 60 fps.

## [1.7.0] - 2026-12-21

Rilis publik pertama (portable, tanpa installer). **Paket ZIP tidak menyertakan engine TikTok** — engine resmi 1.41.2 diunduh pengguna lewat **Settings → Engine** saat pertama kali jalan.

### Ditambahkan (Fitur)
- **Go LIVE sungguhan ke TikTok** lewat engine resmi 1.41.2: create room, upload cover, pilih topik, game picker (1500+ game + custom), visibility, gift/chat auth, dan ping anchor berkala saat LIVE.
- **Encoder otomatis sesuai GPU** (DXGI): AMD H264_AMF, NVIDIA H264_NVENC_EX, Intel H264_QSV.
- **Preview real-time 60 fps** melalui shared texture D3D11 + stream MJPEG dari host (fallback snapshot bila stream gagal).
- **Manajemen scene & sumber lengkap**: multi-scene, duplicate, reorder, lock, visible, drag/resize/rotate, source settings.
- **Teks overlay**: 12 preset, gradient, background, outline, letter-spacing, uppercase, live preview; PNG overlay mengikuti aspek kotak.
- **Transisi GPU** antar scene (fade/slide/swipe, durasi bisa diatur).
- **Dual Canvas**: kanvas landscape + portrait tampil berdampingan, sumber otomatis dibagi dua dengan geometri terpisah (portrait disimpan per sumber), kanvas portrait bisa digeser/resize/double-click, overlay interaktif di atas preview.
- **Floating LIVE Chat & LIVE Performance**: jendela borderless selalu-di-atas, tombol pin/lepas pin, auto-muncul saat LIVE ketika Studio tertimpa aplikasi lain, sinkron via push 800 ms.
- **Tray icon & safe mode**: sembunyi ke tray saat jendela ditutup ketika LIVE, tooltip timer LIVE, notifikasi balloon (LIVE mulai/berakhir/engine terputus), menu Buka/End LIVE/Keluar; Keluar diblok saat LIVE.
- **Soundboard**: 12 pad bawaan + pad custom (upload audio MP3/WAV/OGG/M4A/FLAC maks 15 MB), hotkey per pad (satu tombol atau kombinasi), hapus pad custom.
- **Teks penyambutan join**: banner otomatis di stream saat penonton join, template `{user}`, durasi, posisi atas/bawah, opsi kirim ke chat TikTok (throttle 5 dtk), tombol tes.
- **Mobile to PC (scrcpy)**: deteksi perangkat Android, mode layar/kamera, facing, resolusi, FPS, bitrate, auto-add sumber ke scene.
- **Audio Settings baru**: kartu Mikrofon, Audio PC, Monitor/headphone + channel tambahan, noise suppression, level meter.
- **Hotkey aplikasi**: 9 aksi inti di Settings (record, deteksi duplikat, reset).
- **Tools LIVE**: Goal, Countdown, Poll (vote dari chat LIVE).
- **Profil & akun**: avatar asli, modal profil, copy UID/link, ganti bahasa, logout/login.
- **Engine updater resmi** dari dalam aplikasi (cek, unduh, verifikasi, swap `.runtime`, start ulang).
- **Workspace persistence** di `.userdata/workspace.json` (scene, sumber, audio, settings, hotkey), splash screen.
- **Dukungan bahasa** Indonesia & English, logo & branding sendiri.

### Diubah
- UI di-embed ke dalam exe (satu exe + `WebView2Loader.dll`), tanpa Electron/Node untuk frontend.
- Kualitas preview ditingkatkan: caps 30 fps saat offline, skip saat jendela tersembunyi, audio meter di-throttle.
- Hotkey soundboard dipindah ke menu **Soundboard** (bukan lagi di Settings); tab soundboard di dock bawah dihapus; tombol Help dihapus.
- Menu sidebar dipisah: **Floating** (panel mengambang) dan **Mobile** (HP ke PC).
- `BridgeClient::shutdown` dibuat non-blocking agar aplikasi selalu bisa ditutup meski engine sibuk.
- Engine bridge sekarang menyinkronkan sumber visual (layar, kamera, game/window, media, browser, gambar) antara landscape dan portrait lewat clone visual.

### Diperbaiki (Bug)
- **Go LIVE tidak muncul di TikTok**: `plainText` ingest diperbaiki menjadi JSON `{uid, roomId, aid, timestamp}` + `vpaasConfig`; ping anchor status 2 dikirim berkala.
- **Error `OUTPUT_INVALID_VIDEO_CODEC`** di GPU AMD: pemilihan encoder tidak lagi memaksa NVENC.
- **Teks overlay gepeng** saat kotak di-resize: PNG overlay dirender sesuai aspek kotak.
- **Floating chat blank putih & tidak bisa ditutup**: WebView2 float tidak lagi dibuat saat runtime (penyebab deadlock UI thread); kedua jendela floating dibuat sekali saat startup dalam keadaan tersembunyi, buka/tutup hanya show/hide, dan tidak dihancurkan.
- **Aplikasi tidak bisa ditutup/di-hide**: deadlock pada shutdown bridge (pipe penuh) dihilangkan; penutupan kini instan.
- **Preview portrait tidak muncul / hanya mock**: kanvas portrait kini mengambil snapshot live canvas portrait dari engine dan menampilkannya; box sumber transparan tetap bisa digeser/resize.
- **Kontrol resize portrait tidak berfungsi**: handle resize tidak lagi terblokir overlay preview.
- **Isi layar portrait gepeng/beda frame**: sumber capture dipakai bersama (CloneVisual) dan engine menjaga rasio aspek dengan center-crop (cover) saat kotak berbeda rasio.
- **Audio device tidak terdeteksi** saat kamera belum siap: fallback ke `listSources(false)` + tombol refresh.
- **Klip layar kamera/HP** dan window capture lebih stabil; filter duplikat/cleanup layer diperbaiki.
- **Soundboard hotkey Shift+angka** tidak terdeteksi: memakai `e.code` (Digit/Key/F) agar Shift+digit tetap benar.
- **Shortcut floating chat bentrok dengan WebView2**: default dipindah ke `Ctrl+Alt+C` / `Ctrl+Alt+P`, migrasi otomatis dari default lama.
- **Mikrofon/desktop mute & volume** tidak sinkron ke engine setelah perubahan setting.

### Diketahui masih (Known Issues)
- Sinkronisasi preview **Dual Canvas portrait** di editor kadang masih terlihat berbeda dari landscape saat sumber layar merekam desktop yang menampilkan aplikasi ini sendiri (efek rekursif + latensi snapshot); perbaikan lanjutan akan dirilis terpisah.
- Fitur Mobile (scrcpy) membutuhkan Android dengan USB debugging aktif; belum semua perangkat diuji.
- Login TikTok memakai sesi engine resmi; jika engine hang saat start, tutup lalu buka ulang aplikasi.
- Auto-kirim teks penyambutan ke chat TikTok dapat terkena rate limit platform.
- Paket rilis tidak berisi `.runtime`; pengguna perlu internet sekali untuk mengunduh engine lewat Settings → Engine.

---

## [Unreleased]
- Perbaikan lanjutan sinkronisasi Dual Canvas portrait di editor.
