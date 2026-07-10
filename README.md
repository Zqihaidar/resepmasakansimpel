# Resep Keluarga (Versi HTML Statis)

Versi ini murni HTML, CSS, dan JavaScript biasa (tanpa framework, tanpa build process). Terhubung langsung ke Supabase lewat CDN. Cocok kalau kamu mau yang paling simpel untuk dipahami dan di-deploy.

## Struktur File

```
resep-keluarga-html/
├── index.html          # Halaman utama, daftar resep
├── add.html             # Form tambah resep
├── detail.html           # Detail resep (?id=xxx)
├── edit.html             # Form edit resep (?id=xxx)
├── style.css             # Styling untuk semua halaman
├── config.js              # Konfigurasi koneksi Supabase
└── supabase-schema.sql    # Skema database
```

## Langkah Setup

### 1. Buat Project Supabase

1. Buka https://supabase.com, buat akun (gratis), lalu klik "New Project".
2. Buka menu **SQL Editor**, copy seluruh isi `supabase-schema.sql`, paste, klik **Run**. Query ini otomatis membuat tabel `recipes` **dan** bucket Storage `recipe-images` (untuk upload foto) beserta izin aksesnya.
3. Buka **Project Settings > API**, catat `Project URL` dan `anon public key`.
4. (Opsional) Cek di menu **Storage**, pastikan bucket `recipe-images` sudah muncul dan berstatus **Public**.

### 2. Isi Konfigurasi

Buka file `config.js`, ganti dua baris ini dengan nilai dari Supabase kamu:

```javascript
const SUPABASE_URL = "https://xxxxxxxxxxxx.supabase.co";
const SUPABASE_ANON_KEY = "isi_dengan_anon_key_kamu";
```

### 3. Coba di Lokal

Karena ini file statis, kamu bisa langsung buka `index.html` di browser. Tapi supaya path dan fetch berjalan normal, lebih aman jalankan lewat server lokal sederhana:

```bash
npx serve .
```

Lalu buka link yang muncul di terminal.

### 4. Deploy ke Vercel

1. Push folder ini ke repository GitHub.
2. Buka https://vercel.com, klik **Add New Project**, pilih repository tersebut.
3. Karena ini static site, kamu tidak perlu setting Build Command atau Environment Variable apa pun (URL dan key Supabase sudah ditulis langsung di `config.js`).
4. Klik **Deploy**. Selesai, kamu dapat link seperti `resep-keluarga.vercel.app`.

## Sudah Punya Project Supabase Sebelumnya?

Kalau kamu sudah pernah menjalankan `supabase-schema.sql` versi lama (sebelum ada fitur upload gambar), tabel `recipes` sudah ada dan tidak perlu diulang. Kamu cukup jalankan bagian **Storage** di bagian bawah `supabase-schema.sql` (mulai dari `insert into storage.buckets ...` sampai akhir file) di **SQL Editor** supaya bucket `recipe-images` dan izin aksesnya terbuat.

## Catatan Penting

Karena `SUPABASE_URL` dan `SUPABASE_ANON_KEY` ditulis langsung di `config.js` (bukan environment variable server), nilai ini akan terlihat oleh siapa saja yang membuka source code halaman web. Ini wajar untuk anon key Supabase (memang didesain untuk dipakai di sisi browser), asalkan kamu sudah mengaktifkan Row Level Security seperti di `supabase-schema.sql`. Jangan pernah menaruh `service_role key` di sini, karena itu key rahasia yang punya akses penuh.

## Perbedaan dengan Versi Next.js

| | Versi HTML | Versi Next.js |
|---|---|---|
| Build process | Tidak perlu | Perlu (`npm run build`) |
| Cara deploy | Static site langsung | Vercel build otomatis |
| Environment variable | Ditulis di `config.js` | Diset di dashboard Vercel |
| Cocok untuk | Setup cepat, belajar dasar | Project yang mau dikembangkan lebih jauh |

Keduanya terhubung ke tabel Supabase yang sama persis, jadi kamu bisa pilih salah satu sesuai kebutuhan.
