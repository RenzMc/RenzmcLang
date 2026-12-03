# Fungsi Integrasi Python (Builtin)

RenzMcLang dapat memanggil kode dan pustaka Python secara langsung. Halaman ini mendokumentasikan *builtin* integrasi Python yang selalu tersedia. Untuk panduan naratif lengkap, lihat [python-integration.md](../python-integration.md).

---

## Ringkasan Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `impor_python(modul, alias=None)` | Impor modul Python |
| `panggil_python(fn, *args)` | Panggil fungsi Python (sintaks khusus) |
| `impor_dari_python(modul, *item)` | Impor item dari modul Python |
| `buat_objek_python(kelas, *args)` | Buat objek dari kelas Python |
| `daftar_atribut_python(modul)` | List atribut sebuah modul |
| `bantuan_python(obj)` | Tampilkan dokumentasi objek Python |
| `instal_paket_python(nama)` | Pasang paket via pip |
| `impor_otomatis(modul)` | Impor modul secara otomatis |
| `konversi_ke_python(obj)` | Konversi objek RenzMcLang ke Python |
| `konversi_dari_python(obj)` | Konversi objek Python ke RenzMcLang |
| `bungkus_pintar(obj)` | Bungkus objek agar mudah diakses |
| `cek_modul_tersedia(nama)` | Cek apakah modul Python tersedia |
| `daftar_modul_python()` | List modul Python yang sudah dimuat |
| `impor_semua_python(modul)` | Impor semua isi modul |
| `is_async_function(fn)` | Cek apakah fungsi async |
| `jalankan_python(kode)` | Jalankan kode Python sebagai teks |
| `reload_python(modul)` | Muat ulang modul Python |

### Akses atribut gaya Python

| Fungsi | Deskripsi |
|--------|-----------|
| `getattr(obj, nama)` | Ambil atribut |
| `setattr(obj, nama, nilai)` | Set atribut |
| `hasattr(obj, nama)` | Cek atribut |
| `dir(obj)` | List nama atribut |
| `callable(obj)` | Cek apakah dapat dipanggil |
| `isinstance(obj, tipe)` | Cek tipe |
| `ambil_atribut(obj, nama, default)` | Ambil atribut dengan default |
| `atur_atribut(obj, nama, nilai)` | Set atribut (aman) |
| `cek_atribut(obj, nama)` | Cek atribut (aman) |

---

## impor_python

Mengimpor modul Python agar dapat dipakai. Modul terikat dengan namanya (atau alias).

```rmc
impor_python math
tampilkan panggil_python math.sqrt(16)   # 4.0

impor_python datetime sebagai dt
tampilkan panggil_python dt.datetime.now()
```

---

## panggil_python

Memanggil fungsi Python. **Sintaksnya khusus**: tulis referensi fungsi Python langsung (titik), **tanpa** argumen dalam tanda kutip dan tanpa koma pemisah fungsi/nama.

```rmc
impor_python math
tampilkan panggil_python math.sqrt(256)      # 16.0
tampilkan panggil_python math.pow(2, 10)     # 1024.0
```

> **Salah:** `panggil_python("math", "sqrt", 16)` — bentuk ini tidak valid.
> **Benar:** `panggil_python math.sqrt(16)`.

---

## impor_dari_python

Mengimpor fungsi/kelas tertentu langsung ke namespace.

```rmc
impor_dari_python("math", "factorial")
tampilkan panggil_python factorial(5)   # 120
```

> Saat berhasil, perintah ini mencetak pesan konfirmasi seperti `✓ Berhasil mengimpor 1 item dari modul 'math'`.

---

## buat_objek_python

Membuat objek dari kelas Python.

```rmc
impor_python datetime
sekarang itu buat_objek_python(datetime.datetime, 2024, 1, 1)
tampilkan sekarang
```

---

## daftar_atribut_python dan bantuan_python

```rmc
impor_python math
tampilkan daftar_atribut_python("math")   # ['acos', 'acosh', ...]
bantuan_python("math")                     # tampilkan dokumentasi
```

---

## cek_modul_tersedia

```rmc
tampilkan cek_modul_tersedia("math")      # True
tampilkan cek_modul_tersedia("tidakada")  # False
```

---

## Konversi Tipe

```rmc
data_rmc itu [1, 2, 3]
data_py itu konversi_ke_python(data_rmc)
data_balik itu konversi_dari_python(data_py)
tampilkan data_balik   # [1, 2, 3]
```

---

## Akses Atribut

```rmc
tampilkan hasattr(5, "bit_length")   # True
tampilkan getattr(5, "real")         # 5
tampilkan callable(panjang)          # True
```

---

## jalankan_python

Menjalankan kode Python dari teks.

```rmc
jalankan_python("print('Halo dari Python')")
```

---

## Contoh: Menggunakan NumPy

```rmc
impor_python numpy sebagai np
impor_dari_python("numpy", "array")
arr itu panggil_python np.array([1, 2, 3, 4])
tampilkan panggil_python np.mean(arr)   # 2.5
```

> Membutuhkan paket `numpy` terpasang (`instal_paket_python("numpy")`).

---

## Lihat Juga

- [python-integration.md](../python-integration.md) — panduan lengkap integrasi Python
- [system_functions.md](system_functions.md) — `instal_paket_python`, `jalankan_python`
