# Modul `datetime` — Tanggal & Waktu

Modul `datetime` menyediakan kelas dan fungsi untuk bekerja dengan tanggal, waktu, durasi, dan zona waktu. Modul ini membungkus modul `datetime` Python.

## Impor

```renzmc
impor renzmc.library.datetime sebagai dt
dari renzmc.library.datetime impor sekarang, hari_ini, timedelta
```

## Kelas

| Kelas | Deskripsi |
|-------|-----------|
| `datetime` | Tanggal + waktu |
| `date` | Tanggal saja |
| `time` | Waktu saja |
| `timedelta` | Durasi/selisih waktu |
| `timezone` | Offset zona waktu |
| `tzinfo` | Basis informasi zona waktu |

## Waktu Sekarang

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `now(tz=None)` | `sekarang(tz=None)` | Waktu lokal sekarang |
| `today()` | `hari_ini()` | Tanggal lokal sekarang |
| `utcnow()` | `utc_sekarang()` | Waktu UTC sekarang |
| `time()` | `waktu()` | Epoch time (detik) |
| `sleep(detik)` | `tidur(detik)` | Jeda eksekusi |

```renzmc
impor renzmc.library.datetime sebagai dt

s itu dt.sekarang()
tampilkan s.year
tampilkan s.month
tampilkan s.day
tampilkan dt.hari_ini()      // 2026-12-03
tampilkan dt.utc_sekarang()  // 2026-12-03 01:47:42.049077
```

## Parsing

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `fromisoformat(s)` | `parse_isoformat(s)` | Parse format ISO 8601 |
| `strptime(s, fmt)` | `strptime(s, fmt)` | Parse dengan format kustom |

```renzmc
impor renzmc.library.datetime sebagai dt

tampilkan dt.parse_isoformat("2024-01-15T10:30:00")
// 2024-01-15 10:30:00

tampilkan dt.strptime("15-01-2024", "%d-%m-%Y")
// 2024-01-15 00:00:00
```

## Format

Gunakan `strftime(format)` pada objek tanggal/waktu.

| Kode | Arti | Contoh |
|------|------|--------|
| `%Y` | Tahun 4 digit | 2024 |
| `%m` | Bulan 2 digit | 01 |
| `%d` | Tanggal 2 digit | 15 |
| `%H` | Jam 24-jam | 10 |
| `%M` | Menit | 30 |
| `%S` | Detik | 00 |
| `%A` | Nama hari | Monday |
| `%B` | Nama bulan | January |

```renzmc
impor renzmc.library.datetime sebagai dt

s itu dt.sekarang()
tampilkan s.strftime("%d/%m/%Y")   // 03/12/2026
tampilkan s.strftime("%H:%M:%S")
```

## Membuat Tanggal

```renzmc
impor renzmc.library.datetime sebagai dt

d itu dt.date(2024, 1, 15)
tampilkan d.year          // 2024
tampilkan d.strftime("%A") // Monday

w itu dt.datetime(2024, 1, 15, 10, 30, 0)
tampilkan w
```

## `timedelta` — Durasi

> ⚠️ **Penting:** Argumen `timedelta` harus diberikan **secara posisional**, karena argumen kata kunci tidak diteruskan pada versi ini. Urutan: `timedelta(days, seconds, microseconds, milliseconds, minutes, hours, weeks)`.

```renzmc
impor renzmc.library.datetime sebagai dt

// 1 hari
td itu dt.timedelta(1)
tampilkan td.days           // 1
tampilkan td.total_seconds() // 86400.0

// 2 hari 3 jam → gunakan posisional: days=2, hours=3
td2 itu dt.timedelta(2, 0, 0, 0, 0, 3)
tampilkan td2.total_seconds()   // 183600.0
```

## Aritmetika Tanggal

```renzmc
impor renzmc.library.datetime sebagai dt

s itu dt.sekarang()
besok itu s + dt.timedelta(1)
tampilkan besok > s        // True

selisih itu besok - s
tampilkan selisih.days     // 1
```

## Contoh Lengkap: Hitung Usia

```renzmc
impor renzmc.library.datetime sebagai dt

fungsi hitung_usia(tahun, bulan, hari):
    lahir itu dt.date(tahun, bulan, hari)
    kini itu dt.hari_ini()
    selisih itu kini - lahir
    hasil selisih.days / 365
selesai

tampilkan hitung_usia(2000, 5, 17)
```

## Contoh: Penghitung Mundur

```renzmc
impor renzmc.library.datetime sebagai dt

target itu dt.datetime(2026, 12, 31, 23, 59, 59)
kini itu dt.sekarang()
sisa itu target - kini
tampilkan "Sisa hari: " + ke_teks(sisa.days)
```

## Catatan

- `sekarang()` mengembalikan objek `datetime` dengan komponen `year`, `month`, `day`, `hour`, `minute`, `second`, `microsecond`.
- `strftime`/`strptime` memakai kode format Python standar.
- `timedelta` **wajib** argumen posisional; kata kunci seperti `days=1` diabaikan.
- Operasi `+`/`-` antara `datetime` dan `timedelta` menghasilkan `datetime` baru.
- Untuk zona waktu, gunakan `timezone`/`tzinfo` atau integrasi `pytz` melalui Python.
