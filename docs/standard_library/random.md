# Modul `random` — Bilangan & Pilihan Acak

Modul `random` menghasilkan bilangan acak, memilih elemen secara acak, mengocok daftar, dan menyediakan berbagai distribusi probabilitas. Tersedia nama Inggris dan Indonesia.

## Impor

```renzmc
dari renzmc.library.random impor acak, acak_bulat, pilih_acak
dari renzmc.library.random impor *
```

## Bilangan Acak

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `random()` | `acak()` | Float `0.0 ≤ x < 1.0` |
| `randint(a, b)` | `acak_bulat(a, b)` | Integer `a ≤ x ≤ b` (inklusif) |
| `randrange(start, stop, step)` | `rentang_acak(...)` | Integer dari rentang |
| `uniform(a, b)` | `seragam(a, b)` | Float dalam `[a, b]` |
| `triangular(low, high, mode)` | `segitiga(...)` | Distribusi segitiga |

```renzmc
dari renzmc.library.random impor acak, acak_bulat, seragam

tampilkan acak()               // contoh: 0.6394267984578837
tampilkan acak_bulat(1, 10)    // contoh: 2
tampilkan seragam(1.0, 5.0)    // contoh: 3.42
```

## Memilih Elemen

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `choice(seq)` | `pilih_acak(seq)` | Satu elemen acak |
| `choices(seq, weights=None, k=1)` | `banyak_pilihan(...)` | `k` elemen (boleh berulang) |
| `sample(seq, k)` | `contoh_acak(seq, k)` | `k` elemen unik |
| `shuffle(list)` | `acak_urutan(list)` | Kocok **di tempat** |

```renzmc
dari renzmc.library.random impor pilih_acak, contoh_acak, banyak_pilihan, acak_urutan

tampilkan pilih_acak(["a", "b", "c"])       // contoh: a
tampilkan contoh_acak([1, 2, 3, 4, 5], 2)   // contoh: [3, 2]
tampilkan banyak_pilihan(["x", "y"], k=3)   // contoh: ['x', 'y', 'x']

data itu [1, 2, 3, 4, 5]
acak_urutan(data)
tampilkan data   // contoh: [4, 1, 3, 5, 2]
```

> `acak_urutan` mengubah daftar aslinya dan **tidak** mengembalikan daftar baru.

## Pilihan Berbobot

```renzmc
dari renzmc.library.random impor banyak_pilihan

// "a" 3x lebih sering dari "b"
hasil itu banyak_pilihan(["a", "b"], weights=[3, 1], k=5)
tampilkan hasil
```

## Seed & Reproduksibilitas

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `seed(a=None)` | `inisialisasi(a=None)` | Tetapkan seed |
| `getstate()` | `dapatkan_keadaan()` | Ambil status generator |
| `setstate(state)` | `atur_keadaan(state)` | Pulihkan status |
| `randbytes(n)` | `byte_acak(n)` | `n` byte acak |

```renzmc
dari renzmc.library.random impor inisialisasi, acak_bulat

inisialisasi(42)
tampilkan acak_bulat(1, 100)   // hasil deterministik
inisialisasi(42)
tampilkan acak_bulat(1, 100)   // nilai sama seperti di atas
```

## Distribusi Probabilitas

| Fungsi Inggris | Nama Indonesia |
|----------------|----------------|
| `gauss(mu, sigma)` | `distribusi_gauss` |
| `normalvariate(mu, sigma)` | `distribusi_normal` |
| `expovariate(lambd)` | `distribusi_eksponensial` |
| `gammavariate(alpha, beta)` | `distribusi_gamma` |
| `betavariate(alpha, beta)` | `distribusi_beta` |
| `lognormvariate(mu, sigma)` | `distribusi_log_normal` |
| `paretovariate(alpha)` | `distribusi_pareto` |
| `weibullvariate(alpha, beta)` | `distribusi_weibull` |
| `vonmisesvariate(mu, kappa)` | `distribusi_von_mises` |

```renzmc
dari renzmc.library.random impor distribusi_gauss
tampilkan distribusi_gauss(0, 1)   // contoh: 0.12
```

## Kelas

`Random` (`generator_acak`) dan `SystemRandom` (`generator_sistem`) tersedia untuk membuat generator terpisah dengan status sendiri.

```renzmc
dari renzmc.library.random impor generator_acak
gen itu generator_acak(123)
tampilkan gen.randint(1, 6)
```

## Contoh Lengkap: Dadu

```renzmc
dari renzmc.library.random impor acak_bulat

fungsi lempar_dadu():
    hasil acak_bulat(1, 6)
selesai

frekuensi itu {}
untuk i dari 1 sampai 100
    angka itu lempar_dadu()
    jika angka dalam kunci(frekuensi)
        frekuensi[angka] itu frekuensi[angka] + 1
    kalau tidak
        frekuensi[angka] itu 1
    selesai
selesai
tampilkan frekuensi
```

## Catatan

- `acak_bulat(a, b)` **inklusif** pada kedua ujung, berbeda dengan `range`.
- Gunakan `inisialisasi` agar hasil dapat direproduksi untuk pengujian.
- Untuk keperluan keamanan (token, kata sandi), gunakan `SystemRandom`/`generator_sistem` atau modul `secrets` Python.
- `contoh_acak` gagal jika `k` lebih besar dari panjang urutan.
