# Tugas P2: lengkapi profil usaha penyelenggara LPBBTI dengan bukti yang bisa diperiksa

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Python: `C:\Users\arche\AppData\Local\Programs\Python\Python312\python.exe` (selalu pakai `-I`).
Berkas penugasan kamu: `K\tugas\daftar_P2_<n>.json` (n diberikan di pesan). Keluaran kamu: `K\isian_profil\isian_P2_<n>.json`.

Data ini dipakai untuk uji buta skripsi dan bisa diperiksa penguji. Setiap isian WAJIB punya kutipan persis dari berkas sumber yang tersimpan di disk. Mengarang, menebak, atau menyimpulkan tanpa kutipan dilarang. Lebih baik kosong daripada salah.

## Alat (jalankan dari PowerShell, semua di `K\alat_agen`)
- `python -I periksa.py berkas <KODE>`: daftar berkas sumber entitas (nama berkas, ukuran, baris "Sumber: url").
- `python -I periksa.py grep <KODE> "<regex>"`: cari baris di semua berkas entitas. Pakai ini DULU sebelum mengunduh apa pun.
- `python -I ambil.py <KODE> <url> [label]`: unduh halaman atau PDF (curl, lalu Chrome bila diblokir). Hasil: `sumber_halaman\<KODE>__p2_<label>.txt`.
- `python -I arsip.py daftar <domain> "<saring_regex>" [maks]`: daftar tangkapan Wayback (untuk situs yang sudah mati atau dokumen lama).
- `python -I arsip.py ambil <KODE> <timestamp> <url_asli> [label]`: simpan satu tangkapan Wayback ke `sumber_halaman`.
- `python -I cari.py "<kata kunci>" [jumlah]`: pencarian web (DuckDuckGo lewat Chrome). Pakai nama PT lengkap dan nama aplikasi.
- `python -I periksa.py kutip <berkas> "<kutipan>"`: cek satu kutipan.
- `python -I periksa.py json <berkas_keluaran>`: audit seluruh keluaran. WAJIB dijalankan sampai "salah 0" sebelum selesai.

## Sumber prioritas (sudah ada di disk, periksa dulu sebelum mengunduh)
- `<KODE>__r3_dok_riplay_*.txt` = RIPLAY resmi (Ringkasan Informasi Produk dan Layanan): sumber terbaik untuk `biaya` (biaya platform, bunga/manfaat ekonomi, denda), `tenor_dan_plafon`, `calon_pelanggan_awal` (syarat peminjam), `produk`, `rencana_gagal_bayar`.
- `<KODE>__r3_dok_lk_*.txt` dan `<KODE>__live_pdf_*.txt` = laporan keuangan/dokumen resmi dari situs penyelenggara: sumber `pendapatan`, `biaya` (beban usaha), `laporan_keuangan` (tahun buku, pendapatan, beban, laba/rugi, total aset, ekuitas), `modal_disetor_aktual`, `pemegang_saham`.
- `<KODE>__r3_dok_tahunan_*.txt` = laporan tahunan: `rencana_sdm` (direksi, komisaris, jumlah karyawan), `pemegang_saham`, `kinerja_penyaluran`, `tahun_berdiri`.
- `<KODE>__live_*.txt` = halaman situs resmi yang dibuka langsung pada 19 Des 2026 (tentang kami, FAQ, syarat, privasi, kontak).
- Entitas `gagal` (izin dicabut/tanda terdaftar dibatalkan): situs sering mati, jadi pakai Wayback (`arsip.py`) dan pencarian berita (`cari.py "<nama PT> OJK cabut izin"`). Isi `riwayat_perusahaan` (kapan berdiri, kapan dan mengapa berhenti, siapa yang mengumumkan) dengan kutipan dari halaman yang diunduh.
- Halaman OJK (ojk.go.id: siaran pers, pengumuman pencabutan izin) boleh dipakai dengan `jenis_sumber` = `dokumen_resmi_ojk`.

Jangan mengubah berkas lain selain keluaran kamu dan berkas sumber baru yang dibuat alat. Jangan menjalankan git.
DILARANG memakai folder scratchpad/Temp. Skrip bantu dan berkas sementara kamu simpan di `K\tugas\skrip_agen\<batch>\` (misalnya `K\tugas\skrip_agen\P3_4\`), supaya tidak bertabrakan dengan agen lain dan tetap tersimpan di drive E.
Setiap isian hanya diterima bila sumbernya tersimpan offline sebagai txt DAN PDF. Berkas yang diunduh dengan `ambil.py` otomatis memenuhi ini (PDF dibuat oleh pemberi tugas dari txt dan URL). Jangan mengutip sumber yang tidak tersimpan sebagai berkas di `sumber_halaman`.

## Yang dikerjakan untuk tiap entitas di penugasan
1. `fakta_belum_cocok`: fakta lama (6-7 Des 2026) yang berkas sumbernya hilang. Cari ulang sumbernya: grep berkas yang ada, lalu ambil halaman yang paling mungkin (petunjuk: `berkas_lama` berawalan `live` = halaman situs resmi, `lk2`/`r3_dok_lk`/`live_pdf` = PDF laporan keuangan di situs resmi, `r3_play` = Google Play, `r3_hal` = arsip Wayback situs). Kalau kutipan lama ketemu persis, pakai kutipan itu. Kalau isinya berubah, tulis isi baru sesuai halaman sekarang.
2. `isian_kosong`: isian inti yang masih kosong. Cari di situs resmi (tentang kami, produk, FAQ, syarat dan ketentuan, kebijakan privasi, RIPLAY, laporan keuangan, tata kelola, kontak), Google Play, atau Wayback bila situs mati.
3. Perdalam profil perusahaan bila ada sumbernya: `tahun_berdiri`, `alamat_kantor`, `pemegang_saham`, `modal_disetor_aktual`, `rencana_sdm` (direksi, komisaris, jumlah karyawan), `kinerja_penyaluran`, `tkb90`, `sertifikasi`, `keanggotaan_asosiasi`, `mitra_kerja_sama`, `kontak_pengaduan`, `laporan_keuangan` (angka pokok: pendapatan, beban, laba/rugi, total aset, tahun buku), dan untuk entitas gagal `riwayat_perusahaan` (apa yang terjadi, kapan berhenti).
4. Batas: paling banyak 12 kali unduh per entitas. Jangan mengulang URL yang gagal.

Arti isian inti (14): deskripsi_singkat, segmen (sasaran pasar), calon_pelanggan_awal (syarat/profil peminjam awal), produk, layanan, saluran (aplikasi/situs/mitra), wilayah, jenis_pendanaan (konvensional/syariah, konsumtif/produktif), pendapatan (sumber pendapatan: bunga, biaya platform, dsb.), biaya (struktur beban perusahaan atau biaya bagi pengguna), tenor_dan_plafon, rencana_gagal_bayar (penagihan, asuransi, mitigasi), rencana_data (perlindungan data pribadi), rencana_sdm.

## Aturan kutipan (diaudit otomatis; yang gagal dibuang)
- `kutipan` disalin APA ADANYA dari satu berkas di `sumber_halaman` (atau `dataset_90_30\entitas`), minimal 15 karakter. Beberapa potongan dari berkas yang sama boleh digabung dengan ` ... `, tiap potongan minimal 15 karakter.
- `berkas` = nama berkas saja (contoh `S031__p2_tentang_kami.txt`), harus berawalan kode entitas itu.
- `url` = isi baris pertama berkas setelah "Sumber: ".
- `isi` = ringkasan bahasa Indonesia yang setia pada kutipan (angka, nama, tanggal sama persis). Sebut tahun/tanggal data bila ada.
- `jenis_sumber`: salah satu `situs_resmi`, `laporan_keuangan`, `dokumen_resmi_ojk`, `toko_aplikasi`, `arsip_wayback`, `media`, `direktori_pihak_ketiga`.
- Halaman spam/judi/parkir domain, atau situs yang jelas milik pihak lain, TIDAK boleh dipakai. Catat di `catatan`.

## Format keluaran (JSON UTF-8)
```
{"batch": "P2_<n>", "entitas": [
  {"kode": "S012", "nama_pt": "...",
   "fakta": {"biaya": {"isi": "...", "kutipan": "...", "berkas": "S012__p2_lk_2024.txt", "url": "https://...", "jenis_sumber": "laporan_keuangan"}},
   "masih_kosong": ["wilayah"],
   "penelusuran": {"wilayah": ["S012__live_01.txt", "https://contoh.id/faq (tidak ada info wilayah)"]},
   "catatan": "..."}
]}
```
Tulis berkas keluaran sedikit demi sedikit (simpan setelah tiap entitas selesai) agar tidak hilang bila terhenti.

## Selesai bila
`python -I periksa.py json K\isian_profil\isian_P2_<n>.json` menunjukkan `salah 0`. Laporan akhir ke pemberi tugas: jumlah entitas, jumlah isian terisi, isian yang tetap kosong, dan sumber bermasalah. Singkat.
