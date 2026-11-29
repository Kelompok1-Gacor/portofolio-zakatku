# Portofolio Testing: ZakatKu

Evaluasi kualitas dan kesiapan go-live aplikasi ZakatKu (zakat fitrah digital, PHP + MySQL).
Mata kuliah Testing dan Implementasi Sistem, UIN Sulthan Thaha Saifuddin Jambi.
Dosen pengampu: Fatimah Felawati, S.Kom., M.Kom.

Aplikasi sumber: https://github.com/Zeustika/Zakatku (karya pihak lain, diunduh tim untuk diuji; sumber dicantumkan sesuai ketentuan etika). Repository fork tim untuk perbaikan v2: https://github.com/Kelompok1-Gacor/Zakatku (v1 pada tag `v1.0-baseline`, v2 pada tag `v2.0`).

## Anggota dan peran
| Nama | NIM | Peran |
|---|---|---|
| Yunisya Adryani | 701240034 | Test Lead merangkap Implementation Lead |
| Novi Yanti | 701240038 | Integration/System Tester |
| Pasha Nurul Ain | 701240054 | Quality Analyst merangkap Documentation Lead |

Kontribusi tiap anggota dapat ditelusuri dari riwayat commit (`git log --author`).

## Ringkasan hasil v1
13 test case dieksekusi: 4 lulus, 4 sebagian, 5 gagal; pass rate 30,8%. 18 defect (2 Tinggi, 9 Sedang, 7 Rendah). Keputusan v1: **No-Go**. Status v2 (parsial): retest INT-05 setelah composer install lulus pada 29/11/2026 (EV-32 sampai EV-35); perbaikan lain belum dilaksanakan. Lihat 04-defect-log (kolom Status v2) dan laporan Bagian N. D-19 ditemukan saat retest dan dihitung pada pengukuran v2.

## Cara menelusuri bukti
1. Mulai dari `05-laporan/Laporan_Evaluasi_ZakatKu.pdf` (ringkasan eksekutif di halaman awal).
2. Setiap angka merujuk ID bukti (EV-xx). Buka `03-evidence/INDEX.md` untuk memetakan ID ke file gambar.
3. Test case dan hasil: `02-test-case/`. Defect: `04-defect-log/`. KPI dan Pareto: `06-metrik/`.

## Struktur
```
01-test-plan/   rencana uji
02-test-case/   test case dan hasil (md, csv)
03-evidence/    screenshot EV-01..EV-35, SS-04, PR-01
04-defect-log/  defect log v1 dan status v2
05-laporan/     laporan akhir (docx, pdf)
06-metrik/      KPI, Pareto
07-refleksi/    refleksi Gibbs, Start-Stop-Continue
```

## Pernyataan penggunaan AI
Kerangka laporan, templat test case, rancangan quality checklist, serta analisis kode dan screenshot disusun dengan bantuan Claude (Anthropic). Pengujian dijalankan dan screenshot diambil oleh anggota kelompok; seluruh angka ditelusuri ke bukti EV.
