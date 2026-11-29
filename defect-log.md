# Defect Log v1

Semua defect berstatus Open pada v1. Perbarui kolom Status v2 setelah perbaikan dan retest.

| ID | Modul | Temuan | Bukti | Severity | Status v1 | Status v2 |
|---|---|---|---|---|---|---|
| D-01 | Distribusi / Bayar Zakat | Beras terdistribusi 74 Kg melebihi beras terkumpul 12 Kg; distribusi tidak dibatasi stok; laporan PDF memuat Mustahik Lainnya 22 Kg sehingga total distribusi 96 Kg | EV-13, EV-14, EV-35 | Tinggi | Open | belum diperiksa |
| D-02 | Mustahik | Kategori Mampu (hak 4 Kg) berstatus penerima zakat; bukan golongan asnaf | EV-15 | Sedang | Open | belum diperiksa |
| D-03 | Bayar Zakat | Ace Hermawan 5 orang tercatat 12 Kg, seharusnya 12,5 Kg pada 2,5 Kg/jiwa | EV-12 | Sedang | Open | belum diperiksa |
| D-04 | Bayar Zakat | Format uang Rp. 180000 dan Rp.390000 tanpa pemisah ribuan dan tidak konsisten | EV-12, EV-13 | Rendah | Open | belum diperiksa |
| D-05 | Konfigurasi | $path tertulis permanen http://localhost/zakatfitrah; README menyebut /zakatku | SRC-01, SRC-04 | Sedang | Open | belum diperiksa |
| D-06 | Dokumentasi | README mencantumkan akun bawaan iyus/12345, padahal akun tidak ada di database | EV-03, EV-20, SRC-04 | Rendah | Open | belum diperiksa |
| D-07 | UI / bahasa | Campuran Indonesia-Inggris dan placeholder Jumlah Tanggupan | EV-07, EV-12 | Rendah | Open | belum diperiksa |
| D-08 | Front-end | Font Awesome dimuat lewat kit dan cdnjs; link favicon ganda; link CSS di dalam main | SRC-01, SRC-02, SRC-03, EV-21 | Rendah | Open | belum diperiksa |
| D-09 | Dokumentasi | README menyebut Bootstrap padahal tidak dipakai | SRC-01, SRC-04 | Rendah | Open | belum diperiksa |
| D-10 | Muzakki | Jumlah tanggungan -1 dan 1000 diterima dan tersimpan | EV-05, EV-06, EV-07 | Sedang | Open | belum diperiksa |
| D-11 | Muzakki | Input kosong dan 0 ditolak tanpa pesan di halaman; 0 dianggap kosong | EV-08, EV-09 | Rendah | Open | belum diperiksa |
| D-12 | Signup | Email yang sama dipakai dua akun; email salah ketik diterima | EV-03, EV-04 | Sedang | Open | belum diperiksa |
| D-13 | Muzakki | Nama berisi tag HTML dirender sebagai huruf tebal (tidak di-escape) | EV-07 | Sedang | Open | belum diperiksa |
| D-14 | Bayar Zakat | Uang dan beras diketik manual, bertentangan dengan klaim Perhitungan otomatis; halaman formulir tanpa gaya seragam | EV-11, SS-04 | Sedang | Open | belum diperiksa |
| D-15 | Mustahik / Distribusi | Kategori yang masih dipakai dapat dihapus; rekap kategori menjadi kosong | EV-14, EV-15, EV-16 | Sedang | Open | belum diperiksa |
| D-16 | Responsif | Layar 440 px: navigasi terpotong dan tabel Bayar Zakat perlu digeser | EV-19 | Rendah | Open | belum diperiksa |
| D-17 | Cetak Laporan | Cetak Laporan Bayar Zakat dan Distribusi gagal total pada dua instalasi: vendor/autoload.php tidak ada; README tanpa composer install | EV-23, EV-29, SRC-04, SRC-05 | Tinggi | Open | Retest lulus 29/11/2026 (EV-32..EV-35); commit README menunggu |
| D-18 | Konfigurasi / keamanan | Warning dan Fatal error PHP tampil ke pengguna beserta path server | EV-23 | Sedang | Open | belum diperiksa |
| D-19 | Cetak Laporan | Teks laporan PDF memuat tanggal Hijriah tertanam permanen (tgl 30 Bulan Ramadhan tahun 1443) dan salah ketik (poin point sebegai berikut) | EV-34, EV-35 | Rendah | Open (temuan saat retest) | belum diperiksa |
