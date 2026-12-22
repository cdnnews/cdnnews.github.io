# Template Redirect Instan (Cloudflare Workers + D1) untuk https://cdnnews.github.io

Repository ini hanya berfungsi sebagai domain redirect ringan (tanpa dashboard, **0 kuota Firestore**).
Semua short link dibaca langsung secara real-time dari Cloudflare Worker + D1:
**`https://restless-lab-fe7e.ujanganusholeh.workers.dev`**

## Cara Pasang (Cukup 1 Kali)

1. Buka repository GitHub `cdnnews/cdnnews.github.io`.
2. Unggah 3 file ini ke root repository (branch `main`):
   - `404.html`
   - `index.html`
   - `.nojekyll`
3. Aktifkan GitHub Pages di **Settings → Pages → Deploy from branch (main / root)**.
4. Selesai! Semua short link baru untuk **cdnnews.github.io** langsung aktif otomatis dalam **< 1 detik** tanpa perlu upload ulang.
