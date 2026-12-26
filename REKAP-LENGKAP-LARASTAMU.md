# REKAP LENGKAP LARASTAMU — Acuan Develop dari 0 untuk AI Lain

Versi rekap: 26 Desember 2026. Dokumen ini satu-satunya acuan fitur,
rule, harga, arsitektur, dan kontrak tema LarasTamu. Ia menggabungkan
tiga dokumen resmi: Paket Kolaborasi Antar-AI v14, Engine Core Theme,
dan Protokol Import Tema.

## ARAHAN WAJIB UNTUK AI YANG MEMBACA DOKUMEN INI

1. Baca dokumen ini sampai habis sebelum menulis kode atau desain
   apa pun. Jangan mengarang fitur, harga, atau aturan di luar
   dokumen ini.
2. Setelah membaca, **jangan langsung develop**. Buat dulu alur
   kerjamu dan tunjukkan ke owner, berisi:
   - Pemahamanmu: ringkasan produk, tier, harga, dan rule yang
     menurutmu paling mengikat, dengan kata-katamu sendiri.
   - Alur yang akan kamu kerjakan langkah demi langkah, urut,
     termasuk apa yang kamu buat di tiap langkah.
   - Bagian yang menurutmu kurang jelas, bertentangan, atau
     berisiko, sebagai daftar pertanyaan.
   - Usulan revisi atau tambahan fitur bila ada, terpisah dari
     yang sudah terkunci, diberi label USULAN.
3. Tunggu owner menyetujui, merevisi, atau menambah alur itu.
   Baru setelah owner bilang lanjut, kamu develop mengikuti alur
   yang disetujui.
4. Keputusan terkunci di dokumen ini tidak boleh diubah tanpa
   persetujuan owner. Kalau menurutmu ada yang salah, sampaikan
   sebagai pertanyaan di langkah 2, jangan diam-diam diganti.
5. Sebut versi dokumen yang kamu baca di awal balasanmu.
6. Bahasa balasan: Bahasa Indonesia, singkat, langsung ke inti.

---



---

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


---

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


---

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

