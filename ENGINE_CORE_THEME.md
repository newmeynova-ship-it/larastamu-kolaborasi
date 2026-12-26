# Engine Core Theme LarasTamu — Acuan Wajib AI Pembuat Tema

Dokumen ini menjelaskan persis cara engine LarasTamu me-render tema,
supaya tema yang dibuat AI lain pas sejak awal dan Muse tinggal
mengimport tanpa menerjemahkan atau mengarang. Baca bersama
`THEME_IMPORT_PROTOCOL.md` dan dokumen kolaborasi versi terbaru.

Ada dua jalur tema. Pilih satu sejak brief, jangan dicampur:

- **Jalur A — Tema Engine (disarankan, import tinggal pasang):**
  tema ditulis dalam skema engine di dokumen ini. Renderer generik
  engine yang menggambar. Desain harus hidup di dalam batas elemen
  dan perilaku di bawah; jangan menjanjikan visual di luar itu.
- **Jalur B — Tema theme-css (renderer khusus):** paket membawa
  `src/theme.css` + kontrak DOM sendiri. Muse membangun renderer
  khusus per tema. Lebih lama, dan hasil akhir tetap harus lulus
  verifikasi visual owner sebelum published.

## Skema definisi tema (Jalur A)

Satu file JSON, struktur persis ini. Field di luar struktur ini
diabaikan engine, jadi jangan menitipkan keputusan desain di field
karangan.

```json
{
  "schemaVersion": 1,
  "engine": { "minVersion": "1.0.0" },
  "theme": {
    "id": "slug-tema", "slug": "slug-tema", "name": "Nama Tema",
    "family": "Modern Floral", "adat": "Bukan Adat",
    "tierMin": "Regular",
    "photoModes": ["with-photo", "without-photo"],
    "photoSupport": "Dengan & Tanpa",
    "dominantColors": ["#FAF6EE", "#7D9070", "#C2A15C"]
  },
  "tokens": {
    "colors": {
      "background": "#FAF6EE", "surface": "#FFFFFF",
      "primary": "#66785C", "accent": "#C2A15C",
      "text": "#2E2A24", "muted": "#57503F"
    },
    "fonts": {
      "display": "'Playfair Display', Georgia, serif",
      "body": "'Jost', sans-serif",
      "script": "'Pinyon Script', cursive"
    }
  },
  "assets": [
    { "assetId": "bg", "key": "https://larastamu.my.id/themes/slug-tema/01_background.webp",
      "category": "ornament", "mimeType": "image/webp" }
  ],
  "sections": []
}
```

Aturan token:

- `colors.background` latar semua section, `surface` latar kartu
  bawaan, `primary` warna tombol, `accent` garis/ornamen/judul,
  `text` teks utama, `muted` teks sekunder. Token warna tambahan
  boleh, dirujuk lewat `style.colorToken`.
- `fonts.display` dipakai judul section, nama mempelai, angka
  countdown, tanggal acara. `fonts.body` teks isi dan quote.
  `fonts.script` hanya untuk elemen teks dengan `style.font:
  "script"` (nama cover, penutup). **Jangan jadikan font script
  sebagai display**, seluruh isi akan ikut script.
- Font harus Google Fonts yang sudah dimuat engine: Playfair
  Display, Jost, Plus Jakarta Sans, Cormorant Garamond, Fraunces,
  Pinyon Script. Font lain wajib dinyatakan sebagai kebutuhan
  engine baru di brief, bukan diasumsikan ada.

## Section

Urutan baku: `cover`, `opening`, `couple`, `event`, `gallery`,
`envelope`, `rsvp`, `wishes`, `closing`. Id section menentukan
perilaku engine, jangan mengarang id baru untuk section baku.

- `cover`: `layout: "canvas"`, kanvas desain lebar **390**,
  `height` bebas (820 lazim, 693 untuk rasio 9/16). Elemen
  diposisikan absolut dengan `frame {x, y, width, height, zIndex}`
  dalam satuan kanvas 390, diskalakan otomatis ke lebar HP.
- Section lain: `layout: "flow"`, elemen bertumpuk vertikal
  rata tengah, jarak antar elemen tetap dari engine.
- **Engine menambahkan judul section otomatis** di section flow:
  opening "Assalamu'alaikum Warahmatullahi Wabarakatuh", couple
  "Mempelai", event "Save the Date", gallery "Galeri", envelope
  "Tanda Kasih", rsvp "Konfirmasi Kehadiran", wishes "Ucapan &
  Doa", closing "Penutup", dengan font display warna accent/primary
  dan garis kecil di bawahnya. Desain tema harus menerima judul
  ini, atau tema masuk Jalur B. Jangan menggambar judul sendiri
  di aset.
- Latar berlayer section flow: `section.props.backgroundAssets`
  berisi daftar `{assetId, opacity, widthPercent, anchor}`.
  Tanpa widthPercent aset memenuhi section; dengan widthPercent
  aset menempel sudut (`top-left`/`bottom-right`). Bila ada latar
  berlayer, isi section dibungkus kartu dengan
  `section.props.cardBackground` dan `cardBorder`.

## Elemen yang dikenal engine

Hanya tipe ini. Tipe lain diabaikan/diganti ornamen generik,
jadi dilarang dipakai di Jalur A:

- `text`: isi `content.text`, boleh memakai placeholder
  `{{couple.bride.name}}`, `{{couple.groom.name}}`,
  `{{guest.name}}`, `{{event.dateText}}`. `style`: `font`
  (display/body/script), `size` (px kanvas), `colorToken`,
  `letterSpacing`, `background` (pill). Rata tengah, baris baru
  dengan `\n`. Khusus inisial segel: `props.initials: true`
  menghasilkan "R & N" dinamis wanita dulu.
- `ornament`: gambar aset `assetId` memenuhi frame-nya,
  `props.fit` cover/contain, `props.animation` nama animasi.
- `photo`: foto mempelai customer; `props.shape: "arch"` bentuk
  lengkung ring accent. Di cover wajib frame; di flow tampil
  arch maks 280px. Tanpa foto tampil placeholder inisial.
- `divider`: ornamen garis tengah; `props.variant` yang tersedia:
  `star`, `lotus`, `diamond`, `arch`, `corner`, `mosque`.
  Varian lain tidak ada, jangan diasumsikan.
- `button`: tombol Buka Undangan, warna primary, teks putih,
  ikon amplop bawaan. Hanya di cover.
- `quote`: quote customer, font body italic, sumber di bawahnya
  huruf kapital accent. Teks quote dari data customer, bukan tema.
- `personCard`: kartu satu mempelai; `props.person` bride/groom.
  Isi bawaan: lingkaran inisial, label Mempelai Wanita/Pria,
  nama lengkap font display, orang tua. `props.hideInitial: true`
  menghilangkan lingkaran dan label. Susunan di dalam kartu tidak
  bisa diubah tema.
- `countdown`: empat kotak Hari/Jam/Menit/Detik live, angka font
  display warna primary, latar surface.
- `eventCard`: satu kartu acara gabungan: label Waktu & Tempat,
  tanggal font display, jam, garis, venue, alamat, **peta Google Maps tertanam (semua tier)**, tombol Lihat
  Lokasi + Simpan ke Kalender + Unduh .ics. Engine hanya punya
  **satu** acara (akad/resepsi tidak terpisah) dan tombol .ics
  selalu ada. Tema yang butuh dua kartu acara terpisah atau tanpa
  .ics masuk Jalur B.
- `gallery`: grid foto customer. `envelope`: amplop digital gaya **kartu kredit** satu rekening + tombol salin nomor (semua tier). `rsvpForm`: form RSVP engine. `wishesList`:
  daftar ucapan engine. Gaya internal keempatnya bawaan engine,
  tema hanya mengatur token warna/font.

Binding data yang dikenal hanya: couple.bride/groom
name/fullName/parents, couple.displayNameStacked, guest.name,
event.dateText/timeText/venue/venueAddress/countdownDate,
quote.text/source. Data di luar itu tidak tersedia untuk tema.

Animasi elemen: `props.animation` memakai pustaka animasi engine.
Semua nama ini tersedia dan boleh dipakai tema sesuai tier-nya:

- Masuk (sekali): `fade`, `fade-up`, `fade-down`, `fade-left`,
  `fade-right`, `rise`, `settle`, `settle-right`, `zoom-in`,
  `zoom-out`, `blur-in`, `flip-in`, `rotate-in`, `bounce-soft`.
- Hidup (berulang): `pulse`, `sway`, `swing`, `float`, `drift`,
  `spin-slow`, `shimmer`, `slow-zoom`, `kenburns`.
- `props.delayMs` menunda mulai animasi elemen.

Pembagian tier: Regular hanya animasi masuk dasar (`fade`,
`fade-up`, `fade-down`, `fade-left`, `fade-right`, `zoom-in`)
+ `pulse` tombol. Premium membuka semua animasi masuk + hidup
ringan (`sway`, `swing`, `float`, `drift`, `shimmer`, `slow-zoom`).
Signature membuka semuanya termasuk `spin-slow` dan `kenburns`.
Semua animasi menghormati `prefers-reduced-motion`.

## Aset

- Layer ornamen WebP transparan kanvas 1080x1920, total paket di
  bawah ±4 MB, tiap layer di bawah ±700 KB.
- Aset dihosting di `https://larastamu.my.id/themes/<slug>/`,
  `key` di definisi memakai URL itu persis.
- Bunga/ornamen sudut dirender diskalakan dari frame-nya; gambar
  sudut harus sudah menempel di sudut kanvas asetnya.
- Preview katalog: `preview_cover.jpg` di folder tema yang sama.

## Yang engine TIDAK bisa (jangan dijanjikan di Jalur A)

Snap per section, RSVP scroll bebas/internal, dua kartu acara
terpisah, baris acara berikon hairline, separator SVG khusus di
luar varian divider, sakelar segel/foto cover, toggle model foto
selain with/without-photo, judul section custom, susunan dalam
kartu custom, font di luar daftar, animasi di luar daftar.
Kebutuhan seperti itu berarti Jalur B sejak brief.

## Paket kiriman AI pembuat tema (Jalur A)

1. `BRIEF.md` terkunci + tanggal persetujuan owner.
2. `theme-definition.json` persis skema di atas, siap import.
3. `assets/` WebP sesuai daftar assets di definisi +
   `preview_cover.jpg`.
4. `demo-data.json` untuk verifikasi.
5. Golden screenshot cover + isi dari render definisi itu sendiri,
   bukan dari mockup terpisah.

Muse mengimport apa adanya: salin aset, daftarkan definisi,
verifikasi, status imported sampai owner menyetujui visual,
baru published.


## Add-on dan sakelar fitur (feature flags)

Fitur tambahan di luar tier dijual sebagai add-on dan **wajib punya
sakelar on/off per undangan** di dashboard. Engine membaca flag dari
data undangan, bukan dari tema: tema tidak boleh menghidupkan fitur
yang flag-nya mati, dan tidak boleh menyembunyikan fitur yang
flag-nya menyala dan sudah dibayar.

Daftar add-on resmi: `qrCheckin`, `waReminder`, `loveStory`,
`liveStreaming`, `twibbon`, `openingVideo`, `customMusic`,
`customDomain`, `extraGallery`. Bentuk data:

```json
"addons": {
  "qrCheckin": { "enabled": true, "purchasedAt": "2026-12-26" },
  "loveStory": { "enabled": false }
}
```

Aturan:

- `enabled: false` atau add-on tidak ada berarti elemen fitur itu
  tidak dirender sama sekali, bukan dirender lalu disembunyikan.
- Sakelar di dashboard hanya bisa menyalakan add-on yang sudah
  dibeli; mematikan selalu boleh.
- Tema Jalur A menyatakan dukungan add-on lewat section/element
  opsional; tema yang tidak mendukung add-on tertentu wajib
  menyatakannya di brief, dan dashboard memperingatkan customer
  sebelum membeli.
- Harga add-on ditetapkan owner terpisah dari harga tier.
