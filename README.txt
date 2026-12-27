PATCH: DATA PER LEAD (trader yang diikuti)
==========================================

File hasil patch ada di folder ini:
- code.gs       -> ganti isi Code.gs di Apps Script lalu DEPLOY ulang (ada action=renameLead baru)
- index.html    -> ganti index.html di repo GitHub
- sw.js         -> ganti sw.js di repo GitHub (cache version sudah naik jadi v61-stat-info-calendar-pnl)
- manifest.json   -> ganti manifest.json di repo GitHub (nama/short_name + icon lokal 192/512).
- fonts/          -> folder font BinancePlex untuk kartu PnL (Share PNL / Kartu Hasil).
  WAJIB ikut di-push, letaknya satu folder dengan index.html.
- icon-64.png     -> favicon tab browser (64x64).
- icon-180.png    -> apple-touch-icon untuk home screen iOS.
- icon-192.png    -> icon PWA "any" (manifest).
- icon-512.png    -> icon PWA "any maskable" (manifest, diambil dari CDN 512x512 asli).
- shortcut-url.js -> alamat pintasan di halaman Profil. Edit FILE INI SAJA kalau mau ganti
  tautan Binance / Sheet / daftar host yang dibolehkan. Tidak perlu menyentuh index.html.
- appsscript.json -> panduan scope UrlFetchApp (TIDAK di-push ke GitHub; dipakai di Apps Script)
- Database.js   -> TIDAK berubah (tetap pakai ACCOUNTS_URL)
- WarnaCoin.gs  -> TIDAK berubah (tetap mewarnai kolom D / Pair)

Konsep
------
- Akun/login = siapa yang memakai aplikasi (sudah ada, satu tab per akun).
- Lead       = trader di Binance yang diikuti. Satu akun boleh punya banyak lead.
- Lead bukan tab/login tersendiri, tapi kolom di tiap trade (kolom O di tab akun).
- Daftar lead disimpan di tab "Lead" dan dipakai BERSAMA oleh semua akun dalam Sheet yang sama.
- Id lead case-sensitive: "my-DreAM" dan "My-Dream" adalah dua lead berbeda.

Langkah pasang
--------------
1. Buka Google Sheet -> Ekstensi -> Apps Script -> tempel seluruh isi code.gs ini -> Simpan.
2. Jalankan fungsi adminIsiLeadDefault() sekali. Fungsi ini otomatis memanggil setup(),
   jadi tab "Lead" akan dibuat kalau belum ada, dengan baris default:
   utama | Lead Utama | #a5a8ff | aktif | (foto kosong).
   Fungsi ini hanya mengisi kolom O yang kosong. Id yang sudah ada dibiarkan apa adanya.
3. Apps Script -> Terapkan -> Kelola deployment -> pensil -> Versi: Versi baru -> Terapkan.
   Link /exec tidak berubah, jadi Database.js tidak perlu diedit.
4. Push index.html dan sw.js ke GitHub (repo romini1993/konbrut).
5. Buka aplikasi. Service worker v61 akan membuang cache lama otomatis.

PENTING untuk fitur ambil dari link
-----------------------------------
Karena script sekarang memanggil UrlFetchApp, project Apps Script harus punya scope
"https://www.googleapis.com/auth/script.external_request".
- Buka Apps Script -> Project Settings -> centang "Show appsscript.json".
- Buka appsscript.json. Kalau ada "oauthScopes", TAMBAHKAN scope di atas ke dalam daftar.
  Kalau belum ada, boleh ganti seluruh isinya dengan file appsscript.json yang disertakan
  di folder ini (scopes: spreadsheets + script.external_request).
- Simpan, lalu buat Versi baru & Terapkan lagi.

Kalau scope ini belum ada, errors-nya persis:
  "Data lead tidak terbaca. Detail: You do not have permission to call fetch."
Setelah scope ditambahkan + deployment versi baru, pesan error akan hilang dan nama/foto
langsung terisi.

Tambah lead dari aplikasi (TIDAK perlu edit Sheet manual)
---------------------------------------------------------
- Di form input trade, sebelah kanan pilihan "Lead yang diikuti" ada tombol "Tambah".
- Klik "Tambah" -> isi nama lead -> pilih warna (palette / color picker) -> opsional: pilih foto
  -> klik "Tambah lead".
- Foto bisa dipotong & diperbesar dulu di dialog cropper. Foto disimpan sebagai data URL JPEG
  kecil (±10 KB) di kolom E tab "Lead", bukan sebagai file.
- Lead baru langsung masuk ke tab "Lead" lewat Apps Script (action=addLead lewat POST), lalu
  otomatis terpilih di pilihan lead form.
- Kalau nama lead PERSIS sama (termasuk huruf besar/kecil) sudah ada, aplikasi memakai lead lama
  (tidak dobel). Foto akan diisi kalau lead lama belum punya foto.
- Akun "gabungan" bersifat read-only, jadi tombol ini tidak bisa dipakai dari akun itu.

Ambil nama + foto otomatis dari link Binance
--------------------------------------------
- Di dialog tambah lead ada kolom "Link lead Binance (opsional)" dan tombol
  "Ambil nama & foto dari link".
- Tempel misalnya:
  https://www.binance.com/id/copy-trading/lead-details/5121809002771580416
- Pengambilan otomatis setelah link selesai ditempel (sekitar 0,7 detik). Tombol
  "Ambil nama & foto dari link" tetap ada kalau mau trigger manual. Boleh juga langsung
  klik "Tambah lead" dengan link saja; nama akan diambil dulu sebelum disimpan.
- Apps Script yang mengunjungi halaman Binance (bukan browser), jadi tidak kena CORS.
  Yang diambil HANYA uid + nama + foto; statistik diabaikan.
- Kalau Binance memblok IP server / isi halaman baru muncul setelah JavaScript, Apps Script
  otomatis mencoba pembaca halaman cadangan (r.jina.ai). Ini layanan pihak ketiga; kalau
  suatu hari tidak bisa, input manual tetap tersedia.
- Link boleh membawa query seperti ?timeRange=30D dan prefiks /id/. Supaya bisa diakses,
  link itu juga dicoba dalam bentuk bersih: https://www.binance.com/copy-trading/lead-details/<uid>.
  Jadi ada empat sumber yang dicoba berurutan: halaman link asli, halaman bersih, pembaca
  halaman (r.jina.ai) pada URL bersih, lalu pembaca pada link asli. Proses berhenti hanya kalau
  nama DAN foto sudah didapat — tidak berhenti di nama saja.
- Nama otomatis mengisi kolom "Nama lead". Foto otomatis dipotong tengah jadi 192px JPEG
  (±10 KB) dan muncul di preview. Kamu tetap bisa ganti nama, ganti foto manual, dan pilih warna
  sebelum klik "Tambah lead".
- Link divalidasi ketat: harus https://(www.)binance.com/.../copy-trading/lead-details/<angka>.
  Host lain ditolak.
- Tidak perlu mengubah Apps Script tiap kali menambah lead. Cukup deploy versi baru SEKALI
  setelah action=previewLead terpasang. Kalau Binance mengubah struktur halamannya, baru
  parser di Apps Script yang perlu disesuaikan; input manual tetap bisa dipakai.
- Kalau foto tidak ketemu / gagal diunduh, nama tetap terisi dan kamu bisa pilih foto manual.
  Teks status sekarang menyertakan ringkasan `Sumber: ...` (mis. `halaman:200+nama |
  pembaca:200+nama+foto`), jadi kalau masih gagal, kirim teks itu untuk mendebug.
  Teks status di dialog sekarang dibungkus (tidak pakai `truncate`), jadi kalimat panjang tidak
  lagi terpotong di tengah.
- Foto asli sampai 2 MB dikirim ke browser lalu dipotong jadi avatar 192px (~10 KB); batas
  45.000 karakter di Sheet tetap dijaga. Kalau lebih dari 2 MB, nama tetap terisi dan statusnya
  meminta foto manual.
- CATATAN perbaikan: dulu Apps Script berhenti begitu ada nama yang ketemu, walaupun fotonya
  belum ada. Padahal halaman Binance langsung sering cuma memuat nama; fotonya baru muncul di
  halaman versi render (r.jina.ai). Sekarang keempat sumber dibaca sampai nama DAN foto dapat.
  Regex foto juga diperlonggar supaya URL di markdown `![](...)` tidak ikut menelan tanda `)`.

Hapus lead
----------
- Buka daftar pilihan "Lead yang diikuti" di form input trade.
- Di sebelah kanan tiap baris ada tombol "Hapus" (kecuali "Lead Utama", yang memang tidak bisa
  dihapus). Tombol ini HANYA ada di popup form, supaya tidak terpicu saat kamu sedang edit trade.
- Akan muncul dialog konfirmasi. Setelah disetujui, lead hilang dari daftar pilihan form/edit/impor.
- Yang terjadi di Sheet: baris tab "Lead" TIDAK dihapus, kolom status (D) diubah jadi "nonaktif".
  Tujuannya supaya riwayat trade yang sudah memakai lead itu tetap menyimpan nama + foto yang sama.
  Lead yang dihapus masuk daftar arsip (`leadsArsip`) dan masih bisa dipakai untuk filter riwayat
  (ditandai "(dihapus)"), tapi tidak bisa dipilih untuk trade baru.
- Kalau lead yang sedang dipilih ikut dihapus, pilihan otomatis balik ke "Lead Utama".
- Akun "gabungan" tetap read-only, jadi tidak bisa menghapus lead.

Foto lead muncul di mana
------------------------
- Di tombol pilihan "Lead yang diikuti" form input trade: foto + nama nempel di dalam tombol.
  Diklik akan membuka daftar lead; tiap baris juga berisi foto + nama (mirip badge riwayat).
- Modal Edit Trade dan modal Impor massal pakai pola yang sama: foto + nama di tombol dan di daftar.
  Tombol "Tambah" di samping pilihan lead form sengaja TANPA foto.
- Tombol filter lead di modal filter Riwayat Trade: diklik akan membuka daftar lead dengan
  foto + nama (select biasa tidak bisa menampilkan gambar). Daftar ini tampil selebar modal.
- Badge kecil di tiap kartu riwayat trade.
- Kalau lead belum punya foto, aplikasi menampilkan inisial dengan warna lead.
- <select> aslinya disimpan hidden tapi tetap dipakai sebagai sumber nilai, jadi semua kode lama
  yang membaca .value (form, edit, impor, filter) tetap bekerja.

Catatan tab "Lead" (untuk admin / kalau mau rapih manual)
---------------------------------------------------------
Format: id | nama | warna | aktif | foto
Contoh:
  my-DreAM  | my-DreAM | #34d399 | aktif | (data:image/jpeg;base64,...)
  My-Dream  | My-Dream | #f59e0b | aktif |
  Lead 中国  | Lead 中国 | #38bdf8 | aktif |
- id dibuat otomatis dari nama dengan huruf besar/kecil TETAP dipakai. Spasi/tanda baca jadi "-".
- Huruf China / Korea / Jepang tetap dipakai sebagai id (mis. "Lead 中国" -> "Lead-中国").
- Status selain "aktif" tidak muncul di dropdown, tapi trade lama yang memakai id itu tetap terbaca.
- Kolom foto boleh dikosongkan. Kalau diisi manual, pakai data URL `data:image/jpeg;base64,...`
  (maksimal 45.000 karakter).

Yang berubah di aplikasi
------------------------
- Form input & modal edit: dropdown "Lead yang diikuti" + avatar lead.
- Tombol "+" di samping dropdown form untuk tambah lead + warna + foto + import dari link Binance.
- Pilihan lead terakhir diingat per akun (localStorage), jadi input berikutnya cepat.
- Tiap baris riwayat ada badge nama lead + foto/inisial + warna sesuai master.
- Filter riwayat: tombol lead dengan popup berisi foto + nama (plus "Semua lead").
- Statistik Lanjutan: blok "Per lead (total P&L)".
- Impor massal: dropdown lead tujuan + avatar; duplikat dicek per lead.
- v41: kolom lead tujuan di modal Impor SELALU kosong saat modal dibuka ("Pilih lead tujuan").
  Tidak ada default/lead terakhir yang otomatis terpilih. User WAJIB memilih lead dulu;
  selama belum dipilih, ringkasan menampilkan peringatan dan tombol Impor tetap nonaktif.
- v43: tombol "+" kembali membuka lembar "Tambah trade" seperti sebelumnya (bukan menu
  tambahan di luar). Di DALAM lembar itu, di paling atas — di atas "Lead yang diikuti" —
  ada tombol "Impor massal". Jadi impor tetap bisa dibuka dari halaman mana pun lewat "+".
  Di desktop tombol "Impor massal" tampil di atas form Beranda (sejak v47 dipindah ke
  halaman Statistik).
- v44: Kalkulator Futures PnL jadi bagian app. Di lembar "Tambah trade", tepat di bawah
  "Impor massal", ada tombol "Kalkulator PnL". Tombol itu membuka kalkulator layar penuh:
  margin, leverage, arah/mode, harga entry/exit, PnL, ROI, harga likuidasi, target ROI, dan
  tabel skenario. Isian terakhir tersimpan di perangkat. Tombol kembali / tombol Back
  menutup kalkulator dan kembali ke app.
- v45: Perpindahan tab Rekap Harian <-> Riwayat Trade di Beranda HP dibikin mulus. Baris
  daftar yang jauh di luar layar sekarang dilewati render-nya (content-visibility), jadi
  geser kiri-kanan tidak lagi patah-patah walau riwayatnya ratusan trade. Perpindahan
  lewat ketukan tab dianimasikan sama halusnya dengan geser (300ms, ease-out); warna teks
  tab ikut bergerak dari abu ke putih mengikuti posisi geseran. Baris lead di kartu
  "Lead & sorotan"/Statistik dirapikan: avatar lebih besar, nama satu baris lebih tegas,
  jumlah trade pas di tengah, dan nominal Rupiah di bawah nominal USDT seperti di Riwayat.
- v46: Penyetelan ulang animasi pindah tab. Di HP 120Hz gerakan 240ms terasa terlalu
  cepat (hampir seperti tidak ada animasi), jadi durasinya jadi 300ms dengan kurva
  ease-out yang lebih rata. Cache version dinaikkan supaya HP yang masih menyimpan
  versi v45 lama langsung mengambil file baru (dulu cache-nya tidak berubah, jadi
  animasi lama yang tersendat masih terus dipakai).
- v47: Di mode desktop, tombol "Impor massal" dan "Kalkulator PnL" TIDAK lagi tampil di
  form Beranda. Keduanya hanya ada di halaman Statistik: "Impor massal" di paling atas,
  lalu "Kalkulator PnL" tepat di bawahnya. Di HP tidak berubah: keduanya tetap ada di
  lembar "Tambah trade" (tombol +), dan urutan Statistik HP tetap sama (hanya Impor massal
  di atas, kalkulator tidak ditambahkan ke sana).
- v48: tombol kalender filter tanggal Riwayat keluar dari modal filter dan sekarang duduk
  di ujung kanan baris "Tampilan" (Per hari / Daftar penuh). Popup kalender muncul tepat
  di bawah baris itu, dan tinggi pager HP ikut menyesuaikan saat popup dibuka/ditutup.
  Background profil otomatis memakai foto profil sebagai background kalau profil punya
  foto; pilihan "Mati" disimpan sebagai mode `none` supaya tidak aktif sendiri lagi,
  dan bisa dinyalakan kembali dari baris yang sama.
- v49: kalender filter tanggal Riwayat sekarang mengikuti model Kalender aktivitas:
  ada judul bulan dengan tombol ‹ ›, sel tanggal muncul berurutan (pop) saat kalender
  dibuka atau bulan diganti, dan bulan bisa diganti dengan geser kiri/kanan (sentuh di
  HP, tarik dengan mouse di desktop). Pemilihan rentang tanggal dan filternya tetap sama.
- v50: kalau filter tanggal Riwayat sedang aktif, tombol silang (x) muncul tepat di kiri
  ikon kalender pada baris "Tampilan". Ketuk silang itu untuk menghapus rentang tanggal
  dan kembali ke semua tanggal (sama seperti "Hapus tanggal" di dalam popup). Silang
  otomatis hilang lagi saat tidak ada rentang aktif.
- v51: tombol silang filter tanggal dipindah ke KANAN ikon kalender dan bentuknya bukan
  huruf x lagi, tapi ikon lingkaran merah dengan tanda silang di tengah (mirip tombol
  hapus trade). Fungsinya tetap sama: ketuk untuk kembali ke semua tanggal.
- v52: kartu PnL (Share PNL per trade, Kartu Hasil Total P&L, dan Share Rekap Harian)
  sekarang memakai font BinancePlex seperti kartu share di aplikasi Binance. Angka USDT
  di kartu memakai koma untuk desimal (contoh +1.234,56 USDT), bukan titik lagi.
  Tampilan lain di aplikasi tidak berubah.
- v53: angka PnL besar di kartu (yang hijau saat profit, merah saat loss) memakai
  bobot Black (BinancePlex Black, 900) supaya lebih tebal seperti contoh. Teks lain
  tetap bobot sebelumnya. Catatan: "Krasar Black" adalah font berbayar Romnea Type,
  jadi dipakai BinancePlex Black yang sekeluarga dengan kartu contoh.
- v54: ringkasan total di Riwayat dan Rekap Harian menampilkan 3 metrik:
  "X hari ? Y hari trade ? Z trade". "X hari" = total hari kalender dari hari trade
  pertama sampai terakhir di rentang yang ditampilkan (termasuk hari tanpa trade).
  "Y hari trade" = jumlah hari yang benar-benar ada trade.
- v55: tiga perbaikan kecil:
  * Lembar "Tambah trade" (tombol + di HP) tidak lagi otomatis memfokuskan kolom Pairs, jadi
    keyboard HP tidak langsung muncul. Keyboard baru muncul setelah kolom isian diketuk.
  * Tombol Kembali HP saat modal "Impor massal" terbuka sekarang menutup modal itu dulu,
    tidak langsung keluar dari aplikasi.
  * Di bawah kotak Win rate pada "Statistik lanjutan" ditampilkan total trade beserta
    jumlah profit - loss, mis. "Total trade 100 · 91 profit - 9 loss".
- v56: tombol Kembali di halaman utama sekarang minta konfirmasi dulu seperti aplikasi
  Binance. Tekan pertama memunculkan peringatan "Tekan Kembali sekali lagi untuk keluar",
  tekan kedua dalam 2,5 detik untuk keluar. Modal/lembar/kalender/kalkulator/Impor yang
  sedang terbuka tetap ditutup lebih dulu oleh tombol Kembali (termasuk modal "Lanjutan"
  Statistik). Kartu "Statistik lanjutan" dirombak mengikuti kartu Performance Binance:
  Win Rate (2 desimal) + Profit Factor di kiri, gauge setengah lingkaran berisi jumlah trade
  di kanan, dengan Wins hijau dan Losses merah. Ringkasan total trade / profit / loss tetap
  ada, dan modal "Lanjutan" ikut memakai kartu yang sama.

- v57: tiga penyesuaian kecil:
  * Baris "Total trade ... profit - loss" di kartu performa Statistik dihapus karena
    jumlah trade, Wins, dan Losses sudah terlihat di gauge sebelah kanan.
  * Di bawah Profit Factor ditambahkan keterangan "Total profit ÷ total loss" supaya
    jelas apa yang dihitung.
  * Tombol impor di lembar "Tambah trade" (HP) diringkas labelnya jadi "Import".

- v58: dua perbaikan:
  * Urutan HP Statistik: "Hari terbaik/terburuk" dan "Trade terakhir" dipindah ke paling bawah,
    tepat setelah "Statistik lanjutan", dengan "Trade terakhir" persis di bawah "Hari terbaik/terburuk".
  * Gauge Win Rate di kartu performa tidak lagi memakai pathLength (diabaikan WebView HP);
    dasharray dihitung dari panjang busur asli (π × 66) supaya hijau di kiri dan merah di kanan.

- v59: tombol Kembali di halaman utama sekarang terikat ke popup peringatan:
  * Selama popup "Tekan Kembali sekali lagi untuk keluar" masih tampil, tekan Kembali sekali
    lagi untuk keluar aplikasi.
  * Kalau popup sudah hilang (habis waktunya atau ditutup dengan diketuk), tekan Kembali
    berikutnya memunculkan popup lagi, jadi harus tekan 2x lagi untuk keluar.

- v60: tombol Kembali HP dijamin konsisten sejak aplikasi pertama dibuka:
  * Di Chrome HP (yang mendukung CloseWatcher), tombol Kembali di halaman utama ditahan
    oleh CloseWatcher, bukan entri riwayat. Tidak ada lagi pushState saat aplikasi mulai,
    jadi Back pertama tidak "dilewati" browser dan selalu memunculkan popup peringatan.
  * Saat popup peringatan tampil, penahan Back dilepas: Back kedua langsung keluar aplikasi.
    Begitu popup hilang (habis waktu atau diketuk), penahan dipasang lagi, jadi Back
    berikutnya memunculkan popup lagi (harus 2x lagi untuk keluar).
  * Modal tanpa entri riwayat (Statistik lanjutan, filter Riwayat, dialog, menu profil,
    potong foto, menu Edit/Hapus trade) ditutup dulu oleh Back; setelah tertutup, Back
    berikutnya memunculkan popup. Preview kartu, kalender Rekap, Impor, lembar Tambah trade,
    dan kalkulator tetap memakai entri riwayat seperti sebelumnya.
  * Browser lama tanpa CloseWatcher memakai cadangan penjaga entri riwayat seperti v59.

- v61: tiga penyesuaian tampilan:
  * Keterangan "Total profit ÷ total loss" di bawah Profit Factor dihapus.
  * Di HP, tiap kolom Statistik lanjutan bisa diketuk untuk membuka popup penjelasan
    (Win Rate, Profit Factor, Rata-rata profit/loss, MDD, streak, pair, Buy/Sell).
    Popup ikut tertutup oleh tombol Back/Esc.
  * Kalender filter tanggal Riwayat mewarnai tanggal: hijau kalau hari itu profit,
    merah kalau rugi, dan tetap normal kalau tidak ada trade.

- ANTI-DUPLIKAT: pengecekan memakai JUMLAH kemunculan, bukan sekadar ada/tidaknya. Trade scalping
  yang tanggal/pair/side/PNL-nya identik (mis. SOXL 05/11 Buy 0.03 berulang) tetap dianggap transaksi
  berbeda, jadi tidak lagi kepotong 20 baris seperti sebelumnya. Yang dilewati hanya sebanyak baris
  identik yang MEMANG sudah ada di Sheet untuk lead tujuan. Kalau Sheet punya 2 dan tempelan 3,
  yang dikirim tetap 1. Baris lead lain tidak ikut terhitung.
- Di modal Impor, ringkasan dan TIAP baris preview sekarang ikut menampilkan avatar + nama lead
  tujuan, jadi jelas ke lead mana trade akan masuk sebelum tombol Impor ditekan.
- Modal Impor sekarang melebar mengikuti layar (max-w-3xl di desktop, tetap penuh di HP) dan
  teks/inputnya diperbesar. Kalau pengiriman gagal, modal tidak langsung tutup: alasan gagalnya
  (mis. pesan dari Sheet) ditampilkan di ringkasan & toast.
- Modal Impor sekarang cuma menyediakan dua input: pilih lead tujuan dan kolom "Smart input".
  Input manual Opened/Closed/Pair/Side/PNL plus tombol "+ Tambah ke daftar" sudah dihapus —
  tidak perlu mengisi trade satu per satu. Tempel saja data Binance, lalu tekan Impor.
- Halaman Statistik punya tombol header "Impor massal" tersendiri. Di HP tombol ini ada
  di PALING ATAS. Di desktop tombolnya jadi header tersendiri di atas "Statistik lanjutan"
  (grid area "imp"), jadi tidak menempel di judul kartu. "Statistik lanjutan" di HP ada
  di PALING BAWAH; tata letak desktop tidak berubah.
- URUTAN IMPOR: salinan riwayat Binance biasanya descending (terbaru di atas). Sebelum dikirim ke
  Sheet, semua baris diurutkan ASCENDING memakai timestamp Ditutup yang lengkap (tanggal + jam),
  bukan cuma tanggalnya. Jadi dalam tanggal yang sama, posisi yang ditutup pagi masuk lebih dulu,
  yang malam di belakang. Baris manual 5 kolom juga ikut diurutkan ascending.
  Untuk baris manual yang cuma punya TANGGAL (tanpa jam), urutan asli salinan Binance dibalik:
  karena salinan descending, baris paling bawah di blok tanggal yang sama dianggap yang paling awal.
  Contoh: tiga SNDKUSDT Sell 19/11/2026 (1.10, 4.70, 15.11) masuk sebagai 15.11, 4.70, 1.10.
  Catatan: baris lama yang sudah salah urut di Sheet tidak diubah otomatis — hapus baris itu dulu
  kalau mau hasil impor yang benar-benar kronologis.
- Cadangan CSV: ikut membawa kolom Lead (nama lead, bukan foto).
- Total P&L di hero tetap total SEMUA lead. Filter lead hanya mengubah daftar riwayat
  dan statistik lanjutan, supaya angka gabungan tidak membingungkan.

Impor: semua format diteks langsung ke Modal Impor
---------------------------------------------------
- v41: modal Impor SELALU membuka dengan lead tujuan kosong ("Pilih lead tujuan"). Tidak ada
  lead default maupun lead terakhir yang otomatis terpilih, dan pilihan tidak diingat. User
  wajib memilih lead manual sebelum menempel/mengimpor; tanpa lead, ringkasan menampilkan
  peringatan dan tombol Impor tetap nonaktif. Ini mencegah trade masuk ke lead yang salah.
- v42: baris pembuka blok Binance boleh TANPA spasi, mis. "BSOXLUSDT" / "SSOXLUSDT",
  bukan cuma "B SOXLUSDT". Huruf depan B = Buy, S = Sell. Simbol dibaca sampai akhiran
  USDT/USDC/BUSD/FDUSD/TUSD dan hanya dianggap blok baru kalau baris berikutnya memang
  berisi penanda trade (Perp/Cross/10x/Ditutup/PNL/ROI/Dibuka/dll), jadi simbol biasa
  seperti BTCUSDT tidak salah dipotong. Kata BUY/SELL/LONG/SHORT (dengan atau tanpa spasi
  sebelum simbol) juga dikenali, mis. "SHORTBTCUSDT" atau "LONG SOXLUSDT".
- v40: centang "kurangi fee dari PNL" dihapus. PNL Binance dipakai apa adanya
  (= Realized Profit), sesuai data yang memang sudah terpotong fee.
- TABEL EKSPOR Binance (copy dari Sheet/CSV) sekarang dibaca otomatis. Kolom dicari dari
  NAMA headernya, jadi urutan boleh berubah. Pemisah: tab, koma, titik koma, atau spasi ganda.
  Header yang dikenali antara lain:
    Symbol / Pair / Simbol, Side / Arah, Status, Opened / Dibuka,
    Closing PNL / PNL Penutupan / PNL Terealisasi / Realized Profit,
    Closed / Ditutup. Kolom lain (Entry Price, Max. Open Interest, Avg. Close Price,
    Closed Vol., leverage, ROI) diabaikan.
  Contoh baris yang kebaca:
    SKHYNIXUSDT  Isolated  Long  All Closed  2026-09-01 07:39:54.245
    1198.66000000 USDT  0.38000000 SKHYNIX  -0.29260000 USDT
    2026-09-02 17:37:37.858  1197.89000000 USDT  0.38000000 SKHYNIX
  Angka bersatuan dibersihkan ("-0.29260000 USDT" -> -0.2926, "0,075 ETH" -> 0.075),
  jam + milidetik dipakai untuk sorting ascending. Baris dengan status masih Open dilewati.
- Format blok HP (sama untuk trade akun biasa maupun posisi copy trade):
    B SOXLUSDT              <- B = Buy/Long
    S SOXLUSDT              <- S = Sell/Short
    Perp
    Cross 20x
    PNL Penutupan / PNL Terealisasi (USDT)
    +3,45080034             <- nilai PNL
    Dibuka
    2026-11-27 09:19:53
    Ditutup
    2026-11-27 09:45:42
  Timestamp pertama dalam blok = Dibuka, kedua = Ditutup. Jam ikut dipakai untuk sorting ascending.
- Label dan nilainya boleh terpisah/tertukar urutannya: PNL diambil dari angka bertanda (+/-)
  lebih dulu; kalau tidak ada, dari angka murni pertama di blok (bukan persen). ROI, volume,
  harga entri, leverage, dan status diabaikan.
- Desimal Indonesia dinormalisasi: 105,99 -> 105.99; +3,45080034 -> 3.45080034;
  1.018,41792 -> 1018.41792 (titik = pemisah ribuan, koma = desimal).
- Format lama (Open/Close Long/Short dan baris 5 kolom) tetap diterima.

Ukuran foto lead
----------------
- Pemilih lead di form/edit/impor & filter: avatar 24-30px (sebelumnya 16-20px), baris popup
  lebih tinggi & teks 12px. Pratinjau foto di dialog Tambah Lead: 44px.
- Kartu Riwayat Trade & Rekap Harian: foto lead dapat kolom sendiri di kiri (36px, lingkaran
  mengikuti warna lead). Nama lead dipindah dari badge kecil 8px ke baris PROFIT/LOSS dengan
  teks 10px, jadi foto tidak lagi "nempel" di badge yang sempit.

Perbaikan performa HP & orientasi
---------------------------------
- Foto lead BUKAN penyebab utama berat. Penyebabnya: tiap kartu bikin Intl.NumberFormat baru (~500x),
  pasang 8 event listener long-press (~4000 listener), dan animasi + delay untuk semua baris.
  Sekarang: formatter di-cache (1x), long-press pakai SATU delegasi listener untuk semua kartu,
  avatar di-cache per (id, ukuran) + lazy-load, animasi cuma 12 kartu teratas di HP.
- Efek hover kartu dimatikan di perangkat layar sentuh supaya scroll tidak bikin layer komposit kerja terus.
- `manifest.json`: orientation diubah dari `portrait` ke `any`, jadi HP bisa landscape / mode desktop
  lagi kalau dipiringin. (Cache v41 perlu di-refresh supaya manifest lama terbuang.)

Tata letak desktop & tampilan Riwayat
--------------------------------------
- Beranda desktop: Rekap Harian dan Riwayat Trade masing-masing menampilkan 7 entri terbaru.
  Kartu Riwayat mengisi sisa tinggi kolom supaya batas bawahnya rata dengan kalender aktivitas;
  kotak tanggal kalender tidak gepeng (tinggi minimal 44px per baris).
- v34 — Riwayat Trade sekarang punya DUA tampilan yang dipilih eksplisit lewat tombol
  "Per hari" / "Daftar penuh" (tombol ada di kartu dan di modal filter, keduanya sinkron,
  pilihan diingat di perangkat). Berlaku di HP dan desktop; filter/urutan tidak lagi
  mengganti tampilan dengan sendirinya.
  * "Daftar penuh" (bawaan): semua trade yang lolos filter tampil sebagai kartu biasa,
    diurutkan dari Closed PALING BARU di atas. Jam ikut dihitung, jadi dua trade dalam
    tanggal yang sama tetap berurutan berdasarkan waktu Close.
  * Baris TOTAL (rentang tanggal · jumlah hari · jumlah trade · total USDT + rupiah,
    memakai gaya #rekapSum) tampil di ATAS daftar di kedua tampilan.
  * v35: baris TOTAL itu sekarang ikut muncul di "Daftar penuh" (dulu cuma di "Per hari").
  * v36: baris lead di kartu "Lead & sorotan" bisa diketuk (atau ditekan Enter/Spasi),
    lalu aplikasi pindah ke "Riwayat Trade" dengan filter lead itu aktif. Tampilan
    "Per hari"/"Daftar penuh" yang sedang dipilih tetap dipertahankan.
  * v38: laci lama "Statistik & kalender" yang ditarik ke atas sudah DIHAPUS total
    (markup, CSS, dan kode drag/backdrop-nya ikut dibersihkan). Statistik & Kalender
    tetap ada di halaman Statistik lewat navigasi bawah.
  * v39: semua blok CSS yang dulu ditaruh di bawah markup (bottom-nav, beranda-redesign,
    Sudut membulat, saran pair) sudah dipindah ke <head>. Jadi saat refresh tidak muncul
    lagi hero lama + kurva + kolom isian pair secara sekilas sebelum CSS terbaca.
  * v40: angka USDT di hero (total P&L dan rata-rata harian/mingguan/bulanan) sekarang pakai
    pemisah ribuan ala AS: 1191.71 → +1,197.71. Angka Rupiah sengaja tidak diubah.
  * v41: lead tujuan di modal Impor wajib dipilih manual (selalu kosong saat dibuka), dan
    urutan Statistik HP dipecah jadi: Impor massal → Per lead → Kalender → Statistik →
    Hari baik/buruk → Trade terakhir → Statistik lanjutan.
  * v42: tempelan Binance tanpa spasi ("BSOXLUSDT") sudah terbaca, begitu juga kata
    BUY/SELL/LONG/SHORT.
  * v43: tombol "+" kembali membuka lembar "Tambah trade"; tombol "Impor massal" ditaruh
    di paling atas lembar/form itu (bukan menu terpisah di luar).
  * v44: kalkulator Futures PnL ditambahkan ke lembar "Tambah trade" (di bawah "Impor
    massal"), dibuka sebagai halaman penuh dengan tombol kembali.
  * v45: tab Rekap <-> Riwayat di Beranda HP lebih mulus (baris di luar layar tidak
    dirender; animasi pindah tab 300ms), dan baris lead di Statistik dirapikan (avatar
    besar, nama 1 baris, jumlah trade di tengah, Rupiah di bawah nominal).
  * v46: animasi pindah tab 300ms + cache dinaikkan supaya HP langsung ambil versi baru.
  * v47: desktop: Impor massal & Kalkulator PnL hanya di halaman Statistik (kalkulator
    tepat di bawah Impor massal), tidak lagi di form Beranda; HP tetap di lembar +.
  * v48: tombol kalender pindah ke ujung kanan baris Tampilan Riwayat; background profil
    otomatis dari foto profil dan tombol Mati tetap bisa mematikannya.
  * v49: kalender Riwayat punya judul bulan + panah, sel muncul berurutan (pop), dan bulan
    bisa diganti dengan geser kiri/kanan.
  * v50: tombol silang (x) di kiri ikon kalender Riwayat untuk menghapus filter tanggal
    dan kembali ke semua tanggal; hanya tampil saat rentang tanggal aktif.
  * v51: tombol silang pindah ke kanan ikon kalender, tampil sebagai lingkaran merah
    dengan tanda silang di tengah (bukan huruf x).
  * v52: kartu PnL memakai font BinancePlex dan angka USDT berdesimal koma (+1.234,56).
  * v53: angka PnL besar di kartu pakai BinancePlex Black (lebih tebal).
  * v54: ringkasan Riwayat/Rekap tampil "total hari ? hari trade ? trade".
  * v55: keyboard tidak muncul sendiri saat lembar + dibuka; tombol Kembali menutup modal Impor; ringkasan total trade + profit/loss di bawah Win rate.
  * v56: tombol Kembali minta konfirmasi dulu (tekan dua kali untuk keluar); kartu Statistik lanjutan bergaya Performance Binance (Win Rate, Profit Factor, gauge trade, Wins/Losses).
  * v57: ringkasan total trade di kartu performa dihapus (sudah ada di gauge), keterangan Profit Factor ditambah, label tombol impor di lembar + jadi "Import".
  * v58: di HP, "Hari terbaik/terburuk" dan "Trade terakhir" pindah ke paling bawah (setelah "Statistik lanjutan"); gauge Win Rate memakai panjang busur asli supaya hijau kiri / merah kanan di HP.
  * v59: izin keluar lewat tombol Kembali hanya berlaku selama popup peringatan masih tampil; kalau popup sudah hilang atau ditutup, harus tekan 2x lagi untuk keluar.
  * "Per hari": setelah baris TOTAL ada satu baris ringkasan per tanggal; ketuk baris
    untuk membuka kartu-kartu trade di dalamnya. Grup benar-benar per hari, walaupun
    Closed membawa jam.
- "Atur urutan" otomatis memakai "Daftar penuh" karena panah geser cuma ada di kartu trade.
- Statistik HP (v41, v58): urutannya PERSIS tombol header "Impor massal" → "Per lead" → Kalender →
  Statistik (Cepat) → "Statistik lanjutan" → "Hari baik/buruk" (Hari terbaik/terburuk) → "Trade terakhir" di
  PALING BAWAH. Kartu "Lead & sorotan" dipecah jadi tiga bagian di HP supaya bisa diselipkan
  di sekitar kalender; judul "Lead & sorotan" tidak ditampilkan di HP. Di desktop (>=1024px)
  urutan tidak berubah: tombol Impor jadi header tersendiri di baris paling atas; "Lead &
  sorotan" tetap SATU kartu utuh di KIRI BAWAH di bawah Statistik Cepat, kalender di kanan
  dengan lebar maks. 760px.
- Kartu "Lead & sorotan" sekarang menampilkan SEMUA lead yang punya trade (dulu cuma 5
  teratas), tetap diurutkan dari total P&L terbesar. Ringkasan hari terbaik/terburuk dan
  trade terakhir tetap ada di bawah daftar lead.
- Daftar "Per lead (total P&L)" di modal Statistik lanjutan juga tidak dibatasi 8 lead lagi;
  sekarang ikut menampilkan semua lead. Berlaku sama di HP dan desktop.
- v33: "Lead & sorotan" dan "Per lead (total P&L)" sekarang menampilkan SEMUA lead di tab Lead
  (aktif + arsip + lead yang nanti ditambahkan), walaupun belum punya trade. Lead tanpa transaksi
  muncul dengan `0 trade` dan `+0.00`; urutan tetap P&L terbesar di atas. Berlaku di HP & desktop.
- v32: lead lama yang kolom O-nya masih "utama", kosong, atau memakai pemisah '-' (misal
  "abuSaad12-Closed") sekarang dibaca sebagai lead master yang benar ("Utama" / "abuSaad12 Closed").
  Id tetap case-sensitive; "my-DreAM" dan "My-Dream" tidak digabung. Perlu deploy code.gs baru.
- code.gs juga punya `adminCekLead()` (lihat isi kolom O + tujuan bacaannya) dan
  `adminPerbaikiLead()` (tulis ulang kolom O ke id master yang persis, kolom lain tidak disentuh).
  Jalankan dari editor Apps Script kalau data lama masih tercampur; aman diulang.
  `?action=ping` sekarang mengembalikan `v:3, leadFix:'v32'` untuk cek backend sudah aktif.
- Riwayat Trade: header "Riwayat Trade" sekarang bisa diketuk seperti header "Rekap Harian".
  Filter cari pair, lead, Side/Hasil, urutan, dan atur urutan dipindah ke modal filter
  bergaya Impor, keluar dari #tabPager. Ini memperbaiki bug HP: popup lead tidak lagi
  ketutupan item bawah, dan daftar yang kosong tidak menghitam. Modal filter muncul di
  TENGAH layar, baik di HP maupun desktop (bukan sheet bawah).
- Tombol pilih lead di modal filter diperlebar sampai ujung; tulisan "Urutkan" dihapus,
  tombol Closed/Opened digeser ke kanan.
- Di bawah header Riwayat Trade ada bar filter ringkas SATU BARIS: hanya pilih lead dan
  "Atur urutan" (tanpa Closed/Opened). Boleh dobel dengan modal: keduanya memakai satu
  nilai filter yang sama, jadi pilih lead di mana saja tetap sinkron.
- Filter tanggal Riwayat memakai kalender rentang inline seperti di header Rekap. Sejak v48
  tombol 📅 ada di ujung kanan baris "Tampilan" (Per hari / Daftar penuh), bukan di dalam
  modal filter. Ketuk ikonnya, lalu pilih tanggal mulai dan tanggal sampai (satu ketuk =
  satu hari penuh). Sejak v49 tampilannya mengikuti Kalender aktivitas: ada judul bulan
  dengan panah ‹ ›, sel tanggal muncul berurutan, dan kalender bisa digeser kiri/kanan
  untuk pindah bulan. Popup muncul tepat di bawah baris itu; di HP tinggi pager ikut
  menyesuaikan supaya kalender tidak terpotong. Saat filter tanggal aktif, muncul tombol
  lingkaran merah bertanda silang di kanan ikon kalender untuk menghapus filter dan
  kembali ke semua tanggal tanpa perlu membuka popup (sejak v51; sebelumnya di kiri
  dan masih berupa huruf x).
- Di dalam modal filter, popup lead tampil sebagai blok statis selebar modal, jadi tidak
  bisa terpotong oleh overflow kartu/daftar. Nama lead panjang dibungkus.

Edit lead yang diikuti
----------------------
- Di popup pemilih lead (form Tambah Trade), tombol "Hapus" diganti "EDIT" (kecuali Lead Utama).
- Tekan EDIT -> muncul menu "Ubah Nama" dan "Hapus".
  * Ubah Nama: isi nama baru (maks. 30 karakter). KODE lead sengaja tidak diubah supaya
    semua trade lama yang memakai lead itu tetap terbaca / tidak berpindah lead.
    Nama baru tidak boleh bentrok dengan nama lead lain.
  * Hapus: tetap seperti sebelumnya -> lead dinonaktifkan, trade lama masih tersimpan.
- Perubahan nama langsung tersinkron ke dropdown form/edit/impor/filter dan kartu Riwayat Trade.
- Backend: action POST baru `renameLead` -> `gantiNamaLead_()` di Code.gs (kolom B saja).
  Akun gabungan tetap read-only. Karena code.gs berubah, Apps Script WAJIB di-deploy ulang.

Perubahan Sheet (tambahan saja, tidak menggeser yang lama)
----------------------------------------------------------
Kolom A-N tetap seperti sebelumnya. Kolom baru:
O = Lead (id lead). Rumus F, G, I-N tidak berubah. WarnaCoin.gs tetap aman.
Tab "Lead" sekarang punya 5 kolom: id | nama | warna | aktif | foto.

Edit lead setelah trade tersimpan
---------------------------------
Tahan baris trade -> Edit Trade -> ganti dropdown Lead -> Simpan.
Kalau tanggal Closed ikut diubah, script memindahkan baris dan lead tetap ikut terbawa.

Fungsi admin
------------
adminIsiLeadDefault()  - mengisi kolom O yang kosong; id lama tidak diubah (aman diulang).
adminRapikanSemuaTab() - sudah aman: tab "Lead" tidak ikut dirapikan sebagai tab akun.

Ganti ikon aplikasi
-------------------
1. Upload kelima file ke repo GitHub: manifest.json, icon-64.png, icon-180.png,
   icon-192.png, icon-512.png (satu folder dengan index.html).
2. index.html baris 9-11 sekarang memakai file lokal, bukan data URI lama:
   icon-64.png untuk favicon tab, icon-180.png untuk apple-touch-icon iOS.
3. manifest.json memakai icon-192.png ("any") dan icon-512.png ("any maskable").
   Jangan pakai URL CDN /128/ lalu diklaim 512x512 — hasilnya buram dan bisa gagal install.
4. Push juga sw.js (v61-stat-info-calendar-pnl) supaya cache lama dibuang.
5. Nama di bawah icon diatur lewat "short_name"; warna status bar lewat "theme_color".

Pintasan Profil (Binance & Sheet)
---------------------------------
Semua alamat pintasan ada di shortcut-url.js. Cara ganti: edit file itu, push, refresh aplikasi.

- binance: https://app.binance.info/id/copy-trading/copy-management
  Di HP, domain app.binance.info adalah app link terverifikasi untuk paket com.binance.dev,
  jadi langsung masuk aplikasi Binance ke halaman Kelola Copy (tanpa popup "Tautan ini tidak
  berfungsi"). Di desktop, domain ini otomatis mengarah ke
  https://www.binance.info/id/copy-trading/copy-management di browser.
  Catatan: app.binance.com dengan path yang sama justru memicu popup error di Android, makanya
  tidak dipakai.
- sheet: link Sheet data trading (bisa ditimpa lewat "Atur tautan Sheet", tersimpan per akun).
- binanceHosts: daftar host yang boleh disimpan di "Atur tautan Binance". Daftar eksplisit
  (bukan regex longgar) supaya domain palsu tidak bisa masuk. Kalau mau menambah domain,
  tambahkan di array itu.

Tombol "Pakai bawaan" / "Hapus tautan" menghapus penimpaan di perangkat dan kembali ke nilai
dari shortcut-url.js.
