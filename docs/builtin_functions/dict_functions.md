# Fungsi Kamus (Dictionary)

Fungsi bawaan untuk bekerja dengan kamus (`dict`). Semua fungsi ini **selalu tersedia** tanpa `impor`.

Kamus di RenzMcLang ditulis dengan kurung kurawal dan pasangan `kunci: nilai`:

```rmc
data itu {"nama": "Budi", "umur": 25}
```

---

## Ringkasan Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `kunci(kamus)` | List semua kunci |
| `nilai(kamus)` | List semua nilai |
| `item(kamus)` | List pasangan `(kunci, nilai)` |
| `hapus_kunci(kamus, kunci)` | Hapus satu kunci |

---

## kunci

Mengembalikan **list** berisi semua kunci kamus, sesuai urutan penyisipan.

```rmc
data itu {"a": 1, "b": 2, "c": 3}
tampilkan kunci(data)   # ['a', 'b', 'c']
```

---

## nilai

Mengembalikan **list** berisi semua nilai.

```rmc
data itu {"a": 1, "b": 2, "c": 3}
tampilkan nilai(data)   # [1, 2, 3]
```

---

## item

Mengembalikan **list pasangan** `(kunci, nilai)` sebagai tuple.

```rmc
data itu {"a": 1, "b": 2}
tampilkan item(data)   # [('a', 1), ('b', 2)]
```

Berguna untuk mengiterasi kunci dan nilai sekaligus:

```rmc
data itu {"apel": 3, "jeruk": 2}
untuk setiap pasangan dari item(data)
    tampilkan pasangan[0] + " = " + ke_teks(pasangan[1])
selesai
```

---

## hapus_kunci

Menghapus sebuah kunci dari kamus. Jika kunci tidak ada akan error.

```rmc
data itu {"a": 1, "b": 2}
hapus_kunci(data, "a")
tampilkan data   # {'b': 2}
```

---

## Mengakses dan Mengubah Kamus

Akses nilai dengan `kamus[kunci]`:

```rmc
data itu {"nama": "Siti"}
tampilkan data["nama"]   # Siti
```

Menambah atau mengubah nilai memakai `itu` untuk penetapan indeks:

```rmc
data itu {}
data["umur"] itu 20
data["nama"] itu "Siti"
tampilkan data   # {'umur': 20, 'nama': 'Siti'}
```

> **Penting:** penetapan indeks memakai `itu`, **bukan** `=`. `data["umur"] = 20` akan menghasilkan *ParserError*. Gunakan `data["umur"] itu 20`.

---

## Mengecek Keberadaan Kunci

Gunakan operator `dalam` pada `kunci(kamus)`:

```rmc
data itu {"a": 1}
jika "a" dalam kunci(data)
    tampilkan "Kunci ada"
selesai
```

> Jangan memakai `berisi(kunci(data), "a")` — `berisi` khusus untuk teks dan akan error jika argumen pertama berupa list.

---

## Contoh: Menghitung Frekuensi

```rmc
kata itu ["apel", "jeruk", "apel", "mangga", "apel"]
frekuensi itu {}

untuk setiap k dari kata
    jika k dalam kunci(frekuensi)
        frekuensi[k] itu frekuensi[k] + 1
    kalau tidak
        frekuensi[k] itu 1
    selesai
selesai

tampilkan frekuensi   # {'apel': 3, 'jeruk': 1, 'mangga': 1}
```

---

## Lihat Juga

- [list_functions.md](list_functions.md) — fungsi list
- [iteration_functions.md](iteration_functions.md) — iterasi dan `item`
- [type-system.md](../type-system.md) — kamus dan himpunan
