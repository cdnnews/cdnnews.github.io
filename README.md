# Template Redirect Khusus untuk https://cdnnews.github.io

Repository ini hanya berfungsi sebagai domain redirect ringan (tanpa aplikasi dashboard).
Dashboard utama tetap berada di **https://newscdn.github.io**.

## Cara Pasang (Cukup 1 Kali)

1. Buka repository GitHub `cdnnews/cdnnews.github.io`.
2. Unggah 3 file ini ke root repository (branch `main`):
   - `404.html`
   - `index.html`
   - `.nojekyll`
3. Aktifkan GitHub Pages di **Settings → Pages → Deploy from branch (main / root)**.
4. Selesai! Semua short link untuk **cdnnews.github.io** yang dibuat/diubah di dashboard **https://newscdn.github.io** akan otomatis langsung berfungsi dan mengarah ke URL tujuan secara real-time.
