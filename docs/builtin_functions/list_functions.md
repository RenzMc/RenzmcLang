# Fungsi List

Fungsi bawaan untuk memanipulasi list. Semua fungsi ini **selalu tersedia** tanpa `impor`.

> **Penting:** Sebagian besar fungsi list memodifikasi list **secara langsung** (*in-place*) dan mengembalikan `None`. Pengecualian yang jelas ditandai pada tabel.

---

## Ringkasan Fungsi

| Fungsi | Deskripsi | In-place? |
|--------|-----------|-----------|
| `tambah(list, item)` | Tambah item di akhir (append) | Ya |
| `extend(list, iterable)` | Tambah banyak item di akhir | Ya |
| `masukkan(list, index, item)` | Sisipkan item pada posisi | Ya |
| `hapus(list, item)` | Hapus kemunculan pertama item | Ya |
| `hapus_pada(list, index)` | Hapus item pada indeks | Ya |
| `urutkan(list)` | Urutkan naik | Ya |
| `balikkan(list)` | Balik urutan | Ya |
| `hitung(list, item)` | Hitung kemunculan item | Tidak |
| `indeks(list, item)` | Indeks pertama item | Tidak |
| `salin(obj)` | Salinan dangkal | Tidak |
| `salin_dalam(obj)` | Salinan dalam (deep copy) | Tidak |

---

## tambah (append)

```rmc
buah itu ["apel", "jeruk"]
tambah(buah, "mangga")
tampilkan buah   # ['apel', 'jeruk', 'mangga']
```

---

## extend

Menambahkan seluruh elemen dari iterable lain ke akhir list.

```rmc
a itu [1, 2, 3]
extend(a, [4, 5])
tampilkan a   # [1, 2, 3, 4, 5]
```

> Catatan: `gabung_daftar` **tidak tersedia** di interpreter walaupun namanya ada di kode sumber lama. Gunakan `extend` untuk menambah banyak item sekaligus, atau panggil `tambah` berulang kali untuk satu item.

---

## masukkan (insert)

Menyisipkan item pada indeks tertentu; elemen setelahnya bergeser.

```rmc
a itu [1, 2, 3]
masukkan(a, 0, 99)
tampilkan a   # [99, 1, 2, 3]

masukkan(a, 2, 50)
tampilkan a   # [99, 1, 50, 2, 3]
```

---

## hapus (remove)

Menghapus **kemunculan pertama** dari item tertentu. Jika tidak ditemukan akan error.

```rmc
a itu [1, 2, 3, 2]
hapus(a, 2)
tampilkan a   # [1, 3, 2]
```

---

## hapus_pada (pop)

Menghapus item berdasarkan **indeks**.

```rmc
a itu [10, 20, 30]
hapus_pada(a, 1)
tampilkan a   # [10, 30]
```

---

## urutkan (sort)

Mengurutkan list secara menaik. Parameter opsional `terbalik=benar` untuk urutan menurun.

```rmc
x itu [3, 1, 2]
urutkan(x)
tampilkan x   # [1, 2, 3]

y itu [3, 1, 2]
urutkan(y, terbalik=benar)
tampilkan y   # [3, 2, 1]
```

> Untuk mendapatkan **list baru** tanpa mengubah aslinya, gunakan `terurut(list)` — lihat [iteration_functions.md](iteration_functions.md).

---

## balikkan (reverse)

Membalik urutan list secara in-place.

```rmc
a itu [1, 2, 3]
balikkan(a)
tampilkan a   # [3, 2, 1]
```

---

## hitung (count)

Menghitung berapa kali sebuah item muncul.

```rmc
tampilkan hitung([1, 2, 2, 3, 2], 2)   # 3
```

---

## indeks (index)

Mengembalikan indeks pertama sebuah item. Error jika tidak ditemukan.

```rmc
tampilkan indeks([10, 20, 30], 20)   # 1
```

---

## salin dan salin_dalam

`salin` membuat salinan **dangkal** (nested list masih berbagi referensi). `salin_dalam` membuat salinan **penuh**.

```rmc
asli itu [1, 2, 3]
salinan itu salin(asli)
tambah(salinan, 4)
tampilkan asli     # [1, 2, 3]
tampilkan salinan  # [1, 2, 3, 4]

nested itu [[1], [2]]
salinan_dalam itu salin_dalam(nested)
tambah(nested[0], 99)
tampilkan salinan_dalam    # [[1], [2]]  (tidak terpengaruh)
```

---

## Contoh: Mengelola Daftar Belanja

```rmc
belanja itu []

tambah(belanja, "beras")
tambah(belanja, "telur")
tambah(belanja, "minyak")

jika hitung(belanja, "telur") > 0
    tampilkan "Telur sudah ada di daftar"
selesai

urutkan(belanja)
tampilkan belanja   # ['beras', 'minyak', 'telur']
```

---

## Lihat Juga

- [iteration_functions.md](iteration_functions.md) — `terurut`, `terbalik`, `map_func`, dll.
- [dict_functions.md](dict_functions.md) — fungsi kamus
- [type-system.md](../type-system.md) — mutabilitas list
