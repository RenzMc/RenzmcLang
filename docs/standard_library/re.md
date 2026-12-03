# Modul `re` — Regular Expression

Modul `re` menyediakan pencocokan pola (regular expression), penggantian, pemisahan, serta validator siap pakai untuk email, telepon, dan URL.

> ⚠️ **Penting:** `cocok` adalah **kata kunci** bahasa RenzMcLang, sehingga **tidak bisa** diimpor langsung dengan `dari ... impor cocok`. Gunakan impor modul dengan alias:

```renzmc
impor renzmc.library.re sebagai re
tampilkan re.cocok("\\d+", "123abc")
```

> Fungsi lain (mis. `cari`, `ganti`, `cari_semua`) dapat diimpor langsung.

## Impor

```renzmc
impor renzmc.library.re sebagai re

// atau impor fungsi non-keyword
dari renzmc.library.re impor cari, cari_semua, ganti, bagi
```

## Pencocokan

| Fungsi | Deskripsi | Mengembalikan |
|--------|-----------|---------------|
| `cocok(pattern, string, flags=0)` | Cocokkan dari **awal** string | Match object / `kosong` |
| `full_cocok(pattern, string, flags=0)` | Cocokkan **seluruh** string | Match object / `kosong` |
| `cari(pattern, string, flags=0)` | Cari kemunculan **pertama** | Match object / `kosong` |
| `cari_semua(pattern, string, flags=0)` | Semua kemunculan | List string |
| `cari_iterasi(pattern, string, flags=0)` | Iterator Match | Iterator |

```renzmc
impor renzmc.library.re sebagai re

tampilkan re.cocok("\\d+", "123abc")      // <re.Match ...>
tampilkan re.cocok("\\d+", "abc123")      // kosong
tampilkan re.full_cocok("\\d+", "123")    // <re.Match ...>
tampilkan re.full_cocok("\\d+", "123abc") // kosong
tampilkan re.cari("\\d+", "abc123def").group()   // 123
tampilkan re.cari_semua("\\d+", "a1b22c333")     // ['1', '22', '333']
```

> `cocok` dan `full_cocok` mengembalikan **Match object**, bukan `benar`/`salah`. Untuk memeriksa keberhasilan, bandingkan dengan `kosong` atau gunakan `jika hasil`.

## Mengambil Informasi Match

| Fungsi | Deskripsi |
|--------|-----------|
| `dapatkan_grup(match, group=0)` | Isi grup tertentu |
| `dapatkan_semua_grup(match)` | Tuple semua grup |
| `dapatkan_nama_grup(match)` | Dict grup bernama |
| `dapatkan_posisi(match)` | Tuple `(start, end)` |

```renzmc
impor renzmc.library.re sebagai re

m itu re.cari("(\\w+)@(\\w+)", "a@b")
tampilkan re.dapatkan_grup(m, 1)        // a
tampilkan re.dapatkan_semua_grup(m)     // ('a', 'b')
tampilkan re.dapatkan_posisi(re.cari("\\d+", "ab123"))  // (2, 5)
```

## Penggantian & Pemisahan

| Fungsi | Deskripsi |
|--------|-----------|
| `ganti(pattern, replacement, string, count=0, flags=0)` | Ganti kecocokan |
| `ganti_dengan_fungsi(pattern, func, string, count=0, flags=0)` | Ganti dengan hasil fungsi |
| `bagi(pattern, string, maxsplit=0, flags=0)` | Pisah berdasarkan pola |
| `escape(pattern)` | Escape karakter khusus regex |
| `kompile(pattern, flags=0)` | Kompilasi pola (untuk pemakaian berulang) |

```renzmc
impor renzmc.library.re sebagai re

tampilkan re.ganti("\\d+", "#", "a1b22c333")   // a#b#c#
tampilkan re.bagi(",", "a,b,c")                // ['a', 'b', 'c']
tampilkan re.escape("a.b")                     // a\.b
```

## Validator Siap Pakai

| Fungsi | Deskripsi |
|--------|-----------|
| `validasi_email(email)` | `True` jika format email valid |
| `validasi_telepon(telepon)` | `True` jika format telepon valid |
| `validasi_url(url)` | `True` jika format URL valid |

```renzmc
impor renzmc.library.re sebagai re

tampilkan re.validasi_email("a@b.com")       // True
tampilkan re.validasi_email("bukan-email")   // False
tampilkan re.validasi_url("https://contoh.com")  // True
```

## Ekstraksi

| Fungsi | Deskripsi | Mengembalikan |
|--------|-----------|---------------|
| `extract_email(teks)` | Semua email | List string |
| `extract_url(teks)` | Semua URL | List string |
| `extract_angka(teks)` | Semua angka | List string |
| `extract_kata(teks)` | Semua kata | List string |

```renzmc
impor renzmc.library.re sebagai re

tampilkan re.extract_angka("a1b22c333")                       // ['1', '22', '333']
tampilkan re.extract_email("hubungi a@b.com atau c@d.id")     // ['a@b.com', 'c@d.id']
```

> `extract_*` mengembalikan **list string**, bukan angka. Konversi dengan `ke_angka` bila perlu.

## Flag

Konstanta flag: `IGNORECASE`, `MULTILINE`, `DOTALL`, `VERBOSE`, `ASCII`, `LOCALE`.

```renzmc
impor renzmc.library.re sebagai re
tampilkan re.cari("halo", "HALO dunia", re.IGNORECASE).group()   // HALO
```

## Contoh Lengkap: Validasi Formulir

```renzmc
impor renzmc.library.re sebagai re

fungsi validasi_form(nama, email, telepon):
    errs itu []
    jika panjang(nama) < 3
        tambah(errs, "Nama terlalu pendek")
    selesai
    jika tidak re.validasi_email(email)
        tambah(errs, "Email tidak valid")
    selesai
    jika tidak re.validasi_telepon(telepon)
        tambah(errs, "Telepon tidak valid")
    selesai
    hasil errs
selesai

tampilkan validasi_form("Budi", "budi@mail.com", "08123456789")
```

## Catatan

- Pola regex ditulis sebagai string; gunakan `\\d` (double backslash) di dalam string RenzMcLang.
- `cocok` hanya cocok di **awal** string; gunakan `cari` untuk mencari di mana saja.
- `cari_semua` mengembalikan daftar **string** penuh; gunakan `cari_iterasi` bila butuh grup.
- `kompile` berguna bila pola yang sama dipakai berulang kali.
- Regex bisa lambat untuk pola kompleks; hindari backtracking berlebihan.
