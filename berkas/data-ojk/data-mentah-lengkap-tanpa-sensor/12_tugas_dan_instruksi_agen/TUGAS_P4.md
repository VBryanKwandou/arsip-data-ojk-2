# Tugas P4 (22 Des 2026 sore): isi kolom profil yang masih kosong dengan dokumen resmi yang bisa diperiksa penguji

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Python: `C:\Users\arche\AppData\Local\Programs\Python\Python312\python.exe` (selalu pakai `-I`).
Berkas penugasan: `K\tugas\daftar_P4_<n>.json` (n ada di pesan). Keluaran: `K\isian_profil\isian_P4_<n>.json`.

Data ini dipakai untuk uji buta skripsi dan diperiksa penguji. Setiap isian WAJIB punya kutipan persis dari berkas sumber yang tersimpan di disk. Dilarang mengarang, menebak, atau menyimpulkan tanpa kutipan. Lebih baik kosong (dengan jejak penelusuran) daripada salah. Isian dari perusahaan lain (nama PT berbeda, misalnya perusahaan multifinance atau grup yang namanya mirip) DITOLAK.

## Alat (semua di `K\alat_agen`, jalankan dari PowerShell)
- `python -I periksa.py berkas <KODE>`: daftar berkas sumber entitas (nama, ukuran, baris "Sumber: url").
- `python -I periksa.py grep <KODE> "<regex>"`: cari baris di semua berkas entitas. Jalankan DULU sebelum mengunduh apa pun. Banyak isian sudah ada di berkas lama (terutama laporan keuangan hasil OCR `*_ocr.txt`) tetapi belum dikutip.
- `python -I ambil.py <KODE> <url> [label]`: unduh halaman atau PDF (curl, lalu Chrome bila diblokir). Hasil: `sumber_halaman\<KODE>__p2_<label>.txt`.
- `python -I arsip.py daftar <domain> "<saring_regex>" [maks]`: daftar tangkapan Wayback.
- `python -I arsip.py ambil <KODE> <timestamp> <url_asli> [label]`: simpan satu tangkapan Wayback ke `sumber_halaman`.
- `python -I cari.py "<kata kunci>" [jumlah]`: pencarian web (DuckDuckGo lewat Chrome).
- `python -I periksa.py kutip <berkas> "<kutipan>"`: cek satu kutipan.
- `python -I periksa.py json <berkas_keluaran>`: audit seluruh keluaran. WAJIB dijalankan sampai "salah 0" sebelum selesai.

Catatan keadaan sore ini: web.archive.org kadang menjawab "Temporarily Offline". Kalau `arsip.py` gagal karena itu, lanjutkan dengan sumber lain dan coba Wayback sekali lagi di akhir. Situs afpi.or.id sedang dalam pemeliharaan, jadi jangan menghabiskan unduhan ke sana.

## Isi tiap entitas di `daftar_P4_<n>.json`
- `isian_kosong`: isian inti (dari 14) yang belum ada. Prioritas pertama.
- `isian_tambahan_belum_ada`: isian profil perusahaan yang belum ada. Prioritas kedua, terutama yang dibuktikan dokumen resmi.
- `isian_sudah_ada`: jangan dikerjakan ulang. Kalau menemukan dokumen resmi yang lebih kuat (laporan keuangan atau dokumen OJK), tulis dengan nama `<isian>_lengkap`.
- `jejak_penelusuran_P3_yang_gagal`: URL dan kata kunci yang sudah dicoba gelombang sebelumnya dan gagal. JANGAN diulang; cari jalan lain.
- `status_ojk`, `izin_usaha`, `tanda_terdaftar`, `tercatat_di_direktori`: fakta dari Direktori OJK, untuk kata kunci pencarian saja.

## Sumber prioritas (dokumen resmi dulu)
1. Laporan keuangan (LK) publikasi atau teraudit. Cari dulu di berkas lama (`periksa.py grep <KODE> "Akta|Notaris|AHU-|Direktur|Komisaris|pemegang saham|modal ditempatkan|disetor"`). Bagian "Catatan atas Laporan Keuangan, 1. Umum" biasanya memuat: akta pendirian (nomor, tanggal, notaris), pengesahan Menteri Hukum (nomor AHU-...), alamat, susunan direksi dan komisaris, jumlah karyawan, pemegang saham, modal disetor. Kalau belum ada LK, cari halaman "laporan keuangan", "laporan publikasi", "tata kelola", "hubungan investor" di situs resmi atau arsip Wayback (`arsip.py daftar <domain> "laporan|keuangan|financial|audit|\.pdf"`).
2. Dokumen OJK (ojk.go.id: siaran pers, pengumuman pencabutan atau pembatalan tanda terdaftar). `jenis_sumber` = `dokumen_resmi_ojk`.
3. Putusan pengadilan, hanya untuk entitas gagal/keluar (kode G dan X): cari `"<nama PT lengkap>" putusan pailit`, `"<nama PT lengkap>" PKPU`, `"<nama PT lengkap>" site:putusan3.mahkamahagung.go.id`. Unduh halaman putusan dengan `ambil.py`. Isi `putusan_pengadilan` hanya kalau nama PT di putusan sama persis. `jenis_sumber` = `putusan_pengadilan`.
4. Situs resmi (tentang kami, manajemen, tata kelola, produk, FAQ, syarat dan ketentuan, kebijakan privasi, kontak, karier): isian inti, `alamat_kantor`, `kontak_pengaduan`, `rencana_sdm`, `direksi_komisaris`, `sertifikasi` (ISO 27001, dsb.), `keanggotaan_asosiasi` (AFPI/AFSI), `mitra_kerja_sama`, `tkb90`, `kinerja_penyaluran`. RIPLAY untuk `biaya`, `tenor_dan_plafon`, `calon_pelanggan_awal`, `produk`, `rencana_gagal_bayar`.
5. Google Play / App Store (nama dan alamat pengembang): `toko_aplikasi`.
6. Media berita (nama media jelas): `riwayat_perusahaan`, `pemegang_saham`, `tahun_berdiri`, `kinerja_penyaluran`.

## Arti isian
Inti (14): deskripsi_singkat, segmen, calon_pelanggan_awal, produk, layanan, saluran, wilayah, jenis_pendanaan, pendapatan, biaya, tenor_dan_plafon, rencana_gagal_bayar, rencana_data, rencana_sdm.
Tambahan: tahun_berdiri, alamat_kantor, pemegang_saham, modal_disetor_aktual (angka dari LK/akta, bukan syarat aturan), kinerja_penyaluran, tkb90, sertifikasi, keanggotaan_asosiasi, mitra_kerja_sama, kontak_pengaduan, laporan_keuangan (angka pokok + tahun buku), riwayat_perusahaan (hanya gagal/keluar), dan tiga isian baru:
- `direksi_komisaris`: nama dan jabatan direksi/komisaris beserta tanggal datanya.
- `akta_pendirian`: nomor dan tanggal akta pendirian, nama notaris, dan nomor pengesahan Menteri Hukum (AHU-...), bila ada.
- `putusan_pengadilan` (hanya gagal/keluar): nomor perkara, pengadilan, tanggal, dan amar singkat (pailit, PKPU, pidana, perdata).

## Aturan kutipan (diaudit otomatis; yang gagal dibuang)
- `kutipan` disalin APA ADANYA dari satu berkas di `sumber_halaman` (atau `dataset_90_30\entitas`), minimal 15 karakter. Beberapa potongan dari berkas yang sama boleh digabung dengan ` ... `, tiap potongan minimal 15 karakter.
- `berkas` = nama berkas saja (contoh `S031__p2_tentang_kami.txt`) dan harus berawalan kode entitas itu.
- `url` = isi baris pertama berkas setelah "Sumber: ".
- `isi` = ringkasan bahasa Indonesia yang setia pada kutipan (angka, nama, dan tanggal sama persis). Sebut tahun atau tanggal data bila ada.
- `jenis_sumber`: salah satu `situs_resmi`, `laporan_keuangan`, `dokumen_resmi_ojk`, `putusan_pengadilan`, `toko_aplikasi`, `arsip_wayback`, `media`, `direktori_pihak_ketiga`.
- Halaman spam, judi, parkir domain, atau situs yang jelas milik pihak lain (domain sudah dibeli orang lain) TIDAK boleh dipakai. Catat di `catatan`.
- Setiap isian yang tetap kosong WAJIB punya jejak di `penelusuran`: berkas yang diperiksa, URL yang dicoba (dan hasilnya), dan kata kunci pencarian.

## Batas dan larangan
- Paling banyak 10 kali unduh per entitas. Jangan mengulang URL yang gagal atau yang ada di `jejak_penelusuran_P3_yang_gagal`.
- Setiap isian hanya diterima bila sumbernya tersimpan offline sebagai txt DAN PDF. Berkas yang diunduh dengan `ambil.py` atau `arsip.py` otomatis memenuhi ini (PDF dibuat pemberi tugas). Jangan mengutip sumber yang tidak tersimpan sebagai berkas di `sumber_halaman`.
- Jangan mengubah berkas lain selain keluaran kamu dan berkas sumber baru yang dibuat alat. Jangan menjalankan git.
- DILARANG memakai folder scratchpad/Temp. Skrip bantu dan berkas sementara disimpan di `K\tugas\skrip_agen\P4_<n>\`.
- Jangan login ke situs mana pun, jangan mengisi formulir, dan jangan mengirim data pribadi.

## Format keluaran (JSON UTF-8)
```
{"batch": "P4_<n>", "entitas": [
  {"kode": "S012", "nama_pt": "...",
   "fakta": {"akta_pendirian": {"isi": "...", "kutipan": "...", "berkas": "S012__p2_lk_2024_ocr.txt", "url": "https://...", "jenis_sumber": "laporan_keuangan"}},
   "masih_kosong": ["wilayah"],
   "penelusuran": {"wilayah": ["S012__live_01.txt (tidak ada info wilayah)", "https://contoh.id/faq (404)", "cari: \"PT Contoh\" wilayah layanan (tidak ada hasil relevan)"]},
   "catatan": "..."}
]}
```
Simpan berkas keluaran setelah tiap entitas selesai, supaya hasil tidak hilang kalau terhenti. Kerjakan entitas sesuai urutan di daftar.

## Selesai bila
`python -I periksa.py json K\isian_profil\isian_P4_<n>.json` menunjukkan `salah 0`. Laporan akhir ke pemberi tugas (singkat): jumlah entitas, jumlah isian terisi, isian yang tetap kosong, dan sumber bermasalah.

## Pembaruan alat browser (22 Desember 2026, 18.20)

Layar laptop sedang dipakai presentasi di depan penguji. Aturan berikut wajib:

1. Setiap perintah alat browser diawali `AGEN_ID=P4_<n>`. Chrome berjalan berjendela hanya di desktop Windows tersembunyi `AgenDesktop2`. Desktop itu tidak tampil di layar pengguna, tidak mengambil fokus, dan tidak memaksa siapa pun pindah desktop. Bila desktop 2 tidak bisa dibuat, Chrome berjalan headless.
2. Dilarang menulis atau menjalankan skrip Playwright, Selenium, atau Chrome sendiri. Pakai hanya `alat_agen/`: `cari.py`, `ambil.py`, `arsip.py`, dan `tab.py`.
3. `cari.py` memakai Brave Search lewat curl. DuckDuckGo tidak bisa dijangkau dari jaringan ini. Bila Brave gagal, Chrome di desktop 2 mencoba Brave, DuckDuckGo, lalu Bing.
4. `tab.py` adalah tab Chrome milik satu agen (profil `tugas/profil_browser/<AGEN_ID>`, port sendiri). Tab tetap terbuka di antara perintah dan tidak bisa disentuh agen lain. Perintahnya: `buka`, `teks`, `tautan`, `klik`, `ketik`, `kembali`, `gulir`, `simpan`, `tutup`. Perintah `simpan` menulis `sumber_halaman/<KODE>__p2_<label>.txt`, HTML atau PDF asli, dan cetakan PDF halaman `mentah/<KODE>/<nama>__cetak_tab.pdf`.
5. Captcha dan pemeriksaan "bukan robot" tidak boleh dilewati. Direktori Putusan MA (putusan3.mahkamahagung.go.id) meminta centang "Saya bukan robot", jadi tidak dipakai. `ambil.py` dan `tab.py` menolak menyimpan halaman captcha atau "Akses Ditolak". Berkas `*__p2_putusan_ma.txt` yang berisi halaman semacam itu adalah jejak penelusuran dan tidak boleh dikutip.

## Pembaruan 22 Desember 2026, 19.00: pencarian lewat WebSearch, batas sumber daya

1. Brave Search membatasi permintaan (HTTP 429) karena banyak agen mencari bersamaan. `cari.py` sekarang hanya memakai Brave lewat curl, dengan antrean bersama (jarak 3 detik) dan istirahat bersama 5 menit setelah 429. Bing dan DuckDuckGo tidak dipakai karena hasil Bing acak.
2. Untuk MENEMUKAN URL, pakai alat WebSearch bawaan agen (mode standard). Hasil WebSearch bukan sumber. Setiap fakta tetap harus dikutip dari berkas yang diunduh dengan `ambil.py`, `tab.py`, atau `arsip.py`, supaya ada txt dan PDF offline.
3. Laptop sedang dipakai presentasi. Semua proses agen berjalan dengan prioritas di bawah normal. Batasnya: paling banyak 2 Chrome `ambil.py` bersamaan dan paling banyak 2 Chrome `tab.py` hidup bersamaan. Tab yang menganggur lebih dari 5 menit ditutup otomatis. Tutup tab-mu bila sudah selesai.

## Pembaruan 22 Desember 2026, 22.30: tab mandiri per agen di satu Chrome bersama (desktop 2)

1. `tab.py` sekarang memakai SATU Chrome bersama di desktop tersembunyi `AgenDesktop2`. Setiap `AGEN_ID` mendapat konteks browser sendiri (cookie, cache, dan riwayat terpisah) berisi satu tab miliknya. `tab.py` hanya mengendalikan tab milik `AGEN_ID` pemanggil, jadi tab-mu tidak bisa dibuka, diketik, atau ditimpa agen lain, dan kamu juga tidak menyentuh tab agen lain. Jangan memakai `AGEN_ID` agen lain.
2. Diuji 22.23: dua agen paralel, tiap agen di tabnya sendiri; 0 jendela baru di layar pengguna dan 0 perpindahan fokus. Cetakan PDF halaman (`simpan`) berisi lapisan teks.
3. Perintah: `buka`, `teks`, `tautan`, `klik`, `ketik`, `kembali`, `gulir`, `simpan`, `status`, `tutup`. Bila klik membuka tab baru, tab baru itu menggantikan tab lamamu (tetap satu tab).
4. Paling banyak 3 tab agen hidup bersamaan (sisa RAM laptop sekitar 1 GB). Tab yang menganggur lebih dari 5 menit dilepas otomatis; perintah berikutnya membuka tab baru milikmu di URL terakhirmu. Bila semua tab sedang bekerja, perintahmu menunggu giliran (tercetak "[menunggu giliran tab ...]").
5. `ambil.py` (curl dulu, Chrome hanya bila perlu) sekarang paling banyak 1 Chrome sekaligus.
6. Selesai bekerja: jalankan `AGEN_ID=P4_<n> python -I alat_agen/tab.py tutup`.

## Pembaruan 22 Desember 2026, 22.45: minta bantuan unduh manual (browser fisik pengguna)

Halaman yang tidak bisa diambil `ambil.py`, `tab.py`, atau `arsip.py` (captcha atau "Saya bukan robot", "Akses Ditolak", pemeriksaan keamanan, butuh JavaScript berat, unduhan PDF gagal) JANGAN ditinggalkan. Catat permintaan unduh manual:

    AGEN_ID=P4_<n> python -I alat_agen/minta_manual.py tambah <KODE> <URL> "<alasan>" "<yang dicari>"

Contoh: `AGEN_ID=P4_14 python -I alat_agen/minta_manual.py tambah S043 https://klika2c.co.id/laporan-keuangan "diblokir pemeriksaan keamanan" "laporan keuangan publikasi 2024 dan 2025"`.

1. URL harus halaman yang paling dekat dengan dokumennya (halaman laporan keuangan, halaman manajemen, halaman pencarian putusan dengan nama PT), bukan beranda umum. Untuk Direktori Putusan MA, pakai URL pencarian dengan nama PT persis, dan tulis nama PT serta jenis perkara di "yang dicari".
2. Paling banyak 6 permintaan menunggu per entitas. Permintaan ganda (KODE + URL sama) ditolak otomatis.
3. Pengguna membuka `unduhan_manual/DAFTAR_PERMINTAAN.html`, mengunduh dengan browser fisik (manusia boleh mencentang "Saya bukan robot"), lalu `serap_manual.py` menyerapnya menjadi `sumber_halaman/<KODE>__manual_<label>_<no>.txt` + berkas asli di `mentah/<KODE>/`. PDF bukti dibuat pipeline. Hasilnya juga terbit di github.io (tab "Permintaan unduh manual").
4. Cek status permintaanmu: `AGEN_ID=P4_<n> python -I alat_agen/minta_manual.py daftar`. Kutip fakta HANYA dari berkas `__manual_` yang sudah ada di `sumber_halaman` (status "selesai"), dengan aturan kutipan yang sama. Sebelum itu, isian tetap kosong dan permintaan dicatat di `penelusuran` ("diminta unduh manual #<no>").

## Pembaruan 23 Desember 2026, 12.35: putaran 7 (isian dokumen resmi dari berkas yang sudah ada)

1. Buka `tugas/kandidat/<KODE>.json` untuk setiap entitasmu. Isinya penunjuk baris (`berkas`, `baris`, `cuplikan`) di `sumber_halaman/` untuk isian yang masih kosong, termasuk `akta_pendirian`, `pemegang_saham`, `modal_disetor_aktual`, `direksi_komisaris`, `tahun_berdiri`, `tkb90`, `keanggotaan_asosiasi`, `sertifikasi`, `alamat_kantor`, `kontak_pengaduan`. Penunjuk ini dibuat dengan pencocokan kata, jadi banyak yang salah sasaran: buka berkasnya, baca beberapa baris sekitar, dan pakai hanya bila kalimatnya memang menyatakan fakta tentang PT entitas itu sendiri.
2. Laporan keuangan audit (berkas `__r3_dok_lk`, `__p2_lk`, `__live_pdf`, `__manual_`) hampir selalu punya catatan "Umum"/"General" (akta pendirian: nomor akta, tanggal, notaris, pengesahan Menteri Hukum dan HAM nomor AHU-...) dan catatan "Modal saham"/"Share capital" (nama pemegang saham, jumlah saham, persentase, modal ditempatkan dan disetor). Cari di sana dulu sebelum membuka web.
3. Kutipan wajib persis satu baris (atau potongan baris) dari berkas txt itu; jangan menggabungkan baris yang terpisah jauh. Angka ditulis persis seperti di dokumen, termasuk satuan dan tanggal posisi.
4. Cek `AGEN_ID=P4_<n> python -I alat_agen/minta_manual.py daftar`. Permintaan berstatus `selesai` sudah punya berkas `<KODE>__manual_*.txt` di sumber_halaman: kutip dari berkas itu.
5. Setelah berkas yang ada habis diperiksa, lanjutkan tab.py pada situs resmi yang hidup (halaman manajemen, tata kelola, laporan keuangan). Halaman yang terblokir dicatat lewat minta_manual.py, maksimal 6 permintaan menunggu per entitas.
6. Selesai bila audit `periksa.py json` salah 0; tutup tab dengan `tab.py tutup`.
