# Fungsi Teks (String)

Fungsi bawaan untuk mengolah teks. Semua fungsi ini **selalu tersedia** tanpa `impor`. Untuk fungsi teks yang lebih lengkap (padding, validasi, enkripsi ROT13, dan lain-lain), lihat modul pustaka standar [string](../standard_library/string.md).

---

## Ringkasan Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `huruf_besar(teks)` | Ubah ke huruf besar |
| `huruf_kecil(teks)` | Ubah ke huruf kecil |
| `potong(teks, start, end)` | Ambil sebagian teks |
| `gabung(pemisah, *item)` | Gabungkan beberapa teks |
| `pisah(teks, pemisah)` | Pecah teks menjadi list |
| `ganti(teks, lama, baru)` | Ganti substring |
| `mulai_dengan(teks, awalan)` | Cek awalan |
| `akhir_dengan(teks, akhiran)` | Cek akhiran |
| `berisi(teks, subteks)` | Cek substring |
| `hapus_spasi(teks)` | Hapus spasi di awal/akhir |
| `format_teks(template, *args)` | Format template `{}` |
| `adalah_huruf(teks)` | Semua karakter huruf? |
| `adalah_angka(teks)` | Semua karakter digit? |
| `adalah_alfanumerik(teks)` | Huruf/angka saja? |
| `adalah_huruf_besar(teks)` | Semua huruf besar? |
| `adalah_huruf_kecil(teks)` | Semua huruf kecil? |
| `adalah_spasi(teks)` | Semua whitespace? |

---

## huruf_besar dan huruf_kecil

```rmc
tampilkan huruf_besar("halo dunia")   # HALO DUNIA
tampilkan huruf_kecil("HALO DUNIA")   # halo dunia
```

---

## potong

Mengambil potongan teks dari indeks `start` hingga sebelum `end`. Jika `end` dihilangkan, mengambil sampai akhir.

```rmc
tampilkan potong("abcdef", 1, 4)   # bcd
tampilkan potong("abcdef", 2)      # cdef
tampilkan potong("abcdef", 0, 3)   # abc
```

> Indeks dimulai dari 0. Karakter pada posisi `end` **tidak** ikut.

---

## gabung

Menggabungkan beberapa item dengan pemisah. Argumen pertama adalah pemisah, diikuti item-item yang digabung.

```rmc
tampilkan gabung("-", "a", "b", "c")       # a-b-c
tampilkan gabung(", ", "apel", "jeruk")    # apel, jeruk
tampilkan gabung("", "Ha", "lo")           # Halo
```

---

## pisah

Memecah teks menjadi list berdasarkan pemisah. Jika pemisah dihilangkan, memecah berdasarkan whitespace.

```rmc
tampilkan pisah("a,b,c", ",")          # ['a', 'b', 'c']
tampilkan pisah("apel jeruk mangga")   # ['apel', 'jeruk', 'mangga']
```

---

## ganti

Mengganti semua kemunculan substring lama dengan yang baru.

```rmc
tampilkan ganti("aaa", "a", "b")             # bbb
tampilkan ganti("halo dunia", "dunia", "kawan")  # halo kawan
```

---

## mulai_dengan dan akhir_dengan

```rmc
tampilkan mulai_dengan("halo", "ha")   # True
tampilkan akhir_dengan("halo", "lo")   # True
tampilkan mulai_dengan("halo", "lo")   # False
```

---

## berisi

Mengecek apakah sebuah **teks** mengandung subteks tertentu. Argumen pertama **harus teks**.

```rmc
tampilkan berisi("halo dunia", "dunia")   # True
tampilkan berisi("halo dunia", "mars")    # False
```

> Untuk mengecek keanggotaan pada **list/kamus**, gunakan operator `dalam`, misalnya `"apel" dalam daftar` atau `"a" dalam kunci(kamus)`. `berisi` khusus untuk teks.

---

## hapus_spasi

Menghapus spasi/whitespace di awal dan akhir teks.

```rmc
tampilkan hapus_spasi("   halo   ")   # "halo"
```

---

## format_teks

Memformat template dengan placeholder `{}`. Berguna sebagai alternatif penggabungan teks.

```rmc
tampilkan format_teks("Halo {}", "Dunia")             # Halo Dunia
tampilkan format_teks("{} + {} = {}", 1, 2, 3)        # 1 + 2 = 3
```

---

## Fungsi Pemeriksa Karakter

```rmc
tampilkan adalah_huruf("abc")          # True
tampilkan adalah_huruf("ab1")          # False
tampilkan adalah_angka("123")          # True
tampilkan adalah_angka("12a")          # False
tampilkan adalah_alfanumerik("ab12")   # True
tampilkan adalah_huruf_besar("ABC")    # True
tampilkan adalah_huruf_kecil("abc")    # True
tampilkan adalah_spasi("   ")          # True
```

---

## Contoh: Normalisasi Input

```rmc
masukan_mentah itu "   Budi Santoso   "
nama_bersih itu hapus_spasi(masukan_mentah)
tampilkan huruf_besar(nama_bersih)   # BUDI SANTOSO
```

---

## Lihat Juga

- [standard_library/string.md](../standard_library/string.md) — fungsi teks lengkap (padding, `judul`, `rot13`, dll.)
- [type_functions.md](type_functions.md) — konversi `ke_teks`
