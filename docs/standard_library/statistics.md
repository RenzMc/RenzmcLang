# Modul `statistics` — Statistik

Modul `statistics` menghitung ukuran statistik deskriptif dari kumpulan data numerik: rata-rata, median, modus, deviasi standar, variansi, kuantil, dan lainnya. Tersedia nama Inggris dan Indonesia.

## Impor

```renzmc
dari renzmc.library.statistics impor rata_rata, nilai_tengah, deviasi_standar
dari renzmc.library.statistics impor *
```

## Ukuran Pemusatan

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `mean(data)` | `rata_rata(data)` | Rata-rata aritmetika |
| `fmean(data)` | `rata_rata_cepat(data)` | Rata-rata float cepat |
| `median(data)` | `nilai_tengah(data)` | Median |
| `mode(data)` | `modus(data)` | Nilai paling sering |
| `multimode(data)` | `banyak_modus(data)` | Semua modus |
| `geometric_mean(data)` | `rata_rata_geometrik(data)` | Rata-rata geometrik |
| `harmonic_mean(data, weights=None)` | `rata_rata_harmonik(...)` | Rata-rata harmonik |

```renzmc
dari renzmc.library.statistics impor rata_rata, nilai_tengah, modus

data itu [10, 20, 30, 40, 50]
tampilkan rata_rata(data)      // 30
tampilkan nilai_tengah(data)   // 30
tampilkan modus([1, 2, 2, 3])  // 2
```

## Ukuran Penyebaran

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `stdev(data, xbar=None)` | `deviasi_standar(...)` | Deviasi standar sampel |
| `pstdev(data, mu=None)` | `deviasi_standar_populasi(...)` | Deviasi standar populasi |
| `variance(data, xbar=None)` | `variansi(...)` | Variansi sampel |
| `pvariance(data, mu=None)` | `variansi_populasi(...)` | Variansi populasi |
| `range_data(data)` | `rentang_data(data)` | Maks − min |
| `cv(data)` | `koefisien_variasi(data)` | Deviasi / rata-rata |
| `z_score(x, data)` | `nilai_z(x, data)` | Skor-z |

```renzmc
dari renzmc.library.statistics impor deviasi_standar, variansi, rentang_data

data itu [10, 20, 30, 40, 50]
tampilkan deviasi_standar(data)   // 15.811388300841896
tampilkan variansi(data)          // 250
tampilkan rentang_data(data)      // 40
```

## Kuantil

`quantiles(data, n=4)` / `kuantil(data, n=4)` membagi data menjadi `n` bagian dan mengembalikan `n-1` titik potong.

```renzmc
dari renzmc.library.statistics impor kuantil

data itu [10, 20, 30, 40, 50]
tampilkan kuantil(data, 4)   // [15.0, 30.0, 45.0]
```

## Contoh Lengkap: Ringkasan Nilai

```renzmc
dari renzmc.library.statistics impor rata_rata, nilai_tengah, deviasi_standar, rentang_data

fungsi ringkas(nilai):
    hasil {
        "rata_rata": rata_rata(nilai),
        "median": nilai_tengah(nilai),
        "stdev": deviasi_standar(nilai),
        "rentang": rentang_data(nilai)
    }
selesai

nilai_ujian itu [78, 85, 90, 66, 92, 88]
tampilkan ringkas(nilai_ujian)
```

## Catatan

- `stdev`/`variance` mengasumsikan **sampel** (pembagi `n-1`); gunakan `pstdev`/`pvariance` untuk **populasi** (pembagi `n`).
- Data harus berisi minimal dua nilai untuk `stdev`/`variance`.
- `modus` melempar `StatisticsError` jika tidak ada nilai yang berulang; gunakan `banyak_modus` bila memungkinkan lebih dari satu modus.
- Semua fungsi menerima list/tuple angka; hasil berupa `float` kecuali `modus` (nilai asli).
- `koefisien_variasi` berguna membandingkan sebaran antar dataset dengan skala berbeda.
