# Fungsi Tipe dan Konversi

Fungsi bawaan (*builtin*) untuk memeriksa tipe, mengonversi nilai, dan operasi dasar pada angka/koleksi. Semua fungsi di halaman ini **selalu tersedia** tanpa perlu `impor`.

> **Penting:** RenzMcLang adalah bahasa dinamis. Tipe ditentukan saat runtime, dan `jenis()` mengembalikan **nama tipe dalam bentuk teks** (misalnya `"int"`, `"str"`, `"list"`).

---

## Ringkasan Fungsi

### Fungsi khas RenzMcLang

| Fungsi | Deskripsi |
|--------|-----------|
| `panjang(obj)` | Jumlah elemen/karakter (alias `len`) |
| `jenis(obj)` | Nama tipe sebagai teks |
| `ke_teks(obj)` | Konversi ke teks (alias `str`) |
| `ke_angka(obj)` | Konversi ke angka (int/float) |

### Fungsi tipe Python yang tersedia

| Fungsi | Deskripsi |
|--------|-----------|
| `len(obj)` | Panjang objek |
| `str(obj)` | Konversi ke string |
| `int(x)` | Konversi ke integer |
| `float(x)` | Konversi ke float |
| `bool(x)` | Konversi ke boolean |
| `list(iterable)` | Buat list |
| `dict(...)` | Buat kamus |
| `set(iterable)` | Buat himpunan |
| `tuple(iterable)` | Buat tuple |
| `type(obj)` | Tipe objek (objek tipe Python) |
| `isinstance(obj, tipe)` | Cek keanggotaan tipe |
| `abs(x)` | Nilai absolut |
| `round(x, n)` | Pembulatan |
| `pow(base, exp)` | Perpangkatan |
| `sum(iterable)` | Jumlah seluruh elemen |
| `min(iterable)` | Nilai terkecil |
| `max(iterable)` | Nilai terbesar |
| `all(iterable)` | Benar jika semua truthy |
| `any(iterable)` | Benar jika ada yang truthy |

---

## panjang / len

Mengembalikan jumlah elemen pada list, tuple, kamus, himpunan, atau jumlah karakter pada teks.

```rmc
tampilkan panjang([1, 2, 3])        # 3
tampilkan panjang("halo")           # 4
tampilkan panjang({"a": 1, "b": 2}) # 2
tampilkan len([1, 2, 3])            # 3 (alias)
```

---

## jenis

Mengembalikan **nama tipe** sebagai teks. Berguna untuk percabangan berdasarkan tipe.

```rmc
tampilkan jenis(5)          # int
tampilkan jenis(3.14)       # float
tampilkan jenis("halo")     # str
tampilkan jenis(benar)      # bool
tampilkan jenis([1, 2])     # list
tampilkan jenis({"a": 1})   # dict
```

Contoh pemakaian:

```rmc
nilai itu 42
jika jenis(nilai) == "int"
    tampilkan "Ini bilangan bulat"
selesai
```

> `jenis()` mengembalikan **teks**. Jika Anda butuh objek tipe untuk `isinstance`, gunakan `int`, `str`, dan seterusnya (tanpa tanda kutip).

---

## ke_teks / str

Mengonversi nilai apa pun menjadi teks.

```rmc
tampilkan ke_teks(123)        # "123"
tampilkan ke_teks(3.5)        # "3.5"
tampilkan ke_teks(benar)      # "True"
tampilkan ke_teks([1, 2, 3])  # "[1, 2, 3]"
```

Berguna saat menggabungkan angka dengan teks:

```rmc
umur itu 20
tampilkan "Umur saya " + ke_teks(umur) + " tahun"
```

---

## ke_angka

Mengonversi teks atau nilai lain menjadi angka. Teks yang berisi titik desimal menjadi `float`; teks bilangan bulat menjadi `int`.

```rmc
tampilkan ke_angka("45")     # 45
tampilkan ke_angka("3.14")   # 3.14
tampilkan ke_angka("100")    # 100
```

Jika konversi gagal, akan muncul error yang dapat ditangkap:

```rmc
coba
    angka itu ke_angka("bukan angka")
tangkap sebagai e
    tampilkan "Konversi gagal"
selesai
```

---

## int, float, bool

```rmc
tampilkan int("42")        # 42
tampilkan int(3.9)         # 3   (dipotong, bukan dibulatkan)
tampilkan float("3.14")    # 3.14
tampilkan float(5)         # 5.0
tampilkan bool(0)          # False
tampilkan bool(1)          # True
tampilkan bool("")         # False
tampilkan bool("halo")     # True
```

---

## list, dict, set, tuple

```rmc
tampilkan list("abc")          # ['a', 'b', 'c']
tampilkan tuple([1, 2, 3])     # (1, 2, 3)
tampilkan set([1, 2, 2, 3])    # {1, 2, 3}
tampilkan dict([("a", 1)])     # {'a': 1}
```

> Literal himpunan di RenzMcLang memakai `{|...|}` karena `{...}` selalu kamus. Namun `set([...])` tetap berfungsi.

---

## type dan isinstance

```rmc
tampilkan type(5)              # <class 'int'>
tampilkan isinstance(5, int)   # True
tampilkan isinstance("hi", str) # True
tampilkan isinstance(5, str)   # False
```

> Argumen kedua `isinstance` harus berupa **objek tipe** (`int`, `str`, ...), bukan teks. `isinstance(5, "int")` akan error.

---

## abs, round, pow, sum, min, max

```rmc
tampilkan abs(-7)          # 7
tampilkan round(3.14159, 2) # 3.14
tampilkan pow(2, 10)       # 1024
tampilkan sum([1, 2, 3])   # 6
tampilkan min([4, 2, 9])   # 2
tampilkan max([4, 2, 9])   # 9
```

---

## all dan any

```rmc
tampilkan all([1, 2, 3])   # True  (semua truthy)
tampilkan all([1, 0, 3])   # False (ada yang falsy)
tampilkan any([0, 0, 1])   # True  (ada yang truthy)
tampilkan any([0, 0, 0])   # False
```

Padanan berbahasa Indonesia `semua` dan `ada` didokumentasikan di [iteration_functions.md](iteration_functions.md).

---

## Lihat Juga

- [iteration_functions.md](iteration_functions.md) — `semua`, `ada`, `terurut`, `map_func`, dll.
- [list_functions.md](list_functions.md) — operasi list
- [type-system.md](../type-system.md) — penjelasan lengkap sistem tipe
