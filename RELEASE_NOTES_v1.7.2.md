# TikTok LIVE Studio Rust v1.7.2 — Popup TikTok LIVE Engine Setup + Unduh Engine Sekali Klik

Rilis perbaikan UX instalasi engine pertama kali.

## Asset
- `TikTok-Live-Studio-Rust-v1.7.2-portable.zip` (**23 MB**) — paket portable, **tanpa source code & tanpa engine TikTok**.
- `SHA256SUMS.txt` — checksum SHA-256.

## Yang baru di v1.7.2
- **Popup "TikTok LIVE Engine Setup" otomatis saat pertama kali jalan** (meniru alur TikTok Studio Rust by JiwanDev): kalau engine belum ada di folder aplikasi, muncul popup dengan tombol **Download v1.41.2** sekali klik — tidak perlu cari menu Settings dulu. Popup menampilkan progress download, verifikasi, sampai engine siap dan langsung tersambung.
- **Opsi pakai TikTok LIVE Studio yang sudah terpasang**: kalau di PC terdeteksi instalasi resmi TikTok LIVE Studio, popup juga menawarkan tombol **Salin dari TikTok LIVE Studio terpasang** — engine disalin ke `.runtime` tanpa unduh ulang ±357 MB.
- **Klik "Unduh engine" di Settings → Engine langsung mulai download** (sebelumnya klik pertama hanya memunculkan kotak konfirmasi kedua yang sering tidak terlihat, sehingga download tidak pernah mulai). Konfirmasi hanya muncul bila sedang LIVE.
- Tombol menyesuaikan: **Unduh engine** bila engine belum ada, **Perbarui engine** bila sudah terpasang.
- Progress menampilkan tahap: unduh engine resmi TikTok LIVE Studio 1.41.2 (±357 MB) → verifikasi MD5 + tanda tangan digital (Authenticode) → ekstrak schema MediaSDK → finalisasi `.runtime`.
- **Salin dari TikTok LIVE Studio terpasang diperbaiki**: skrip `bridge/stage_runtime.ps1` sekarang ikut di paket ZIP dan tidak lagi crash di PowerShell 5.1 ketika environment punya `HTTPS_PROXY` + `https_proxy` sekaligus.
- Ekstraksi schema MediaSDK otomatis retry bila antivirus/indexer masih mengunci file yang baru diunduh (exit 5/32/33), dan aktivasi `.runtime` otomatis retry bila folder staging masih terkunci sesaat setelah ekstraksi.
- Versi aplikasi 1.7.2.

## Cara pakai
1. Unduh ZIP v1.7.2, ekstrak ke folder yang bisa ditulis (misal `D:////TikTok-Live-Studio`).
2. Jalankan `TikTok-Live-Studio.exe`.
3. **Pertama kali jalan:** popup **TikTok LIVE Engine Setup** muncul otomatis. Klik **Download v1.41.2** (atau **Salin dari TikTok LIVE Studio terpasang** bila di PC ada TikTok LIVE Studio). Tunggu sampai selesai — butuh internet, download ±357 MB, terpasang ±766 MB. Jangan tutup aplikasi selama proses.
4. Setelah selesai, aplikasi otomatis start engine (status `Engine 1.41.2 · connected`) dan popup menutup sendiri. Login TikTok lewat QR / browser lalu Go LIVE.
5. Data tersimpan di `.userdata` di sebelah exe.

Kebutuhan: Windows 10/11 64-bit, WebView2 Runtime, internet.

## Isi engine berasal dari mana?
Sama seperti TikTok Studio Rust by JiwanDev: aplikasi mengunduh package engine **resmi TikTok LIVE Studio 1.41.2 langsung dari server TikTok** (`tiktok.com/tos-live-studio/releases/...`), memverifikasi MD5 tiap berkas + tanda tangan digital Authenticode semua `.exe`/`.dll`, mengekstrak schema MediaSDK, lalu memasangnya ke `.runtime`. Jika TikTok LIVE Studio resmi sudah terpasang di PC, berkasnya bisa langsung disalin dari sana.

## Known issues
- Preview Dual Canvas portrait di editor kadang masih terlihat beda dari landscape saat sumber layar merekam desktop aplikasi ini sendiri (efek rekursif + latensi snapshot) — perbaikan lanjutan menyusul.
- Engine diunduh saat pertama kali (butuh internet; download ±357 MB, terpasang ±766 MB).
- Mobile scrcpy butuh USB debugging aktif.

## Checksum
```
SHA256 (TikTok-Live-Studio-Rust-v1.7.2-portable.zip):
f61a08803e09b2a6e930cab06b3500fcf6a25d99c2304a35971bb371df4b970a
```

## Lisensi
Kode aplikasi: GPL-3.0-only (lihat LICENSE & NOTICE). Engine TikTok LIVE Studio 1.41.2 milik TikTok/ByteDance; scrcpy Apache-2.0. Proyek independen, tidak berafiliasi dengan TikTok.
