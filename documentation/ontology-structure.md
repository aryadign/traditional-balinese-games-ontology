# Struktur Ontologi

## Deskripsi
Ontologi dikembangkan untuk merepresentasikan pengetahuan permainan tradisional Bali menggunakan Methontology. Implementasi dilakukan dengan Protégé dalam format OWL dan divisualisasikan menggunakan OntoGraf.

## Komponen
| Komponen | Jumlah |
|---|---:|
| Class | 14 |
| Subclass | 5 |
| Object Property | 8 |
| Data Property | 1 |
| Individual | 91 |

## Class Utama
- `PermainanTradisional`
- `Peserta`
- `Peralatan`
- `Iringan`
- `Nilai`
- `JenisKelamin`
- `KelompokUsia`
- `Lokasi`
- `WaktuBermain`

## Subclass
- `IringanInstrumental` → `Iringan`
- `IringanVokal` → `Iringan`
- `NilaiBudaya` → `Nilai`
- `NilaiPendidikan` → `Nilai`
- `NilaiSosial` → `Nilai`

## Object Property
- `dimainkanDi`
- `dimainkanOleh`
- `dimainkanPadaWaktu`
- `memilikiIringan`
- `memilikiJenisKelamin`
- `memilikiKelompokUsia`
- `memilikiNilai`
- `menggunakanPeralatan`

## Data Property
- `namaPermainan`

## Individual
Individual merepresentasikan entitas spesifik seperti permainan, peserta, peralatan, iringan, jenis kelamin, kelompok usia, lokasi, waktu bermain, dan nilai. Secara keseluruhan terdapat **91 individual**.

## Visualisasi
OntoGraf digunakan untuk memperlihatkan hierarki class, subclass, serta hubungan antarkonsep melalui object property.
