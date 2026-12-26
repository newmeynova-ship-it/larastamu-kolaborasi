# Protokol Import Tema LarasTamu

Berlaku untuk semua tema, semua AI, dan semua engine renderer.
Tujuan: tema yang sudah dikunci tampil identik setelah import.
Adaptasi diam-diam adalah kegagalan import, bukan inisiatif.

## Prinsip

1. **Paket tema adalah sumber kebenaran desain.** Brief terkunci,
   `theme.json`, `layout.spec.json`, `src/theme.css`, dan golden
   screenshot mengalahkan kebiasaan renderer engine.
2. **Fail closed.** Jika engine tidak mendukung kontrak tema, import
   berhenti dan dilaporkan sebagai blocker. Dilarang fallback ke
   renderer generik, komponen mirip, separator lain, font lain,
   susunan lain, atau tombol tambahan.
3. **Tidak ada elemen di JSON, tidak ada elemen di layar.** Judul,
   label, ikon, tombol, dan teks yang tidak didefinisikan tema
   tidak boleh ditambahkan engine atau AI.
4. **Build sukses bukan bukti selesai.** Selesai berarti validator,
   pemeriksaan DOM, dan perbandingan screenshot lulus.

## Syarat paket tema

Paket tema yang boleh diimpor wajib berisi:

- `BRIEF.md` dengan status terkunci dan tanggal persetujuan owner
- `theme.json`: id, tier, harga, palet, font, opsi, section, element,
  `renderMode`, `layoutVersion`, `requiredCapabilities`,
  `forbiddenElements`
- `layout.spec.json`: posisi cover dan susunan elemen **semua**
  section, termasuk style token tiap teks, aset separator, daftar
  tombol, lebar kartu, dan aturan scroll
- `src/theme.css`: gaya persis tema dengan class berprefix tema
- `assets/` + `assets.manifest.json` berisi ukuran dan sha256
- `demo-data.json`: data tetap untuk verifikasi
- `tests/golden/`: screenshot acuan per section dan per varian opsi
- `tests/ACCEPTANCE_CHECKLIST.md` dan tes DOM otomatis
- `theme.lock.json`: hash file kunci paket
- `README_IMPORT.md` dan `ENGINE_CONTRACT.md`

Paket yang layout-nya hanya detail sebagian section belum boleh
dikunci. Section bertipe umum seperti `quote` atau `mempelai`
wajib diuraikan menjadi elemen eksplisit di layout spec.

## Capability dan render mode

- Tema menyatakan `requiredCapabilities`, contoh:
  `layered-ornaments`, `svg-separator`, `event-rows`,
  `snap-section`, `free-scroll-rsvp`, `cover-stage-9-16`.
- Validator import memeriksa kemampuan engine. Satu saja tidak
  didukung, import gagal sebelum kode diubah.
- `renderMode: "theme-css"` berarti renderer memakai CSS dan DOM
  kontrak paket apa adanya.
- `renderMode: "layout-spec"` hanya boleh dipakai jika interpreter
  layout sudah lulus tes visual pada minimal tiga tema berbeda
  karakter. Sebelum itu, tema terkunci memakai renderer khusus.
- Elemen tidak dikenal membuat build gagal. Dilarang melewati,
  menyembunyikan, atau mengganti elemen.

## Alur import wajib

1. Baca `README_IMPORT.md`, `BRIEF.md`, `ENGINE_CONTRACT.md`.
2. Jalankan validator paket. Gagal berarti berhenti.
3. Periksa capability engine terhadap `requiredCapabilities`.
4. Tulis rencana import dan daftar penyimpangan yang diperkirakan.
   Daftar tidak kosong wajib persetujuan owner sebelum coding.
5. Import aset, CSS, dan definisi tanpa mengubah isi file kunci.
   Salinan di engine harus sama hash-nya dengan paket.
6. Render DOM persis kontrak. Data demo dari `demo-data.json`.
7. Jalankan tes DOM dan ambil screenshot 360, 390, dan 430px
   untuk semua section dan varian opsi.
8. Bandingkan dengan golden. Laporkan file yang diubah, hasil tes,
   screenshot, dan daftar penyimpangan akhir.

## Status tema

`draft` lalu `imported` lalu `verified` lalu `published`.

- `imported`: kode masuk, belum terbukti identik. Tidak boleh
  dijual dan tidak boleh jadi demo publik.
- `verified`: validator, tes DOM, dan screenshot lulus, owner
  menyetujui hasil visual.
- `published`: boleh tampil di katalog dan demo publik.

## Larangan keras

- Mengganti separator, font peran, palet, atau susunan section
- Menambah judul, label, tombol, atau teks bawaan engine
- Menggabung atau memecah kartu di luar layout spec
- Memakai data demo engine untuk verifikasi tema
- Mengedit manual salinan aset atau CSS tema di engine
- Menyatakan selesai hanya karena halaman berhasil dibuka

## Jika blocker

Laporkan dengan format: kontrak yang tidak didukung, file paket
yang mensyaratkannya, kemampuan engine yang kurang, dan opsi
perbaikan engine. Jangan menawarkan desain pengganti kecuali
owner memintanya.
