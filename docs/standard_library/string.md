# Modul `string` — Manipulasi Teks

Modul `string` berisi fungsi bantu untuk mengubah, memeriksa, dan mengekstrak teks. Berbeda dengan fungsi bawaan `huruf_besar`/`potong` pada inti bahasa, modul ini menyediakan operasi yang lebih lengkap seperti padding, pemeriksaan karakter, pembalikan kata, dan enkripsi sederhana.

## Impor

```renzmc
dari renzmc.library.string impor huruf_besar, judul, balik_kata
dari renzmc.library.string impor *
```

## Perubahan Huruf

| Fungsi | Deskripsi | Contoh |
|--------|-----------|--------|
| `huruf_besar(teks)` | Semua huruf menjadi kapital | `"halo"` → `"HALO"` |
| `huruf_kecil(teks)` | Semua huruf menjadi kecil | `"HALO"` → `"halo"` |
| `huruf_besar_awal(teks)` | Kapitalkan huruf pertama saja | `"halo dunia"` → `"Halo dunia"` |
| `judul(teks)` | Kapitalkan awal setiap kata | `"halo dunia"` → `"Halo Dunia"` |
| `swap_case(teks)` | Tukar besar/kecil | `"Halo"` → `"hALO"` |

```renzmc
dari renzmc.library.string impor huruf_besar, huruf_kecil, huruf_besar_awal, judul, swap_case
tampilkan huruf_besar("halo")        // HALO
tampilkan huruf_kecil("HALO")        // halo
tampilkan huruf_besar_awal("halo dunia")  // Halo dunia
tampilkan judul("halo dunia")        // Halo Dunia
tampilkan swap_case("Halo Dunia")    // hALO dUNIA
```

## Spasi

| Fungsi | Deskripsi |
|--------|-----------|
| `hapus_spasi(teks)` | Hapus spasi di kedua ujung |
| `hapus_spasi_kiri(teks)` | Hapus spasi kiri |
| `hapus_spasi_kanan(teks)` | Hapus spasi kanan |
| `bersihkan_spasi(teks)` | Rapatkan spasi berlebih menjadi satu |

```renzmc
dari renzmc.library.string impor hapus_spasi, bersihkan_spasi
tampilkan hapus_spasi("  hi  ")        // hi
tampilkan bersihkan_spasi("a   b   c") // a b c
```

## Padding & Perataan

| Fungsi | Deskripsi | Contoh |
|--------|-----------|--------|
| `tengah(teks, lebar, fillchar=' ')` | Rata tengah | `tengah("hi", 6, "*")` → `**hi**` |
| `kiri(teks, lebar, fillchar=' ')` | Rata kiri | `kiri("hi", 5, ".")` → `hi...` |
| `kanan(teks, lebar, fillchar=' ')` | Rata kanan | `kanan("hi", 5, ".")` → `...hi` |
| `zfill(teks, lebar)` | Isi nol di kiri | `zfill("7", 3)` → `007` |

```renzmc
dari renzmc.library.string impor tengah, kiri, kanan, zfill
tampilkan tengah("hi", 6, "*")   // **hi**
tampilkan kiri("hi", 5, ".")     // hi...
tampilkan kanan("hi", 5, ".")    // ...hi
tampilkan zfill("7", 3)          // 007
```

## Hapus Awalan / Akhiran

| Fungsi | Deskripsi |
|--------|-----------|
| `hapus_prefix(teks, prefix)` | Hapus awalan jika ada |
| `hapus_suffix(teks, suffix)` | Hapus akhiran jika ada |

```renzmc
dari renzmc.library.string impor hapus_prefix, hapus_suffix
tampilkan hapus_prefix("hello", "he")   // llo
tampilkan hapus_suffix("hello", "lo")   // hel
```

## Pemeriksaan Karakter

Semua fungsi pemeriksaan mengembalikan `True` atau `False`.

| Fungsi | `True` jika… |
|--------|--------------|
| `is_alpha(teks)` | Semua karakter huruf |
| `is_digit(teks)` | Semua karakter angka |
| `is_alnum(teks)` | Semua karakter huruf/angka |
| `is_space(teks)` | Semua karakter spasi |
| `is_lower(teks)` | Semua huruf kecil |
| `is_upper(teks)` | Semua huruf kapital |
| `is_title(teks)` | Berformat judul |

```renzmc
dari renzmc.library.string impor is_alpha, is_digit
tampilkan is_alpha("abc")    // True
tampilkan is_digit("12a")    // False
```

## Kumpulan Karakter

Fungsi berikut mengembalikan string berisi kumpulan karakter:

| Fungsi | Isi |
|--------|-----|
| `huruf_vokal()` | `"aeiouAEIOU"` |
| `huruf_konsonan()` | Semua konsonan |
| `angka()` | `"0123456789"` |
| `huruf_besar_all()` | `"ABCDEFGHIJKLMNOPQRSTUVWXYZ"` |
| `huruf_kecil_all()` | `"abcdefghijklmnopqrstuvwxyz"` |
| `huruf_all()` | Gabungan huruf besar & kecil |
| `punctuation()` | Semua tanda baca |
| `whitespace()` | Karakter spasi |
| `printable()` | Semua karakter yang dapat dicetak |

```renzmc
dari renzmc.library.string impor huruf_vokal, angka, punctuation
tampilkan huruf_vokal()   // aeiouAEIOU
tampilkan angka()         // 0123456789
```

## Pembalikan & Perhitungan

| Fungsi | Deskripsi | Contoh |
|--------|-----------|--------|
| `balik_kata(teks)` | Balik urutan kata | `"halo dunia"` → `"olah ainud"` |
| `balik_kalimat(teks)` | Balik urutan kata dalam kalimat | `"halo dunia indah"` → `"indah dunia halo"` |
| `hitung_vokal(teks)` | Jumlah vokal | `"halo"` → `2` |
| `hitung_konsonan(teks)` | Jumlah konsonan | `"halo"` → `2` |
| `hitung_kata(teks)` | Jumlah kata | `"halo dunia indah"` → `3` |

```renzmc
dari renzmc.library.string impor balik_kata, hitung_vokal, hitung_kata
tampilkan balik_kata("halo dunia")        // olah ainud
tampilkan hitung_vokal("halo")            // 2
tampilkan hitung_kata("halo dunia indah") // 3
```

## Ekstraksi

| Fungsi | Deskripsi | Contoh |
|--------|-----------|--------|
| `extract_angka(teks)` | Ambil semua digit sebagai string | `"abc123def45"` → `"12345"` |
| `extract_huruf(teks)` | Ambil semua huruf sebagai string | `"abc123def"` → `"abcdef"` |

```renzmc
dari renzmc.library.string impor extract_angka, extract_huruf
tampilkan extract_angka("abc123def45")   // 12345
tampilkan extract_huruf("abc123def")     // abcdef
```

> **Penting:** `extract_angka` mengembalikan **string** hasil penggabungan digit, bukan daftar angka.

## Teks Acak

| Fungsi | Deskripsi |
|--------|-----------|
| `acak_huruf(length=10)` | String huruf acak |
| `acak_angka(length=10)` | String angka acak |
| `acak_alphanumeric(length=10)` | String huruf+angka acak |

```renzmc
dari renzmc.library.string impor acak_alphanumeric
tampilkan acak_alphanumeric(8)   // contoh: a7K2mQ9x
```

## Enkripsi Sederhana

| Fungsi | Deskripsi |
|--------|-----------|
| `rot13(teks)` | Rotasi alfabet 13 langkah |
| `caesar(teks, shift=3)` | Caesar cipher dengan pergeseran |

```renzmc
dari renzmc.library.string impor rot13, caesar
tampilkan rot13("hello")     // uryyb
tampilkan caesar("abc", 1)   // bcd
```

## Contoh Lengkap

```renzmc
dari renzmc.library.string impor judul, hitung_kata, acak_alphanumeric

fungsi ringkas(teks):
    jumlah itu hitung_kata(teks)
    hasil judul(teks) + " (" + ke_teks(jumlah) + " kata)"
selesai

tampilkan ringkas("belajar bahasa renzmc lang")
// Belajar Bahasa Renzmc Lang (4 kata)
tampilkan acak_alphanumeric(6)
```

## Catatan

- Semua fungsi menerima dan mengembalikan **teks** (`str`). Untuk mengubah hasil `extract_angka` menjadi bilangan, gunakan `ke_angka(...)`.
- `rot13` dan `caesar` **bukan** enkripsi aman; hanya untuk keperluan edukasi atau obfuscation ringan.
- `is_*` mengembalikan `False` untuk string kosong, kecuali `is_space("")` juga `False`.
