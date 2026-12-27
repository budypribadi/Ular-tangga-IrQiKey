# IrQiKey Ular Tangga (3D Edition — Exact Visual & Audio Matching)

Game papan edukasi keluarga **IrQiKey Ular Tangga** (50 kotak, 2–5 pemain, 500 soal acak Kelas 2–5 SD) dengan visual preview asli `1344×756`, 21 maskot asli, musik latar asli 75 BPM (`Violin, Flute, Guitar Nylon`), serta animasi kereta uap 3D dan mobil 3D presisi jalur.

## Cara Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misalnya `irqikey-ular-tangga`).
2. Ekstrak seluruh isi file ZIP ini lalu unggah/push ke branch `main` repository Anda (pastikan `index.html`, folder `assets/`, `data/`, `.nojekyll`, dan `ASSET_INVENTORY.md` berada di root repo).
3. Buka **Settings → Pages** di repository GitHub Anda.
4. Pada **Build and deployment → Source**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga tautan GitHub Pages aktif dan siap dimainkan di desktop maupun smartphone.

## Struktur Folder
- `index.html` — Aplikasi utama game (HTML5 + Canvas 3D isometrik, responsive 16:9).
- `assets/images/` — Background asli preview (`1344×756`) dan seluruh 21 sprite maskot asli (`assets/images/mascots/`).
- `assets/audio/bgm_a_quiet_turn.mp3` — Musik latar asli 75 BPM looping (128 kbps).
- `data/bank_soal_500_irqikey.json` — Bank 500 soal terverifikasi (Matematika, Agama Islam, IPA).
- `ASSET_INVENTORY.md` — Inventaris lengkap & hasil verifikasi aset visual dan audio.
