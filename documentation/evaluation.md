# Evaluasi Ontologi

Evaluasi dilakukan menggunakan Competency Question (CQ), DL Query, SPARQL Query, dan HermiT reasoner.

## Ringkasan

| Metode | Hasil |
|---|---|
| Competency Question | 3 kebutuhan informasi ditentukan |
| DL Query | Berhasil mengambil informasi peralatan, nilai, serta peserta |
| SPARQL Query | Berhasil mengambil informasi peralatan, nilai, kelompok usia, dan jenis kelamin |
| HermiT Reasoner | Ontologi diproses dalam 140 ms tanpa indikasi inkonsistensi |

## HermiT Reasoner

HermiT digunakan setelah pengujian query untuk memeriksa konsistensi dan melakukan reasoning.

Hasil *pre-computing inferences* mencakup:
- class hierarchy
- object property hierarchy
- data property hierarchy
- class assertions
- object property assertions
- same individuals

Hasil dokumentasi menunjukkan:

```text
Ontologies processed in 140 ms by HermiT
```

Ontologi berhasil diproses tanpa menunjukkan indikasi ketidakkonsistenan.

## Kesimpulan Evaluasi

Hasil evaluasi menunjukkan bahwa pengetahuan yang direpresentasikan dapat ditelusuri melalui DL Query dan SPARQL Query, sedangkan HermiT berhasil memproses ontologi untuk pemeriksaan konsistensi dan reasoning.
