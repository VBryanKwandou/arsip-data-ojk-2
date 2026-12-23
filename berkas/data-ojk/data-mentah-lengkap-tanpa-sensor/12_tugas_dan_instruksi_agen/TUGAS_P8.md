# Tugas P8 (23 Des 2026 sore): kutip dokumen resmi hasil unduhan manual dan arsip Wayback

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Python: `/c/Users/arche/AppData/Local/Programs/Python/Python312/python.exe` (Git Bash) dengan `-I`. Jalankan alat dari folder K
(`cd "/e/Download/draf skripsi fintech ai agentic multiagent 18 nov 2026/13_penelitian_skripsi_des2026/04_data_lengkap"`).

Aturan kutipan, batas, larangan, dan format keluaran SAMA dengan `tugas/TUGAS_P4.md` (baca bagian "Aturan kutipan",
"Batas dan larangan", "Format keluaran"). Data ini diperiksa penguji sidang; isian tanpa kutipan persis dibuang.

## A. Agen kutipan (P8_1 sampai P8_6)
Masukan: `tugas/daftar_P8_<n>.json`. Keluaran: `isian_profil/isian_P8_<n>.json` (`"batch": "P8_<n>"`).
1. Untuk tiap entitas, baca setiap berkas di `berkas_manual_baru` (ada di `sumber_halaman/`). Berkas besar: cari dulu dengan
   `python -I alat_agen/periksa.py grep <KODE> "Akta|Notaris|AHU-|Direktur|Komisaris|pemegang saham|modal|disetor|didirikan|alamat|MENGADILI|pailit|PKPU|Terdakwa|Tergugat|Penggugat"`
   lalu baca beberapa baris di sekitarnya (`sed -n '<awal>,<akhir>p' "sumber_halaman/<berkas>"`).
2. Isi kolom di `isian_belum_ada`, utamakan: akta_pendirian, direksi_komisaris, pemegang_saham, modal_disetor_aktual,
   laporan_keuangan (angka pokok + tahun buku), alamat_kantor, tahun_berdiri, dan putusan_pengadilan (kode G dan X saja).
   Kolom di `isian_sudah_ada` hanya ditulis bila berkas manual ini dokumen resmi yang lebih kuat, dengan nama `<isian>_lengkap`.
3. `jenis_sumber`: laporan keuangan = `laporan_keuangan`; putusan pengadilan (termasuk Pengadilan Pajak) = `putusan_pengadilan`;
   salinan Wayback halaman situs perusahaan = `arsip_wayback`; halaman situs resmi yang masih hidup = `situs_resmi`.
   `url` = persis teks baris pertama berkas setelah "Sumber: ".
4. Fakta harus tentang PT entitas itu sendiri (`nama_pt`). Putusan: PT itu harus tertulis sebagai pihak (Penggugat, Tergugat,
   Pemohon, Termohon, Turut Tergugat) atau perbuatannya yang diadili; sebut perannya di `isi` beserta nomor perkara, pengadilan,
   tanggal, dan amar singkat. Putusan yang hanya menyebut nama PT sambil lalu: catat di `catatan`, jangan di `fakta`.
5. Hasil pencarian kosong (misalnya "Kata kunci yang anda cari tidak ditemukan pada semua dokumen") dicatat di `penelusuran`,
   bukan di `fakta`, dengan nama berkasnya.
6. Teks OCR boleh mengandung salah baca: `kutipan` tetap disalin persis dari berkas; di `isi` tulis "(teks OCR)".
7. Tidak perlu browser dan tidak perlu mencari di web pada putaran ini. Yang tidak ada di berkas manual: tulis di `penelusuran`.
8. Simpan keluaran setelah tiap entitas. Selesai bila `python -I alat_agen/periksa.py json isian_profil/isian_P8_<n>.json`
   menunjukkan `salah 0`.

## B. Agen browser (P8_7 dan P8_8): sumber yang situs aslinya mati atau terblokir
Alat (semua di `alat_agen/`, Chrome di desktop tersembunyi, tidak tampil di layar presentasi):
- `AGEN_ID=P8_<n> python -I alat_agen/tab.py buka|teks|tautan|klik|simpan|tutup ...` (lihat kepala `alat_agen/tab.py`).
  `simpan <KODE> <label>` sudah menghasilkan txt di `sumber_halaman/` + HTML/PDF asli + cetakan PDF di `mentah/<KODE>/`.
- Daftar tangkapan Wayback: `curl -s "https://web.archive.org/cdx/search/cdx?url=<domain>/*&output=json&filter=statuscode:200&collapse=urlkey&limit=500"`.
- Ambil satu tangkapan Wayback untuk permintaan: `python -I alat_agen/wayback.py <id_permintaan> <timestamp> <url_asli> "<keterangan>"`.
  Alat menolak tangkapan yang terpotong (pesan "TERPOTONG"); cari tangkapan lain dengan CDX.
- Captcha atau "Saya bukan robot" TIDAK BOLEH dilewati dan tidak boleh diklik oleh agen. Catat saja di laporan.
- Paling banyak 10 unduhan per permintaan. Tutup tab di akhir: `AGEN_ID=P8_<n> python -I alat_agen/tab.py tutup`.
Laporan akhir: untuk tiap permintaan, berkas yang tersimpan (nama txt di `sumber_halaman/`), URL sumber, atau alasan gagal.
