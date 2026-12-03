# Modul `collections` — Struktur Data Lanjutan

Modul `collections` menyediakan struktur data siap pakai: antrian (queue), tumpukan (stack), dictionary dengan nilai default, dictionary terurut, penghitung frekuensi, rantai map, dan named tuple. Juga menyediakan fungsi heap.

## Impor

```renzmc
impor renzmc.library.collections sebagai c
dari renzmc.library.collections impor buat_antrian, buat_counter
```

## Antrian (Queue) — `Antrian`

Antrian FIFO (First-In-First-Out).

| Metode | Deskripsi |
|--------|-----------|
| `append(x)` | Tambah ke belakang |
| `popleft()` | Ambil dari depan |
| `appendleft(x)` | Tambah ke depan |
| `pop()` | Ambil dari belakang |
| `extend(iterable)` | Tambah banyak |

```renzmc
impor renzmc.library.collections sebagai c

a itu c.buat_antrian([1, 2, 3])
tampilkan a.popleft()   // 1
tampilkan a             // Antrian([2, 3])
```

## Tumpukan (Stack) — `Tumpukan`

Tumpukan LIFO (Last-In-First-Out).

```renzmc
impor renzmc.library.collections sebagai c

t itu c.buat_tumpukan([1, 2, 3])
tampilkan t.pop()   // 3
tampilkan t         // Tumpukan([1, 2])
```

## `DefaultDict`

Dictionary yang otomatis membuat nilai default untuk kunci yang belum ada.

```renzmc
impor renzmc.library.collections sebagai c

d itu c.buat_defaultdict(int)
d["x"] itu d["x"] + 1
tampilkan d   // DefaultDict(<class 'int'>, {'x': 1})
```

> Tanpa `DefaultDict`, mengakses kunci yang tidak ada akan memunculkan `KeyError`. Dengan `DefaultDict`, nilai default (`0` untuk `int`, `""` untuk `str`, `[]` untuk `list`) dibuat otomatis.

## `OrderedDict`

Dictionary yang mengingat urutan penyisipan.

```renzmc
impor renzmc.library.collections sebagai c

od itu c.buat_ordered_dict()
od["b"] itu 2
od["a"] itu 1
tampilkan od   // OrderedDict({'b': 2, 'a': 1})
```

## `Counter`

Menghitung frekuensi elemen.

| Metode | Deskripsi |
|--------|-----------|
| `most_common(n)` | `n` elemen paling sering |
| `elements()` | Iterator elemen berulang |
| `update(iterable)` | Tambah hitungan |
| `subtract(iterable)` | Kurangi hitungan |

```renzmc
impor renzmc.library.collections sebagai c

co itu c.buat_counter(["a", "b", "a", "c", "a"])
tampilkan co.most_common(2)   // [('a', 3), ('b', 1)]
tampilkan co["a"]             // 3
```

## `RantaiMap` (ChainMap)

Menggabungkan beberapa dictionary menjadi satu tampilan.

```renzmc
impor renzmc.library.collections sebagai c

default itu {"tema": "terang", "bahasa": "id"}
pengguna itu {"tema": "gelap"}
gabung itu c.buat_chain_map(pengguna, default)
tampilkan gabung["tema"]     // gelap (prioritas map pertama)
tampilkan gabung["bahasa"]   // id
```

## `NamedTuple`

Tuple dengan field bernama.

```renzmc
impor renzmc.library.collections sebagai c

Titik itu c.buat_named_tuple("Titik", ["x", "y"])
p itu Titik(3, 4)
tampilkan p.x   // 3
tampilkan p.y   // 4
```

## Fungsi Heap

| Fungsi | Deskripsi |
|--------|-----------|
| `heapify(list)` | Ubah list menjadi heap (di tempat) |
| `heappush(heap, item)` | Tambah item |
| `heappop(heap)` | Ambil item terkecil |
| `heappushpop(heap, item)` | Push lalu pop |
| `heapreplace(heap, item)` | Pop lalu push |
| `nlargest(n, iterable, key=None)` | `n` terbesar |
| `nsmallest(n, iterable, key=None)` | `n` terkecil |

```renzmc
impor renzmc.library.collections sebagai c

tampilkan c.nlargest(2, [3, 1, 4, 1, 5])   // [5, 4]
tampilkan c.nsmallest(2, [3, 1, 4, 1, 5])  // [1, 1]

heap itu [5, 1, 3]
c.heapify(heap)
tampilkan c.heappop(heap)   // 1
```

## Fungsi Lain

| Fungsi | Deskripsi |
|--------|-----------|
| `buat_antrian(iterable=None)` | Buat `Antrian` |
| `buat_tumpukan(iterable=None)` | Buat `Tumpukan` |
| `buat_defaultdict(factory=None)` | Buat `DefaultDict` |
| `buat_ordered_dict()` | Buat `OrderedDict` |
| `buat_counter(iterable=None)` | Buat `Counter` |
| `buat_named_tuple(typename, fields)` | Buat kelas named tuple |
| `buat_chain_map(*maps)` | Buat `RantaiMap` |
| `deque_siklus(iterable, maxlen=None)` | Deque dengan panjang maksimum |

## Contoh Lengkap: Hitung Frekuensi Kata

```renzmc
impor renzmc.library.collections sebagai c
dari renzmc.library.string impor huruf_kecil

teks itu "apel jeruk apel mangga jeruk apel"
kata itu pisah(huruf_kecil(teks), " ")
frekuensi itu c.buat_counter(kata)

untuk setiap pasangan dari frekuensi.most_common()
    tampilkan pasangan[0] + ": " + ke_teks(pasangan[1])
selesai
```

## Catatan

- `Counter`, `DefaultDict`, dan `OrderedDict` adalah subclass `dict`; operasi `dict` biasa tetap berlaku.
- `buat_named_tuple` mengembalikan **kelas**, bukan instance; panggil dengan nilai untuk membuat objek.
- `heapify` mengubah list **di tempat** dan tidak mengembalikan list baru.
- `nlargest`/`nsmallest` lebih efisien daripada mengurutkan seluruh data bila `n` kecil.
- Akses kunci yang tidak ada pada `DefaultDict` akan **membuat** entri baru; hati-hati saat hanya ingin memeriksa.
