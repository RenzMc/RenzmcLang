# Sistem Tipe RenzMcLang

RenzMcLang adalah bahasa **dinamis**: tipe variabel ditentukan saat runtime, dan Anda tidak wajib menulis anotasi tipe. Namun RenzMcLang juga menyediakan **anotasi tipe opsional** yang diperiksa saat runtime, sehingga kesalahan tipe dapat ditangkap lebih awal.

## 1. Tipe Dasar

| Tipe RenzMcLang | Padanan Python | Contoh literal |
|-----------------|----------------|----------------|
| `int` | `int` | `42`, `-7` |
| `float` | `float` | `3.14`, `-0.5` |
| `str` | `str` | `"halo"`, `'halo'` |
| `bool` | `bool` | `benar`, `salah` |
| `list` | `list` | `[1, 2, 3]` |
| `dict` | `dict` | `{"a": 1}` |
| `set` | `set` | `{|1, 2, 3|}` |
| `tuple` | `tuple` | `(1, 2, 3)` |
| `NoneType` | `NoneType` | `kosong` |

Fungsi `jenis()` mengembalikan nama tipe sebagai string:

```text
tampilkan jenis(42)        // int
tampilkan jenis(3.14)      // float
tampilkan jenis("halo")    // str
tampilkan jenis(benar)     // bool
tampilkan jenis([1, 2])    // list
tampilkan jenis({"a": 1})  // dict
tampilkan jenis({|1, 2|})  // set
tampilkan jenis((1, 2))    // tuple
tampilkan jenis(kosong)    // NoneType
```

## 2. Boolean

Hanya `benar` dan `salah` yang merupakan literal boolean. Kata `true` dan `false` **tidak** dikenali dan akan dianggap nama variabel yang tidak terdefinisi.

```text
aktif itu benar
selesai itu salah
```

Operasi logika:

```text
tampilkan benar dan salah    // False
tampilkan benar atau salah   // True
tampilkan tidak benar        // False
```

### Nilai truthy dan falsy

Dalam kondisi `jika`, `selama`, dan operator logika, nilai berikut dianggap **falsy**:

- `salah`
- `kosong` (`None`)
- `0`, `0.0`
- `""` (string kosong)
- `[]`, `{}`, `(| |)` (koleksi kosong)

Selain itu dianggap **truthy**.

```text
jika []
    tampilkan "tidak akan tercetak"
lainnya
    tampilkan "list kosong itu falsy"
selesai
```

## 3. Konversi Tipe

Fungsi konversi bawaan:

```text
tampilkan int("42")        // 42
tampilkan float("3.5")     // 3.5
tampilkan str(42)          // "42"
tampilkan bool(0)          // False
tampilkan list("abc")      // ['a', 'b', 'c']
tampilkan tuple([1, 2])    // (1, 2)
tampilkan dict()           // {}
tampilkan set([1, 1, 2])   // {1, 2}
```

Alias bahasa Indonesia juga tersedia untuk beberapa konversi:

```text
tampilkan ke_angka("42")   // 42
tampilkan ke_teks(42)      // "42"
```

## 4. Pemeriksaan Tipe

### `isinstance`

`isinstance(nilai, tipe)` membutuhkan objek tipe, bukan string:

```text
tampilkan isinstance(5, int)       // True
tampilkan isinstance("a", str)     // True
tampilkan isinstance(3.14, int)    // False
```

> `isinstance(5, "int")` akan gagal karena argumen kedua harus berupa tipe, bukan string.

### `type`

```text
tampilkan type(5)       // <class 'int'>
tampilkan type("halo")  // <class 'str'>
```

## 5. Anotasi Tipe

Anotasi tipe bersifat **opsional** tetapi **diperiksa saat runtime**.

### Variabel

```text
umur: int itu 20
nama: str itu "Budi"
skor: float itu 9.5
```

### Parameter dan nilai kembali fungsi

```text
fungsi kuadrat(x: int) -> int:
    hasil x * x
selesai
```

Jika tipe argumen tidak sesuai, interpreter melempar `TypeHintError`:

```text
fungsi f(x: int) -> int:
    hasil x
selesai

f("teks")
// TypeHintError: Parameter 'x' harus bertipe 'int'
```

### Anotasi pada metode

```text
kelas Kalkulator:
    metode tambah(a: int, b: int) -> int:
        hasil a + b
    selesai
selesai
```

## 6. Alias Tipe

Gunakan `tipe Nama = tipe_asli`:

```text
tipe Angka = int
tipe Teks = str

x: Angka itu 5
nama: Teks itu "Budi"
tampilkan x
```

Alias berguna untuk memberi nama domain yang jelas pada tipe primitif.

## 7. Kesamaan vs Identitas

RenzMcLang membedakan **kesamaan nilai** dan **identitas objek**.

| Operator | Arti |
|----------|------|
| `==` | Nilai sama |
| `!=` | Nilai berbeda |
| `adalah` | Objek yang sama (identitas) |
| `bukan` | Objek berbeda (bukan identitas) |

```text
a itu [1, 2, 3]
b itu [1, 2, 3]
c itu a

tampilkan a == b        // True  (nilai sama)
tampilkan a adalah b    // False (objek berbeda)
tampilkan a adalah c    // True  (objek sama)
tampilkan a bukan b     // True
```

## 8. Mutabilitas

Tipe yang **dapat diubah** (mutable): `list`, `dict`, `set`.
Tipe yang **tidak dapat diubah** (immutable): `int`, `float`, `str`, `bool`, `tuple`, `None`.

```text
angka itu [1, 2, 3]
angka[0] = 99
tampilkan angka          // [99, 2, 3]

teks itu "halo"
// teks[0] = "H"  -> error: str tidak mendukung item assignment
```

Karena `list` mutable, hati-hati saat menyalin:

```text
asli itu [1, 2, 3]
salinan itu asli          // salinan dan asli menunjuk objek yang sama
salinan[0] = 99
tampilkan asli            // [99, 2, 3]

// Untuk salinan dangkal:
salinan2 itu salin(asli)
// Untuk salinan dalam:
salinan3 itu salin_dalam(asli)
```

## 9. Bilangan

RenzMcLang membedakan `int` dan `float`. Pembagian `/` selalu menghasilkan `float`, sedangkan `//` menghasilkan `int` (pembagian bulat).

```text
tampilkan 7 / 2      // 3.5
tampilkan 7 // 2     // 3
tampilkan 7 % 2      // 1
tampilkan 2 ** 10    // 1024
```

Pembagian dengan nol melempar `DivisionByZeroError`:

```text
coba
    x itu 1 / 0
tangkap DivisionByZeroError sebagai e
    tampilkan "Tidak bisa membagi nol"
selesai
```

## 10. String

String adalah objek `str` Python, sehingga **method Python** dapat dipanggil langsung:

```text
s itu "Halo Dunia"
tampilkan s.upper()          // HALO DUNIA
tampilkan s.lower()          // halo dunia
tampilkan s.split(" ")       // ['Halo', 'Dunia']
tampilkan s.replace("a", "o")// Holo Dunio
tampilkan s.strip()          // Halo Dunia
tampilkan s.startswith("Halo") // True
```

Selain method Python, tersedia fungsi bawaan berbahasa Indonesia:

```text
tampilkan huruf_besar("halo")   // HALO
tampilkan huruf_kecil("HALO")   // halo
tampilkan potong("halodunia", 0, 4) // halo
tampilkan gabung("-", "a", "b") // a-b
tampilkan pisah("a,b,c", ",")   // ['a', 'b', 'c']
tampilkan ganti("halo", "a", "o") // holo
tampilkan mulai_dengan("halo", "ha") // True
tampilkan akhir_dengan("halo", "lo") // True
tampilkan berisi("halo", "al")  // True
tampilkan hapus_spasi("  halo  ") // halo
```

## 11. List, Dict, dan Set

### List

```text
angka itu [3, 1, 2]
tampilkan panjang(angka)   // 3
tampilkan angka[0]         // 3
tampilkan angka[-1]        // 2

tambah(angka, 4)           // menambah di akhir
tampilkan angka            // [3, 1, 2, 4]

urutkan(angka)
tampilkan angka            // [1, 2, 3, 4]

balikkan(angka)
tampilkan angka            // [4, 3, 2, 1]
```

Method Python juga bisa dipakai:

```text
angka itu [3, 1, 2]
angka.sort()
tampilkan angka            // [1, 2, 3]
angka.append(4)
tampilkan angka            // [1, 2, 3, 4]
```

### Dict

```text
orang itu {"nama": "Budi", "umur": 20}
tampilkan orang["nama"]    // Budi
tampilkan kunci(orang)     // dict_keys(['nama', 'umur'])
tampilkan nilai(orang)     // dict_values(['Budi', 20])
tampilkan item(orang)      // dict_items([('nama', 'Budi'), ('umur', 20)])
tampilkan panjang(orang)   // 2
```

### Set

```text
unik itu {|1, 2, 2, 3|}
tampilkan unik             // {1, 2, 3}
tampilkan panjang(unik)    // 3
```

Set tidak mendukung indeks. Untuk membuat set dari list:

```text
unik itu set([1, 2, 2, 3])
tampilkan unik             // {1, 2, 3}
```

## 12. `kosong` (None)

`kosong` merepresentasikan ketiadaan nilai.

```text
x itu kosong
tampilkan x                // None
tampilkan jenis(x)         // NoneType

jika x adalah kosong
    tampilkan "x kosong"
selesai
```

Fungsi yang tidak mengembalikan nilai secara eksplisit akan menghasilkan `kosong`:

```text
fungsi sapa(nama):
    tampilkan f"Halo {nama}"
selesai

hasil itu sapa("Budi")
tampilkan hasil            // None
```

## 13. Ringkasan Aturan Penting

1. Tipe bersifat dinamis; anotasi tipe opsional dan diperiksa runtime.
2. Gunakan `benar`/`salah`, bukan `true`/`false`.
3. Gunakan `kosong`, bukan `null`/`None`.
4. `{...}` selalu `dict`; set memakai `{|...|}` atau `set([...])`.
5. `==` membandingkan nilai; `adalah` membandingkan identitas.
6. `/` menghasilkan float; `//` menghasilkan int.
7. `jenis()` mengembalikan nama tipe sebagai string.
8. `isinstance()` membutuhkan objek tipe, bukan string.

## Langkah Selanjutnya

- [Dasar Sintaks](syntax-basics.md)
- [Fitur Lanjutan](advanced-features.md)
- [Fungsi Bawaan](builtin_functions/)
