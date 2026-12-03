# Fungsi Iterasi dan Koleksi

Fungsi bawaan untuk mengiterasi, memetakan, memfilter, mengurutkan, dan meringkas koleksi. Semua fungsi ini **selalu tersedia** tanpa `impor`.

> **Peringatan penting tentang nama yang bentrok dengan kata kunci.** Beberapa nama fungsi berbahasa Indonesia (`peta`, `saring`, `kurangi`, `map`, `filter`, `reduce`, `sorted`) merupakan **kata kunci** bahasa sehingga **tidak dapat dipanggil sebagai fungsi**. Gunakan varian berakhiran `_func` yang disediakan: `map_func`, `filter_func`, `reduce_func`, `sorted_func`. Detail ada di tabel di bawah.

---

## Ringkasan Fungsi

| Fungsi | Deskripsi | Dapat dipanggil? |
|--------|-----------|------------------|
| `ada(iterable)` | Benar jika ada elemen truthy (alias `any`) | Ya |
| `semua(iterable)` | Benar jika semua elemen truthy (alias `all`) | Ya |
| `all_func(iterable)` | Sama dengan `all` | Ya |
| `any_func(iterable)` | Sama dengan `any` | Ya |
| `terurut(iterable)` | Kembalikan list terurut baru | Ya |
| `sorted_func(iterable, key, reverse)` | Sama dengan `terurut` | Ya |
| `terbalik(seq)` | Kembalikan urutan terbalik | Ya |
| `reversed(seq)` | Sama dengan `terbalik` | Ya |
| `map_func(fn, *iterables)` | Terapkan fungsi ke setiap elemen | Ya |
| `filter_func(fn, iterable)` | Saring elemen berdasarkan predikat | Ya |
| `reduce_func(fn, iterable, initial)` | Lipat elemen menjadi satu nilai | Ya |
| `enumerate_func(iterable, start)` | Pasangan `(indeks, nilai)` | Ya |
| `zip_func(*iterables)` | Gabungkan beberapa iterable | Ya |
| `range_func(*args)` | Rentang angka | Ya |
| `rentang(*args)` | Rentang angka (alias) | Ya |
| `peta`, `saring`, `kurangi`, `map`, `filter`, `reduce`, `sorted` | Kata kunci bahasa | **Tidak** |

Fungsi Python berikut juga tersedia langsung: `range`, `enumerate`, `zip`, `all`, `any`, `reversed`.

---

## ada dan semua

```rmc
tampilkan ada([0, 0, 1])    # True  (ada yang truthy)
tampilkan ada([0, 0, 0])    # False
tampilkan semua([1, 2, 3])  # True
tampilkan semua([1, 0, 3])  # False
```

Padanan Python `all` dan `any` juga tersedia langsung:

```rmc
tampilkan all([1, 2, 3])   # True
tampilkan any([0, 0, 1])   # True
```

---

## terurut / sorted_func

Mengembalikan **list baru** yang sudah terurut, tanpa mengubah list asli. Mendukung `key` dan `reverse`.

```rmc
angka itu [3, 1, 2]
hasil itu terurut(angka)
tampilkan hasil    # [1, 2, 3]
tampilkan angka    # [3, 1, 2]  (asli tidak berubah)

tampilkan terurut([3, 1, 2], reverse=benar)   # [3, 2, 1]
```

Mengurutkan berdasarkan kunci:

```rmc
kata itu ["apel", "kiwi", "jeruk"]
tampilkan terurut(kata, key=panjang)   # ['kiwi', 'apel', 'jeruk']
```

> `urutkan(list)` (tanpa awalan `ter`) mengurutkan **in-place**. Lihat [list_functions.md](list_functions.md).

---

## terbalik / reversed

Mengembalikan iterator urutan terbalik. Untuk melihat hasilnya, bungkus dengan `list(...)`.

```rmc
tampilkan list(terbalik([1, 2, 3]))   # [3, 2, 1]
tampilkan list(reversed([1, 2, 3]))   # [3, 2, 1]
```

---

## map_func

Menerapkan fungsi ke setiap elemen. Mengembalikan **list** hasil pemetaan.

```rmc
hasil itu map_func(lambda x: x * 2, [1, 2, 3])
tampilkan hasil   # [2, 4, 6]
```

Dengan beberapa iterable:

```rmc
tampilkan map_func(lambda a, b: a + b, [1, 2], [10, 20])   # [11, 22]
```

> `peta` dan `map` adalah kata kunci sehingga tidak bisa dipanggil. Gunakan `map_func`, atau lebih idiomatis: **list comprehension** `[x * 2 untuk setiap x dari data]`.

---

## filter_func

Menyaring elemen yang memenuhi predikat.

```rmc
hasil itu filter_func(lambda x: x > 1, [1, 2, 3])
tampilkan hasil   # [2, 3]
```

> Gunakan `filter_func` (bukan `saring`/`filter` yang merupakan kata kunci), atau comprehension `[x untuk setiap x dari data jika x > 1]`.

---

## reduce_func

Melipat iterable menjadi satu nilai dengan fungsi dua-argumen. Parameter `initial` opsional.

```rmc
tampilkan reduce_func(lambda a, b: a + b, [1, 2, 3, 4])          # 10
tampilkan reduce_func(lambda a, b: a + b, [1, 2, 3, 4], 100)     # 110
```

> Gunakan `reduce_func` (bukan `kurangi`/`reduce` yang merupakan kata kunci).

---

## enumerate_func dan enumerate

Menghasilkan pasangan `(indeks, nilai)`.

```rmc
tampilkan enumerate_func(["a", "b"])        # [(0, 'a'), (1, 'b')]
tampilkan list(enumerate(["a", "b"], 1))    # [(1, 'a'), (2, 'b')]
```

---

## zip_func dan zip

Menggabungkan beberapa iterable menjadi pasangan.

```rmc
tampilkan zip_func([1, 2], [3, 4])    # [(1, 3), (2, 4)]
tampilkan list(zip([1, 2], ["a", "b"]))  # [(1, 'a'), (2, 'b')]
```

---

## range_func, rentang, dan range

Menghasilkan deret angka. `rentang(n)` = `0..n-1`.

```rmc
tampilkan rentang(5)          # [0, 1, 2, 3, 4]
tampilkan rentang(2, 6)       # [2, 3, 4, 5]
tampilkan list(range(3))      # [0, 1, 2]
```

> Perhatikan: perulangan `untuk i dari 1 sampai 5` memakai batas atas **inklusif**, sedangkan `rentang`/`range` mengikuti aturan Python (batas atas **eksklusif**).

---

## Contoh: Ringkasan Data

```rmc
nilai itu [80, 95, 70, 88, 92]

# Filter nilai di atas 85
tinggi itu filter_func(lambda x: x > 85, nilai)
tampilkan tinggi                          # [95, 88, 92]

# Kalikan dua
dobel itu map_func(lambda x: x * 2, tinggi)
tampilkan dobel                           # [190, 176, 184]

# Jumlahkan
total itu reduce_func(lambda a, b: a + b, nilai)
tampilkan total                           # 425

# Rata-rata
tampilkan total / panjang(nilai)          # 85.0
```

---

## Lihat Juga

- [list_functions.md](list_functions.md) — `urutkan`, `balikkan`
- [dict_functions.md](dict_functions.md) — `item`, `kunci`
- [type_functions.md](type_functions.md) — `all`, `any`, `sum`
- [advanced-features.md](../advanced-features.md) — list comprehension
