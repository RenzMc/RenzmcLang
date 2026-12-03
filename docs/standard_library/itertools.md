# Modul `itertools` — Iterasi & Kombinasi

Modul `itertools` menyediakan alat untuk membangun iterator, kombinasi, permutasi, dan pengolahan urutan secara efisien.

> **Penting:** Sebagian besar fungsi mengembalikan **iterator**, bukan list. Untuk melihat atau memakai hasilnya sebagai list, bungkus dengan `list(...)`.

```renzmc
impor renzmc.library.itertools sebagai it
tampilkan list(it.rantai([1, 2], [3, 4]))   // [1, 2, 3, 4]
```

## Impor

```renzmc
impor renzmc.library.itertools sebagai it

// atau impor fungsi tertentu
dari renzmc.library.itertools impor rantai, produk, kombinasi
```

## Iterator Dasar

| Fungsi | Deskripsi | Hasil |
|--------|-----------|-------|
| `hitung(start=0, step=1)` | Hitungan tak terbatas | Iterator |
| `siklus(iterable)` | Ulang tanpa henti | Iterator |
| `ulangi(object, times=None)` | Ulangi objek | Iterator |
| `akumulasi(iterable, func=+)` | Akumulasi berjalan | Iterator |
| `rantai(*iterables)` | Gabung berurutan | Iterator |
| `rantai_dari_iterable(iterable)` | Gabung dari iterable of iterables | Iterator |
| `islice(iterable, start, stop, step)` | Potong iterator | Iterator |
| `teteskan(iterable, n)` | Lewati `n` elemen | Iterator |
| `konsumsi(iterator, n=None)` | Habiskan iterator | — |

```renzmc
impor renzmc.library.itertools sebagai it

tampilkan list(it.rantai([1, 2], [3, 4]))       // [1, 2, 3, 4]
tampilkan list(it.ulangi("x", 3))               // ['x', 'x', 'x']
tampilkan list(it.akumulasi([1, 2, 3, 4]))      // [1, 3, 6, 10]
tampilkan list(it.islice([1, 2, 3, 4, 5], 1, 4)) // [2, 3, 4]
```

## Kombinasi & Permutasi

| Fungsi | Deskripsi | Hasil |
|--------|-----------|-------|
| `produk(*iterables, repeat=1)` | Cartesian product | Iterator tuple |
| `permutasi(iterable, r=None)` | Permutasi | Iterator tuple |
| `kombinasi(iterable, r)` | Kombinasi | Iterator tuple |
| `kombinasi_dengan_pengulangan(iterable, r)` | Kombinasi dengan pengulangan | Iterator tuple |

```renzmc
impor renzmc.library.itertools sebagai it

tampilkan list(it.produk([1, 2], ["a", "b"]))
// [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]

tampilkan list(it.permutasi([1, 2, 3], 2))
// [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]

tampilkan list(it.kombinasi([1, 2, 3], 2))
// [(1, 2), (1, 3), (2, 3)]
```

## Pengelompokan & Pemotongan

| Fungsi | Deskripsi |
|--------|-----------|
| `batched(iterable, n)` | Bagi menjadi batch ukuran `n` |
| `chunked(iterable, n)` | Bagi menjadi potongan ukuran `n` |
| `grupby(iterable, key=None)` | Kelompokkan elemen berurutan |
| `kompres(data, selectors)` | Saring berdasarkan mask |
| `filterfalse(predicate, iterable)` | Elemen yang **gagal** predikat |
| `ambil_while(predicate, iterable)` | Ambil selama predikat benar |
| `perpanjang(iterable, fillvalue=None)` | Ratakan satu level |
| `zip_longest(*iterables, fillvalue=None)` | Zip dengan pengisi |

```renzmc
impor renzmc.library.itertools sebagai it

tampilkan list(it.batched([1, 2, 3, 4, 5], 2))   // [[1, 2], [3, 4], [5]]
tampilkan list(it.flatten([[1, 2], [3], [4, 5]])) // [1, 2, 3, 4, 5]
tampilkan list(it.filterfalse(lambda x: x % 2 == 0, [1, 2, 3, 4]))  // [1, 3]
```

## Jendela & Pasangan

| Fungsi | Deskripsi |
|--------|-----------|
| `pairwise(iterable)` | Pasangan berurutan |
| `sliding_window(iterable, n)` | Jendela bergeser |
| `roundrobin(*iterables)` | Ambil bergiliran |
| `interleave(*iterables)` | Selang-seling |

```renzmc
impor renzmc.library.itertools sebagai it

tampilkan list(it.pairwise([1, 2, 3, 4]))   // [(1, 2), (2, 3), (3, 4)]
tampilkan list(it.interleave([1, 3], [2, 4])) // [1, 3, 2, 4]
```

> ⚠️ **Bug:** `sliding_window` dapat **menggantung (infinite loop)** ketika iterator habis. Hindari pemakaian pada versi ini; sebagai gantinya gunakan `batched` atau loop manual.

## Utilitas Lain

| Fungsi | Deskripsi |
|--------|-----------|
| `nth(iterable, n, default=None)` | Elemen ke-`n` |
| `quantify(iterable, pred=bool)` | Hitung elemen yang lolos predikat |
| `filter_tee(iterable, n=2)` | Salin iterator menjadi `n` |

```renzmc
impor renzmc.library.itertools sebagai it

tampilkan it.nth([10, 20, 30], 1)                       // 20
tampilkan it.quantify([1, 2, 3, 4], lambda x: x % 2 == 0)  // 2
```

## Contoh Lengkap: Semua Kombinasi Menu

```renzmc
impor renzmc.library.itertools sebagai it

makanan itu ["nasi", "mie", "roti"]
minuman itu ["teh", "kopi"]

kombinasi_menu itu list(it.produk(makanan, minuman))
untuk setiap pasangan dari kombinasi_menu
    tampilkan pasangan[0] + " + " + pasangan[1]
selesai
```

## Catatan

- Iterator bersifat **sekali pakai**: setelah dihabiskan, tidak bisa diulang. Simpan ke list bila perlu dipakai berkali-kali.
- `hitung` dan `siklus` tak terbatas; selalu batasi dengan `islice` atau `berhenti`.
- `list(...)` adalah builtin untuk mengubah iterator menjadi list.
- `zip_longest` dengan `fillvalue` kustom mungkin tidak diterapkan pada versi ini; hasil default mengisi `kosong`.
- Hindari `sliding_window` karena bug infinite loop.
