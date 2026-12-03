# Modul `math` — Matematika

Modul `math` menyediakan konstanta dan fungsi matematika. Semua fungsi tersedia dalam dua gaya nama: nama Inggris (kompatibel dengan Python, mis. `sqrt`) dan nama Indonesia (mis. `akar`). Keduanya memanggil fungsi yang sama.

## Impor

```renzmc
// Impor fungsi tertentu
dari renzmc.library.math impor akar, pangkat, pi

// Impor semua isi modul
dari renzmc.library.math impor *

// Impor modul dengan alias
impor renzmc.library.math sebagai math
tampilkan math.pi
```

> **Catatan:** `dari math impor ...` juga dikenali sebagai singkatan, tetapi bentuk lengkap `renzmc.library.math` lebih eksplisit dan disarankan.

## Konstanta

| Nama | Nilai | Keterangan |
|------|-------|------------|
| `pi` | `3.141592653589793` | Konstanta π |
| `e` | `2.718281828459045` | Bilangan Euler |
| `tau` | `6.283185307179586` | 2π |
| `inf` | `inf` | Tak terhingga positif |
| `nan` | `nan` | Not-a-Number |

```renzmc
dari renzmc.library.math impor pi, e, tau, inf, nan
tampilkan pi          // 3.141592653589793
tampilkan tau         // 6.283185307179586
tampilkan e ** 2      // 7.38905609893065
tampilkan inf         // inf
tampilkan nan         // nan
```

## Fungsi Umum

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `abs(x)` | `nilai_absolut(x)` | Nilai absolut |
| `round(x, digits=0)` | — | Pembulatan ke `digits` desimal |
| `pow(base, exp)` | `pangkat(base, exp)` | Perpangkatan |
| `sqrt(x)` | `akar(x)` | Akar kuadrat |
| `ceil(x)` | `pembulatan_atas(x)` | Pembulatan ke atas |
| `floor(x)` | `pembulatan_bawah(x)` | Pembulatan ke bawah |
| `trunc(x)` | — | Potong bagian desimal |
| `fsum(iterable)` | `jumlah_presisi(iterable)` | Jumlah dengan presisi tinggi |
| `factorial(n)` | `faktorial(n)` | Faktorial |
| `gcd(a, b)` | — | Faktor persekutuan terbesar |
| `lcm(a, b)` | — | Kelipatan persekutuan terkecil |

```renzmc
dari renzmc.library.math impor akar, pangkat, faktorial, pembulatan_atas
tampilkan akar(16)          // 4.0
tampilkan pangkat(2, 10)    // 1024.0
tampilkan faktorial(5)      // 120
tampilkan pembulatan_atas(4.2)  // 5
```

## Trigonometri

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `sin(x)` | `sinus(x)` | Sinus (radian) |
| `cos(x)` | `cosinus(x)` | Cosinus (radian) |
| `tan(x)` | `tangen(x)` | Tangen (radian) |
| `asin(x)` | — | Arc sinus |
| `acos(x)` | — | Arc cosinus |
| `atan(x)` | — | Arc tangen |
| `atan2(y, x)` | — | Arc tangen dua argumen |
| `degrees(x)` | `derajat(x)` | Radian → derajat |
| `radians(x)` | `radian(x)` | Derajat → radian |

```renzmc
dari renzmc.library.math impor sinus, pi, derajat, radian
tampilkan sinus(pi / 2)     // 1.0
tampilkan derajat(pi)       // 180.0
tampilkan radian(180)       // 3.141592653589793
```

## Logaritma & Eksponensial

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `log(x, base=e)` | `logaritma(x, base=e)` | Logaritma basis bebas |
| `log10(x)` | — | Logaritma basis 10 |
| `log2(x)` | — | Logaritma basis 2 |
| `ln(x)` | `logaritma_natural(x)` | Logaritma natural |

```renzmc
dari renzmc.library.math impor logaritma, log10, log2, logaritma_natural, e
tampilkan logaritma(100, 10)      // 2.0
tampilkan log10(1000)             // 3.0
tampilkan log2(8)                 // 3.0
tampilkan logaritma_natural(e)    // 1.0
```

## Hiperbolik

`sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh` — fungsi hiperbolik standar.

```renzmc
dari renzmc.library.math impor sinh, cosh
tampilkan sinh(0)    // 0.0
tampilkan cosh(0)    // 1.0
```

## Pemeriksaan Nilai Khusus

| Fungsi | Deskripsi |
|--------|-----------|
| `isfinite(x)` | `True` jika bukan `inf`/`nan` |
| `isinf(x)` | `True` jika tak terhingga |
| `isnan(x)` | `True` jika NaN |
| `copysign(x, y)` | Nilai `x` dengan tanda dari `y` |
| `frexp(x)` | Pecah menjadi `(mantissa, eksponen)` |
| `ldexp(x, i)` | `x * 2**i` |

```renzmc
dari renzmc.library.math impor inf, nan, isinf, isnan, isfinite
tampilkan isinf(inf)       // True
tampilkan isnan(nan)       // True
tampilkan isfinite(10)     // True
```

## Contoh Lengkap

```renzmc
dari renzmc.library.math impor akar, pangkat, pi

fungsi luas_lingkaran(r):
    hasil pi * pangkat(r, 2)
selesai

fungsi jarak(x1, y1, x2, y2):
    dx itu x2 - x1
    dy itu y2 - y1
    hasil akar(pangkat(dx, 2) + pangkat(dy, 2))
selesai

tampilkan luas_lingkaran(7)        // 153.93804002589985
tampilkan jarak(0, 0, 3, 4)        // 5.0
```

## Catatan

- Semua sudut pada fungsi trigonometri menggunakan **radian**, bukan derajat.
- `akar(x)` mengembalikan `float`, bahkan untuk kuadrat sempurna (`akar(16)` → `4.0`).
- `faktorial(n)` hanya menerima bilangan bulat non-negatif.
- Untuk operasi matriks atau statistik lanjutan, gunakan modul `statistics` atau integrasi Python (`panggil_python numpy...`).
