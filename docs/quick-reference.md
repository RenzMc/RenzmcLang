# Referensi Cepat RenzMcLang

Lembar contekan sintaks dan fungsi yang paling sering dipakai. Semua contoh sudah diverifikasi terhadap RenzMcLang 1.0.0.

## Menjalankan Program

```bash
renzmc program.rmc          # jalankan berkas
rmc program.rmc             # alias
renzmc -c 'tampilkan 1+2'   # kode inline
renzmc --lint program.rmc   # periksa
renzmc --format --fix file  # format & simpan
renzmc --version            # versi
python -m renzmc file.rmc   # lewat modul
```

## Komentar

```text
// satu baris
# satu baris
-- satu baris
/* multi
   baris */
--[[ multi
     baris ]]
```

## Variabel

```text
nama itu "Budi"          // deklarasi
umur: int itu 20         // dengan tipe
a, b itu 1, 2            // banyak variabel
buat x sebagai 42        // alternatif
x = 10                   // ubah nilai
x += 1                   // majemuk
simpan x ke 20           // alternatif
```

## Tipe & Literal

```text
42              // int
3.14            // float
"halo"          // str
'halo'          // str
"""multi"""     // str multi-baris
f"Halo {nama}"  // f-string
r"C:\path"      // raw string
benar / salah   // bool
kosong          // None
[1, 2, 3]       // list
{"a": 1}        // dict
{|1, 2, 3|}     // set
(1, 2, 3)       // tuple
```

## Operator

```text
+  -  *  /  //  %  **        // aritmetika
==  !=  >  <  >=  <=         // perbandingan
dan  atau  tidak  !          // logika
adalah  bukan                // identitas
dalam  tidak dalam           // keanggotaan
&  |  ^  ~  <<  >>           // bitwise
:=                           // walrus
x jika cond lainnya y        // ternary
```

## Output

```text
tampilkan "Halo"
tampilkan(1 + 2)
tampilkan f"Nama: {nama}"
```

## Percabangan

```text
jika x > 10
    tampilkan "besar"
lainnya jika x > 5
    tampilkan "sedang"
lainnya
    tampilkan "kecil"
selesai
```

## Perulangan

```text
// rentang inklusif
untuk i dari 1 sampai 5:
    tampilkan i
selesai

// iterasi koleksi
untuk setiap x dari [1, 2, 3]
    tampilkan x
selesai

// alternatif
untuk x dalam [1, 2, 3]:
    tampilkan x
selesai

// while
selama n < 5:
    n += 1
selesai

// kendali
lanjut     // continue
berhenti   // break
```

## Fungsi

```text
fungsi tambah(a, b):
    hasil a + b
selesai

fungsi sapa dengan nama
    tampilkan f"Halo {nama}"
selesai

fungsi kuadrat(x: int) -> int:
    hasil x * x
selesai
```

## Lambda

```text
f itu lambda a, b: a + b        // multi-param
g itu lambda dengan x -> x * 2  // satu param
```

## Kelas

```text
kelas Hewan:
    konstruktor(nama):
        diri.nama = nama
    selesai
    metode suara():
        hasil "..."
    selesai
selesai

h itu Hewan("Budi")
tampilkan h.nama
tampilkan h.suara()
```

## Penanganan Error

```text
coba
    x itu 1 / 0
tangkap sebagai e
    tampilkan e
tangkap ValueError sebagai e
    tampilkan "value error"
akhirnya
    tampilkan "selesai"
selesai
```

## Switch

```text
cocok nilai
    kasus 1
        tampilkan "satu"
    kasus 2
        tampilkan "dua"
    bawaan
        tampilkan "lain"
selesai
```

## Comprehension

```text
[i * i untuk setiap i dari [1,2,3,4]]
[i untuk setiap i dari [1,2,3,4] jika i % 2 == 0]
{i: i * i untuk setiap i dari [1,2,3]}
```

## Import

```text
impor renzmc.library.math
dari renzmc.library.fileio impor baca_teks
impor os
dari math impor sqrt
impor_python math
tampilkan panggil_python math.sqrt(16)
```

## Dekorator

```text
@dekor
buat fungsi halo():
    hasil "hi"
selesai
```

## Async

```text
asinkron fungsi ambil():
    hasil "data"
selesai

tampilkan tunggu ambil()
```

## Context Manager

```text
dari renzmc.library.fileio impor buka_teks
dengan buka_teks("data.txt", "w") sebagai f
    f.write("halo")
selesai
```

## Fungsi Bawaan Populer

### Teks
```text
panjang(s)          huruf_besar(s)      huruf_kecil(s)
potong(s, a, b)     gabung(sep, ...)    pisah(s, sep)
ganti(s, a, b)      mulai_dengan(s, p)  akhir_dengan(s, p)
berisi(s, sub)      hapus_spasi(s)      ke_teks(x)
ke_angka(x)         format_teks(t, ...) base64_encode(s)
base64_decode(s)    url_encode(s)       url_decode(s)
hash_teks(s, alg)
```

### Angka
```text
abs(x)  round(x)  min(...)  max(...)  sum(iter)
pow(a, b)  int(x)  float(x)
```

### List
```text
tambah(l, x)     hapus(l, x)      hapus_pada(l, i)
masukkan(l, i, x) urutkan(l)      balikkan(l)
hitung(l, x)     indeks(l, x)     extend(l, it)
salin(l)         salin_dalam(l)
```

### Dict
```text
kunci(d)  nilai(d)  item(d)  hapus_kunci(d, k)
```

### Iterasi
```text
map_func(f, it)   filter_func(f, it)  reduce_func(f, it)
zip(a, b)         enumerate(it)       range_func(n)
sorted_func(it)   reversed_renzmc(it) any_func(it)  all_func(it)
```

### Tipe
```text
jenis(x)  isinstance(x, tipe)  type(x)
list(x)   tuple(x)  dict()  set(x)  str(x)  bool(x)
```

### Sistem
```text
waktu()  tanggal()  acak()  tidur(detik)
```

> Daftar lengkap 143 fungsi ada di [builtin_functions/](builtin_functions/).

## Standard Library

```text
renzmc.library.base64       renzmc.library.collections
renzmc.library.datetime     renzmc.library.fileio
renzmc.library.hashlib      renzmc.library.http
renzmc.library.itertools    renzmc.library.json
renzmc.library.math         renzmc.library.os
renzmc.library.pathlib      renzmc.library.random
renzmc.library.re           renzmc.library.statistics
renzmc.library.string       renzmc.library.urllib
renzmc.library.uuid
```

## Kata Kunci Terlarang (ringkas)

```text
jika kalau maka tidak lainnya kalau_tidak selesai akhir selama ulangi kali
untuk setiap dari sampai lanjut berhenti lewati coba tangkap akhirnya cocok
kasus bawaan simpan ke dalam itu adalah bukan tampilkan tunjukkan tanya buat
fungsi dengan parameter panggil jalankan kembali hasil kembalikan kelas metode
konstruktor warisi gunakan impor impor_python panggil_python modul paket lambda
fungsi_cepat async asinkron await tunggu yield hasilkan hasil_bertahap hasil_dari
dekorator properti metode_statis metode_kelas sebagai jenis_data tipe generator
dan atau benar salah self ini diri rute get post put delete api endpoint stream
aliran emit pancar listen dengar map peta filter saring reduce kurangi error
kesalahan some none kosong simpan_cache lazy malas
```

## Jebakan Umum

| Salah | Benar |
|-------|-------|
| `itu x = 5` | `x itu 5` |
| `true` / `false` | `benar` / `salah` |
| `null` / `None` | `kosong` |
| `jika x > 5:` | `jika x > 5` |
| `fungsi f(a, b)` | `fungsi f(a, b):` |
| `[i*i untuk i dari ...]` | `[i*i untuk setiap i dari ...]` |
| `{1,2,3}` (set) | `{\|1,2,3\|}` atau `set([1,2,3])` |
| `lambda dengan a, b ->` | `lambda a, b:` |
| `tangkap e` (semua) | `tangkap sebagai e` |
| `impor fileio` | `impor renzmc.library.fileio` |
| `tampilkan "a", "b"` | `tampilkan f"a {'b'}"` |

## Langkah Selanjutnya

- [Dasar Sintaks](syntax-basics.md)
- [Sistem Tipe](type-system.md)
- [Fitur Lanjutan](advanced-features.md)
- [Contoh Program](examples.md)
