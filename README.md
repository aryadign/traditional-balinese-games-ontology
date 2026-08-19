# Ontologi Permainan Tradisional Bali

Ontologi untuk merepresentasikan pengetahuan **permainan tradisional Bali** secara terstruktur dan semantik menggunakan pendekatan **Methontology**.

## Deskripsi

Proyek ini merupakan implementasi ontologi permainan tradisional Bali yang dikembangkan berdasarkan pengetahuan dari buku *Permainan Rakyat Daerah Bali* yang diterbitkan oleh Kementerian Kebudayaan.

Ontologi diimplementasikan menggunakan **Protégé** dalam format **OWL** dan divisualisasikan menggunakan **OntoGraf**. Evaluasi dilakukan menggunakan **Competency Question (CQ)**, **DL Query**, **SPARQL Query**, dan **HermiT Reasoner**.

## Tujuan

Ontologi ini bertujuan untuk:

- Merepresentasikan pengetahuan permainan tradisional Bali secara terstruktur.
- Menghubungkan informasi permainan dengan peserta, peralatan, iringan, nilai, lokasi, waktu bermain, kelompok usia, dan jenis kelamin.
- Memungkinkan penelusuran pengetahuan menggunakan DL Query dan SPARQL.
- Menjadi dasar pengembangan sistem berbasis pengetahuan untuk dokumentasi dan eksplorasi permainan tradisional Bali.

## Struktur Ontologi

Hasil implementasi ontologi terdiri atas:

| Komponen | Jumlah |
|---|---:|
| Class | 14 |
| Subclass | 5 |
| Object Property | 8 |
| Data Property | 1 |
| Individual | 91 |

### Class Utama

- `PermainanTradisional`
- `Peserta`
- `Peralatan`
- `Iringan`
- `Nilai`
- `JenisKelamin`
- `KelompokUsia`
- `Lokasi`
- `WaktuBermain`

### Subclass

- `IringanInstrumental`
- `IringanVokal`
- `NilaiBudaya`
- `NilaiPendidikan`
- `NilaiSosial`

### Object Property

- `dimainkanDi`
- `dimainkanOleh`
- `dimainkanPadaWaktu`
- `memilikiIringan`
- `memilikiJenisKelamin`
- `memilikiKelompokUsia`
- `memilikiNilai`
- `menggunakanPeralatan`

### Data Property

- `namaPermainan`

## Evaluasi

Evaluasi dilakukan menggunakan tiga Competency Question:

1. Apa peralatan yang digunakan Macingklak?
2. Permainan apa yang memiliki nilai Toleransi?
3. Apa kelompok usia dan jenis kelamin peserta Macingklak?

Hasil pengujian:

- DL Query berhasil mengambil 6 peralatan untuk Macingklak.
- DL Query berhasil mengambil 4 permainan yang memiliki nilai Toleransi.
- SPARQL Query berhasil mengambil informasi peralatan, nilai, kelompok usia, dan jenis kelamin peserta.
- HermiT Reasoner berhasil memproses ontologi dalam **140 ms** tanpa menunjukkan indikasi ketidakkonsistenan.

Detail query dan hasil pengujian tersedia pada folder [`documentation/`](documentation/).

## Struktur Repository

```text
.
├── ontology/
│   └── permainan-tradisional-bali.owl
├── documentation/
│   ├── ontology-structure.md
│   ├── competency-questions.md
│   ├── dl-query.md
│   ├── sparql-query.md
│   └── evaluation.md
├── README.md
└── .gitignore
```

> Sesuaikan nama file OWL pada struktur di atas dengan nama file `.owl` yang digunakan di repository.

## Teknologi

- **Protégé** — pengembangan dan implementasi ontologi
- **OWL** — format representasi ontologi
- **OntoGraf** — visualisasi struktur ontologi
- **HermiT Reasoner** — pemeriksaan konsistensi dan reasoning
- **DL Query** — penelusuran pengetahuan berbasis deskripsi logika
- **SPARQL** — pengambilan pengetahuan berdasarkan pola hubungan

## Sumber Pengetahuan

Pengetahuan utama diperoleh dari buku:

*Permainan Rakyat Daerah Bali*, diterbitkan oleh Kementerian Kebudayaan.

## Dokumentasi

Dokumentasi teknis tersedia di folder [`documentation/`](documentation/), meliputi:

- Struktur class dan subclass.
- Object property dan data property.
- Competency Question.
- DL Query beserta hasilnya.
- SPARQL Query beserta hasilnya.
- Evaluasi menggunakan HermiT Reasoner.

## Penelitian

Proyek ini dikembangkan sebagai bagian dari penelitian:

**“Pengembangan Ontologi untuk Representasi Pengetahuan Permainan Tradisional Bali Menggunakan Methontology”**

Program Studi Informatika, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Udayana.
