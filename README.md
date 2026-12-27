PATCH: DATA PER LEAD (trader yang diikuti)
==========================================

File hasil patch ada di folder ini:
- code.gs       -> ganti isi Code.gs di Apps Script
- index.html    -> ganti index.html di repo GitHub
- sw.js         -> ganti sw.js di repo GitHub (cache version sudah naik jadi v61-stat-info-calendar-pnl)
- fonts/        -> folder font BinancePlex untuk kartu PnL (Share PNL / Kartu Hasil).
  WAJIB ikut di-push, letaknya satu folder dengan index.html.
- manifest.json   -> ganti manifest.json di repo GitHub (nama/short_name + icon lokal 192/512).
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
  link itu juga dicoba dalam bentuk bersih: `https://www.binance.com/copy-trading/lead-details/<uid>`.
  Jadi ada empat sumber yang dicoba berurutan: halaman link asli, halaman bersih, pembaca
  halaman (r.jina.ai) pada URL bersih, lalu pembaca pada link asli. Proses berhenti hanya kalau
  nama DAN foto sudah didapat — tidak berhenti di nama saja.
- Nama otomatis mengisi kolom "Nama lead". Foto otomatis dipotong tengah jadi 192px JPEG
  (±10 KB) dan muncul di preview. Kamu tetap bisa ganti nama, ganti foto manual, dan pilih warna
  sebelum klik "Tambah lead".
- Link divalidasi ketat: harus `https://(www.)binance.com/.../copy-trading/lead-details/<angka>`.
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
- Tombol filter lead di Riwayat Trade: diklik akan membuka daftar lead dengan foto + nama
  (select biasa tidak bisa menampilkan gambar).
- Badge kecil di tiap kartu riwayat trade.
- Kalau lead belum punya foto, aplikasi menampilkan inisial dengan warna lead.
- `<select>` aslinya disimpan hidden tapi tetap dipakai sebagai sumber nilai, jadi semua kode lama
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
- Statistik Lanjutan: blok "Per lead (total P&L)" sekarang menampilkan SEMUA lead (dulu cuma 8).
  Kartu "Lead & sorotan" juga menampilkan semua lead yang punya trade (dulu cuma 5).
- Impor massal: dropdown lead tujuan + avatar; duplikat dicek per lead.
- Cadangan CSV: ikut membawa kolom Lead (nama lead, bukan foto).
- Total P&L di hero tetap total SEMUA lead. Filter lead hanya mengubah daftar riwayat
  dan statistik lanjutan, supaya angka gabungan tidak membingungkan.

### Impor massal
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
- URUTAN IMPOR: salinan riwayat Binance biasanya descending (terbaru di atas). Sebelum dikirim ke
  Sheet, semua baris diurutkan ASCENDING memakai timestamp Ditutup yang lengkap (tanggal + jam),
  bukan cuma tanggalnya. Jadi dalam tanggal yang sama, posisi yang ditutup pagi masuk lebih dulu,
  yang malam di belakang. Baris manual 5 kolom juga ikut diurutkan ascending.
  Untuk baris manual yang cuma punya TANGGAL (tanpa jam), urutan asli salinan Binance dibalik:
  karena salinan descending, baris paling bawah di blok tanggal yang sama dianggap yang paling awal.
  Contoh: tiga SNDKUSDT Sell 19/11/2026 (1.10, 4.70, 15.11) masuk sebagai 15.11, 4.70, 1.10.
  Catatan: baris lama yang sudah salah urut di Sheet tidak diubah otomatis — hapus baris itu dulu
  kalau mau hasil impor yang benar-benar kronologis.

### Riwayat perubahan
- v32: data lama dengan kolom O = "utama"/kosong/"abuSaad12-Closed" kini dibaca sebagai
  "Utama"/"abuSaad12 Closed". Id lain tetap case-sensitive. Perlu deploy code.gs baru.
- Diagnosa/perbaikan Sheet: jalankan `adminCekLead()` atau `adminPerbaikiLead()` dari editor Apps Script.
  Fungsi terakhir menulis ulang kolom O ke id master yang persis tanpa menyentuh kolom lain.
  Cek backend aktif lewat `?action=ping` → `v:3, leadFix:'v32'`.
- v33: kartu "Lead & sorotan" dan blok "Per lead (total P&L)" menampilkan SEMUA lead di tab Lead,
  termasuk yang belum punya trade (`0 trade`, `+0.00`) dan lead yang ditambahkan kemudian.
- v34: Riwayat Trade punya dua tampilan: "Per hari" (baris harian bisa dibuka) dan
  "Daftar penuh" (semua trade yang lolos filter, Closed terbaru — jam ikut dihitung — di atas).
  Tombol di kartu & modal filter sinkron, pilihan diingat. "Atur urutan" otomatis memakai
  "Daftar penuh" karena panah geser hanya ada di kartu trade.
- v35: baris TOTAL `#riwayatSum` (rentang tanggal · jumlah hari · jumlah trade · total
  USDT + rupiah) sekarang tampil juga di "Daftar penuh", bukan cuma di "Per hari".
- v36: baris lead di kartu "Lead & sorotan" bisa diketuk (atau ditekan Enter/Spasi):
  aplikasi pindah ke "Riwayat Trade" dengan filter lead itu aktif, tombol cepat dan
  modal ikut sinkron. Tampilan "Per hari"/"Daftar penuh" yang sedang dipilih tetap dipertahankan.
- v38: laci lama "Statistik & kalender" yang ditarik ke atas sudah DIHAPUS total (markup,
  CSS, dan kode drag/backdrop-nya ikut dibersihkan). Statistik & Kalender tetap ada di
  halaman Statistik lewat navigasi bawah.
- v39: semua blok CSS yang dulu ditaruh di bawah markup (bottom-nav, beranda-redesign,
  Sudut membulat, saran pair) dipindah ke `<head>`, supaya hero lama + kurva + form pair
  tidak muncul sekilas saat refresh. Urutan CSS tetap sama.
- v40: angka USDT di hero (total P&L + rata-rata harian/mingguan/bulanan) sekarang pakai
  pemisah ribuan AS: 1191.71 → +1,197.71. Rupiah tetap seperti lama.
- v41: lead tujuan di modal Impor SELALU kosong saat dibuka ("Pilih lead tujuan") dan wajib
  dipilih manual — tidak ada lead default/terakhir yang otomatis terpilih dan pilihan tidak
  diingat. Tombol Impor tetap nonaktif sampai lead dipilih. Centang fee dihapus (PNL =
  Realized Profit). Urutan HP Statistik PERSIS: Impor massal → Per lead → Kalender → Statistik →
  Hari baik/buruk → Trade terakhir → Statistik lanjutan. Desktop tetap satu kartu "Lead &
  sorotan" utuh di kiri bawah.
- v42: baris pembuka blok boleh tanpa spasi ("BSOXLUSDT" / "SSOXLUSDT"). Huruf depan B = Buy,
  S = Sell; simbol dibaca sampai akhiran USDT/USDC/BUSD/FDUSD/TUSD dan hanya dianggap blok baru
  kalau baris berikutnya memuat penanda trade (Perp/Cross/10x/Ditutup/PNL/ROI/Dibuka/dll).
  Jadi BTCUSDT polos tidak salah dipotong. Kata BUY/SELL/LONG/SHORT juga dikenali.
- v43: tombol "+" kembali membuka lembar "Tambah trade" seperti sebelumnya (bukan menu
  tambahan di luar). Di dalam lembar itu, di paling atas — di atas "Lead yang diikuti" —
  ada tombol "Impor massal". Di desktop tombol itu tampil di atas form Beranda
  (sejak v47 dipindah ke halaman Statistik).
- v44: Kalkulator Futures PnL jadi bagian app. Di lembar "Tambah trade", tepat di bawah
  "Impor massal", ada tombol "Kalkulator PnL". Membuka kalkulator layar penuh (margin,
  leverage, arah/mode, entry/exit, PnL, ROI, likuidasi, target ROI, skenario). Isian
  tersimpan di perangkat; tombol kembali / Back menutup kalkulator.
- v45: perpindahan tab Rekap Harian <-> Riwayat Trade di Beranda HP dibikin mulus. Baris
  daftar yang jauh di luar layar dilewati render-nya, jadi geser kiri-kanan tidak
  patah-patah walau riwayatnya ratusan trade; pindah lewat ketukan tab dianimasikan
  sama halusnya (300ms, ease-out) dan warna teks tab ikut bergerak dari abu ke putih
  mengikuti posisi geseran. Baris lead di Statistik juga dirapikan: avatar lebih besar,
  nama satu baris, jumlah trade pas di tengah, dan Rupiah di bawah nominal USDT.
- v46: animasi pindah tab disetel ulang: 300ms dengan ease-out lebih rata (di HP 120Hz
  240ms terasa terlalu cepat), dan cache version dinaikkan supaya HP yang masih memakai
  v45 lama langsung mengambil file baru.
- v47: di desktop, "Impor massal" dan "Kalkulator PnL" hanya ada di halaman Statistik
  (kalkulator tepat di bawah Impor massal), tidak lagi di form Beranda. Di HP tetap di
  lembar "Tambah trade" lewat tombol +.
- v48: tombol kalender filter tanggal Riwayat pindah ke ujung kanan baris Tampilan
  (Per hari / Daftar penuh); popup kalender muncul tepat di bawahnya dan tinggi pager HP
  menyesuaikan supaya tidak terpotong. Background profil otomatis memakai foto profil
  kalau ada; pilihan "Mati" disimpan sebagai mode none dan tetap bisa dinyalakan lagi.
- v49: kalender filter tanggal Riwayat mengikuti model Kalender aktivitas: judul bulan
  dengan panah ‹ ›, sel tanggal muncul berurutan (pop), dan bulan bisa diganti dengan
  geser kiri/kanan (sentuh di HP, tarik dengan mouse di desktop). Pemilihan rentang tetap.
- v50: kalau filter tanggal Riwayat aktif, tombol silang (x) muncul di baris Tampilan.
  Ketuk silang untuk menghapus rentang dan kembali ke semua tanggal (sama seperti
  "Hapus tanggal" di popup). Silang hilang lagi saat filter mati.
- v51: tombol silang dipindah ke KANAN ikon kalender dan diganti ikon lingkaran merah
  dengan tanda silang di tengah (mirip tombol hapus trade), bukan huruf x lagi.
- v52: kartu PnL (Share PNL per trade, Kartu Hasil Total P&L, dan Share Rekap Harian)
  memakai font BinancePlex seperti kartu share di aplikasi Binance. Angka USDT di kartu
  memakai koma untuk desimal (contoh +1.234,56 USDT), bukan titik. Tampilan lain tidak berubah.
- v53: angka PnL besar di kartu (hijau saat profit, merah saat loss) memakai bobot
  BinancePlex Black (900), lebih tebal seperti contoh. Teks lain di kartu tetap.
- v54: ringkasan total Riwayat/Rekap Harian menampilkan 3 metrik:
  "X hari · Y hari trade · Z trade". "X hari" = total hari kalender dari hari trade
  pertama sampai terakhir di rentang tampil (termasuk hari tanpa trade).
- v55: tiga perbaikan kecil:
  * Lembar "Tambah trade" (tombol + di HP) tidak lagi otomatis memfokuskan kolom Pairs, jadi
    keyboard HP tidak langsung muncul. Keyboard baru muncul setelah kolom isian diketuk.
  * Tombol Kembali HP saat modal "Impor massal" terbuka sekarang menutup modal itu dulu,
    tidak langsung keluar dari aplikasi.
  * Di bawah kotak Win rate pada "Statistik lanjutan" ditampilkan total trade beserta
    jumlah profit - loss, mis. "Total trade 100 · 91 profit - 9 loss".

- v56: tombol Kembali di halaman utama sekarang minta konfirmasi dulu seperti aplikasi
  Binance: tekan pertama memunculkan peringatan "Tekan Kembali sekali lagi untuk keluar",
  tekan kedua dalam 2,5 detik untuk keluar. Modal/lembar/kalender/kalkulator/Impor yang
  sedang terbuka tetap ditutup lebih dulu oleh tombol Kembali. Kartu "Statistik lanjutan"
  dirombak mengikuti kartu Performance Binance: Win Rate (2 desimal) + Profit Factor di
  kiri, gauge setengah lingkaran berisi jumlah trade di kanan, dengan Wins hijau dan Losses
  merah. Ringkasan total trade / profit / loss tetap ada, dan modal "Lanjutan" ikut memakai
  kartu yang sama.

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
