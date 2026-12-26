# Tugas P10 (26 Des 2026 siang): kutip dokumen resmi yang sudah ada di disk tetapi belum pernah dikutip

Folder kerja (sebut K): `E:\Download\draf skripsi fintech ai agentic multiagent 18 nov 2026\13_penelitian_skripsi_des2026\04_data_lengkap`
Jalankan semua perintah dari Git Bash di folder K:
`cd "/e/Download/draf skripsi fintech ai agentic multiagent 18 nov 2026/13_penelitian_skripsi_des2026/04_data_lengkap"`
Python: `/c/Users/arche/AppData/Local/Programs/Python/Python312/python.exe` (selalu dengan `-I`). Di bawah disingkat `PY`.

Masukan: `tugas/daftar_P10_<n>.json` (n ada di pesan). Keluaran: `isian_profil/isian_P10_<n>.json` dengan `"batch": "P10_<n>"`.
Aturan kutipan, batas dan larangan, dan format keluaran SAMA dengan `tugas/TUGAS_P4.md` (bagian "Arti isian",
"Aturan kutipan", "Batas dan larangan", "Format keluaran"). Data ini diperiksa penguji sidang. Isian tanpa kutipan
persis dibuang. Dilarang mengarang, menebak, atau menyimpulkan tanpa kutipan. Lebih baik kosong (dengan jejak) daripada salah.

## Isi tiap entitas di daftar
- `isian_belum_ada`: isian yang masih kosong. Hanya ini yang dikerjakan. `isian_sudah_ada` jangan ditulis ulang.
- `berkas_calon_per_isian`: berkas di `sumber_halaman/` yang BELUM PERNAH dikutip dan memuat kata kunci isian itu
  (pencocokan kata, bisa salah sasaran). Berkas `_ocr.txt` adalah hasil OCR dari PDF pindai; PDF aslinya sudah tersimpan.
- `berkas_lk_belum_dikutip`: laporan keuangan, hasil OCR, dan unduhan manual entitas itu yang belum dikutip.
- `catatan_putaran_lalu`: jejak putaran sebelumnya. Jangan mengulang yang sudah tercatat gagal.

## Langkah per entitas (urut sesuai daftar; simpan keluaran setelah tiap entitas)
1. Untuk tiap isian di `berkas_calon_per_isian`, cari barisnya:
   `grep -n -i -E "<regex>" "sumber_halaman/<berkas>" | head`, lalu baca sekitarnya: `sed -n '<awal>,<akhir>p' "sumber_halaman/<berkas>"`.
   Laporan keuangan audit: catatan "Umum"/"General" memuat akta pendirian (nomor akta, tanggal, notaris, pengesahan
   AHU-...), tempat kedudukan/alamat, direksi dan komisaris, jumlah karyawan; catatan "Modal saham"/"Share capital" memuat
   nama pemegang saham, jumlah saham, persentase, dan modal ditempatkan dan disetor. Laporan posisi keuangan dan laba rugi
   memuat jumlah aset, liabilitas, ekuitas, pendapatan, laba/rugi.
2. Pastikan kalimat itu tentang PT entitas itu sendiri (bukan auditor, bukan pemegang saham korporat, bukan contoh di
   kebijakan privasi, bukan perusahaan lain dalam satu grup).
3. Tulis fakta:
   - `akta_pendirian`: nomor dan tanggal akta, nama notaris, nomor AHU bila ada, persis seperti tertulis.
   - `tahun_berdiri`: kutipan WAJIB memuat kata "didirikan"/"berdiri"/"established" beserta tanggal atau tahunnya.
   - `pemegang_saham`: nama pemegang saham dan jumlah saham/persentase, sebut tanggal posisinya (misal 31 Desember 2024).
   - `modal_disetor_aktual`: angka modal ditempatkan dan disetor penuh dari LK/akta, sebut tanggal posisinya.
   - `laporan_keuangan`: tahun buku + angka pokok (jumlah aset, liabilitas/ekuitas, pendapatan, laba/rugi). Sebut opini
     auditor hanya bila dikutip.
   - `rencana_sdm`: jumlah karyawan dengan tahun posisinya (dari LK). `alamat_kantor`: alamat/kedudukan kantor PT.
   - `direksi_komisaris`: nama dan jabatan, dengan tanggal posisinya.
   - `keanggotaan_asosiasi`: hanya bila teksnya menyebut anggota/terdaftar di AFPI/AFSI (logo atau tautan saja tidak cukup).
   - `jenis_sumber`: `laporan_keuangan` untuk LK; `arsip_wayback` bila baris pertama berkas berisi web.archive.org;
     `situs_resmi` untuk halaman situs resmi; `dokumen_resmi_ojk` untuk dokumen OJK.
   - `url` = persis teks baris pertama berkas setelah "Sumber: ".
4. Teks OCR: kutip persis seperti tertulis di berkas `_ocr.txt` (termasuk salah eja OCR). Tulis angka di `isi` SAMA dengan
   kutipan. Kalau angka di OCR rusak (ada spasi atau huruf di tengah angka, kolom tahun tidak jelas, digit terpotong),
   JANGAN dikutip; tulis di `penelusuran` "angka OCR tidak terbaca pasti: <berkas> baris <n>". Bila berkas yang sama punya
   versi teks asli (tanpa `_ocr`) yang memuat angka utuh, utamakan versi teks asli.
5. Isian yang tetap kosong: tulis jejak di `penelusuran` (berkas yang diperiksa + hasilnya).
6. Opsional, hanya bila berkas disk habis dan situs resmi entitas (S/A) masih hidup: buka paling banyak 4 halaman di tab
   milikmu sendiri (Chrome di desktop tersembunyi AgenDesktop2, tidak tampil di layar presentasi):
   `AGEN_MAKS_TAB=4 AGEN_ID=P10_<n> PY -I alat_agen/tab.py buka <url>`, `... tab.py teks 0 6000`,
   lalu simpan halaman yang dikutip: `... tab.py simpan <KODE> <label_singkat>` dan kutip dari berkas txt hasil simpan.
   Perintah tab bisa menunggu giliran: jalankan dengan timeout 600000 ms. Entitas G/X (gagal/dicabut) tidak perlu dibuka di web.
7. Captcha, "Saya bukan robot", pemeriksaan keamanan: JANGAN dilewati dan jangan diklik. Bila halaman itu dokumen resmi,
   catat satu permintaan unduh manual: `AGEN_ID=P10_<n> PY -I alat_agen/minta_manual.py tambah <KODE> <URL> "<alasan>" "<yang dicari>"`.
   Periksa keluarannya: tulis "diminta unduh manual #<no>" di `penelusuran` hanya bila perintah itu mencetak nomor.

## Batas dan larangan tambahan
- Hanya alat di `alat_agen/` (`tab.py`, `ambil.py`, `periksa.py`, `minta_manual.py`) dan perintah baca (grep, sed, head).
  Dilarang menulis atau menjalankan Playwright, Selenium, atau Chrome sendiri. Jangan login, jangan mengisi formulir.
- Hanya pakai `AGEN_ID=P10_<n>` milikmu. Jangan menyentuh tab agen lain.
- Jangan mengubah berkas lain selain keluaranmu dan berkas sumber baru yang dibuat alat. Jangan menjalankan git.
- DILARANG memakai folder scratchpad/Temp. Skrip bantu disimpan di `tugas/skrip_agen/P10_<n>/`.

## Selesai bila
`PY -I alat_agen/periksa.py json isian_profil/isian_P10_<n>.json` menunjukkan `salah 0`. Bila kamu membuka tab, tutup:
`AGEN_ID=P10_<n> PY -I alat_agen/tab.py tutup`.
Laporan akhir (singkat): jumlah entitas, isian terisi per entitas, angka OCR yang tidak dikutip karena rusak, dan
permintaan unduh manual (dengan nomornya).
