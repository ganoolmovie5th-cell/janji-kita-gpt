# JanjiKita

Undangan pernikahan Rp99.000 per dokumen. Pilih salah satu dari sepuluh tema, masukkan nama pasangan, jadwal WIB/WITA/WIT dan lokasi. Isi slug 3–60 karakter (huruf kecil, angka dan tanda hubung). Masuk untuk menambahkan foto dan MP3. Simpan perubahan setelah unggah atau setelah menggunakan saran AI.

Setelah pembayaran disetujui, buka Dashboard → Edit / Bagikan. Masukkan nama tamu dan bagikan melalui WhatsApp. Alamat berbentuk `/u/slug?to=Nama`. Siapa pun dengan tautan dapat membaca informasi undangan termasuk rekening amplop. Nama tamu merupakan personalisasi, bukan autentikasi. Perubahan slug memutus tautan lama.

Ucapan tampil publik (80 terbaru). Status hadir hanya tersedia pada dashboard pemilik. Rekap menghitung respons, bukan orang unik. Musik diputar melalui kontrol audio. Menghapus referensi di editor tidak menghapus objek media dari Storage.

## Menjalankan proyek

Gunakan Node.js 24.6+ dan npm. Aplikasi memakai Next.js App Router, TypeScript, Tailwind CSS, Input yang diadaptasi dari shadcn/ui, Supabase, dan OpenAI Responses API.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Ikuti [DEPLOYMENT.md](DEPLOYMENT.md) untuk konfigurasi. Tanpa Supabase hanya halaman awal dan editor lokal yang bisa digunakan. Tidak ada transaksi atau akun contoh. Data belum tersimpan hingga Simpan berhasil.

## Pengujian

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

Tes memakai Node test runner. Pemeriksaan akses API menyimulasikan respons Supabase secara terisolasi. Pengujian staging tetap diperlukan untuk SQL, Storage, verifikasi email dan pembayaran.

## Struktur

- `app/page.tsx` mengelola editor, akun, dashboard dan checkout.
- `app/core.ts` menyimpan aturan validasi serta harga voucher.
- `app/api/route.ts` memeriksa token dan akses, memproses unggahan, pembayaran dan permintaan AI.
- `supabase/migrations` berisi tabel, indeks, fungsi, RLS dan bucket.
