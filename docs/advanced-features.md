# Fitur Lanjutan RenzMcLang

Dokumen ini membahas fitur-fitur di luar dasar sintaks: comprehension, lambda, dekorator, async/await, context manager, alias tipe, walrus, JIT, caching, linter, formatter, dan katalog error. Setiap fitur disertai status implementasi yang sebenarnya pada versi 1.0.0.

## 1. Comprehension

### List comprehension

Sintaks: `[ekspresi untuk setiap variabel dari iterable]`, dengan filter opsional `jika`.

```text
kuadrat itu [i * i untuk setiap i dari [1, 2, 3, 4]]
tampilkan kuadrat          // [1, 4, 9, 16]

genap itu [i untuk setiap i dari [1, 2, 3, 4, 5, 6] jika i % 2 == 0]
tampilkan genap            // [2, 4, 6]
```

Perhatikan kata kunci `setiap` **wajib**. Menulis `[i*i untuk i dari ...]` akan gagal.

### Dict comprehension

```text
peta itu {i: i * i untuk setiap i dari [1, 2, 3]}
tampilkan peta             // {1: 1, 2: 4, 3: 9}
```

Filter juga didukung:

```text
peta_genap itu {i: i * i untuk setiap i dari [1, 2, 3, 4] jika i % 2 == 0}
tampilkan peta_genap       // {2: 4, 4: 16}
```

## 2. Lambda

Lambda dua parameter atau lebih memakai titik dua:

```text
tambah itu lambda a, b: a + b
tampilkan tambah(2, 3)     // 5
```

Lambda satu parameter boleh memakai `dengan ... ->`:

```text
kuadrat itu lambda dengan x -> x * x
tampilkan kuadrat(5)       // 25
```

Lambda sangat berguna sebagai argumen fungsi tingkat tinggi:

```text
angka itu [3, 1, 4, 1, 5]
terurut itu sorted_func(angka, key=lambda dengan x -> -x)
tampilkan terurut          // [5, 4, 3, 1, 1]

hasil_kali itu map_func(lambda dengan x -> x * 2, angka)
tampilkan list(hasil_kali) // [6, 2, 8, 2, 10]
```

> Bentuk `lambda dengan a, b -> ...` tidak valid. Gunakan `lambda a, b: ...`.

## 3. Dekorator

Dekorator ditulis dengan `@nama` sebelum deklarasi fungsi/kelas. Deklarasi yang didekorasi **harus** memakai `buat fungsi` atau `buat kelas`.

```text
fungsi dekor(f):
    hasil f
selesai

@dekor
buat fungsi halo():
    hasil "hi"
selesai

tampilkan halo()   // hi
```

Dekorator dengan argumen:

```text
fungsi ulang(n):
    fungsi pembungkus(f):
        fungsi dalam():
            untuk i dari 1 sampai n:
                f()
            selesai
        selesai
        hasil dalam
    selesai
    hasil pembungkus
selesai

@ulang(3)
buat fungsi sapa():
    tampilkan "halo"
selesai

sapa()
// halo
// halo
// halo
```

Dekorator tanpa `buat` akan menghasilkan error:

```text
@dekor
fungsi halo():    // ERROR: Dekorator hanya dapat diterapkan pada fungsi atau kelas
    hasil "hi"
selesai
```

## 4. Async / Await

Fungsi asinkron dideklarasikan dengan `asinkron fungsi` (atau `async fungsi`). Pemanggilannya harus diawali `tunggu`/`await` agar coroutine dijalankan.

```text
asinkron fungsi ambil_data():
    hasil "data selesai"
selesai

tampilkan tunggu ambil_data()   // data selesai
```

Tanpa `tunggu`, pemanggilan mengembalikan objek coroutine, bukan hasil:

```text
tampilkan ambil_data()
// <coroutine object ...>
```

Kata kunci `tunggu` dan `await` sinonim.

## 5. Generator dan `hasil_bertahap`

Kata kunci `hasil_bertahap` (yield) dikenali parser, tetapi **belum berfungsi di dalam fungsi biasa** pada versi 1.0.0. Fungsi yang berisi `hasil_bertahap` akan mengembalikan `None`, sehingga iterasi gagal.

```text
fungsi hitung_naik(n):
    untuk i dari 1 sampai n:
        hasil_bertahap i
    selesai
selesai

g itu hitung_naik(3)
tampilkan g                 // None
untuk setiap x dari g       // ERROR: Objek tipe 'NoneType' tidak dapat diiterasi
    tampilkan x
selesai
```

### Workaround

Gunakan list biasa atau bangun generator melalui integrasi Python:

```text
fungsi hitung_naik(n):
    hasil_data itu []
    untuk i dari 1 sampai n:
        tambah(hasil_data, i)
    selesai
    hasil hasil_data
selesai

untuk setiap x dari hitung_naik(3)
    tampilkan x
selesai
// 1
// 2
// 3
```

## 6. Context Manager (`dengan`)

Blok `dengan ... sebagai ...` menjalankan `__enter__` dan `__exit__` dari objek context manager.

```text
dari renzmc.library.fileio impor buka_teks

dengan buka_teks("/tmp/data.txt", "w") sebagai f
    f.write("halo")
selesai
```

Objek harus memiliki `__enter__`/`__exit__`. Objek Python seperti file memenuhi syarat ini.

## 7. Alias Tipe

```text
tipe Angka = int
tipe Nama = str

umur: Angka itu 20
nama: Nama itu "Budi"
tampilkan umur
```

Alias hanya nama alternatif; pemeriksaan tipe tetap mengacu pada tipe aslinya.

## 8. Operator Walrus

`:=` mendeklarasikan variabel di tengah ekspresi:

```text
data itu [1, 2, 3, 4, 5]
jika (n := panjang(data)) > 3
    tampilkan f"Data punya {n} elemen"
selesai
```

Walrus juga bisa dipakai di dalam `selama`:

```text
angka itu [1, 2, 3]
i itu 0
selama (x := angka[i] jika i < panjang(angka) lainnya kosong) bukan kosong
    tampilkan x
    i += 1
selesai
```

## 9. JIT Compiler

RenzMcLang memiliki JIT compiler berbasis Numba. Bila Numba tidak terpasang, JIT jatuh ke mode interpretasi biasa.

```text
fungsi tambah(a, b):
    hasil a + b
selesai

tampilkan jit_compile(tambah)
```

Fungsi bawaan terkait JIT antara lain `jit_compile`, `jit_force`, `profile`, `gpu`, dan `parallel`. Lihat [jit-compiler.md](jit-compiler.md) untuk detail.

## 10. AST Caching

Interpreter menyimpan AST hasil parse ke direktori `.rmc_cache` agar eksekusi berikutnya lebih cepat. Opsi CLI:

```bash
renzmc --no-cache program.rmc     # nonaktifkan cache untuk sesi ini
renzmc --hapuscache               # hapus semua cache AST
```

Fungsi bawaan terkait cache: `aktifkan_cache_inline`, `nonaktifkan_cache_inline`, `bersihkan_cache`, `bersihkan_cache_inline`, `info_cache`, `info_cache_inline`, `reset_cache_inline`.

## 11. Linter

Periksa kode tanpa menjalankannya:

```bash
renzmc --lint program.rmc
```

Keluaran contoh:

```
🔍 Memeriksa file: program.rmc
✅ Tidak ada masalah yang ditemukan!
```

## 12. Formatter

Formatter menstandarkan format kode. Tanpa `--fix`, hasil hanya ditampilkan; dengan `--fix`, perubahan disimpan.

```bash
renzmc --format program.rmc
renzmc --format --fix program.rmc
```

## 13. Penanganan Error

### Struktur `coba` / `tangkap` / `akhirnya`

```text
coba
    x itu 1 / 0
tangkap DivisionByZeroError sebagai e
    tampilkan f"Error: {e}"
akhirnya
    tampilkan "blok akhirnya selalu dijalankan"
selesai
```

### Katalog error

RenzMcLang memberi kode unik pada setiap error. Kategori kode:

| Prefix | Kategori |
|--------|----------|
| `RMC-L` | Lexer (kesalahan tokenisasi) |
| `RMC-P` | Parser (kesalahan sintaks) |
| `RMC-N` | Name (variabel/fungsi tidak ditemukan) |
| `RMC-T` | Type (kesalahan tipe) |
| `RMC-V` | Value (nilai tidak valid) |
| `RMC-IX` | Index (indeks di luar batas) |
| `RMC-K` | Key (kunci tidak ditemukan) |
| `RMC-A` | Attribute (atribut tidak ditemukan) |
| `RMC-I` | Import (kesalahan impor) |
| `RMC-F` | File (kesalahan berkas) |
| `RMC-AS` | Async (kesalahan async) |
| `RMC-R` | Runtime (kesalahan runtime umum) |
| `RMC-C` | Connection (kesalahan koneksi) |
| `RMC-S` | System (kesalahan sistem) |
| `RMC-J` | JSON (kesalahan JSON) |
| `RMC-PY` | Python integration |
| `RMC-NI` | Native/Internal |
| `RMC-IX` | Index |

Contoh pesan error:

```
🚫 Error [RMC-P001] Parser
📋 Sintaks Tidak Valid
💬 Token tidak dikenal: 'TokenType.ITU'
📍 Lokasi: Baris 1, Kolom 1
```

Log error disimpan di `~/.renzmc/logs/error_logs/` dan dapat dibersihkan dengan `renzmc --hapussampaherror`.

## 14. Modul dan Namespace

RenzMcLang mendukung:

- Modul standard library bawaan di `renzmc.library.*`
- Modul Python standar (`impor os`, `dari math impor sqrt`)
- Integrasi Python eksplisit (`impor_python`, `panggil_python`)
- Modul `.rmc` pengguna melalui module manager

```text
// Modul RenzMcLang
impor renzmc.library.json
dari renzmc.library.math impor sqrt, pi

// Modul Python
impor os
tampilkan os.getcwd()
```

> `impor math` mengimpor modul `math` Python, bukan `renzmc.library.math`. Gunakan path lengkap untuk modul RenzMcLang.

## 15. Fitur yang Belum Berfungsi Penuh

Agar dokumentasi akurat, berikut fitur yang dikenali parser tetapi belum berfungsi penuh:

| Fitur | Status | Workaround |
|-------|--------|------------|
| `warisi` (inheritance) | Tidak berfungsi runtime | Salin metode ke kelas anak / komposisi |
| `hasil_bertahap` di fungsi biasa | Mengembalikan `None` | Kembalikan list |
| `lewati`, `ulangi` | Tidak diimplementasikan | Gunakan `lanjut`, `berhenti` |
| `tanya` (input) | Tidak diimplementasikan | Gunakan `panggil_python`/modul Python |
| Set literal `{1,2,3}` | Tidak valid | `{|1,2,3|}` atau `set([...])` |
| Multi-arg `tampilkan` | Mencetak tuple | Gunakan f-string |

## Langkah Selanjutnya

- [JIT Compiler](jit-compiler.md)
- [Integrasi Python](python-integration.md)
- [Referensi Cepat](quick-reference.md)
- [Contoh Program](examples.md)
