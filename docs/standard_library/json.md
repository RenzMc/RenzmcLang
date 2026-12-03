# Modul `json` — Encoding & Decoding JSON

Modul `json` mengubah antara objek RenzMcLang dan teks JSON. Modul ini mengikuti API modul `json` Python dengan tambahan nama Indonesia.

> ⚠️ **Peringatan penting:** Pada Python 3.11, fungsi **decoding** `loads`, `baca_json`, `load`, dan `validate_json` mengalami bug bawaan (`JSONDecoder.__init__() got an unexpected keyword argument 'encoding'`). Fungsi **encoding** (`dumps`, `tulis_json`, `dump`, `format_json`, `minify_json`) berjalan normal. Lihat bagian [Keterbatasan & Workaround](#keterbatasan--workaround).

## Impor

```renzmc
dari renzmc.library.json impor dumps, tulis_json, format_json, minify_json
dari renzmc.library.json impor *
```

## Encoding (Objek → JSON)

### `dumps()` / `tulis_json()`

Mengubah objek menjadi string JSON.

```renzmc
dari renzmc.library.json impor dumps

data itu {"nama": "Budi", "umur": 25, "aktif": benar}
tampilkan dumps(data)
// {"nama": "Budi", "umur": 25, "aktif": true}
```

> ⚠️ **Argumen keyword tidak diteruskan ke fungsi pustaka Python.** Memanggil `dumps(data, indent=2)` **tidak** membuat JSON berindentasi — argumen `indent` diabaikan diam-diam dan hasilnya tetap satu baris. Untuk JSON yang rapi, gunakan `format_json(obj, indent)` yang menerima indent sebagai argumen **posisional** (lihat di bawah). Hal yang sama berlaku untuk `sort_keys`, `ensure_ascii`, dan `separators`: semuanya tidak dapat dipakai lewat `dumps` dari RenzMcLang.

```renzmc
dari renzmc.library.json impor dumps

data itu {"nama": "Budi", "umur": 25, "aktif": benar}
tampilkan dumps(data)   // {"nama": "Budi", "umur": 25, "aktif": true}
```

### `format_json(obj, indent=2)`

Cara singkat menghasilkan JSON yang rapi.

```renzmc
dari renzmc.library.json impor format_json
tampilkan format_json({"a": 1, "b": [1, 2]}, 2)
```

### `minify_json(obj)`

Menghasilkan JSON tanpa spasi.

```renzmc
dari renzmc.library.json impor minify_json
tampilkan minify_json({"a": 1, "b": 2})   // {"a":1,"b":2}
```

### `dump(obj, fp)`

Menulis JSON langsung ke objek berkas yang sudah dibuka.

```renzmc
dari renzmc.library.fileio impor buka_teks
dari renzmc.library.json impor dump

dengan buka_teks("/tmp/out.json", "w") sebagai f
    dump({"a": 1, "b": 2}, f)
selesai
```

## Decoding (JSON → Objek)

### `loads()` / `baca_json()`

Mengubah string JSON menjadi objek.

> ⚠️ **Tidak berfungsi pada Python 3.11** karena bug encoding. Gunakan workaround di bawah.

```renzmc
// TIDAK BEKERJA di Python 3.11: `loads` memanggil
// JSONDecoder(encoding=...) yang sudah tidak didukung.
dari renzmc.library.json impor loads

coba
    data itu loads('{"a": 1}')
    tampilkan data
tangkap RuntimeError sebagai e
    tampilkan "loads gagal: " + ke_teks(e)
selesai
```

### `load(fp)` / `baca_dari_file()`

Membaca JSON dari objek berkas.

> ⚠️ Juga terkena bug yang sama pada Python 3.11.

### `validate_json(s)`

Memeriksa validitas JSON. **Juga terkena bug** karena memanggil `loads` secara internal.

## Keterbatasan & Workaround

Bug terjadi di `renzmc/library/json/__init__.py` saat meneruskan argumen `encoding` ke `json.loads` Python. Ada tiga cara aman:

### 1. Baca JSON dari berkas dengan `fileio.baca_json` (disarankan)

```renzmc
dari renzmc.library.fileio impor baca_json

data itu baca_json("/tmp/data.json")
tampilkan data["nama"]
```

Ini **bekerja dengan baik** karena `fileio` memakai jalur pembacaan berkas yang berbeda.

### 2. Gunakan Python asli via `impor_python`

```renzmc
impor_python json
data itu panggil_python json.loads('{"a": 1, "b": [2, 3]}')
tampilkan data["a"]   // 1
```

### 3. Bangun objek langsung tanpa parsing

Jika data berasal dari kode, cukup tulis literal dict/list RenzMcLang.

## Contoh Lengkap: Konfigurasi

```renzmc
dari renzmc.library.fileio impor ada, tulis_json, baca_json

fungsi simpan_konfigurasi(path, konfig):
    tulis_json(path, konfig, 2)
    tampilkan "Konfigurasi disimpan"
selesai

fungsi muat_konfigurasi(path):
    jika ada(path)
        hasil baca_json(path)
    kalau tidak
        hasil {}
    selesai
selesai

simpan_konfigurasi("/tmp/konfig.json", {"tema": "gelap", "bahasa": "id"})
konfig itu muat_konfigurasi("/tmp/konfig.json")
tampilkan konfig["tema"]   // gelap
```

## Tipe yang Didukung

| RenzMcLang | JSON |
|------------|------|
| `dict` | object |
| `list` / `tuple` | array |
| `str` | string |
| `int` / `float` | number |
| `benar` / `salah` | `true` / `false` |
| `kosong` | `null` |

## Catatan

- `dumps` memakai `ensure_ascii=True` (default Python), sehingga karakter non-ASCII di-escape menjadi `\uXXXX`. Opsi ini **tidak dapat** diubah dari RenzMcLang karena argumen keyword tidak diteruskan (lihat peringatan di atas).
- `indent` harus bilangan bulat atau `kosong`. Lewat `dumps` nilai ini diabaikan; gunakan `format_json(obj, indent)`.
- Kunci `dict` non-string akan menyebabkan error; `skipkeys` tidak dapat dipakai dari RenzMcLang.
- Selalu tangani kemungkinan berkas tidak ada atau JSON rusak dengan `coba`/`tangkap`.
