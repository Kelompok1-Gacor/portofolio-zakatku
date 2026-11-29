# Metrik dan KPI v1

| Indikator | Sumber | Nilai v1 | Target | Status |
|---|---|---|---|---|
| Pass rate | 4 / 13 | 30,8% | >= 90% | Merah |
| Test executed ratio | 13 / 13 | 100% | 100% | Hijau |
| Cakupan modul diuji | 6 / 6 | 100% | 100% | Hijau |
| Waktu respons rata-rata (ab, c=20) | EV-17 | 26,5 ms | <= 1000 ms | Hijau |
| Waktu respons p95 | EV-17 | 69 ms | <= 2000 ms | Hijau |
| Error rate uji singkat | 0 / 200 | 0% | <= 1% | Hijau |
| Defect Tinggi/Kritis terbuka | defect log | 2 | 0 | Merah |
| Lighthouse Performance (mobile) | EV-18 | 59 | pita Lighthouse | Kuning |
| Lighthouse Accessibility | EV-18 | 95 | pita Lighthouse | Hijau |
| Total defect | defect log | 18 (2 Tinggi, 9 Sedang, 7 Rendah) | - | Informasi |
| DRE | E/(E+D) | tidak dihitung (belum ada rilis) | - | - |
| Defect density | defect/KLOC | tidak dihitung (jumlah baris kode belum ada) | - | - |

![Pareto](pareto.png)

Pareto: Konfigurasi/dependensi/dokumen/error 6 (33,3%), Logika bisnis/data 5 (61,1%), Validasi/keamanan 4 (83,3%), UI/bahasa/responsif 3 (100%).
