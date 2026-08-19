# Competency Questions

Competency Question (CQ) digunakan sebagai acuan kebutuhan informasi yang harus dapat dijawab oleh ontologi.

| Kode | Competency Question |
|---|---|
| CQ1 | Apa peralatan yang digunakan Macingklak? |
| CQ2 | Permainan apa yang memiliki nilai Toleransi? |
| CQ3 | Apa kelompok usia dan jenis kelamin peserta Macingklak? |

### Fokus Pengujian
- **CQ1:** hubungan `Macingklak` dengan `Peralatan` melalui `menggunakanPeralatan`.
- **CQ2:** hubungan permainan dengan `Nilai` melalui `memilikiNilai`.
- **CQ3:** hubungan permainan dengan peserta, kelompok usia, dan jenis kelamin melalui `dimainkanOleh`, `memilikiKelompokUsia`, dan `memilikiJenisKelamin`.

CQ selanjutnya diuji menggunakan DL Query dan SPARQL Query.
