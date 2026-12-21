# TikTok LIVE Studio Rust v1.7.1 — Fix Install Engine Pertama Kali

Rilis perbaikan untuk v1.7.0: **engine TikTok tidak disertakan di ZIP** dan sekarang bisa diunduh/dipasang langsung dari dalam aplikasi dengan benar.

## Asset
- `TikTok-Live-Studio-Rust-v1.7.1-portable.zip` (**23 MB**) — paket portable siap ekstrak, **tanpa source code & tanpa engine TikTok**.
- `SHA256SUMS.txt` — checksum SHA-256.
- Source code tidak dipublikasikan di repositori ini; hanya dokumentasi & build rilis.

## Yang diperbaiki di v1.7.1
- **Install engine pertama kali gagal**: file helper `scripts/extract_mediasdk_proto.js` sebelumnya tidak ikut di ZIP, sehingga setelah download selesai proses berhenti di tahap ekstraksi schema MediaSDK. Sekarang `scripts/` sudah disertakan.
- **Timeout Update engine** dinaikkan dari 5 menit ke 30 menit untuk mengakomodasi download engine ±357 MB di koneksi lambat.
- Versi aplikasi naik ke **1.7.1**.

Sudah diverifikasi di folder bersih tanpa `.runtime`: download engine resmi 1.41.2 → verifikasi Authenticode → ekstrak schema → `.runtime` terpasang (766 MB) → aplikasi otomatis `bridge ready 1.41.2` dan preview jalan.

## Cara pakai
1. Unduh ZIP v1.7.1, ekstrak ke folder yang bisa ditulis (misal `D://TikTok-Live-Studio`).
2. Jalankan `TikTok-Live-Studio.exe`.
3. **Pertama kali jalan:** buka **Settings → Engine**, klik **Update engine**. Aplikasi mengunduh engine resmi **TikTok LIVE Studio 1.41.2** dari server resmi TikTok (±357 MB) ke folder `.runtime`, verifikasi tanda tangan digital, lalu menyiapkannya otomatis. Tunggu sampai selesai (bisa beberapa menit tergantung internet).
4. Login TikTok lewat QR / browser di dalam aplikasi, lalu Go LIVE.
5. Data (login, scene, setelan, log) tersimpan di `.userdata` di sebelah exe.

Kebutuhan: Windows 10/11 64-bit, WebView2 Runtime, internet (untuk unduh engine & login).

## Highlight fitur
- Go LIVE asli ke akun TikTok (cover, topik, game picker, encoder otomatis sesuai GPU).
- Preview real-time 60 fps, scene & multi-layer, teks overlay 12 preset, transisi GPU.
- Dual Canvas landscape + portrait, sumber otomatis dibagi dua dengan ukuran masing-masing.
- Floating LIVE Chat & LIVE Performance otomatis saat LIVE (anti blank putih, aman ditutup).
- Tray & safe mode: tutup jendela saat LIVE = sembunyi ke tray, stream tetap jalan.
- Soundboard custom + hotkey per pad; teks penyambutan join; Mobile to PC via scrcpy; audio settings 3 kartu; profil & bahasa ID/EN.

## Known issues
- Preview Dual Canvas portrait di editor kadang masih terlihat beda dari landscape saat sumber layar merekam desktop aplikasi ini sendiri (efek rekursif + latensi snapshot) — perbaikan lanjutan menyusul.
- Engine diunduh saat pertama kali (butuh internet; ukuran download ±357 MB, terpasang ±766 MB).
- Mobile scrcpy butuh USB debugging aktif.
- Auto-kirim teks penyambutan ke chat TikTok bisa terkena rate limit platform.

## Checksum
```
SHA256 (TikTok-Live-Studio-Rust-v1.7.1-portable.zip):
33a2d7f8b761554217e6c82f44b5315b406f286633c9dcc9d12b8b0032028470
```

## Lisensi
Kode aplikasi: GPL-3.0-only (lihat LICENSE & NOTICE). Engine TikTok LIVE Studio 1.41.2 milik TikTok/ByteDance; scrcpy Apache-2.0. Proyek independen, tidak berafiliasi dengan TikTok.
