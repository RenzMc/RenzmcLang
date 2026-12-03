# RenzMcLang

![Logo RenzMcLang](icon.png)

**Bahasa pemrograman modern dengan sintaks Bahasa Indonesia.**

RenzMcLang adalah bahasa pemrograman yang ditulis di atas Python dan menggunakan
kata kunci Bahasa Indonesia. Tujuannya sederhana: membuat pemrograman terasa
akrab bagi penutur Bahasa Indonesia, tanpa mengorbankan fitur bahasa modern
seperti fungsi kelas satu, pemrograman berorientasi objek, penanganan error,
komprehensi, dan integrasi langsung dengan ekosistem Python.

[![PyPI version](https://img.shields.io/pypi/v/renzmc.svg)](https://pypi.org/project/renzmc/)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

> Dokumentasi ini ditulis berdasarkan perilaku interpreter versi **1.0.0**.
> Setiap contoh di dalamnya sudah dijalankan dan diverifikasi terhadap kode sumber.

---

## Daftar Isi

- [Instalasi cepat](#instalasi-cepat)
- [Program pertama](#program-pertama)
- [Sekilas sintaks](#sekilas-sintaks)
- [Fitur bahasa](#fitur-bahasa)
- [Fungsi bawaan](#fungsi-bawaan)
- [Standard library](#standard-library)
- [Integrasi Python](#integrasi-python)
- [Struktur dokumentasi](#struktur-dokumentasi)
- [Berkontribusi](#berkontribusi)
- [Lisensi](#lisensi)

---

## Instalasi cepat

Dari PyPI:

```bash
pip install renzmc
```

Dari sumber:

```bash
git clone https://github.com/RenzMc/RenzmcLang.git
cd RenzmcLang
pip install -e .
```

Verifikasi:

```bash
renzmc --version
```

Menjalankan berkas `.rmc`:

```bash
renzmc program.rmc
```

Perintah `rmc` adalah alias dari `renzmc`, jadi keduanya bisa dipakai bergantian.

---

## Program pertama

Buat berkas `halo.rmc`:

```rmc
tampilkan "Halo, Dunia!"
```

Jalankan:

```bash
renzmc halo.rmc
```

Keluaran:

```text
Halo, Dunia!
```

---

## Sekilas sintaks

RenzMcLang memakai kata kunci Bahasa Indonesia dan blok yang ditutup dengan
`selesai`. Berikut gambaran singkat fitur-fitur inti.

### Variabel

```rmc
nama itu "Budi"
umur itu 25
tinggi itu 175.5
aktif itu benar

# Penugasan ulang memakai 'simpan ... ke ...'
simpan umur ke 26
```

### Percabangan

```rmc
jika umur >= 18
    tampilkan "Dewasa"
lainnya
    tampilkan "Belum dewasa"
selesai
```

### Perulangan

```rmc
# Rentang numerik, batas akhir ikut dihitung (inklusif)
untuk i dari 1 sampai 5
    tampilkan i
selesai

# Iterasi elemen
untuk setiap buah dari ["apel", "jeruk", "mangga"]
    tampilkan buah
selesai

# While
selama umur < 30
    simpan umur ke umur + 1
selesai
```

### Fungsi

```rmc
# Bentuk dengan tanda kurung wajib diakhiri titik dua
fungsi tambah(a, b):
    hasil a + b
selesai

# Bentuk tanpa tanda kurung memakai 'dengan'
fungsi sapa dengan nama
    hasil "Halo, " + nama
selesai

tampilkan tambah(2, 3)   # 5
tampilkan sapa("Ani")    # Halo, Ani
```

### Kelas

```rmc
kelas Mahasiswa:
    konstruktor(nama, nim):
        diri.nama itu nama
        diri.nim itu nim
    selesai

    metode perkenalan():
        hasil "Nama: " + diri.nama + ", NIM: " + diri.nim
    selesai
selesai

mhs itu Mahasiswa("Budi", "12345")
tampilkan mhs.perkenalan()
```

### Komprehensi

```rmc
angka itu [1, 2, 3, 4, 5]

kuadrat itu [x * x untuk setiap x dari angka]
genap   itu [x untuk setiap x dari angka jika x % 2 == 0]
peta_kuadrat itu {x: x * x untuk setiap x dari angka}
```

### Penanganan error

```rmc
coba
    hasil itu 10 / 0
tangkap sebagai e
    tampilkan "Terjadi kesalahan:", e
akhirnya
    tampilkan "Selesai."
selesai
```

> **Catatan penting:** untuk menangkap semua error dan mengikatnya ke sebuah
> variabel, gunakan `tangkap sebagai e`. Bentuk `tangkap e` dianggap sebagai
> "tangkap error bertipe `e`" sehingga tidak menangkap error umum.

---

## Fitur bahasa

| Kategori | Ringkasan |
| --- | --- |
| Tipe data | bilangan bulat, desimal, teks, boolean, `kosong` (None), list, kamus (dict), tuple, himpunan (`set([...])`) |
| Operator | aritmetika, perbandingan, logika, bitwise, penugasan majemuk, walrus `:=`, ternary |
| Kontrol alur | `jika`/`lainnya`, `selama`, `untuk ... dari ... sampai`, `untuk setiap`, `cocok`/`kasus`/`bawaan`, `berhenti`, `lanjut` |
| Fungsi | deklarasi `fungsi`, lambda, parameter default, argumen kata kunci, closure |
| OOP | `kelas`, `konstruktor`, `metode`, `diri`, `warisi` |
| Error handling | `coba`/`tangkap`/`akhirnya`, `lempar` |
| Fungsional | lambda, `map`/`filter`/`reduce` (alias Indonesia), komprehensi list/dict |
| Integrasi Python | `impor_python`, `panggil_python`, akses modul dan kelas Python |
| Async | `asinkron`/`tunggu` (lihat [advanced-features](docs/advanced-features.md)) |
| Lain-lain | f-string, raw string, komentar `//` `#` `/* */`, decorator, context manager |

Beberapa perilaku yang perlu diketahui sejak awal:

- Batas atas `untuk i dari a sampai b` **inklusif** (`b` ikut dihitung).
- `tampilkan` dengan beberapa argumen yang dipisah koma akan mencetak sebuah
  **tuple**, misalnya `tampilkan "Nama:", nama` menghasilkan `('Nama:', 'Budi')`.
  Gunakan `+` atau f-string bila ingin teks menyambung.
- Kurung kurawal `{ ... }` selalu berarti **kamus**, bukan himpunan. Untuk
  himpunan gunakan `set([...])`.
- Kata kunci bersifat reserved dan tidak bisa dipakai sebagai nama variabel
  (misalnya `kali`, `selesai`, `itu`, `akhir`).

Detail lengkap ada di [docs/syntax-basics.md](docs/syntax-basics.md).

---

## Fungsi bawaan

Interpreter versi 1.0.0 mendaftarkan **143 fungsi bawaan** yang selalu tersedia
tanpa impor. Sebagian besar memakai nama Indonesia, dan beberapa memiliki alias
Inggris. Contoh yang sering dipakai:

```rmc
tampilkan panjang([1, 2, 3])        # 3
tampilkan huruf_besar("halo")       # HALO
tampilkan urutkan([3, 1, 2])        # [1, 2, 3]
tampilkan ke_angka("42")            # 42
tampilkan jenis(3.14)               # 'float'
```

Daftar lengkap dan tanda tangan fungsinya ada di
[docs/builtin_functions/](docs/builtin_functions/).

---

## Standard library

Selain fungsi bawaan, tersedia **17 modul standard library** yang diimpor secara
eksplisit. Modul dimuat dari paket `renzmc.library`:

```rmc
dari renzmc.library.math impor sqrt, pi
dari renzmc.library.fileio impor read_text, write_text

tampilkan sqrt(16)          # 4.0
write_text("catatan.txt", "Halo dari RenzMcLang")
tampilkan read_text("catatan.txt")
```

Modul yang tersedia: `base64`, `collections`, `datetime`, `fileio`, `hashlib`,
`http`, `itertools`, `json`, `math`, `os`, `pathlib`, `random`, `re`,
`statistics`, `string`, `urllib`, `uuid`.

Dokumentasi per modul ada di [docs/standard_library/](docs/standard_library/).

> Sebagian nama modul (misalnya `math`, `json`, `random`) juga merupakan modul
> Python standar. Untuk memastikan Anda memakai versi RenzMcLang, impor dengan
> jalur lengkap `dari renzmc.library.<nama> impor ...`.

---

## Integrasi Python

RenzMcLang dapat memakai pustaka Python secara langsung:

```rmc
impor_python "math"
tampilkan panggil_python math.sqrt(144)

impor_python "json"
teks itu panggil_python json.dumps({"nama": "Budi", "umur": 25})
tampilkan teks
```

Selengkapnya di [docs/python-integration.md](docs/python-integration.md).

---

## Struktur dokumentasi

```text
docs/
├── installation.md          Panduan instalasi
├── syntax-basics.md         Dasar sintaks: variabel, operator, kontrol alur, fungsi
├── type-system.md           Tipe data, anotasi tipe, validasi runtime
├── advanced-features.md     OOP, lambda, komprehensi, error handling, async, dll.
├── jit-compiler.md          Kompilasi JIT (opsional, berbasis Numba)
├── python-integration.md    Memakai pustaka Python
├── quick-reference.md       Referensi cepat kata kunci & operator
├── examples.md              Kumpulan contoh terverifikasi
├── builtin_functions/       Dokumentasi 143 fungsi bawaan
└── standard_library/        Dokumentasi 17 modul standard library
```

---

## Berkontribusi

Kontribusi dalam bentuk laporan bug, perbaikan dokumentasi, atau contoh program
sangat diterima. Silakan buka issue atau pull request di
[GitHub RenzMc/RenzmcLang](https://github.com/RenzMc/RenzmcLang).

Ekstensi editor: [renzmc-extension](https://github.com/RenzMc/renzmc-extension).
Contoh situs yang dibangun dengan RenzMcLang:
[renzmc-website](https://github.com/RenzMc/renzmc-website).

---

## Lisensi

RenzMcLang dirilis di bawah lisensi MIT. Lihat berkas [LICENSE](LICENSE).
