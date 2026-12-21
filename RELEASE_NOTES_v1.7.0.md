# TikTok LIVE Studio Rust v1.7.0 — Rilis Publik Pertama

Aplikasi live streaming TikTok native Windows yang ringan & portable: host Rust + WebView2 dengan engine resmi TikTok LIVE Studio 1.41.2.

## Asset
- `TikTok-Live-Studio-Rust-v1.7.0-portable.zip` (**23 MB**) — paket portable siap ekstrak, **tanpa source code & tanpa engine TikTok**.
- `SHA256SUMS.txt` — checksum SHA-256.
- Source code tidak dipublikasikan di repositori ini; hanya dokumentasi & build rilis.

## Cara pakai
1. Unduh ZIP, ekstrak ke folder yang bisa ditulis (misal `D:/TikTok-Live-Studio`).
2. Jalankan `TikTok-Live-Studio.exe`.
3. **Pertama kali jalan:** buka **Settings → Engine**, klik **Install / Update Engine**. Aplikasi akan mengunduh engine resmi **TikTok LIVE Studio 1.41.2** dari server resmi TikTok ke folder `.runtime` (butuh internet, beberapa ratus MB) lalu menyiapkannya otomatis.
4. Login TikTok lewat QR / browser di dalam aplikasi, lalu Go LIVE.
5. Data (login, scene, setelan, log) tersimpan di `.userdata` di sebelah exe.

Engine TikTok sengaja **tidak disertakan** di ZIP agar paket ringan (±23 MB) dan setiap pengguna mengambil engine langsung dari sumber resminya.

Kebutuhan: Windows 10/11 64-bit, WebView2 Runtime, internet (untuk unduh engine & login).

## Highlight fitur
- Go LIVE asli ke akun TikTok (cover, topik, game picker, encoder otomatis sesuai GPU).
- Preview real-time 60 fps, scene & multi-layer, teks overlay 12 preset, transisi GPU.
- Dual Canvas landscape + portrait, sumber otomatis dibagi dua dengan ukuran masing-masing.
- Floating LIVE Chat & LIVE Performance otomatis saat LIVE (anti blank putih, aman ditutup).
- Tray & safe mode: tutup jendela saat LIVE = sembunyi ke tray, stream tetap jalan.
- Soundboard custom + hotkey per pad (satu tombol atau kombinasi).
- Teks penyambutan join dengan `{user}` + opsi kirim ke chat TikTok.
- Mobile to PC via scrcpy (layar/kamera HP).
- Audio settings simpel 3 kartu, profil & ganti bahasa ID/EN, tools Goal/Countdown/Poll, engine updater.

## Perbaikan bug utama
- Go LIVE tidak muncul di TikTok (plainText ingest + pingAnchor).
- Error OUTPUT_INVALID_VIDEO_CODEC di GPU AMD.
- Teks overlay gepeng saat resize.
- Floating chat blank putih tidak bisa ditutup & aplikasi tidak bisa ditutup (deadlock WebView2/pipe bridge).
- Preview portrait tidak muncul, resize portrait tidak jalan, layar portrait gepeng (aspect-preserving cover crop).
- Hotkey Shift+digit, deteksi audio device, default shortcut floating yang bentrok.

## Known issues
- Preview Dual Canvas portrait di editor kadang masih terlihat beda dari landscape saat sumber layar merekam desktop aplikasi ini sendiri (efek rekursif + latensi snapshot) — perbaikan lanjutan menyusul.
- Engine tidak disertakan di ZIP; perlu internet sekali untuk mengunduh engine lewat Settings → Engine.
- Mobile scrcpy butuh USB debugging aktif.
- Auto-kirim teks penyambutan ke chat TikTok bisa terkena rate limit platform.

## Checksum
```
SHA256 (TikTok-Live-Studio-Rust-v1.7.0-portable.zip):
1973ba37564f6fb8c01f436ad561abd77ef3b5da2452db42461344bae7e7488f
```

## Lisensi
Kode aplikasi: GPL-3.0-only (lihat LICENSE & NOTICE). Engine TikTok LIVE Studio 1.41.2 milik TikTok/ByteDance; scrcpy Apache-2.0. Proyek independen, tidak berafiliasi dengan TikTok.
