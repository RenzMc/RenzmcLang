# Dasar Sintaks RenzMcLang

Dokumen ini menjelaskan sintaks inti RenzMcLang: komentar, variabel, tipe data, operator, percabangan, perulangan, fungsi, kelas, penanganan error, dan struktur data. Semua contoh di sini sudah diuji terhadap interpreter versi 1.0.0.

## 1. Komentar

RenzMcLang mendukung lima gaya komentar:

```text
// Komentar satu baris gaya C

# Komentar satu baris gaya Python

-- Komentar satu baris gaya Lua

/* Komentar
   multi-baris */

--[[ Komentar
     multi-baris gaya Lua ]]
```

Komentar `//` memiliki keistimewaan: jika `//` menempel langsung pada operand tanpa spasi, token tersebut dibaca sebagai operator pembagian bulat (`//`), bukan komentar. Contoh:

```text
tampilkan 7 // 2      // hasil: 3 (pembagian bulat)
// ini komentar
```

Karena itu, selalu beri spasi sebelum `//` jika maksud Anda adalah komentar.

## 2. Variabel

### Deklarasi

Sintaks deklarasi adalah `nama itu nilai`. Kata kunci `itu` diletakkan **setelah** nama variabel.

```text
nama itu "Budi"
umur itu 20
tinggi itu 175.5
aktif itu benar
kosong itu kosong
```

Deklarasi dengan anotasi tipe:

```text
umur: int itu 20
nama: str itu "Budi"
skor: float itu 9.5
```

Beberapa variabel sekaligus:

```text
a, b itu 1, 2
x, y, z itu 10, 20, 30
```

### Alternatif `buat ... sebagai`

```text
buat x sebagai 42
buat nama sebagai "Ani"
```

Bentuk ini setara dengan `x itu 42`.

### Penugasan ulang

```text
x itu 5
x = 10
tampilkan x        // 10
```

Bentuk `simpan ... ke ...` juga tersedia:

```text
simpan x ke 20
tampilkan x        // 20
```

### Penugasan majemuk

```text
x += 1
x -= 1
x *= 2
x /= 2
x //= 2
x %= 2
x **= 2
x &= 1
x |= 1
x ^= 1
x <<= 1
x >>= 1
```

### Aturan penamaan

- Nama harus diawali huruf atau garis bawah, lalu boleh berisi huruf, angka, dan garis bawah.
- Nama **tidak boleh** sama dengan kata kunci (lihat daftar di bawah).
- RenzMcLang peka huruf besar/kecil: `Nama` dan `nama` adalah dua variabel berbeda.

## 3. Tipe Data

| Tipe | Contoh | Keterangan |
|------|--------|------------|
| `int` | `42`, `-7`, `0` | Bilangan bulat |
| `float` | `3.14`, `-0.5`, `2.0` | Bilangan desimal |
| `str` | `"halo"`, `'halo'`, `"""multi"""` | Teks |
| `bool` | `benar`, `salah` | Boolean (`true`/`false` tidak dikenali) |
| `None` | `kosong` | Nilai kosong |
| `list` | `[1, 2, 3]` | Daftar terurut, bisa diubah |
| `dict` | `{"a": 1, "b": 2}` | Pemetaan kunci-nilai |
| `set` | `{|1, 2, 3|}` | Himpunan unik |
| `tuple` | `(1, 2, 3)` | Urutan tetap |

> Penting: `{1, 2, 3}` **bukan** himpunan. Kurung kurawal selalu dibaca sebagai `dict`, sehingga `{1, 2, 3}` menghasilkan error "Diharapkan ':' setelah kunci dalam kamus". Gunakan `{|1, 2, 3|}` untuk himpunan.

### String

String dapat ditulis dengan kutip tunggal, kutip ganda, atau tiga kutip:

```text
s1 itu 'halo'
s2 itu "halo"
s3 itu """teks
multi baris"""
```

String mentah (raw) mempertahankan backslash apa adanya:

```text
path itu r"C:\Users\Budi"
```

String format (f-string) menyisipkan ekspresi di dalam `{...}`:

```text
nama itu "Budi"
umur itu 20
tampilkan f"Halo {nama}, umur {umur}"
tampilkan f"2 + 3 = {2 + 3}"
```

Escape sequence yang didukung: `\n` (baris baru), `\t` (tab), `\r` (carriage return), `\\` (backslash), `\"`/`\'` (kutip).

### Angka

```text
bulat itu 42
desimal itu 3.14
negatif itu -10
besar itu 1_000_000    // garis bawah pemisah tidak didukung; tulis 1000000
```

> RenzMcLang tidak mendukung garis bawah sebagai pemisah angka. Tulis `1000000`, bukan `1_000_000`.

## 4. Operator

### Aritmetika

| Operator | Arti | Contoh |
|----------|------|--------|
| `+` | Penjumlahan / konkatenasi string | `2 + 3` → `5` |
| `-` | Pengurangan | `5 - 2` → `3` |
| `*` | Perkalian | `4 * 3` → `12` |
| `/` | Pembagian | `7 / 2` → `3.5` |
| `//` | Pembagian bulat | `7 // 2` → `3` |
| `%` | Sisa bagi | `7 % 2` → `1` |
| `**` | Pangkat | `2 ** 3` → `8` |

### Perbandingan

| Operator | Arti |
|----------|------|
| `==` | Sama dengan |
| `!=` | Tidak sama dengan |
| `>` | Lebih dari |
| `<` | Kurang dari |
| `>=` | Lebih dari atau sama dengan |
| `<=` | Kurang dari atau sama dengan |

Bentuk kata juga tersedia: `sama dengan`, `tidak sama dengan`, `lebih dari`, `kurang dari`, `lebih dari atau sama dengan`, `kurang dari atau sama dengan`.

### Logika

| Operator | Arti |
|----------|------|
| `dan` | DAN logika |
| `atau` | ATAU logika |
| `tidak` | Negasi |
| `!` | Negasi (simbol) |

### Identitas dan keanggotaan

```text
a adalah b          // identitas (is)
a bukan b           // bukan identitas (is not)
x dalam daftar      // keanggotaan (in)
x tidak dalam daftar
```

### Bitwise

```text
a & b      // AND
a | b      // OR
a ^ b      // XOR
~a         // NOT
a << 1     // geser kiri
a >> 1     // geser kanan
```

### Ternary

```text
status itu "dewasa" jika umur >= 18 lainnya "anak"
```

### Operator walrus

Walrus `:=` mendeklarasikan variabel di tengah ekspresi, umumnya di dalam kondisi:

```text
data itu [1, 2, 3, 4]
jika (n := panjang(data)) > 3
    tampilkan f"Panjang {n} lebih dari 3"
selesai
```

## 5. Output

Gunakan `tampilkan`:

```text
tampilkan "Halo"
tampilkan("Halo")
tampilkan 1 + 2
```

`tampilkan` menerima lebih dari satu argumen, tetapi hasilnya dicetak sebagai **tuple**, bukan dipisah spasi:

```text
tampilkan "Nama:", "Budi"
// keluaran: ('Nama:', 'Budi')
```

Untuk keluaran yang rapi, gunakan f-string:

```text
tampilkan f"Nama: {'Budi'}"
```

## 6. Percabangan

### `jika` / `lainnya`

Tidak ada titik dua setelah kondisi. Blok diakhiri `selesai`.

```text
nilai itu 75

jika nilai >= 90
    tampilkan "A"
lainnya jika nilai >= 75
    tampilkan "B"
lainnya
    tampilkan "C"
selesai
```

Kata kunci `maka` boleh ditambahkan setelah kondisi, tetapi opsional:

```text
jika nilai > 60 maka
    tampilkan "lulus"
selesai
```

Bentuk `kalau tidak` setara dengan `lainnya`:

```text
jika aktif
    tampilkan "aktif"
kalau tidak
    tampilkan "nonaktif"
selesai
```

> Jangan menulis `jika nilai > 60:` — titik dua setelah kondisi `jika` akan menghasilkan error parser.

## 7. Perulangan

### `untuk ... dari ... sampai ...`

Batas atas **inklusif**. Artinya `dari 1 sampai 3` menghasilkan `1, 2, 3`.

```text
untuk i dari 1 sampai 3:
    tampilkan i
selesai
```

Titik dua setelah `sampai` opsional.

### `untuk setiap ... dari ...`

Iterasi langsung atas koleksi. Titik dua **tidak** diperbolehkan pada bentuk ini.

```text
untuk setiap buah dari ["apel", "jeruk", "mangga"]
    tampilkan buah
selesai
```

### `untuk ... dalam ...`

Bentuk alternatif untuk iterasi koleksi, titik dua opsional:

```text
untuk x dalam [10, 20, 30]:
    tampilkan x
selesai
```

### `selama`

```text
n itu 0
selama n < 3:
    tampilkan n
    n += 1
selesai
```

### `berhenti` dan `lanjut`

```text
untuk i dari 1 sampai 5:
    jika i == 3
        lanjut        // lewati iterasi ini
    selesai
    jika i == 4
        berhenti      // hentikan perulangan
    selesai
    tampilkan i
selesai
// keluaran: 1, 2
```

> Kata kunci `lewati` dan `ulangi` dikenali lexer tetapi **tidak** diimplementasikan oleh parser. Gunakan `lanjut` dan `berhenti`.

## 8. Fungsi

### Deklarasi dengan tanda kurung

Fungsi dengan parameter di dalam tanda kurung **wajib** diakhiri titik dua setelah `)`.

```text
fungsi tambah(a, b):
    hasil a + b
selesai

tampilkan tambah(2, 3)   // 5
```

### Deklarasi tanpa tanda kurung

Bentuk `dengan` tidak memerlukan titik dua:

```text
fungsi sapa dengan nama
    tampilkan f"Halo {nama}"
selesai

sapa("Budi")
```

### Mengembalikan nilai

```text
fungsi faktorial(n):
    jika n <= 1
        hasil 1
    selesai
    hasil n * faktorial(n - 1)
selesai
```

`hasil` dan `kembalikan` adalah sinonim.

### Anotasi tipe

```text
fungsi kuadrat(x: int) -> int:
    hasil x * x
selesai
```

### Parameter default

```text
fungsi sapa(nama, sapaan="Halo"):
    hasil f"{sapaan}, {nama}"
selesai

tampilkan sapa("Budi")           // Halo, Budi
tampilkan sapa("Budi", "Hai")    // Hai, Budi
```

### Lambda

Lambda dua parameter atau lebih memakai titik dua:

```text
kali itu lambda a, b: a * b
tampilkan kali(3, 4)   // 12
```

Lambda satu parameter boleh memakai `dengan ... ->`:

```text
kuadrat itu lambda dengan x -> x * x
tampilkan kuadrat(5)   // 25
```

> Bentuk `lambda dengan a, b -> ...` **tidak** valid. Untuk banyak parameter gunakan `lambda a, b: ...`.

## 9. Kelas dan Objek

```text
kelas Hewan:
    konstruktor(nama):
        diri.nama = nama
    selesai

    metode perkenalan():
        hasil "Saya " + diri.nama
    selesai
selesai

h itu Hewan("Budi")
tampilkan h.perkenalan()   // Saya Budi
tampilkan h.nama           // Budi
```

- `diri` adalah referensi ke instance (setara `self`/`ini`).
- `konstruktor` dijalankan saat objek dibuat.
- `metode` mendefinisikan method.

### Pewarisan (`warisi`)

Sintaks `warisi` dikenali parser dan disimpan pada kelas, tetapi **belum berfungsi saat runtime**. Metode dan atribut induk tidak diwariskan ke anak.

```text
kelas Kucing warisi Hewan:
    konstruktor(nama):
        diri.nama = nama
    selesai
selesai

k itu Kucing("Tom")
tampilkan k.nama          // Tom (atribut milik sendiri)
tampilkan k.perkenalan()  // ERROR: Objek 'Kucing' tidak memiliki metode 'perkenalan'
```

Untuk saat ini, salin metode yang dibutuhkan ke kelas anak atau gunakan komposisi.

## 10. Penanganan Error

```text
coba
    hasil itu 10 / 0
tangkap sebagai e
    tampilkan f"Terjadi error: {e}"
akhirnya
    tampilkan "selesai"
selesai
```

Bentuk penangkapan:

| Sintaks | Arti |
|---------|------|
| `tangkap sebagai e` | Tangkap semua error, ikat ke `e` |
| `tangkap Tipe sebagai e` | Tangkap error bertipe `Tipe`, ikat ke `e` |
| `tangkap Tipe` | Tangkap error bertipe `Tipe` tanpa variabel |

Contoh menangkap tipe tertentu:

```text
coba
    x itu 1 / 0
tangkap DivisionByZeroError sebagai e
    tampilkan "Tidak bisa membagi nol"
selesai
```

> Perhatikan perbedaan: `tangkap sebagai e` menangkap **semua** error, sedangkan `tangkap e` berarti "tangkap error bertipe `e`".

## 11. `cocok` (switch)

```text
nilai itu 2

cocok nilai
    kasus 1
        tampilkan "satu"
    kasus 2
        tampilkan "dua"
    bawaan
        tampilkan "lainnya"
selesai
```

## 12. Struktur Data

### List

```text
angka itu [1, 2, 3, 4, 5]
tampilkan angka[0]        // 1
tampilkan angka[-1]       // 5
angka[0] = 10
tampilkan panjang(angka)  // 5
```

### Dict

```text
orang itu {"nama": "Budi", "umur": 20}
tampilkan orang["nama"]   // Budi
orang["umur"] = 21
tampilkan kunci(orang)    // dict_keys(['nama', 'umur'])
```

### Set

```text
unik itu {|1, 2, 2, 3|}
tampilkan unik            // {1, 2, 3}
tampilkan jenis(unik)     // set
```

### Tuple

```text
koordinat itu (10, 20)
tampilkan koordinat[0]    // 10
```

### Comprehension

List comprehension memakai `untuk setiap`:

```text
kuadrat itu [i * i untuk setiap i dari [1, 2, 3, 4]]
tampilkan kuadrat         // [1, 4, 9, 16]

genap itu [i untuk setiap i dari [1, 2, 3, 4, 5, 6] jika i % 2 == 0]
tampilkan genap           // [2, 4, 6]
```

Dict comprehension:

```text
peta itu {i: i * i untuk setiap i dari [1, 2, 3]}
tampilkan peta            // {1: 1, 2: 4, 3: 9}
```

## 13. Import

```text
// Modul standard library RenzMcLang (path lengkap)
impor renzmc.library.math
dari renzmc.library.fileio impor baca_teks, tulis_teks

// Modul Python standar
impor os
dari math impor sqrt

// Integrasi Python eksplisit
impor_python math
tampilkan panggil_python math.sqrt(16)
```

> `impor math` mengimpor modul `math` milik **Python**, bukan `renzmc.library.math`. Untuk modul RenzMcLang, selalu gunakan path `renzmc.library.<nama>`.

## 14. Kata Kunci Terlarang

Nama variabel tidak boleh menggunakan kata kunci berikut:

```text
jika, kalau, maka, tidak, lainnya, kalau_tidak, selesai, akhir, selama,
ulangi, kali, untuk, setiap, dari, sampai, lanjut, berhenti, lewati,
coba, tangkap, akhirnya, cocok, kasus, bawaan, simpan, ke, dalam, itu,
adalah, bukan, tampilkan, tunjukkan, tanya, buat, fungsi, dengan,
parameter, panggil, jalankan, kembali, hasil, kembalikan, kelas, metode,
konstruktor, warisi, gunakan, impor, impor_python, panggil_python, modul,
paket, lambda, fungsi_cepat, async, asinkron, await, tunggu, yield,
hasilkan, hasil_bertahap, hasil_dari, dekorator, properti, metode_statis,
metode_kelas, sebagai, jenis_data, tipe, generator, dan, atau, benar,
salah, self, ini, diri, rute, get, post, put, delete, api, endpoint,
stream, aliran, emit, pancar, listen, dengar, map, peta, filter, saring,
reduce, kurangi, error, kesalahan, some, none, kosong, simpan_cache,
lazy, malas
```

Karena `kali`, `map`, `filter`, `reduce`, `get`, `post`, `error`, dan `none` termasuk kata kunci, jangan memakainya sebagai nama variabel. Gunakan nama seperti `kali_fn`, `peta_data`, `hasil_filter`, dan seterusnya.

## 15. Catatan Kompatibilitas

Beberapa fitur yang tampak didukung oleh kata kunci ternyata belum berfungsi penuh pada versi 1.0.0:

| Fitur | Status |
|-------|--------|
| Pewarisan `warisi` | Di-parse, tidak berfungsi runtime |
| Generator (`hasil_bertahap` di fungsi biasa) | Fungsi mengembalikan `None`; iterasi gagal |
| `lewati` / `ulangi` | Kata kunci ada, tidak diimplementasikan |
| Input (`tanya`) | Tidak diimplementasikan |
| Set literal `{1,2,3}` | Tidak valid; gunakan `{|1,2,3|}` atau `set([...])` |

Lihat [advanced-features.md](advanced-features.md) untuk pembahasan lengkap dan workaround.

## Langkah Selanjutnya

- [Sistem Tipe](type-system.md)
- [Fitur Lanjutan](advanced-features.md)
- [Referensi Cepat](quick-reference.md)
- [Fungsi Bawaan](builtin_functions/)
- [Standard Library](standard_library/)
