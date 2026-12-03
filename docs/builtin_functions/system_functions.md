# Fungsi Sistem, Pustaka, dan Cache

Halaman ini mendokumentasikan *builtin* tingkat sistem yang selalu tersedia: pengelolaan pustaka standar, modul `.rmc`, mode aman, cache, dan instalasi paket Python.

> **Catatan:** Operasi berkas (baca/tulis), operasi sistem operasi (environment, direktori, proses), tanggal/waktu, dan penundaan (`sleep`) **tidak** berada di *builtin* inti. Semua itu tersedia melalui pustaka standar:
> - Berkas → [fileio](../standard_library/fileio.md)
> - OS & proses → [os](../standard_library/os.md)
> - Tanggal & waktu → [datetime](../standard_library/datetime.md)

---

## Pengelolaan Pustaka Standar

RenzMcLang memiliki 17 pustaka standar di bawah `renzmc.library.*`. Fungsi berikut membantu menelusurinya.

| Fungsi | Deskripsi |
|--------|-----------|
| `daftar_library()` | List nama semua pustaka standar |
| `info_library(nama)` | Info detail sebuah pustaka (fungsi, kelas, konstanta) |
| `impor_library(nama, fungsi=None)` | Impor pustaka atau fungsi tertentu |
| `dapatkan_library()` | Daftar pustaka yang sudah dimuat |
| `impor_stdlib(nama, fungsi=None)` | Alias `impor_library` |

```rmc
tampilkan daftar_library()
# ['base64', 'collections', 'datetime', 'fileio', 'hashlib', 'http',
#  'itertools', 'json', 'math', 'os', 'pathlib', 'random', 're',
#  'statistics', 'string', 'urllib', 'uuid']

tampilkan info_library("math")
```

Cara yang lebih umum untuk memakai pustaka standar adalah sintaks `impor`/`dari`:

```rmc
dari renzmc.library.math impor akar
tampilkan akar(25)   # 5.0
```

---

## Pengelolaan Modul RenzMcLang (.rmc)

Fungsi untuk mengimpor berkas `.rmc` lain sebagai modul.

| Fungsi | Deskripsi |
|--------|-----------|
| `impor_renzmc(nama, alias=None)` | Impor modul `.rmc` |
| `impor_dari_renzmc(nama, *item)` | Impor item tertentu dari modul `.rmc` |
| `impor_semua_dari_renzmc(nama)` | Impor semua item dari modul `.rmc` |
| `muat_ulang_modul(nama)` | Muat ulang modul |
| `daftar_modul_renzmc()` | List modul `.rmc` yang tersedia |
| `info_modul_renzmc(nama)` | Info sebuah modul |
| `tambah_jalur_modul(path)` | Tambah direktori ke jalur pencarian modul |

```rmc
# Misalkan ada berkas util.rmc dengan fungsi sapa()
impor_renzmc("util")
tampilkan util.sapa("Budi")
```

Bentuk deklaratif juga didukung:

```rmc
# Misalkan ada berkas util.rmc di direktori kerja
impor util
dari util impor sapa
```

---

## Mode Aman (Safe Mode)

Mode aman membatasi operasi berisiko (misalnya eksekusi perintah sistem). Secara default aktif.

| Fungsi | Deskripsi |
|--------|-----------|
| `atur_mode_aman(aktif)` | Aktif/nonaktifkan mode aman |
| `cek_mode_aman()` | Cek status mode aman |

```rmc
tampilkan cek_mode_aman()   # benar
atur_mode_aman(salah)
tampilkan cek_mode_aman()   # salah
```

> Nonaktifkan mode aman hanya jika Anda benar-benar memahami risikonya.

---

## Cache

RenzMcLang menyimpan hasil evaluasi (AST/inline cache) untuk mempercepat eksekusi berulang.

| Fungsi | Deskripsi |
|--------|-----------|
| `info_cache()` | Statistik cache AST |
| `bersihkan_cache()` | Bersihkan cache AST |
| `info_cache_inline()` | Statistik inline cache |
| `reset_cache_inline()` | Reset statistik inline cache |
| `bersihkan_cache_inline()` | Bersihkan isi inline cache |
| `aktifkan_cache_inline()` | Aktifkan inline cache |
| `nonaktifkan_cache_inline()` | Nonaktifkan inline cache |

```rmc
tampilkan info_cache_inline()
# {'hits': 0, 'misses': 4, 'total_lookups': 4, ...}

bersihkan_cache()
tampilkan info_cache()
```

Cache juga bisa dikendalikan dari CLI dengan opsi `--no-cache` dan `--hapuscache`.

---

## Instalasi Paket Python

| Fungsi | Deskripsi |
|--------|-----------|
| `instal_paket_python(nama)` | Pasang paket Python via `pip` |

```rmc
instal_paket_python("requests")
```

> Membutuhkan `pip` dan koneksi internet. Untuk penggunaan paket Python, lihat [python-integration.md](python_integration.md).

---

## Eksekusi dan Bantuan Python

| Fungsi | Deskripsi |
|--------|-----------|
| `jalankan_python(kode)` | Jalankan kode Python sebagai teks |
| `bantuan_python(obj)` | Tampilkan dokumentasi objek Python |

```rmc
jalankan_python("print('Halo dari Python')")
bantuan_python("math")
```

Detail lengkap ada di [python_integration.md](python_integration.md).

---

## Lihat Juga

- [python_integration.md](python_integration.md) — integrasi Python
- [standard_library/os.md](../standard_library/os.md) — operasi sistem operasi
- [standard_library/fileio.md](../standard_library/fileio.md) — operasi berkas
- [installation.md](../installation.md) — opsi CLI termasuk cache
