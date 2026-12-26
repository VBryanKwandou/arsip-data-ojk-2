# Tugas P11 (26 Des 2026 sore): situs resmi 7 penyelenggara aktif yang tabnya gagal dibuka di P9

Aturan dan langkah SAMA dengan `tugas/TUGAS_P9.md` (baca seluruhnya), dengan perbedaan berikut:
- Masukan: `tugas/daftar_P11_<n>.json`. Keluaran: `isian_profil/isian_P11_<n>.json` dengan `"batch": "P11_<n>"`.
- `AGEN_ID=P11_<n>` (bukan P9). Skrip bantu di `tugas/skrip_agen/P11_<n>/`. DILARANG memakai folder scratchpad/Temp.
- Fokus pada langkah 2-4 TUGAS_P9 (situs resmi di tab milikmu sendiri): beranda (TKB90 dengan tanggal, tahun berdiri,
  logo dengan teks keanggotaan AFPI/AFSI, ISO 27001), halaman tentang kami/manajemen/tata kelola/pemegang saham, dan
  laporan keuangan tahunan (unduh PDF dengan `PY -I alat_agen/ambil.py <KODE> <url_pdf> lk_<tahun>`).
  Paling banyak 10 kali buka halaman per entitas. Simpan setiap halaman yang dikutip (`tab.py simpan <KODE> <label>`)
  dan kutip dari berkas txt hasil simpan di `sumber_halaman/`.
- Laporan keuangan baru yang diunduh: grep catatan "Umum" (akta pendirian, AHU, kedudukan) dan "Modal saham" (pemegang
  saham, persentase, modal ditempatkan dan disetor). Angka atau nama yang tidak jelas pemetaannya jangan dikutip.
- Nama PT lama: kalau situs resmi menyatakan nama PT berubah (misal "PT A berubah nama menjadi PT B"), dokumen atas nama
  lama itu milik entitas yang sama dan boleh dikutip; sebutkan nama lama di `isi`.
- Captcha atau pemeriksaan keamanan (Cloudflare, "Saya bukan robot"): JANGAN dilewati dan jangan diklik. Catat permintaan
  unduh manual (paling banyak 2 per entitas) dan tulis nomor yang dicetak perintah itu di `penelusuran`.
- Selesai bila `PY -I alat_agen/periksa.py json isian_profil/isian_P11_<n>.json` menunjukkan `salah 0`, lalu
  `AGEN_ID=P11_<n> PY -I alat_agen/tab.py tutup`.
