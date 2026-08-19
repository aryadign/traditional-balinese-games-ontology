# DL Query

DL Query digunakan untuk menelusuri individu berdasarkan struktur class, object property, dan individual pada ontologi.

## CQ1 — Peralatan Macingklak

```text
Peralatan and inverse(menggunakanPeralatan) value Macingklak
```

Hasil: **6 peralatan**
- `Batu_kecil`
- `Biji_buah-buahan`
- `Buah_es`
- `Buah_jeruk`
- `Ceroring`
- `Potongan_lidi`

## CQ2 — Permainan dengan Nilai Toleransi

```text
PermainanTradisional and (memilikiNilai value Toleransi)
```

Hasil: **4 permainan**
- `Juru_Pencar`
- `Makebo-keboan`
- `Maloceng-locengan`
- `Penyu_Mataluh`

## CQ3 — Peserta Macingklak

### Usia Anak-anak
```text
{Macingklak} and
(dimainkanOleh some
  (memilikiKelompokUsia value Usia_Anak-anak
   and memilikiJenisKelamin value Perempuan))
```

### Usia Remaja
```text
{Macingklak} and
(dimainkanOleh some
  (memilikiKelompokUsia value Usia_Remaja
   and memilikiJenisKelamin value Perempuan))
```

### Usia Dewasa
```text
{Macingklak} and
(dimainkanOleh some
  (memilikiKelompokUsia value Usia_Dewasa
   and memilikiJenisKelamin value Perempuan))
```

Ketiga query menghasilkan `Macingklak` sebagai individu yang memenuhi kondisi yang diuji dengan jenis kelamin `Perempuan`.
