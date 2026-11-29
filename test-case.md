# Test Case dan Hasil v1

Pengujian 27 dan 29 November 2026. Kriteria status: LULUS = semua hasil diharapkan terpenuhi; SEBAGIAN = hasil utama benar tetapi pelengkap tidak sesuai atau sebagian langkah tidak terdokumentasi; GAGAL = ada kondisi yang seharusnya ditolak tetapi lolos atau hasil utama bertentangan.

| ID | Level | Skenario | Hasil diharapkan | Hasil aktual | Bukti | Status |
|---|---|---|---|---|---|---|
| INT-01 | Integration | Signup ke Login | Akun tersimpan, sesi terbentuk, Login Berhasil tampil | Pendaftaran dan login berhasil; password hash bcrypt; email ganda diterima (D-12) | EV-01, EV-02, EV-03, EV-04 | LULUS |
| INT-02 | Integration | Login ke Muzakki | Data muzakki tampil di Detail Muzakki | Muzakki tersimpan, pesan Sukses, tampil di tabel | EV-05, EV-06, EV-07 | LULUS |
| INT-03 | Integration | Muzakki ke Bayar Zakat | Jiwa, uang, beras otomatis; rekap cocok | Rekap cocok (18 jiwa, 12 Kg, Rp390000) tetapi uang dan beras diketik manual (D-14); Ace 5 orang 12 Kg (D-03) | EV-11, EV-12, EV-13 | SEBAGIAN |
| INT-04 | Integration | Mustahik ke Distribusi | Hak sesuai kategori; total cocok | Rekap 6 mustahik 74 Kg cocok dengan jumlah hak; kategori dihapus tetap tampil di distribusi (D-15) | EV-14, EV-15, EV-16 | SEBAGIAN |
| INT-05 | Integration | Rekap ke Cetak Laporan | PDF terbentuk dengan angka sama dengan rekap | v1: Bayar Zakat dan Distribusi Fatal error vendor/autoload.php tidak ada (D-17, D-18), pada dua instalasi. Retest 29/11/2026 setelah composer install: kedua PDF terbentuk, angka sama dengan rekap (LULUS pada retest) | EV-23, EV-29, EV-32, EV-33, EV-34, EV-35 | GAGAL |
| SYS-01 | System | Validasi form (negatif) | Input tidak valid ditolak dengan pesan jelas | Kosong dan 0 ditolak tanpa pesan (D-11); huruf diblokir browser; -1 dan 1000 diterima (D-10); nama panjang kemungkinan terpotong | EV-05 s.d. EV-10, EV-27, EV-28, EV-31 | GAGAL |
| SYS-02 | System | Konsistensi data beras | Terdistribusi tidak melebihi terkumpul; 2,5 Kg x jiwa | Terkumpul 12 Kg, terdistribusi 74 Kg (D-01); Ace 5 orang 12 Kg (D-03) | EV-12, EV-13, EV-14 | GAGAL |
| SYS-03 | System | Usability | Tugas selesai tanpa bantuan; layout HP utuh | Navigasi dan tabel terpotong pada layar 440 px (D-16); uji 3 responden belum terdokumentasi; Accessibility 95 | EV-18, EV-19 | SEBAGIAN |
| SYS-04 | System | Kinerja | Rata-rata <= 1 dtk, p95 <= 2 dtk | ab 200 request c=20: 0 gagal, rata-rata 26,5 ms, p95 69 ms; Lighthouse 59/95/96/82 | EV-17, EV-18 | LULUS |
| SYS-05 | System | Keamanan dasar | Akses ditolak; input aman; password ter-hash; sesi hilang | (a) aman; (b) aman; (c) tag HTML dirender, GAGAL (D-13); (d) bcrypt aman; (e) aman; (f) akun iyus tidak ada, aman | EV-03, EV-07, EV-20, EV-24, EV-25, EV-26, EV-30 | GAGAL |
| UAT-01 | Acceptance | Amil mencatat zakat 3 jiwa uang | Total sesuai tarif per jiwa dan muncul di rekap | Tercatat dan muncul di rekap, tetapi nominal diketik manual | EV-11, EV-12, EV-13 | SEBAGIAN |
| UAT-02 | Acceptance | Distribusi tidak melebihi stok | Total distribusi tidak melebihi stok | 74 Kg melebihi 12 Kg; tidak ada pembatasan | EV-13, EV-14 | GAGAL |
| UAT-03 | Acceptance | Pengunjung tanpa login membuka halaman data | Diarahkan ke login, data tidak tampil | Dialihkan ke index.php?error=notLogin, kartu Akses Ditolak | EV-26 | LULUS |

Ringkasan: 13 test dieksekusi, 4 lulus, 4 sebagian, 5 gagal, pass rate 4/13 = 30,8%.

Retest 29/11/2026 (v2 parsial): INT-05 LULUS setelah composer install (EV-32 sampai EV-35).
