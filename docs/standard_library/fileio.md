# Modul `fileio` — Baca & Tulis Berkas

Modul `fileio` adalah cara utama untuk berinteraksi dengan berkas dan direktori. Modul ini menyediakan pasangan fungsi bergaya Inggris (`read_text`) dan Indonesia (`baca_teks`) yang setara. Modul ini juga merupakan cara **yang direkomendasikan** untuk membaca JSON dari berkas (lihat catatan tentang bug `json.loads`).

## Impor

```renzmc
dari renzmc.library.fileio impor baca_teks, tulis_teks, baca_json, tulis_json
dari renzmc.library.fileio impor *
```

## Baca Berkas

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `read_text(path, encoding='utf-8')` | `baca_teks` | Baca seluruh isi sebagai string |
| `read_lines(path, encoding='utf-8')` | `baca_baris` | Baca sebagai daftar baris |
| `read_bytes(path)` | `baca_bytes` | Baca sebagai `bytes` |
| `read_json(path, encoding='utf-8')` | `baca_json` | Baca & parse JSON dari berkas |
| `read_csv(path, delimiter=',')` | `baca_csv` | Baca CSV menjadi list of list |

```renzmc
dari renzmc.library.fileio impor tulis_teks, baca_teks, baca_baris

tulis_teks("/tmp/contoh.txt", "baris1\nbaris2\nbaris3")
tampilkan baca_teks("/tmp/contoh.txt")
// baris1
// baris2
// baris3

tampilkan baca_baris("/tmp/contoh.txt")
// ['baris1\n', 'baris2\n', 'baris3']
```

> `baca_baris` mempertahankan karakter newline `\n` pada setiap baris kecuali baris terakhir.

## Tulis Berkas

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `write_text(path, content)` | `tulis_teks` | Tulis string (menimpa) |
| `write_lines(path, lines)` | `tulis_baris` | Tulis daftar baris |
| `write_bytes(path, content)` | `tulis_bytes` | Tulis `bytes` |
| `write_json(path, data, indent=None)` | `tulis_json` | Serialisasi objek ke JSON |
| `write_csv(path, rows, delimiter=',')` | `tulis_csv` | Tulis list of list sebagai CSV |

```renzmc
dari renzmc.library.fileio impor tulis_json, baca_json

data itu {"nama": "Budi", "umur": 25, "kota": "Bandung"}
tulis_json("/tmp/data.json", data, 2)
tampilkan baca_json("/tmp/data.json")
// {'nama': 'Budi', 'umur': 25, 'kota': 'Bandung'}
```

## Operasi Berkas

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `copy(src, dst)` | `salin` | Salin berkas |
| `move(src, dst)` | `pindahkan` | Pindahkan/rename berkas |
| `delete(path)` | `hapus` | Hapus berkas |
| `exists(path)` | `ada` | Cek keberadaan |
| `size(path)` | `ukuran` | Ukuran dalam byte |
| `is_file(path)` | `adalah_file` | Cek apakah berkas |
| `is_dir(path)` | `adalah_dir` | Cek apakah direktori |

```renzmc
dari renzmc.library.fileio impor tulis_teks, ada, ukuran, adalah_file, salin, hapus

tulis_teks("/tmp/a.txt", "halo")
tampilkan ada("/tmp/a.txt")        // True
tampilkan ukuran("/tmp/a.txt")     // 4
tampilkan adalah_file("/tmp/a.txt") // True
salin("/tmp/a.txt", "/tmp/b.txt")
hapus("/tmp/b.txt")
```

## Direktori

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `create_dir(path, exist_ok=True)` | `buat_dir` | Buat direktori |
| `remove_dir(path, ignore_errors=False)` | `hapus_dir` | Hapus direktori |
| `list_dir(path='.')` | `daftar_dir` | Daftar isi direktori |
| `walk_dir(path)` | `jelajahi_dir` | Telusuri rekursif |

```renzmc
dari renzmc.library.fileio impor buat_dir, daftar_dir, tulis_teks

buat_dir("/tmp/proyek")
tulis_teks("/tmp/proyek/readme.txt", "hai")
tampilkan daftar_dir("/tmp/proyek")   // ['readme.txt']
```

## Membuka Berkas (File Object)

| Fungsi | Deskripsi |
|--------|-----------|
| `open_text(path, mode='r', encoding='utf-8')` / `buka_teks` | Buka berkas teks |
| `open_binary(path, mode='rb')` / `buka_binary` | Buka berkas biner |

Objek berkas menggunakan metode **Python** (bukan nama Indonesia): `read()`, `write()`, `readline()`, `close()`.

```renzmc
dari renzmc.library.fileio impor buka_teks

dengan buka_teks("/tmp/contoh.txt") sebagai f
    tampilkan f.read()
selesai
```

> Gunakan blok `dengan ... sebagai ...` agar berkas otomatis ditutup setelah blok `selesai`.

## Utilitas Path

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `get_extension(path)` | `dapatkan_ekstensi` | Ekstensi termasuk titik (`.txt`) |
| `get_basename(path)` | `dapatkan_nama_file` | Nama berkas (`a.txt`) |
| `get_stem(path)` | `dapatkan_stem` | Nama tanpa ekstensi (`a`) |
| `get_parent(path)` | `dapatkan_induk` | Direktori induk |
| `join_paths(*paths)` | `gabungkan_path` | Gabung komponen path |
| `absolute_path(path)` | `path_absolut` | Path absolut |

```renzmc
dari renzmc.library.fileio impor dapatkan_ekstensi, dapatkan_nama_file, dapatkan_stem, dapatkan_induk, gabungkan_path

tampilkan dapatkan_ekstensi("/tmp/fio/a.txt")   // .txt
tampilkan dapatkan_nama_file("/tmp/fio/a.txt")  // a.txt
tampilkan dapatkan_stem("/tmp/fio/a.txt")       // a
tampilkan dapatkan_induk("/tmp/fio/a.txt")      // /tmp/fio
tampilkan gabungkan_path("/tmp", "fio", "a.txt") // /tmp/fio/a.txt
```

## Contoh Lengkap: Pencatat Sederhana

```renzmc
dari renzmc.library.fileio impor ada, baca_teks, tulis_teks

fungsi catat(pesan):
    jika ada("/tmp/catatan.txt")
        lama itu baca_teks("/tmp/catatan.txt")
        tulis_teks("/tmp/catatan.txt", lama + pesan + "\n")
    kalau tidak
        tulis_teks("/tmp/catatan.txt", pesan + "\n")
    selesai
selesai

catat("Belajar RenzMcLang")
catat("Menulis dokumentasi")
tampilkan baca_teks("/tmp/catatan.txt")
```

## Catatan & Keterbatasan

- **`baca_json` dari `fileio` bekerja dengan baik** dan merupakan cara aman membaca JSON dari berkas. Ini berbeda dari `json.loads`/`json.baca_json` yang memiliki bug pada Python 3.11 (lihat dokumentasi modul `json`).
- `tulis_teks` **menimpa** berkas. Untuk menambahkan isi, baca dulu isi lama lalu tulis ulang, atau gunakan `buka_teks(path, "a")`.
- Semua path dapat berupa path relatif terhadap direktori kerja saat program dijalankan.
- Fungsi direktori tidak membuat induk secara otomatis kecuali `create_dir` dengan `exist_ok=True`; gunakan path yang valid.
