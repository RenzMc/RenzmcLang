# JIT Compiler RenzMcLang

RenzMcLang menyertakan JIT (Just-In-Time) compiler opsional berbasis [Numba](https://numba.pydata.org/). JIT dapat mempercepat fungsi numerik yang berat perulangan dengan mengompilasinya ke kode mesin.

Dokumen ini menjelaskan cara kerja, batasan, dan penggunaan JIT secara akurat.

## 1. Prasyarat

JIT hanya aktif jika modul `numba` tersedia:

```bash
pip install "numba>=0.57.0"
```

Jika Numba tidak terpasang, RenzMcLang tetap berjalan normal. Semua fungsi JIT akan jatuh ke eksekusi interpretasi biasa (fallback), sehingga hasil program tetap benar meskipun tanpa percepatan.

## 2. Cara Kerja

JIT compiler menganalisis fungsi sebelum eksekusi:

1. **Deteksi fungsi numerik** — fungsi harus beroperasi pada angka.
2. **Analisis kompleksitas** — fungsi harus memiliki perulangan atau lebih dari lima operasi.
3. **Deteksi rekursi** — fungsi rekursif **tidak** dikompilasi.
4. **Generasi kode Python** dari AST RenzMcLang.
5. **Kompilasi dengan Numba** (`numba.jit`).
6. **Caching** — hasil kompilasi disimpan agar tidak diulang.

Jika salah satu syarat tidak terpenuhi, fungsi dijalankan secara interpretatif.

## 3. Mengaktifkan JIT

### Dekorator `@jit_compile`

Dekorator diterapkan pada fungsi yang dideklarasikan dengan `buat fungsi`:

```text
@jit_compile
buat fungsi jumlah_kuadrat(n):
    total itu 0
    untuk i dari 1 sampai n:
        total += i * i
    selesai
    hasil total
selesai

tampilkan jumlah_kuadrat(5)   // 55
```

Compiler akan mencoba mengompilasi fungsi. Jika tidak memenuhi syarat, fungsi tetap berjalan (interpretatif).

### Dekorator `@jit_force`

`@jit_force` memaksa percobaan kompilasi meskipun analisis otomatis tidak merekomendasikannya:

```text
@jit_force
buat fungsi hitung(n):
    hasil n * 2 + 1
selesai

tampilkan hitung(10)   // 21
```

### Fungsi `jit_compile`

Selain dekorator, tersedia fungsi bawaan `jit_compile`:

```text
fungsi tambah(a, b):
    hasil a + b
selesai

tampilkan jit_compile(tambah)
```

## 4. Fungsi Numerik yang Cocok

JIT paling efektif untuk:

- Perulangan numerik berat (`untuk i dari ... sampai ...`)
- Operasi aritmetika intensif
- Fungsi tanpa rekursi
- Fungsi yang hanya memakai tipe angka (`int`, `float`)

Contoh yang cocok:

```text
@jit_compile
buat fungsi jumlah_deret(n):
    total itu 0
    untuk i dari 1 sampai n:
        total += i
    selesai
    hasil total
selesai

tampilkan jumlah_deret(1000)   // 500500
```

Contoh yang **tidak** cocok:

```text
@jit_compile
buat fungsi sapa(nama):
    hasil "Halo " + nama   // operasi string, bukan numerik
selesai
```

```text
@jit_compile
buat fungsi faktorial(n):
    jika n <= 1
        hasil 1
    selesai
    hasil n * faktorial(n - 1)   // rekursif, tidak dikompilasi
selesai
```

## 5. Dekorator Lanjutan

RenzMcLang menyediakan beberapa dekorator terkait performa. Daftar lengkap dapat dilihat dengan:

```text
tampilkan daftar_fitur_lanjutan()
// {'decorators': ['waktu', 'cache', 'coba_ulang', 'jit_compile',
//                 'jit_force', 'parallel', 'gpu', 'profile'],
//  'context_managers': [], 'generators': [], 'async_functions': []}
```

| Dekorator | Kegunaan |
|-----------|----------|
| `@jit_compile` | Coba kompilasi otomatis |
| `@jit_force` | Paksa percobaan kompilasi |
| `@profile` | Ukur waktu eksekusi |
| `@cache` | Cache hasil fungsi |
| `@coba_ulang` | Ulangi eksekusi saat gagal |
| `@parallel` | Tandai untuk eksekusi paralel |
| `@gpu` | Tandai untuk eksekusi GPU (bila didukung) |
| `@waktu` | Ukur durasi |

Contoh `@profile`:

```text
@profile
buat fungsi lambat():
    total itu 0
    untuk i dari 1 sampai 1000:
        total += i
    selesai
    hasil total
selesai

tampilkan lambat()
```

## 6. GPU dan Paralel

Compiler memiliki metode `compile_with_gpu` yang memanfaatkan `numba.cuda`. Fitur ini hanya berfungsi jika:

- Numba terpasang,
- CUDA tersedia,
- Perangkat GPU kompatibel.

Tanpa kondisi tersebut, dekorator `@gpu` dan `@parallel` tidak memberikan percepatan dan fungsi tetap berjalan di CPU secara interpretatif.

## 7. Batasan

1. **Hanya fungsi numerik** yang dikompilasi secara otomatis.
2. **Fungsi rekursif dilewati.**
3. **Operasi string/objek kompleks** tidak didukung Numba mode nopython.
4. **Tanpa Numba**, semua JIT menjadi no-op (fallback).
5. **Hasil tetap sama**; JIT hanya memengaruhi performa, bukan semantik.
6. Kompilasi pertama memiliki overhead; manfaat terasa pada pemanggilan berulang.

## 8. Kapan JIT Berguna?

JIT berguna ketika:

- Anda menjalankan perhitungan numerik besar berulang kali.
- Fungsi dipanggil ribuan kali dalam loop.
- Operasi didominasi aritmetika sederhana.

JIT **tidak** berguna untuk:

- Program yang didominasi I/O (baca/tulis file, HTTP).
- Manipulasi string.
- Fungsi kecil yang dipanggil sekali.

## 9. Ringkasan

| Aspek | Keterangan |
|-------|------------|
| Backend | Numba |
| Aktif tanpa Numba | Tidak (fallback) |
| Dekorator | `@jit_compile`, `@jit_force` |
| Syarat otomatis | Numerik + loop/operasi > 5 + non-rekursif |
| GPU | Opsional, butuh CUDA |
| Semantik | Tidak berubah |

## Langkah Selanjutnya

- [Fitur Lanjutan](advanced-features.md)
- [Integrasi Python](python-integration.md)
- [Referensi Cepat](quick-reference.md)
