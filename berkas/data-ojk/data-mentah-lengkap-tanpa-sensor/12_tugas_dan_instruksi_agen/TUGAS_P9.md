# Tugas P9 (26 Des 2026 dini hari): perdalam profil perusahaan 90 penyelenggara aktif dari situs resmi dan laporan keuangan

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Jalankan semua perintah dari Git Bash di folder K:
`cd "/e/Download/draf skripsi fintech ai agentic multiagent 18 nov 2026/13_penelitian_skripsi_des2026/04_data_lengkap"`
Python: `/c/Users/arche/AppData/Local/Programs/Python/Python312/python.exe` (selalu dengan `-I`). Di bawah disingkat `PY`.

Masukan: `tugas/daftar_P9_<n>.json` (n ada di pesan). Keluaran: `isian_profil/isian_P9_<n>.json` dengan `"batch": "P9_<n>"`.
Aturan kutipan, batas dan larangan, dan format keluaran SAMA dengan `tugas/TUGAS_P4.md` (baca bagian "Arti isian",
"Aturan kutipan", "Batas dan larangan", "Format keluaran"). Data ini diperiksa penguji sidang. Isian tanpa kutipan
persis dibuang. Dilarang mengarang, menebak, atau menyimpulkan tanpa kutipan. Lebih baik kosong (dengan jejak) daripada salah.

## Isi tiap entitas di daftar
- `isian_belum_ada`: isian profil perusahaan yang masih kosong. Ini yang dikerjakan.
- `isian_sudah_ada`: jangan ditulis ulang. Kalau menemukan laporan keuangan audit yang lebih kuat, tulis `<isian>_lengkap`.
- `petunjuk_di_disk`: berkas di `sumber_halaman/` yang memuat kata kunci isian itu (pencocokan kata, bisa salah sasaran).
- `jejak_url_lama`: URL yang sudah dicoba putaran sebelumnya. Jangan diulang bila tercatat gagal.

## Langkah per entitas (urut sesuai daftar; simpan keluaran setelah tiap entitas)
1. Disk dulu. Untuk tiap isian di `petunjuk_di_disk`: `PY -I alat_agen/periksa.py grep <KODE> "<regex>"`, lalu baca baris
   sekitarnya (`sed -n '<awal>,<akhir>p' "sumber_halaman/<berkas>"`). Kutip hanya kalimat yang memang menyatakan fakta tentang
   PT entitas itu sendiri. Laporan keuangan audit: catatan "Umum"/"General" memuat akta pendirian (nomor, tanggal, notaris,
   pengesahan AHU-...), alamat, direksi dan komisaris, jumlah karyawan; catatan "Modal saham"/"Share capital" memuat pemegang
   saham, jumlah saham, persentase, dan modal ditempatkan dan disetor.
2. Situs resmi di tab milikmu sendiri (Chrome di desktop tersembunyi AgenDesktop2, tidak tampil di layar presentasi):
   `AGEN_MAKS_TAB=4 AGEN_ID=P9_<n> PY -I alat_agen/tab.py buka <situs>` lalu `... tab.py teks 0 6000`.
   Beranda biasanya memuat TKB90 (dengan tanggal), logo/teks AFPI atau AFSI, ISO 27001, total penyaluran, jumlah pengguna.
   Kalau ada isian yang dicari, simpan: `... tab.py simpan <KODE> beranda_p9`.
3. Cari halaman yang tepat: `... tab.py tautan "tentang|about|profil|manajemen|management|tata.kelola|governance|laporan|keuangan|financial|publikasi|investor|perusahaan|kami"`.
   Buka (`buka <href>`) dan simpan (`simpan <KODE> <label_singkat>`) halaman: tentang kami, manajemen/direksi, tata kelola,
   laporan keuangan. Paling banyak 8 kali buka halaman per entitas.
4. Laporan keuangan tahunan (utamakan 2025, lalu 2024; versi audit): unduh PDF-nya dengan
   `PY -I alat_agen/ambil.py <KODE> <url_pdf> lk_<tahun>` (atau buka PDF di tab lalu `simpan <KODE> lk_<tahun>`).
   Lalu grep berkas txt hasilnya untuk akta, modal, pemegang saham, direksi, jumlah aset, ekuitas, pendapatan, laba/rugi.
   Kalau txt hampir kosong (PDF hasil pindai), catat di `catatan` ("PDF pindai, perlu OCR: <berkas>") dan lanjut.
5. Tulis fakta. Isi wajib setia pada kutipan; angka, nama, dan tanggal persis. `laporan_keuangan`: tahun buku + angka pokok
   (jumlah aset, ekuitas/liabilitas, pendapatan, laba/rugi). `tkb90`: angka + tanggal posisi seperti tertulis.
   `keanggotaan_asosiasi`: hanya bila teksnya menyebut anggota/terdaftar di AFPI/AFSI (logo saja tidak cukup).
   `jenis_sumber`: `laporan_keuangan` untuk LK; `situs_resmi` untuk halaman situs yang masih hidup.
   `url` = persis teks baris pertama berkas setelah "Sumber: ".
6. Situs mati (DNS gagal, connection refused, domain dijual) atau halaman kosong: catat di `penelusuran`, lanjut entitas berikutnya.
   Domain parkir, judi, atau milik pihak lain TIDAK boleh dikutip.
7. Captcha, "Saya bukan robot", pemeriksaan keamanan: JANGAN dilewati dan jangan diklik. Bila halaman itu dokumen resmi
   (laporan keuangan, manajemen), catat permintaan unduh manual (paling banyak 2 per entitas):
   `AGEN_ID=P9_<n> PY -I alat_agen/minta_manual.py tambah <KODE> <URL> "<alasan>" "<yang dicari>"`, dan tulis
   "diminta unduh manual #<no>" di `penelusuran`.

## Batas dan larangan tambahan
- Hanya alat di `alat_agen/` (`tab.py`, `ambil.py`, `periksa.py`, `minta_manual.py`). Dilarang menulis atau menjalankan
  Playwright, Selenium, atau Chrome sendiri. Jangan login, jangan mengisi formulir (selain kotak cari situs), jangan mengirim data pribadi.
- Hanya pakai `AGEN_ID=P9_<n>` milikmu. Jangan menyentuh tab agen lain. Perintah tab bisa menunggu giliran
  ("[menunggu giliran tab ...]"): jalankan dengan timeout 600000 ms.
- Jangan mengubah berkas lain selain keluaranmu dan berkas sumber baru yang dibuat alat. Jangan menjalankan git.
- DILARANG memakai folder scratchpad/Temp. Skrip bantu disimpan di `tugas/skrip_agen/P9_<n>/`.

## Selesai bila
`PY -I alat_agen/periksa.py json isian_profil/isian_P9_<n>.json` menunjukkan `salah 0`, lalu tutup tab:
`AGEN_ID=P9_<n> PY -I alat_agen/tab.py tutup`.
Laporan akhir (singkat): jumlah entitas, jumlah isian terisi per entitas, berkas baru yang disimpan, PDF pindai yang perlu
OCR, permintaan unduh manual, dan situs yang mati.
