# 📖 GUIDEBOOK — U deserve to happy

Panduan lengkap project ini: cara edit di **VS Code lokal**, jalanin **preview**,
dan **publish ke Vercel**, plus penjelasan setiap file & folder.

---

## ❓ Kenapa nggak ada `index.html`?

Project ini pakai **TanStack Start** (React 19 + Vite + SSR).
Beda sama project HTML/React biasa, **TanStack Start nggak butuh `index.html`**
karena framework ini render HTML-nya **dari server / SSR** lewat file:

- `src/router.tsx` → konfigurasi router
- `src/routes/__root.tsx` → kerangka `<html>`, `<head>`, `<body>` (gantinya `index.html`)
- `src/routes/index.tsx` → konten halaman home `/`

Jadi **kalau mau ubah `<title>`, meta, atau struktur dasar**, edit
`src/routes/__root.tsx`, **bukan** bikin `index.html`.

---

## 💻 Jalanin di VS Code (Lokal)

### 1. Prasyarat
Install salah satu (rekomendasi **Bun**, lebih cepat):
- [Bun](https://bun.sh) (rekomendasi) — `curl -fsSL https://bun.sh/install | bash`
- atau [Node.js](https://nodejs.org) v20+ (pakai `npm`)

### 2. Clone project ke komputer
1. Di Lovable, klik **GitHub → Connect to GitHub** (kalau belum).
2. Push project, lalu di komputer:
   ```bash
   git clone https://github.com/USERNAME/NAMA-REPO.git
   cd NAMA-REPO
   ```

### 3. Install dependencies
```bash
bun install
# atau
npm install
```

### 4. Jalanin preview lokal
```bash
bun dev
# atau
npm run dev
```
Buka browser ke alamat yang muncul (biasanya `http://localhost:5173`).

### 5. Build untuk production (cek sebelum deploy)
```bash
bun run build
bun run preview
```

---

## 🚀 Deploy ke Vercel

TanStack Start jalan di Vercel pakai **server function** (Edge / Node).
Ikuti salah satu cara:

### Cara A — Via Dashboard Vercel (paling gampang)
1. Push project kamu ke GitHub.
2. Buka [vercel.com/new](https://vercel.com/new) → **Import** repo-nya.
3. Vercel otomatis deteksi Vite. Settings yang perlu kamu **isi/cek**:
   - **Framework Preset**: `Vite`
   - **Build Command**: `bun run build` (atau `npm run build`)
   - **Output Directory**: `dist` *(default Vite)*
   - **Install Command**: `bun install` (atau `npm install`)
4. Klik **Deploy**. Selesai 🎉

### Cara B — Via Vercel CLI
```bash
npm i -g vercel
vercel login
vercel
# ikuti prompt; untuk production:
vercel --prod
```

### ⚠️ Catatan Vercel + TanStack Start
Project ini awalnya target **Cloudflare Workers** (lihat `wrangler.jsonc`).
Untuk **Vercel** kamu tinggal jalanin `vite build` — output `dist/` sudah
siap di-host sebagai static + SSR fungsi. Kalau Vercel komplain soal
`@cloudflare/vite-plugin`, tinggal komen plugin Cloudflare di
`vite.config.ts` (bagian `cloudflare()`), karena Vercel nggak butuh itu.

Saya **TIDAK** ubah kode kamu sekarang biar previewnya di Lovable tetap aman.
Kalau kamu mau saya buatin branch khusus Vercel (tanpa Cloudflare plugin),
tinggal bilang aja.

---

## 📁 Penjelasan Tiap File & Folder

### Root project
| File | Fungsi |
|---|---|
| `package.json` | Daftar dependency + script `dev`, `build`, dll |
| `vite.config.ts` | Konfigurasi Vite (bundler) — plugin TanStack, Tailwind, dll |
| `tsconfig.json` | Konfigurasi TypeScript |
| `wrangler.jsonc` | Konfigurasi Cloudflare Workers (abaikan kalau deploy ke Vercel) |
| `bunfig.toml` | Konfigurasi Bun |
| `eslint.config.js` | Aturan linter |
| `.prettierrc` | Aturan format kode |
| `components.json` | Konfigurasi shadcn/ui |
| `GUIDEBOOK.md` | File ini 🌷 |

### `public/`
File yang di-serve apa adanya di root URL.
- `public/external-games/` → folder game eksternal (HTML/JS).
  Contoh: `public/external-games/nama-game/index.html`
  diakses di `https://situsmu.com/external-games/nama-game/index.html`
- File apapun di sini bisa diakses langsung tanpa import.

### `src/`
Semua source code aplikasi.

#### `src/router.tsx`
Inti TanStack Router. Bikin instance router + setup QueryClient.
Edit kalau mau ubah behavior global router.

#### `src/routes/` — **Halaman web (file = URL)**
- `__root.tsx` → **Pengganti `index.html`**. Ada `<html>`, `<head>` (title,
  meta, favicon), `<body>`. Ini yang kamu edit kalau mau ubah meta SEO.
- `index.tsx` → halaman `/` (home)
- `playground.tsx` → halaman `/playground`
- `shop.tsx` → halaman `/shop`

Mau nambah halaman baru? Bikin file `src/routes/about.tsx` →
otomatis jadi route `/about`.

#### `src/components/`
Komponen React reusable.
- `games/` → semua mini-game native + `EmbedGame.tsx` (iframe)
  - `GameModal.tsx` → modal yang nampilin game terpilih + tombol fullscreen
  - File `*.tsx` lain = satu file = satu game
- `shell/` → komponen tetap UI (HUD, MusicPlayer, ComfortOverlay, dll)
- `ui/` → komponen shadcn/ui (button, dialog, dll). Jangan diedit kecuali perlu.

#### `src/assets/`
Aset statis yang di-import dari kode.
- `animations/` → GIF peluk/elus/cubit + komponen wrapper
- `music/` → file `.mp3` + `tracks.ts` (auto-detect mp3 di folder)
- `logos/` → logo brand
- `pets/` → gambar hewan peliharaan virtual

#### `src/lib/`
Logic & data murni (tanpa UI).
- `games.ts` → daftar semua game (native + embed)
- `pets.ts` → daftar pet di Pet Shop
- `vocab.ts` → kamus untuk game Translate
- `comfortMessages.ts` → kalimat penyemangat
- `utils.ts` → helper umum (`cn` dll)

#### `src/state/`
Context global (data yang dipakai di banyak tempat).
- `AppContext.tsx` → heart points, toast, comfort overlay
- `MusicContext.tsx` → state pemutar musik (auto-play next track)

#### `src/hooks/`
Custom React hooks.

#### `src/styles.css`
**Design system** — semua warna, font, gradient, shadow.
Edit di sini kalau mau ubah tema warna global.

#### `src/routeTree.gen.ts`
**JANGAN DIEDIT.** Auto-generated oleh plugin TanStack Router setiap
kamu jalanin `bun dev` / `bun run build`.

---

## 🎵 Tambah / Hapus Lagu

**Lokasi**: `src/assets/music/`

- **Tambah**: drop file `.mp3` ke folder ini → otomatis muncul.
  Nama file = nama lagu (tanpa `.mp3`).
- **Hapus**: hapus file mp3-nya.
- Music auto-play next track kalau lagu habis (lihat `src/state/MusicContext.tsx`).
- Detail: `src/assets/music/README.md`

---

## 🎞️ Animasi Peluk / Elus / Cubit

**Lokasi**: `src/assets/animations/`

- Drop file: `hug.gif`, `elus.gif`, `cubit.gif`
- Belum ada? Otomatis pakai fallback emoji.
- Detail: `src/assets/animations/README.md`

---

## 🎮 Tambah Mini Game

### A. Game native (React + TypeScript)
1. Bikin `src/components/games/NamaGame.tsx`:
   ```tsx
   import type { GameProps } from "./GameModal";
   export function NamaGame({ onScore }: GameProps) {
     return <button onClick={() => onScore(5)}>Klik aku</button>;
   }
   ```
2. Daftar di `src/components/games/GameModal.tsx` (object `REGISTRY`):
   ```ts
   "nama-game": NamaGame,
   ```
3. Tambah meta di `src/lib/games.ts`:
   ```ts
   { id: "nama-game", name: "Nama Game", emoji: "🎲",
     desc: "...", tone: "from-rose to-mint" }
   ```

### B. Game embed (HTML/CSS/JS dari ZIP)
1. Extract ZIP ke `public/external-games/nama-game/` (harus ada `index.html`)
2. Tambah ke `src/lib/games.ts`:
   ```ts
   { id: "nama-game", name: "Judul", emoji: "🎮", desc: "...",
     tone: "from-mint to-sky",
     embed: "/external-games/nama-game/index.html" }
   ```
3. Detail: `public/external-games/README.md`

### C. Game embed eksternal (Scratch, itch.io)
Sama seperti B, tapi `embed` diisi URL lengkap:
```ts
embed: "https://scratch.mit.edu/projects/XXXXX/embed"
```

---

## 🖥️ Fullscreen Game
Sudah otomatis di semua game (tombol ⛶ di pojok modal).
Kode: `src/components/games/GameModal.tsx` → fungsi `toggleFullscreen`.

---

## 🏷️ Ubah Nama Brand

Cari `"U deserve to happy"` di:
- `src/components/shell/HUD.tsx` (header)
- `src/routes/__root.tsx` (meta title)
- `src/routes/index.tsx`, `playground.tsx`, `shop.tsx` (page title)

Logo: ganti `src/assets/logos/brand.png`.

---

## 🎨 Ubah Warna / Tema

**Lokasi**: `src/styles.css` (block `:root`).
Variabel: `--rose`, `--blush`, `--lavender`, `--sky`, `--mint`, `--butter`,
`--background`, `--foreground`, `--primary`, `--gradient-primary`,
`--shadow-elegant`. Format `oklch(...)`.

---

## 💌 Ubah Kata-Kata Penyemangat
**Lokasi**: `src/lib/comfortMessages.ts` — edit array.

## 📚 Ubah Kosa Kata Translate
**Lokasi**: `src/lib/vocab.ts`

## 🐾 Ubah Pet Shop
**Lokasi**: `src/lib/pets.ts` + gambar di `src/assets/pets/`

---

## 🛠️ Workflow Edit di VS Code

1. Buka folder project di VS Code.
2. Install extension rekomendasi: **ESLint**, **Prettier**, **Tailwind CSS IntelliSense**.
3. Jalanin `bun dev` di terminal terintegrasi VS Code.
4. Edit file → save → browser auto-reload.
5. Sebelum push, jalanin:
   ```bash
   bun run lint
   bun run build
   ```

---

## 📤 Push Perubahan

```bash
git add .
git commit -m "deskripsi perubahan"
git push
```
Vercel otomatis re-deploy setiap push ke branch `main`.

---

## 🆘 Troubleshooting

| Masalah | Solusi |
|---|---|
| `bun dev` error "module not found" | Jalanin `bun install` lagi |
| Vercel build gagal di `@cloudflare/vite-plugin` | Komen plugin `cloudflare()` di `vite.config.ts` |
| Game embed 404 di Vercel | Pastikan path di `embed` diawali `/external-games/...` (case-sensitive!) |
| Halaman blank pas refresh di Vercel | Vercel sudah handle SPA fallback otomatis untuk Vite |
| Mau ubah `<title>` tab browser | Edit `src/routes/__root.tsx` (bagian `head: () => ({ title: ... })`) |

---

Selamat ngoprek! 🌷

---

## 📖 Scrap Book

Scrap Book adalah item spesial di Pet Shop. Setelah dibeli (pakai heart points), tombol mengambang dengan logo 📖 muncul di pojok kanan bawah. Klik untuk buka buku kenangan dengan **animasi page-flip 3D** + **suara halaman dibalik**.

> **Sekarang setiap halaman = SATU file PNG rasio 1:1** (kotak). Kamu desain sendiri di Canva (teks, foto, kutipan semua di-bake ke gambar). Lovable cuma ngurus animasi & suara flip-nya.

### File yang relevan

| File | Fungsinya |
|------|-----------|
| `src/lib/scrapbook.ts` | **Daftar PNG halaman**. Tambah/ganti import gambar di sini. |
| `src/components/ScrapBookModal.tsx` | Komponen modal + animasi page-flip 3D + audio flip. |
| `src/components/shell/ScrapBookButton.tsx` | Tombol mengambang yang muncul setelah scrap book dibeli. |
| `src/assets/scrapbook/` | Folder taruh file PNG halaman kamu (rasio 1:1). |

### Cara nambah / ganti halaman

1. Desain halaman di Canva, ukuran **1080×1080** (atau lebih besar, asal kotak).
2. Export PNG, taruh di `src/assets/scrapbook/halaman-1.png`.
3. Buka `src/lib/scrapbook.ts`, tambahkan import & entry:
   ```ts
   import halaman1 from "@/assets/scrapbook/halaman-1.png";

   export const PAGES: ScrapPage[] = [
     { image: halaman1, alt: "Halaman 1" },
     // ...
   ];
   ```
4. Save → preview reload otomatis.

> Halaman default sekarang pakai placeholder `picsum.photos` biar animasi keliatan jalan walau kamu belum upload PNG. Hapus baris `placeholder("...")` saat sudah punya PNG sendiri.

### Ubah harga / id item

Harga ada di `src/routes/shop.tsx`:
```ts
const SCRAPBOOK_PRICE = 150;
```
ID item (`"scrapbook"`) disimpan di `ownedItems` (localStorage).

### Ubah animasi & suara flip

Di `src/components/ScrapBookModal.tsx`:
- **Durasi flip**: ubah konstanta `FLIP_MS` (default `800` ms).
- **Suara flip**: ubah `FLIP_SOUND_URL`. Default pakai CDN gratis Mixkit. Mau pakai file lokal? Taruh `.mp3` di `public/sounds/page-flip.mp3` lalu set `FLIP_SOUND_URL = "/sounds/page-flip.mp3"`.
- Volume audio diatur di baris `a.volume = 0.55`.


---

## 🎮 Game Eksternal (Embed)

Game yang ada di folder `public/external-games/` dirender via iframe dan **tidak memberi heart points** (sengaja, sesuai permintaan). Heart points hanya didapat dari game internal/native.

Cara nambah game eksternal:
1. Extract folder game ke `public/external-games/<nama-game>/` (harus ada `index.html`).
2. Daftarkan di `src/lib/games.ts` dengan field `embed`:
   ```ts
   { id: "ext-mygame", name: "Game Saya", emoji: "🎮", desc: "...",
     tone: "from-mint to-sky",
     embed: "/external-games/<nama-game>/index.html" }
   ```

Catatan: game yang butuh server Node.js (mis. Discord bot) **tidak bisa** dijalankan di iframe — hanya HTML/CSS/JS murni yang berfungsi.

> **Penting kalau file pendukung tidak punya ekstensi `.js`**: browser akan menolaknya karena MIME type-nya bukan JavaScript. Rename file jadi `.js` dan update referensi di `index.html`. Contohnya `sokoban-3d/config` sudah di-rename jadi `sokoban-3d/config.js`.

> **Game eksternal yang ada teks bahasa asing**: kamu bisa terjemahkan langsung di file `.js` di dalam folder game. Untuk Sokoban 3D, semua teks Vietnam sudah diganti ke Bahasa Indonesia (lihat `public/external-games/sokoban-3d/src/game.js` dan file `assets/levels/level*.js`).

---
