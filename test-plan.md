# Test Plan ZakatKu

## Tujuan
Menilai kesiapan go-live ZakatKu v1 dan membuktikan perbaikan pada v2.

## Objek dan lingkungan
Aplikasi web ZakatKu (PHP native, MySQL). Windows, Google Chrome, XAMPP (Apache 2.4.71), data uji dummy. Alamat uji http://localhost/zakatfitrah.

## Ruang lingkup
Diuji: signup, login, logout, Muzakki, Mustahik, Bayar Zakat, Distribusi, Cetak Laporan, validasi form, keamanan dasar, kinerja dasar, tampilan HP.
Tidak diuji: payment gateway (tidak ada), uji keamanan mendalam.

## Level dan jumlah test
5 Integration (INT-01..05), 5 System (SYS-01..05, termasuk kinerja, keamanan, usability), 3 Acceptance (UAT-01..03). Detail di 02-test-case.

## Peran
Yunisya Adryani: Test Lead merangkap Implementation Lead. Novi Yanti: Integration/System Tester. Pasha Nurul Ain: Quality Analyst merangkap Documentation Lead.

## Alat
Browser DevTools, Lighthouse, ApacheBench (ab), phpMyAdmin, ISO/IEC 25010 sebagai model kualitas.

## Kriteria berhasil
Semua test dijalankan dengan bukti; pass rate >= 90%; tidak ada defect Tinggi/Kritis terbuka.

## Jadwal
Uji v1 27 dan 29 November 2026; perbaikan v2 dan regression mengikuti.
