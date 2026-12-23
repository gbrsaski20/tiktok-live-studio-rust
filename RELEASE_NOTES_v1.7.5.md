# TikTok LIVE Studio Rust v1.7.5 — Perbaikan Layar Hitam (Black Screen) di Laptop GPU Hybrid

## Asset
- `TikTok-Live-Studio-Rust-v1.7.5-portable.zip` (**±22 MB**) — paket portable, **tanpa source code & tanpa engine TikTok**.
- `SHA256SUMS.txt` — checksum SHA-256.

## Yang baru di v1.7.5
- **Fix layar hitam setelah tampilan awal di laptop GPU hybrid** (mis. Intel i5 gen 9 + GTX 1650, Windows 11): UI kembali memakai WebView2 akselerasi hardware secara default, dengan occlusion/background throttling dimatikan agar Chromium tidak berhenti melukis layar.
- **Pemulihan otomatis**: jika WebView2 crash/hang, aplikasi mendeteksi lewat heartbeat + event `ProcessFailed`, mencatat ke `.userdata/host.log`, lalu restart sendiri dalam mode render aman (software). Sekali saja — tidak loop.
- **Kontrol manual di Settings → Engine**: kartu **Display / render mode** — lihat mode aktif, versi WebView2, heartbeat; tombol **Use software rendering / Back to hardware rendering** dan **Restart app**. Kalau di PC kamu masih hitam, buka Settings → Engine → **Use software rendering** (atau jalankan dengan env `TTL_SOFTWARE_UI=1`).
- Error JavaScript tercatat di `host.log` untuk diagnosis.

## Kalau masih hitam di komputer kamu
1. Jalankan `Start-TikTok-Live-Studio.cmd` atau `TikTok-Live-Studio.exe`.
2. Kalau jendela langsung hitam: tutup, lalu buka `Settings → Engine` → **Use software rendering** (aplikasi restart otomatis). Atau set variabel lingkungan `TTL_SOFTWARE_UI=1` sebelum menjalankan.
3. Kirim isi `.userdata/host.log` (baris `ui:` / `watchdog` / `WebView2 process failed`) supaya bisa ditelusuri.

## Cara pakai
1. Unduh ZIP v1.7.5, ekstrak ke folder yang bisa ditulis.
2. Jalankan `Start-TikTok-Live-Studio.cmd` (tanpa prompt SmartScreen) atau `TikTok-Live-Studio.exe`.
3. Pertama kali jalan: popup **TikTok LIVE Engine Setup** → **Download v1.41.2**, atau arahkan ke folder TikTok LIVE Studio ori lewat **Browse… → Check → Copy from installed TikTok LIVE Studio**.

Kebutuhan: Windows 10/11 64-bit, WebView2 Runtime, internet (untuk login & LIVE).
