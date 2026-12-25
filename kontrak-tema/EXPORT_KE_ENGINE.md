# Cara Export Tema Jawa Sogan ke Engine LarasTamu

Paket tema ini tidak mengubah engine. Engine tetap satu, tema masuk
sebagai definisi (`theme.json` / `theme.ts`) + aset layer + CSS tema.

## Cara cepat: pakai script

Dari folder paket tema ini:

```bash
node tools/export-to-engine.mjs ../larastamu
```

Ganti `../larastamu` dengan path repo engine kamu. Script akan:

1. Menyalin 7 aset WebP ke `public/themes/jawa-sogan/`
2. Menyalin `theme.json`, `theme.ts`, `theme.css`
   ke `src/themes/jawa-sogan/`
3. Menulis ulang path aset di `theme.json` hasil salinan,
   dari `assets/webp/01_background_sogan.webp`
   menjadi `/themes/jawa-sogan/01_background_sogan.webp`
4. Mencetak potongan kode registrasi untuk ditempel manual

Hasil akhir di repo engine:

```text
larastamu/
├── public/
│   └── themes/
│       └── jawa-sogan/
│           ├── 01_background_sogan.webp
│           ├── 02_joglo_sogan.webp
│           ├── 03_gunungan_kiri_kanan.webp
│           ├── 04_frame_gebyok.webp
│           ├── 05_melati_gantung_atas.webp
│           ├── 06_bunga_merah_bawah.webp
│           └── 07_wayang_pengantin.webp
└── src/
    └── themes/
        ├── index.ts            <- registry, edit manual (langkah 2)
        └── jawa-sogan/
            ├── theme.json
            ├── theme.ts
            └── theme.css
```

## Langkah 1: export file

Jalankan script di atas, atau salin manual sesuai struktur hasil
akhir. Kalau manual, jangan lupa ubah path `assets` di
`theme.json` menjadi `/themes/jawa-sogan/<nama-file>.webp`.

## Langkah 2: daftarkan tema

Buka `src/themes/index.ts` di engine, tambahkan:

```ts
import { jawaSoganTheme } from "./jawa-sogan/theme";
import "./jawa-sogan/theme.css";

export const THEMES = {
  [jawaSoganTheme.id]: jawaSoganTheme,
  // ...tema lain yang sudah terdaftar
};
```

Contoh lengkapnya ada di `src/register.example.ts` paket ini.
Setelah terdaftar, undangan tinggal memakai `themeId: "jawa-sogan"`.

## Langkah 3: pastikan binding data

Tema ini membaca field data undangan berikut. Nama field mengikuti
`bind` di `theme.json`, sesuaikan kalau skema engine beda:

| Bind | Dipakai untuk |
| --- | --- |
| `groom.nickname`, `bride.nickname` | nama bertumpuk di cover |
| `groom.fullName`, `groom.parents` | kartu mempelai pria |
| `bride.fullName`, `bride.parents` | kartu mempelai wanita |
| `event.dateLabel` | tanggal di cover |
| `event.datetime` | countdown (ISO, contoh `2026-12-28T08:00:00+07:00`) |
| `guest.name` | kotak Kepada Yth |
| `quote.text`, `quote.source` | section quote |
| `events.akad`, `events.resepsi` | kartu acara |
| `envelope.bank/account/name` | amplop digital + salin nomor |
| `closing.text` | section penutup |

Nama tamu: di demo diambil dari `?to=Nama+Tamu`. Di engine ambil
dari data tamu (D1) atau tetap dari query, yang penting masuk ke
`guest.name`.

## Langkah 4: sambungkan RSVP

Di demo, submit RSVP masih lokal (ditandai `TODO engine` di
`src/render.js`). Di engine ganti dengan POST ke API Workers:

```js
await fetch("/api/rsvp", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({
    invitationId,
    name: f.get("name"),
    attendance: f.get("attendance"),
    message: f.get("message"),
  }),
});
```

Lalu daftar ucapan dibaca dari API yang sama. Musik, galeri, dan
countdown ditangani engine, tema tidak perlu tahu.

## Alternatif: tema disimpan di D1 + R2

Kalau engine membaca definisi tema dari database, bukan dari repo:

1. Upload 7 file WebP ke R2 dengan prefix `themes/jawa-sogan/`.
2. Simpan isi `theme.json` sebagai satu record tema, dengan path
   `assets` diarahkan ke URL R2 (atau path publik Worker).
3. `theme.css` tetap ikut build Pages, atau simpan juga sebagai
   teks di record tema kalau engine mendukung CSS per tema.

## Langkah 5: test sebelum deploy

Checklist di lebar 360px (dan 360x640):

- [ ] Nama bertumpuk di antara gunungan, tidak kena melati/joglo
- [ ] Nama panggilan panjang tetap di dalam 62% lebar kanvas
- [ ] Kotak Kepada Yth persis di atas tombol, nama tamu terbaca
      minimal 18px, nama tamu panjang tidak mendorong tombol keluar
- [ ] Tombol Buka Undangan teksnya utuh di dalam pill
- [ ] Semua section snap, RSVP bisa scroll bebas sampai ucapan
      terakhir
- [ ] Countdown jalan, salin nomor amplop jalan
- [ ] Aset termuat dari `/themes/jawa-sogan/...`, tidak ada 404

## Langkah 6: deploy

```bash
npm run build
npx wrangler pages deploy dist
```

Atau push ke repo kalau Pages sudah terhubung ke Git. Aset tema
aman di-cache lama karena nama file-nya tetap; kalau layer diganti,
naikkan `version` di `theme.json` dan ganti nama file atau tambah
query versi supaya cache tidak basi.
