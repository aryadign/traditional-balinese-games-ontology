# SPARQL Query

SPARQL Query digunakan untuk mengambil pengetahuan berdasarkan pola hubungan antarentitas dalam ontologi.

> Prefix mengikuti namespace yang digunakan pada dokumentasi pengujian Protégé.

## CQ1 — Peralatan Macingklak

```sparql
PREFIX : <http://www.semanticweb.org/aryaadiguna/ontologies/2026/7/permainan-tradisional-bali#>

SELECT ?peralatan
WHERE {
    :Macingklak :menggunakanPeralatan ?peralatan .
}
```

Hasil: **6 peralatan**
- `Batu_kecil`
- `Ceroring`
- `Potongan_lidi`
- `Biji_buah-buahan`
- `Buah_es`
- `Buah_jeruk`

## CQ2 — Permainan dengan Nilai Toleransi

```sparql
PREFIX : <http://www.semanticweb.org/aryaadiguna/ontologies/2026/7/permainan-tradisional-bali#>

SELECT ?permainan
WHERE {
    ?permainan a :PermainanTradisional .
    ?permainan :memilikiNilai :Toleransi .
}
```

Hasil: **4 permainan**
- `Makebo-keboan`
- `Juru_Pencar`
- `Maloceng-locengan`
- `Penyu_Mataluh`

## CQ3 — Kelompok Usia dan Jenis Kelamin Peserta Macingklak

```sparql
PREFIX : <http://www.semanticweb.org/aryaadiguna/ontologies/2026/7/permainan-tradisional-bali#>

SELECT ?kelompokUsia ?jenisKelamin
WHERE {
    :Macingklak :dimainkanOleh ?peserta .
    ?peserta :memilikiKelompokUsia ?kelompokUsia .
    ?peserta :memilikiJenisKelamin ?jenisKelamin .
}
```

Hasil:

| kelompokUsia | jenisKelamin |
|---|---|
| `Usia_Anak-anak` | `Perempuan` |
| `Usia_Remaja` | `Perempuan` |
| `Usia_Dewasa` | `Perempuan` |
