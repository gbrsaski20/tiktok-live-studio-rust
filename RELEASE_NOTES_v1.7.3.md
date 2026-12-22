# TikTok LIVE Studio Rust v1.7.3 — Foto Profil Sinkron TikTok + Pakai TikTok LIVE Studio Ori Tanpa Download

Rilis perbaikan: foto profil, opsi pakai engine lokal dengan folder manual, dan peringatan SmartScreen.

## Asset
- `TikTok-Live-Studio-Rust-v1.7.3-portable.zip` (**±22 MB**) — paket portable, **tanpa source code & tanpa engine TikTok**.
- `SHA256SUMS.txt` — checksum SHA-256.

## Yang baru di v1.7.3
- **Foto profil sinkron dengan TikTok.** Avatar di kartu profil, Home, TitleBar, dan ikon rail sekarang diambil dari foto profil TikTok yang asli (`webcast/game/user/profile/self` → `avatar_large`), bukan placeholder lama dari `passport/web/account/info`. Modal profil otomatis refresh tiap dibuka, dan jika URL foto gagal dimuat akan tampil huruf awal.
- **Pakai TikTok LIVE Studio ori tanpa unduh ulang — tinggal arahkan foldernya.** Di popup *TikTok LIVE Engine Setup* maupun **Settings → Engine** ada kolom path + tombol **Browse… / Pilih folder…** (dialog folder Windows) + **Check**. Pilih folder TikTok LIVE Studio (mis. `D://TikTok LIVE Studio` atau `D://TikTok LIVE Studio\1.41.2`), klik **Copy from installed TikTok LIVE Studio** — engine disalin ke `.runtime` tanpa download ±357 MB.
- **Peringatan "Windows protected your PC" (SmartScreen):** exe kini punya ikon aplikasi, manifest Windows, dan VersionInfo lengkap; ZIP menyertakan **`Start-TikTok-Live-Studio.cmd`** — jalankan ini untuk langsung membuka aplikasi tanpa prompt SmartScreen (script menghapus tanda "downloaded from the Internet" di semua file). Kalau menjalankan exe langsung dan muncul peringatan: **More info → Run anyway** (cukup sekali), atau klik kanan ZIP → Properties → Unblock sebelum ekstrak. Build ini belum ditandatangani sertifikat code-signing berbayar, jadi peringatan bisa tetap muncul saat exe dijalankan langsung.
- Versi aplikasi 1.7.3.

## Cara pakai
1. Unduh ZIP v1.7.3, ekstrak ke folder yang bisa ditulis (misal `D://TikTok-Live-Studio`).
2. Jalankan `TikTok-Live-Studio.exe` (atau `Start-TikTok-Live-Studio.cmd`).
3. **Pertama kali jalan:** popup **TikTok LIVE Engine Setup** muncul otomatis. Klik **Download v1.41.2**, atau arahkan ke folder TikTok LIVE Studio ori lewat **Browse… / Pilih folder… → Check → Copy from installed TikTok LIVE Studio**. Setelah selesai aplikasi otomatis start engine dan popup menutup sendiri.
4. Login TikTok lewat QR / browser lalu Go LIVE. Data tersimpan di `.userdata` di sebelah exe.

Kebutuhan: Windows 10/11 64-bit, WebView2 Runtime, internet (untuk login & LIVE).

## Isi engine berasal dari mana?
Aplikasi mengunduh package engine **resmi TikTok LIVE Studio 1.41.2 langsung dari server TikTok**, memverifikasi MD5 tiap berkas + tanda tangan digital Authenticode semua `.exe`/`.dll`, mengekstrak schema MediaSDK, lalu memasangnya ke `.runtime`. Jika TikTok LIVE Studio resmi sudah terpasang di PC, berkasnya bisa disalin langsung dari folder instalasi yang dipilih (tanpa download).
