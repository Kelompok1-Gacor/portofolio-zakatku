# Refleksi Tim (Siklus Gibbs)

Bagian yang bergantung pada pengalaman pribadi tim ditandai TODO dan wajib ditulis sendiri oleh anggota kelompok.

## 1. Description (apa yang terjadi)
Tim menguji ZakatKu v1 pada 27 dan 29 November 2026 dengan 13 test case. Hasilnya 4 lulus, 4 sebagian, 5 gagal (pass rate 30,8%) dan 18 defect, termasuk 2 defect Tinggi: stok beras (D-01) dan Cetak Laporan yang gagal (D-17). Keputusan v1: No-Go.

## 2. Feelings (perasaan)
TODO tim: tuliskan perasaan saat menemukan banyak defect dan saat error cetak muncul.

## 3. Evaluation (baik dan buruk)
Baik: bukti screenshot per test, kinerja baik, password aman, pengalihan akses tanpa login berfungsi. Kurang: sebagian langkah tidak terdokumentasi sejak awal (uji 3 responden), data baseline (kategori mustahik) berubah saat uji hapus.

## 4. Analysis (mengapa)
Akar masalah dominan ada pada konfigurasi dan dependensi (6 dari 18 defect) serta celah requirement antar modul (stok beras). Ini menunjukkan perlunya checklist instalasi dan requirement lintas modul.

## 5. Conclusion (kesimpulan)
Pengujian terstruktur dengan ID bukti membuat keputusan No-Go dapat dipertanggungjawabkan.

## 6. Action plan (rencana)
Cadangkan database sebelum uji, jadwalkan semua test sejak awal, perbaiki D-17, D-05, D-06 lebih dulu, lalu lanjutkan D-13, D-10, D-12, dan D-01. TODO tim: sesuaikan dengan rencana nyata.

## Start - Stop - Continue
Start: backup database, requirement lintas modul, peer review lebih awal. Stop: mengubah data baseline tanpa catatan, validasi hanya di browser. Continue: dokumentasi per test dan ID bukti.
