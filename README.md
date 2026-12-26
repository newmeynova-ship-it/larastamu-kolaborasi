# Laras Tamu — Rekap & Paket Kolaborasi Antar-AI

Dokumen hidup. Setiap ada perubahan penting di proyek, Muse memperbarui dokumen ini dan menaikkan nomor versinya. AI lain (Meta AI, Claude, ChatGPT, Gemini) membaca dokumen ini sebagai satu-satunya acuan bersama sebelum memberi saran, membuat tema, atau menulis kode untuk Laras Tamu.

Versi dokumen: 14 — 26 Desember 2026, 10.20 WIB. Rumah dokumen ini: repo GitHub publik `newmeynova-ship-it/larastamu-kolaborasi`. AI lain membaca versi terbaru dari repo itu sebelum bekerja dan menyebut versi yang dibacanya. Isi repo hanya dokumen acuan + contoh kontrak tema, bukan kode engine, bukan rahasia.
Pemilik proyek: MASMERD (owner). Keputusan akhir selalu milik owner bersama Muse. AI lain adalah kontributor: boleh berkreasi visual dan mengusulkan, tidak mengubah keputusan terkunci tanpa persetujuan owner.

---

## 1. Rekap keadaan saat ini (25 Des 2026)

### Yang sudah tayang
- **larastamu.my.id** — landing page + katalog tema + harga (publik).
- **dash.larastamu.my.id** — login + dashboard (customer, reseller, owner/admin, Theme Studio).
- **api.larastamu.my.id** — API Workers (Hono), health: database ok, storage ok.
- Domain `larastamu.my.id` milik owner (DomainMurah, aktif s.d. 24 Des 2027), Cloudflare zone aktif plan Free, nameserver Cloudflare.
- Database D1 produksi `larastamu-db-prod`. Storage media Backblaze B2 bucket privat `larastamu-media` (endpoint s3.us-east-005.backblazeb2.com), adapter S3 SigV4 di Worker. R2 tidak dipakai karena aktivasi mewajibkan metode pembayaran dan owner tidak punya kartu/saldo. Jangan pernah memakai kartu orang lain di akun owner.
- Akun owner sudah dibuat (display name MASMERD), bootstrap sudah dimatikan dan secret-nya dihapus. Password hanya lewat kartu login aman, tidak pernah lewat chat.
- Smoke test produksi terakhir 12/12 PASS.

### UI (hasil revisi 25 Des 2026)
- Gaya: aplikasi mobile modern bersih — latar putih, kartu abu sangat muda radius 16–20px, tombol pill, chip status pastel, navigasi bawah ikon+label (maks 5 item, Admin/Studio masuk "Lainnya"), target sentuh min 44px, mobile-first.
- Aksen utama hijau emerald `#00b578` (teks kecil hijau memakai `#008f63` untuk kontras). Sage/emas hanya aksen sekunder.
- Dashboard: panel sekunder dilipat (`<details>`), strip angka ringkas, banner status bisa ditutup, pratinjau ponsel hanya tampil bila undangan dipilih.
- UI terpisah dari core: revisi tampilan tidak menyentuh API/database/aturan bisnis, deploy ulang hitungan menit, setiap perubahan lewat branch + commit sehingga bisa mundur.

### Tema
- 5 tema lama (Sakinah, Jawa Keraton, Minang Gadang, Floral Romantic, Modern Minimal) dinilai owner jelek, sudah **diarsipkan** dari katalog (definisi tetap tersimpan, bisa dihidupkan lagi).
- Katalog saat ini tepat **1 tema: Jawa Sogan (Premium)**. Tema Regular Sage Envelope sempat diimport 26 Des 2026 lalu **dihapus owner di hari yang sama** karena hasil import tidak sesuai paketnya; lubang tema Regular terbuka lagi. Aturan owner: paket import dipasang persis sesuai paket, tanpa asumsi Muse, demo di `larastamu.my.id/demo/jawa-sogan`, tombol "Lihat Contoh" di kartu katalog.
- Jawa Sogan berasal dari paket Meta AI: 7 layer WebP transparan kanvas 1080×1920 (background sogan, joglo, gunungan kiri-kanan, frame gebyok, melati gantung, bunga merah bawah, wayang pengantin). Sudah diterjemahkan ke skema engine, v2: nama cover di sepertiga atas di antara gunungan, animasi layer (melati sway, gunungan settle, joglo fade-up, bunga rise, background slow-zoom, tombol pulse), section isi berlayer dengan kartu semi transparan.
- Mode demo realistis: 6 ucapan dummy, RSVP demo bisa diisi/dikirim (sukses + ucapan muncul, berlabel mode demo, tidak tersimpan), amplop contoh dengan tombol salin, galeri contoh. Dummy hanya di mode demo.
- **Tombol floating bagikan WhatsApp dihapus permanen** (keputusan owner). Tombol musik floating tetap bila ada musik.

### Harga & aturan bisnis terkunci
- Regular **Rp55.000**, Premium **Rp99.000**, Signature **Rp149.000** (keputusan owner 25 Des 2026, harga mulai 55 ribu). Masa aktif Regular 6 bulan, Premium 12 bulan, Signature 12 bulan, perpanjangan Rp29.000 per 6 bulan.
- Komisi reseller **30%**. DP minimum **50%**. Pembayaran manual, dikonfirmasi owner/admin.
- Pembayaran manual ke BCA 0971683499, OVO 082220176222, GoPay 082282480122, ShopeePay 082220176222, semua a/n Meyrda Rinaldi. Konfirmasi bukti transfer ke WhatsApp Business admin 085883280311. Info ini terpasang di tab Order dashboard dengan tombol salin. Draft boleh diedit sebelum bayar; publish terbuka setelah DP/lunas terverifikasi.
- Gerbang publish menurut tier: draft boleh dipratinjau dengan peringatan tier, publish diblokir bila tema di atas tier order, owner bisa override.
- Bismillah di undangan adalah pilihan customer, bawaan menyala, bisa dimatikan.

### Berikutnya (belum dikerjakan)
1. Uji alur bisnis end-to-end di produksi: customer uji daftar, order, konfirmasi pembayaran, edit undangan, upload foto asli ke B2, publish, link publik + link tamu pribadi, RSVP/ucapan masuk dashboard, pratinjau tautan WhatsApp (Open Graph), arsipkan undangan uji.
2. Backup remote pertama (`wrangler d1 export`), lalu backup berkala + uji restore sebelum order customer pertama.
3. Owner memverifikasi nama registrant di DomainMurah dan menyimpan kode EPP sendiri (tidak lewat chat).
4. Tema berikutnya per tier (lihat aturan visual di bawah) dan isi tayang awal. Landing baru gaya Claude v4 (disetujui owner) tayang 25 Des 2026: hero, kepercayaan, katalog asli, 5 langkah, fitur, paket + tabel, tanya jawab. Mode Coba terkunci owner: bukan Gratis, tanpa gratis 14 hari; draft/edit/pratinjau bebas, tamu coba maksimal 10, publish dan tamu tanpa batas setelah DP terverifikasi. Jenis acara lain disiapkan struktur, belum diolah. Brief UI login + dashboard gaya sama sudah dikirim ke Claude, menunggu pratinjau.
5. Backlog usulan Gemini: Simpan ke Kalender (Google Calendar + unduh .ics di kartu acara undangan) dan Ekspor CSV tamu/RSVP/ucapan dari panel Tamu dashboard **sudah tayang 25 Des 2026 sore**; restore drill backup remote pertama juga lulus hari yang sama (file SQL dipulihkan ke SQLite lokal, semua tabel terbaca). Berikutnya: Moderasi Ucapan di dashboard (perlu migrasi kolom status ucapan, persetujuan owner), lalu penegakan batas galeri per tier. Kuota Antigravity CLI habis 25 Des sore, reset sekitar 30 Des; pekerjaan kode sementara dikerjakan Muse langsung.

---

## 2. Arsitektur yang tidak boleh dilanggar

- **Satu engine, tema hanya kulit.** Tema = definisi (sections + elements + tokens + assets) + aset layer. Tema tidak membawa logika bisnis, tidak mengubah engine, tidak membaca database langsung.
- Stack: React Vite TypeScript (web, Cloudflare Pages), Workers Hono (API), D1 (database), Backblaze B2 (media). Sisi tamu ringan, mobile-first.
- Definisi tema tersimpan di D1 (`themes` + `theme_versions.definition_json`, checksum SHA-256). Versi tema baru = baris `theme_versions` baru, bukan menimpa versi lama. Undangan customer menunjuk versi tema yang terkunci saat publish.
- RSVP, ucapan, amplop, countdown, musik, galeri ditangani engine/API. Tema hanya menyediakan tempat dan gaya.
- Nama tamu berasal dari token link pribadi engine, **bukan** `?to=Nama`. Daftar tamu utuh tidak pernah di file publik; nomor WA tamu hanya di dashboard. Ucapan publik hanya nama + isi doa; status hadir/pax hanya untuk dashboard/laporan pemesan.
- Open Graph per undangan untuk pratinjau WhatsApp adalah fitur inti jualan (tamu enggan membuka tautan adalah momok utama).
- Rahasia (password, API key, token, kode EPP) tidak pernah lewat chat, tidak pernah dibagikan ke AI lain atau rekan kerja.
- Laras Tamu adalah proyek terpisah dari platform undangan lain milik owner. Jangan mencampur status/keputusan antarproyek.

### Cara kerja tim
- Owner memberi arah dan keputusan; Muse memikul pembangunan, verifikasi, deploy. Owner tidak mengedit kode/menjalankan perintah; semua dari HP.
- Brief dulu, baru eksekusi. Masukan AI lain disaring terhadap keputusan terkunci; yang bertabrakan ditolak dengan alasan, yang lolos diparkir sebagai usulan belum diputuskan.
- Antigravity CLI adalah executor terawasi (spec sempit, branch per tugas, tanpa deploy, commit/merge hanya atas izin owner, model hemat kuota). Spesifikasi, review, verifikasi, merge tidak dilepas ke executor.
- Data harus nyata dan berlabel (resmi/estimasi/skenario). Jangan mengarang angka, harga, atau ketersediaan.

---

## 3. Kontrak paket tema (agar tema dari AI mana pun langsung klop)

AI pembuat tema mengirim **satu ZIP** dengan struktur persis seperti paket Jawa Sogan yang terbukti klop:

```
<nama-tema>/
  README.md               — ringkasan tema, daftar layer, aturan yang dikunci
  EXPORT_KE_ENGINE.md     — panduan pasang langkah demi langkah
  theme.json              — definisi tema (format di bawah)
  preview_cover.png       — contoh hasil cover (wajib, untuk penilaian owner)
  assets/webp/            — layer transparan, kanvas sama semua
    01_background_*.webp
    02_*.webp
    ...
  src/theme.css           — gaya tema + animasi (referensi)
  src/render.js           — renderer contoh standalone (referensi)
  index.html              — demo standalone
```

### Aturan aset
- Semua layer **kanvas sama 1080×1920** (9:16), transparan kecuali background, tinggal tumpuk `position:absolute; inset:0` tanpa reposisi.
- Format WebP, total paket diusahakan di bawah ±4 MB, tiap layer di bawah ±700 KB. Nama file berurutan nomor urutan tumpuk.
- Aset harus orisinal/bebas dipakai jualan. **Dilarang** mengambil ornamen/aset dari undangan brand lain. Referensi hanya sumber gaya, bukan jiplakan.
- Sediakan layer untuk: background, ornamen utama cover, ornamen atas (gantung), ornamen bawah, frame halaman isi, dan elemen pendamping section (mis. wayang/ilustrasi). Tema tanpa foto dan dengan foto dua-duanya harus tetap bagus.

### Aturan definisi (theme.json)
- Berisi: `id`, `name`, `category`, `version`, `canvas`, `palette` (hex), `fonts` (display/body/script dari Google Fonts), `assets` (peta peran → path), `cover` (layout + elements berurutan z + animation per layer), `sections` (quote, mempelai, saveTheDate/countdown, acara, rsvp scroll bebas, amplop, penutup), `safeFrame` (aturan posisi teks).
- Binding data memakai nama ini (engine memetakan ke field undangan): `groom.nickname`, `bride.nickname`, `groom.fullName`, `groom.parents`, `bride.fullName`, `bride.parents`, `event.dateLabel`, `event.datetime`, `guest.name`, `quote.text`, `quote.source`, `events.akad`, `events.resepsi`, `envelope.bank/account/name`, `closing.text`.
- Animasi layer memakai nama yang didukung engine: `sway`, `settle`, `fade-up`, `rise`, `slow-zoom`, `pulse`. Animasi baru boleh diusulkan, sebutkan di README, engine yang memutuskan menambahkannya.
- Safe frame wajib dinyatakan eksplisit, contoh Jawa Sogan: nama bertumpuk vertikal di antara ornamen kiri-kanan, lebar maks 62% kanvas, tidak menyentuh ornamen atas/atap; kotak "Kepada Yth" transparan border aksen radius 24px persis di atas tombol Buka Undangan, nama tamu min 18px; tombol pill animasi pulse.
- Section isi harus dirancang berlayer (background + ornamen atas/bawah + kartu semi transparan), bukan warna polos. Teks krem/terang di atas gelap atau sebaliknya, kontras terbaca di HP murah di luar ruangan.
- RSVP di demo paket boleh lokal, tapi tandai `TODO engine`. Di engine RSVP selalu POST ke API Laras Tamu.

### Yang dilakukan Muse saat memasang paket
Menerjemahkan definisi ke skema engine (canvas 390 lebar, frame elemen, binding engine), menghosting aset di domain Laras Tamu, membuat migrasi tema versi baru, deploy, smoke test, lalu owner menilai demo. Pembuat tema tidak perlu tahu skema internal engine, cukup kontrak di atas.

---

## 4. Aturan visual dan fitur per tier

Status bagian ini: harga, tamu pribadi tanpa batas, pembatasan fitur pola pasar, dan masa aktif adalah keputusan owner 25 Des 2026 dan terkunci. Rincian kekayaan visual per tier adalah usulan Muse yang mengikuti pola pasar; owner boleh mengubahnya kapan pun, dan perubahan itu menaikkan versi dokumen.

Prinsip: tier membedakan **kekayaan visual dan gerak**, bukan fitur dasar. Semua tier tetap rapi, cepat, dan terbaca. Tidak ada tier yang sengaja dibuat jelek.

### Regular — Rp55.000
- 1 keluarga gaya, varian tanpa foto dan dengan foto sederhana.
- Layer terbatas: background + ornamen sudut/atas-bawah (3–5 layer), tanpa ilustrasi adegan besar.
- Animasi dasar: fade-up section, pulse tombol. Tanpa sway/settle/parallax.
- Font display + body standar. Palet 3 warna.
- Section standar lengkap (quote, mempelai, acara, countdown, galeri, amplop, RSVP, ucapan, penutup).

### Premium — Rp99.000
- Layer kaya seperti Jawa Sogan: 6–8 layer transparan sekanvas, ornamen utama khas (gunungan, gebyok, dll.), frame halaman isi, elemen pendamping section.
- Animasi layer penuh: sway, settle, fade-up, rise, slow-zoom, pulse, teks cover masuk berurutan.
- Varian dengan foto dan tanpa foto sama-sama dirancang, bukan tempelan.
- Palet + aksen logam (emas/perak) terkendali, font display berkarakter.
- Demo realistis penuh (ucapan/RSVP/amplop dummy) seperti standar sekarang.

### Signature — Rp149.000
- Semua Premium, ditambah satu pembeda eksklusif per tema, pilih satu atau dua:
  - Motion pembuka (video loop pendek tanpa teks terbakar, teks tetap dari engine), atau
  - Ilustrasi pasangan/adat eksklusif yang tidak dipakai tema lain, atau
  - Interaksi khusus (elemen ketuk, gerbang cover hidup, countdown flip), atau
  - Kustomisasi warna/ornamen per customer dari dashboard.
- Jumlah tema Signature dibatasi, tidak diobral; tiap tema punya cerita visual sendiri.
- Aset paling berat tetap dijaga: total unduhan awal undangan diusahakan di bawah ±3 MB agar tamu di jaringan lemah tetap membuka.

### Aturan fitur per tier

Semua tier: cover + nama tamu pribadi dari token link, quote, mempelai, countdown, kartu acara + tombol Maps, galeri, amplop digital + salin nomor, RSVP + ucapan, musik latar, pratinjau WhatsApp rapi, laporan pemesan.

- **Tamu pribadi tanpa batas di semua tier** (keputusan owner 25 Des 2026). Tidak ada biaya tambahan per tamu. Ini bahan jualan: customer tidak dijebak naik tier karena jumlah tamu.
- **Regular**: galeri maks 10 foto, musik dari pustaka Laras Tamu, masa aktif 6 bulan.
- **Premium**: galeri maks 20 foto + video, musik unggahan customer, varian foto/non-foto, masa aktif 12 bulan.
- **Signature**: galeri maks 40 foto, video/motion, kustomisasi ornamen/warna, prioritas pengerjaan, masa aktif 12 bulan.

Pembatasan tier mengikuti pola pasar atas keputusan owner 25 Des 2026: Regular galeri 10 foto + musik pustaka + aktif 6 bulan; Premium galeri 20 foto + video + musik unggahan sendiri + aktif 12 bulan; Signature galeri 40 foto + video/motion + kustomisasi + aktif 12 bulan. Penegakan batas galeri di engine belum dibangun, pekerjaan berikutnya. Fitur dasar tidak boleh dikunci di tier atas; tier membedakan kekayaan visual, kapasitas foto, dan kustomisasi.

### Larangan semua tier
- Tombol floating bagikan WhatsApp. Musik autoplay tanpa interaksi tamu. Teks kecil di bawah 12px untuk isi penting. Ornamen menutupi nama/tanggal/nama tamu. Aset jiplakan brand lain. Placeholder gambar stok generik sebagai hasil akhir.

---

## 5. Protokol update antar-AI

1. Dokumen ini satu-satunya acuan bersama. AI lain yang menerima dokumen ini menganggap isinya keadaan terakhir; bila ragu, tanyakan ke owner, jangan mengarang keadaan.
2. Setiap perubahan penting (tema baru/arsip, harga, aturan visual, arsitektur, keputusan owner) → Muse memperbarui dokumen ini, menaikkan versi, dan owner meneruskannya ke AI lain. AI lain wajib membaca versi terbaru sebelum bekerja dan menyebut versi yang dibacanya.
3. AI lain boleh: berkreasi visual tema sesuai kontrak, mengusulkan fitur/aturan, mereview spec/diff. AI lain tidak boleh: mengubah harga/aturan bisnis, meminta rahasia, menyuruh owner menjalankan perintah/kode, mengklaim sudah deploy/memasang sesuatu.
4. Usulan yang bertabrakan dengan keputusan terkunci harus ditandai sebagai usulan perubahan keputusan, bukan diam-diam diterapkan.
5. Hasil kerja AI lain kembali ke owner sebagai file (ZIP tema, dokumen, prompt), lalu Muse yang memasang dan memverifikasi di engine. Tidak ada AI lain yang deploy langsung.
6. Bahasa kerja: Bahasa Indonesia santai, to the point, satu langkah berikutnya. Kode/prompt panjang dikirim sebagai file, bukan blok kode di chat (terpotong di HP owner).

---

## 6. Daftar keputusan terkunci (ringkas)

- Satu engine, tema hanya kulit; definisi tema berversi di database.
- Harga 55/99/149 ribu, komisi reseller 30%, DP min 50%, pembayaran manual, masa aktif 6/12/12 bulan, perpanjangan Rp29.000/6 bulan.
- Apex = landing + katalog, dash = login + dashboard, api = API.
- Storage B2, bukan R2; tidak ada kartu orang lain; rahasia tidak lewat chat.
- Nama tamu dari token link, bukan `?to=`; data tamu tidak di file publik.
- Tombol floating WhatsApp tidak ada. Demo wajib realistis dengan dummy berlabel.
- UI dashboard gaya mobile modern bersih, aksen emerald `#00b578`, mobile-first, target sentuh 44px.
- Brief dulu baru eksekusi; owner memutuskan, Muse membangun dan memverifikasi.


## Protokol Import Tema (terpasang 26 Des 2026, perintah owner)

Berlaku untuk semua tema, semua AI, semua engine renderer. Tujuan: tema terkunci tampil identik setelah import. Adaptasi diam-diam adalah kegagalan import, bukan inisiatif.

1. Paket tema adalah sumber kebenaran desain: brief terkunci, `theme.json`, `layout.spec.json`, `src/theme.css`, golden screenshot mengalahkan kebiasaan renderer engine.
2. Fail closed: engine tidak mendukung kontrak tema, import berhenti sebagai blocker. Dilarang fallback renderer generik, komponen mirip, separator/font/susunan lain, tombol tambahan.
3. Tidak ada elemen di JSON, tidak ada elemen di layar. Judul, label, ikon, tombol, teks yang tidak didefinisikan tema tidak boleh ditambahkan.
4. Build sukses bukan bukti selesai. Selesai berarti validator, pemeriksaan DOM, perbandingan screenshot lulus.

Syarat paket: `BRIEF.md` terkunci bertanggal persetujuan owner; `theme.json` (id, tier, harga, palet, font, opsi, section, element, `renderMode`, `layoutVersion`, `requiredCapabilities`, `forbiddenElements`); `layout.spec.json` posisi cover dan susunan elemen semua section termasuk style token tiap teks, aset separator, daftar tombol, lebar kartu, aturan scroll; `src/theme.css` class berprefix tema; `assets/` + `assets.manifest.json` ukuran dan sha256; `demo-data.json`; `tests/golden/` screenshot per section dan varian; `tests/ACCEPTANCE_CHECKLIST.md` + tes DOM otomatis; `theme.lock.json` hash file kunci; `README_IMPORT.md` + `ENGINE_CONTRACT.md`. Layout detail sebagian section belum boleh dikunci; section umum wajib diuraikan jadi elemen eksplisit.

Capability: tema menyatakan `requiredCapabilities`; satu saja tidak didukung engine, import gagal sebelum kode diubah. `renderMode: "theme-css"` memakai CSS dan DOM kontrak apa adanya. `renderMode: "layout-spec"` hanya setelah interpreter lulus tes visual minimal tiga tema berbeda karakter; sebelum itu tema terkunci memakai renderer khusus. Elemen tidak dikenal membuat build gagal, dilarang dilewati/disembunyikan/diganti.

Alur wajib: baca README_IMPORT, BRIEF, ENGINE_CONTRACT; jalankan validator, gagal berhenti; periksa capability; tulis rencana import + daftar penyimpangan diperkirakan, tidak kosong wajib persetujuan owner sebelum coding; import aset/CSS/definisi tanpa mengubah file kunci, hash salinan sama; render DOM persis kontrak dengan demo-data paket; tes DOM + screenshot 360/390/430px semua section dan varian; bandingkan golden, laporkan file diubah, hasil tes, screenshot, penyimpangan akhir.

Status tema: `draft` → `imported` (belum terbukti identik, tidak boleh dijual/demo publik) → `verified` (validator, tes DOM, screenshot lulus, owner menyetujui visual) → `published` (boleh katalog dan demo publik).

Larangan keras: mengganti separator, font peran, palet, susunan section; menambah judul/label/tombol/teks bawaan engine; menggabung/memecah kartu di luar layout spec; memakai data demo engine untuk verifikasi; mengedit manual salinan aset/CSS tema di engine; menyatakan selesai hanya karena halaman terbuka.

Blocker dilaporkan format: kontrak tidak didukung, file paket yang mensyaratkan, kemampuan engine yang kurang, opsi perbaikan engine. Jangan menawarkan desain pengganti kecuali owner meminta.


## Engine Core Theme (acuan wajib AI pembuat tema, 26 Des 2026)

File `ENGINE_CORE_THEME.md` di repo ini adalah penjelasan persis cara engine me-render tema. AI pembuat tema wajib membacanya sebelum brief dikunci dan memilih jalur sejak awal: **Jalur A tema engine** (definisi JSON skema engine, renderer generik, import tinggal pasang, desain hidup di dalam batas elemen engine termasuk judul section otomatis dan satu kartu acara gabungan) atau **Jalur B theme-css** (CSS + kontrak DOM sendiri, renderer khusus, lebih lama). Jangan mencampur keduanya dan jangan menjanjikan visual di luar kemampuan jalur yang dipilih.


## Add-on berbayar (keputusan owner 26 Des 2026)

Fitur tambahan dijual sebagai add-on di luar tier, masing-masing punya sakelar on/off per undangan di dashboard: QR check-in tamu, pengingat WhatsApp H-3/H-1, love story, live streaming embed, twibbon/filter foto, video pembuka, musik pilihan sendiri, domain custom, tambah galeri per 10 foto. Engine membaca flag add-on dari data undangan; flag mati berarti fitur tidak dirender. Harga add-on ditetapkan owner terpisah. Detail kontrak flag di `ENGINE_CORE_THEME.md`.
