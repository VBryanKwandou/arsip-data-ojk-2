# Tugas P3 (22 Des 2026): lengkapi dan perdalam profil penyelenggara LPBBTI dengan bukti resmi yang bisa diperiksa

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Python: `C:\Users\arche\AppData\Local\Programs\Python\Python312\python.exe` (selalu pakai `-I`).
Berkas penugasan: `K\tugas\daftar_P3_<n>.json` (n ada di pesan). Keluaran: `K\isian_profil\isian_P3_<n>.json`.

Data ini dipakai untuk uji buta skripsi dan diperiksa penguji. Setiap isian WAJIB punya kutipan persis dari berkas sumber yang tersimpan di disk. Dilarang mengarang, menebak, atau menyimpulkan tanpa kutipan. Lebih baik kosong (dengan jejak penelusuran) daripada salah.

## Alat (semua di `K\alat_agen`, jalankan dari PowerShell)
- `python -I periksa.py berkas <KODE>`: daftar berkas sumber entitas (nama, ukuran, baris "Sumber: url").
- `python -I periksa.py grep <KODE> "<regex>"`: cari baris di semua berkas entitas. Jalankan DULU sebelum mengunduh apa pun.
- `python -I ambil.py <KODE> <url> [label]`: unduh halaman atau PDF (curl, lalu Chrome bila diblokir). Hasil: `sumber_halaman\<KODE>__p2_<label>.txt`.
- `python -I arsip.py daftar <domain> "<saring_regex>" [maks]`: daftar tangkapan Wayback (situs mati atau dokumen lama).
- `python -I arsip.py ambil <KODE> <timestamp> <url_asli> [label]`: simpan satu tangkapan Wayback ke `sumber_halaman`.
- `python -I cari.py "<kata kunci>" [jumlah]`: pencarian web (DuckDuckGo lewat Chrome). Pakai nama PT lengkap dan nama aplikasi.
- `python -I periksa.py kutip <berkas> "<kutipan>"`: cek satu kutipan.
- `python -I periksa.py json <berkas_keluaran>`: audit seluruh keluaran. WAJIB dijalankan sampai "salah 0" sebelum selesai.

## Isi tiap entitas di `daftar_P3_<n>.json`
- `isian_kosong`: isian inti (dari 14) yang belum ada. Prioritas pertama.
- `isian_tambahan_belum_ada`: isian profil perusahaan yang belum ada. Prioritas kedua, terutama yang dibuktikan dokumen resmi.
- `isian_sudah_ada`: jangan dikerjakan ulang, kecuali kamu menemukan dokumen resmi yang lebih kuat (laporan keuangan atau dokumen OJK). Tulis versi lebih kuat itu dengan nama isian `<isian>_lengkap`.
- `status_ojk`, `izin_usaha`, `tanda_terdaftar`, `tercatat_di_direktori`: fakta dari Direktori OJK. Pakai untuk kata kunci pencarian, jangan disalin sebagai isian (sudah diisi pemberi tugas dari PDF Direktori).
- `berkas_sumber_yang_sudah_ada`: jumlah berkas yang sudah ada di disk. Kalau 0, mulai dari Wayback (`arsip_situs`) dan pencarian web.

## Sumber prioritas (dokumen resmi dulu)
1. Laporan keuangan publikasi. Penyelenggara wajib mengumumkannya di situsnya. Cari halaman "laporan keuangan", "financial report", "laporan publikasi", "tata kelola", "investor relation", "hubungan investor", "tentang kami", dan PDF di situs resmi atau arsip Wayback (`arsip.py daftar <domain> "laporan|keuangan|financial|audit|\.pdf"`). Angka pokok yang dikutip: tahun buku, pendapatan, beban, laba/rugi, total aset, ekuitas, modal disetor, pemegang saham.
2. RIPLAY (Ringkasan Informasi Produk dan Layanan): `biaya`, `tenor_dan_plafon`, `calon_pelanggan_awal`, `produk`, `rencana_gagal_bayar`.
3. Halaman OJK (ojk.go.id: siaran pers, pengumuman pencabutan atau pembatalan): `riwayat_perusahaan` untuk entitas gagal/keluar. `jenis_sumber` = `dokumen_resmi_ojk`.
4. Situs resmi (tentang kami, produk, FAQ, syarat dan ketentuan, kebijakan privasi, kontak, karier, tim): isian inti, `alamat_kantor`, `kontak_pengaduan`, `rencana_sdm` (direksi, komisaris, jumlah karyawan), `sertifikasi` (ISO 27001, dsb.), `keanggotaan_asosiasi` (AFPI), `mitra_kerja_sama`, `tkb90`, `kinerja_penyaluran`.
5. Google Play / App Store (nama pengembang, alamat pengembang, jumlah unduhan, tanggal rilis): `toko_aplikasi`.
6. Media berita (nama media jelas): `riwayat_perusahaan`, `pemegang_saham`, `tahun_berdiri`, `kinerja_penyaluran`.
Entitas gagal/keluar (kode G dan X): situs sering mati. Pakai Wayback dan cari `"<nama PT>" OJK`, `"<aplikasi>" pinjaman online`, `"<nama PT>" dicabut` atau `dibatalkan`. Isi `riwayat_perusahaan`: kapan berdiri, kapan terdaftar, apa yang terjadi, kapan berhenti, dan siapa yang mengumumkan, dengan kutipan dari halaman yang diunduh.

## Arti isian
Inti (14): deskripsi_singkat, segmen (sasaran pasar), calon_pelanggan_awal (syarat/profil peminjam awal), produk, layanan, saluran (aplikasi/situs/mitra), wilayah, jenis_pendanaan (konvensional/syariah, konsumtif/produktif), pendapatan (sumber pendapatan: bunga, biaya platform, dsb.), biaya (struktur beban perusahaan atau biaya bagi pengguna), tenor_dan_plafon, rencana_gagal_bayar (penagihan, asuransi, mitigasi), rencana_data (perlindungan data pribadi), rencana_sdm.
Tambahan (12): tahun_berdiri, alamat_kantor, pemegang_saham, modal_disetor_aktual (angka dari laporan keuangan/akta, bukan syarat aturan), kinerja_penyaluran, tkb90, sertifikasi, keanggotaan_asosiasi, mitra_kerja_sama, kontak_pengaduan, laporan_keuangan (angka pokok + tahun buku), riwayat_perusahaan (hanya entitas gagal/keluar).

## Aturan kutipan (diaudit otomatis; yang gagal dibuang)
- `kutipan` disalin APA ADANYA dari satu berkas di `sumber_halaman` (atau `dataset_90_30\entitas`), minimal 15 karakter. Beberapa potongan dari berkas yang sama boleh digabung dengan ` ... `, tiap potongan minimal 15 karakter.
- `berkas` = nama berkas saja (contoh `S031__p2_tentang_kami.txt`) dan harus berawalan kode entitas itu.
- `url` = isi baris pertama berkas setelah "Sumber: ".
- `isi` = ringkasan bahasa Indonesia yang setia pada kutipan (angka, nama, dan tanggal sama persis). Sebut tahun atau tanggal data bila ada.
- `jenis_sumber`: salah satu `situs_resmi`, `laporan_keuangan`, `dokumen_resmi_ojk`, `toko_aplikasi`, `arsip_wayback`, `media`, `direktori_pihak_ketiga`.
- Halaman spam, judi, parkir domain, atau situs yang jelas milik pihak lain (domain sudah dibeli orang lain) TIDAK boleh dipakai. Catat di `catatan`.
- Setiap isian yang tetap kosong WAJIB punya jejak di `penelusuran`: berkas yang diperiksa, URL yang dicoba (dan hasilnya), dan kata kunci pencarian. Jejak ini menjadi bukti bahwa isian memang tidak tersedia di sumber publik.

## Batas dan larangan
- Paling banyak 15 kali unduh per entitas. Jangan mengulang URL yang gagal.
- Setiap isian hanya diterima bila sumbernya tersimpan offline sebagai txt DAN PDF. Berkas yang diunduh dengan `ambil.py` atau `arsip.py` otomatis memenuhi ini (PDF dibuat pemberi tugas dari txt dan URL). Jangan mengutip sumber yang tidak tersimpan sebagai berkas di `sumber_halaman`.
- Jangan mengubah berkas lain selain keluaran kamu dan berkas sumber baru yang dibuat alat. Jangan menjalankan git.
- DILARANG memakai folder scratchpad/Temp. Skrip bantu dan berkas sementara disimpan di `K\tugas\skrip_agen\P3_<n>\`.
- Jangan login ke situs mana pun, jangan mengisi formulir, dan jangan mengirim data pribadi.

## Format keluaran (JSON UTF-8)
```
{"batch": "P3_<n>", "entitas": [
  {"kode": "S012", "nama_pt": "...",
   "fakta": {"laporan_keuangan": {"isi": "...", "kutipan": "...", "berkas": "S012__p2_lk_2024.txt", "url": "https://...", "jenis_sumber": "laporan_keuangan"}},
   "masih_kosong": ["wilayah"],
   "penelusuran": {"wilayah": ["S012__live_01.txt (tidak ada info wilayah)", "https://contoh.id/faq (404)", "cari: \"PT Contoh\" wilayah layanan (tidak ada hasil relevan)"]},
   "catatan": "..."}
]}
```
Simpan berkas keluaran setelah tiap entitas selesai, supaya hasil tidak hilang kalau terhenti.

## Selesai bila
`python -I periksa.py json K\isian_profil\isian_P3_<n>.json` menunjukkan `salah 0`. Laporan akhir ke pemberi tugas (singkat): jumlah entitas, jumlah isian terisi, isian yang tetap kosong, dan sumber bermasalah.
