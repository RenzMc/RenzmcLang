# Modul `http` — Klien HTTP

Modul `http` membuat permintaan HTTP (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS) dan mengembalikan objek respons yang mudah dibaca. Modul ini dibangun di atas `urllib` Python, tetapi membungkusnya dengan API yang mirip pustaka `requests`: satu objek respons dengan `status_code`, `headers`, `text`, dan `json()`.

Modul ini menyediakan dua set nama: nama Inggris (`get`, `post`, `put`, `delete`, `patch`, `head`, `options`) dan alias Indonesia (`ambil`, `kirim`, `perbarui`, `hapus`, `tambal`, `kepala`, `opsi`).

> ⚠️ **Dua jebakan penting sebelum mulai:**
>
> 1. **`get`, `post`, `put`, dan `delete` adalah keyword bahasa.** Kamu **tidak bisa** menulis `dari renzmc.library.http impor get`. Gunakan alias modul (`impor renzmc.library.http sebagai ht` lalu `ht.get(...)`) atau impor alias Indonesia (`ambil`, `kirim`, `perbarui`, `hapus`).
> 2. **Argumen keyword tidak diteruskan ke fungsi pustaka Python.** `ht.get(url, params={...})` akan **mengabaikan** `params` tanpa pesan error. Semua argumen harus diberikan **secara posisional** sesuai urutan di bawah.

## Impor

Cara yang paling aman adalah memberi alias pada modul, karena itu membebaskan semua nama fungsi:

```renzmc
impor renzmc.library.http sebagai ht

r itu ht.get("https://contoh.com/data")
tampilkan r.status_code
```

Alternatifnya, impor nama-nama yang bukan keyword (alias Indonesia, `patch`, `head`, `options`):

```renzmc
dari renzmc.library.http impor ambil, kirim, perbarui, hapus, tambal, kepala, opsi

r itu ambil("https://contoh.com/data")
```

`dari renzmc.library.http impor *` juga bekerja dan mengikat alias Indonesia, tetapi tidak mengikat `get`/`post`/`put`/`delete` karena nama-nama itu keyword.

## Urutan Argumen (posisional)

Karena keyword argument diabaikan, hafalkan urutan posisional berikut. Argumen opsional yang ingin dilewati diisi `kosong`.

| Fungsi | Urutan argumen |
|---|---|
| `get(url, params, headers, timeout)` | query params → header → timeout |
| `post(url, data, json, headers, timeout)` | form data → JSON body → header → timeout |
| `put(url, data, json, headers, timeout)` | sama seperti `post` |
| `patch(url, data, json, headers, timeout)` | sama seperti `post` |
| `delete(url, headers, timeout)` | header → timeout |
| `head(url, headers, timeout)` | header → timeout |
| `options(url, headers, timeout)` | header → timeout |

Contoh memakai argumen posisional:

```renzmc
impor renzmc.library.http sebagai ht

// GET dengan query string
r itu ht.get("https://contoh.com/cari", {"q": "renzmc", "halaman": 2})
tampilkan r.url   // https://contoh.com/cari?q=renzmc&halaman=2

// POST form (application/x-www-form-urlencoded)
f itu ht.post("https://contoh.com/login", {"user": "budi", "sandi": "rahasia"})

// POST JSON (application/json)
j itu ht.post("https://contoh.com/users", kosong, {"nama": "Budi", "umur": 25})

// GET dengan header kustom dan timeout 5 detik
h itu ht.get("https://contoh.com/rahasia", kosong, {"Authorization": "Bearer token123"}, 5)
```

## Objek Respons: `HTTPResponse`

Semua fungsi mengembalikan objek `HTTPResponse` (alias `respon`). Sebagian anggotanya adalah **properti** (diakses tanpa tanda kurung) dan sebagian adalah **metode** (dipanggil dengan `()`).

### Properti

| Properti | Tipe | Keterangan |
|---|---|---|
| `url` | string | URL akhir setelah redirect |
| `status_code` | angka | Kode status HTTP, mis. `200`, `404` |
| `headers` | dict | Header respons |

### Metode

| Metode | Hasil | Keterangan |
|---|---|---|
| `text` (properti) | string | Body respons sebagai teks UTF-8 |
| `json()` | dict/list | Mengurai body sebagai JSON |
| `content()` | bytes | Body mentah sebagai bytes |
| `ok()` | boolean | `benar` bila status 200–299 |
| `raise_for_status()` | — | Melempar error bila status bukan 2xx |

> Perhatikan: `text` adalah **properti**, jadi tulis `r.text`, bukan `r.text()`. Sebaliknya `json()`, `content()`, `ok()`, dan `raise_for_status()` adalah metode dan wajib memakai tanda kurung.

```renzmc
impor renzmc.library.http sebagai ht

r itu ht.get("https://api.contoh.com/users/1")

tampilkan r.status_code        // 200
tampilkan r.ok()               // benar
tampilkan r.url                // https://api.contoh.com/users/1
tampilkan r.headers["Content-Type"]

data itu r.json()
tampilkan data["nama"]

mentah itu r.content()         // bytes
tampilkan panjang(mentah)
```

## Penanganan Error

Ada dua jenis kegagalan, dan keduanya diperlakukan berbeda.

**Status 4xx/5xx tidak melempar exception.** Modul menangkap `HTTPError` dari `urllib` dan mengembalikannya sebagai objek respons biasa. Jadi kamu memeriksa `status_code` atau `ok()`, dan body error tetap bisa dibaca.

```renzmc
impor renzmc.library.http sebagai ht

r itu ht.get("https://contoh.com/tidak-ada")
tampilkan r.status_code   // 404
tampilkan r.ok()          // salah
tampilkan r.text          // halaman/JSON error dari server
```

**Kegagalan jaringan melempar `HTTPError`.** DNS gagal, koneksi ditolak, atau timeout akan melempar exception yang bisa ditangkap dengan `coba`/`tangkap`.

```renzmc
impor renzmc.library.http sebagai ht

coba
    r itu ht.get("https://alamat-yang-tidak-ada.invalid", kosong, kosong, 5)
    tampilkan r.status_code
tangkap sebagai e
    tampilkan "Permintaan gagal: " + ke_teks(e)
selesai
```

> Nilai yang ditangkap `tangkap sebagai e` adalah pembungkus `RuntimeError`, bukan objek `HTTPError` asli. Ia **tidak** punya atribut seperti `.pesan` atau `.status_code`. Untuk membaca pesannya, ubah ke teks dengan `ke_teks(e)`.

Bila kamu ingin status 4xx/5xx diperlakukan sebagai error, panggil `raise_for_status()` secara eksplisit:

```renzmc
coba
    r itu ht.get("https://contoh.com/tidak-ada")
    r.raise_for_status()
tangkap sebagai e
    tampilkan "Server mengembalikan error"
selesai
```

## Header Default dan Timeout Default

Nilai default berlaku untuk semua permintaan berikutnya, termasuk yang dibuat lewat sesi baru.

| Fungsi | Alias | Kegunaan |
|---|---|---|
| `set_default_header(key, value)` | `atur_header_default` | Menambah/mengganti header default |
| `set_default_timeout(detik)` | `atur_timeout_default` | Mengubah timeout default (awal 30 detik) |

```renzmc
impor renzmc.library.http sebagai ht

ht.atur_header_default("Authorization", "Bearer token123")
ht.atur_header_default("Accept", "application/json")
ht.atur_timeout_default(10)

r itu ht.get("https://api.contoh.com/profil")
```

Header default awal adalah `User-Agent: RenzMcLang-HTTP/1.0`. Header yang kamu berikan per permintaan akan digabung dengan header default; nilai per permintaan menang bila kuncinya sama.

## Sesi: `HTTPSession`

Sesi menyimpan header dan timeout sendiri, sehingga kamu tidak perlu mengulanginya di setiap permintaan. Buat sesi dengan `create_session()` atau `buat_sesi()`.

| Anggota | Keterangan |
|---|---|
| `headers` | dict header sesi (bisa diubah) |
| `timeout` | timeout sesi dalam detik |
| `get(url)` | GET memakai header/timeout sesi |
| `post(url)` | POST |
| `put(url)` | PUT |
| `delete(url)` | DELETE |
| `patch(url)` | PATCH |
| `request(method, url)` | Permintaan dengan metode bebas |

```renzmc
impor renzmc.library.http sebagai ht

s itu ht.buat_sesi()
s.headers["Authorization"] itu "Bearer token123"
s.headers["Accept"] itu "application/json"
s.timeout itu 15

profil itu s.get("https://api.contoh.com/profil")
tampilkan profil.json()

// metode lain pada sesi yang sama
s.post("https://api.contoh.com/logout")
```

> Catatan: `HTTPSession` **tidak** menyimpan cookie antar-permintaan. Jika API membutuhkan cookie, kirim header `Cookie` secara manual. Sesi di sini adalah pembungkus konfigurasi, bukan cookie jar.

## Referensi Fungsi

### `get(url, params, headers, timeout)` / `ambil(...)`

Mengambil data. `params` (dict) diubah menjadi query string dan ditambahkan ke URL. Bila URL sudah mengandung `?`, parameter ditambahkan dengan `&`.

```renzmc
impor renzmc.library.http sebagai ht

r itu ht.get("https://contoh.com/cari", {"kata": "buku", "halaman": 1})
// URL menjadi https://contoh.com/cari?kata=buku&halaman=1
```

### `post(url, data, json, headers, timeout)` / `kirim(...)`

Mengirim data ke server. Bila `json` diisi, body diubah menjadi JSON dan `Content-Type: application/json` dipasang otomatis. Bila `data` berupa dict, body diubah menjadi form-urlencoded. Bila `data` berupa string, dikirim apa adanya.

```renzmc
// JSON
ht.post("https://api.contoh.com/users", kosong, {"nama": "Budi"})

// Form
ht.post("https://api.contoh.com/login", {"user": "budi", "sandi": "rahasia"})
```

### `put(...)` / `perbarui(...)` dan `patch(...)` / `tambal(...)`

Mengganti (`PUT`) atau memperbarui sebagian (`PATCH`) resource. Urutan argumen sama dengan `post`.

```renzmc
impor renzmc.library.http sebagai ht

ht.put("https://api.contoh.com/users/1", kosong, {"nama": "Budi Baru"})
ht.patch("https://api.contoh.com/users/1", kosong, {"umur": 26})
```

### `delete(url, headers, timeout)` / `hapus(...)`

Menghapus resource. Tidak menerima body.

```renzmc
r itu ht.delete("https://api.contoh.com/users/1")
tampilkan r.status_code
```

### `head(url, headers, timeout)` / `kepala(...)`

Mengambil header saja tanpa body. Berguna untuk memeriksa keberadaan resource atau ukuran file.

```renzmc
r itu ht.head("https://contoh.com/berkas.zip")
tampilkan r.status_code
tampilkan r.headers["Content-Length"]
tampilkan "[" + r.text + "]"   // body kosong
```

### `options(url, headers, timeout)` / `opsi(...)`

Menanyakan metode HTTP yang didukung suatu endpoint.

```renzmc
impor renzmc.library.http sebagai ht

r itu ht.options("https://api.contoh.com/users")
tampilkan r.headers["Allow"]
```

## Contoh Lengkap

Program berikut mengambil daftar pengguna dari API, menangani kegagalan, lalu mengirim data baru. Jalankan dengan `python3 -m renzmc berkas.rmc`.

```renzmc
impor renzmc.library.http sebagai ht

ht.atur_header_default("Accept", "application/json")
ht.atur_timeout_default(10)

fungsi ambil_pengguna():
    coba
        r itu ht.get("https://api.contoh.com/users", {"halaman": 1})
        jika tidak r.ok() maka
            tampilkan "Gagal mengambil data: status " + ke_teks(r.status_code)
            hasil []
        selesai
        hasil r.json()["data"]
    tangkap sebagai e
        tampilkan "Kesalahan jaringan: " + ke_teks(e)
        hasil []
    selesai
selesai

daftar_pengguna itu ambil_pengguna()
untuk setiap u dari daftar_pengguna
    tampilkan u["nama"]
selesai

jika panjang(daftar_pengguna) > 0 maka
    baru itu ht.post("https://api.contoh.com/users", kosong, {"nama": "Sari", "umur": 24})
    tampilkan "Dibuat dengan status " + ke_teks(baru.status_code)
selesai
```

## Keterbatasan

- **Verifikasi SSL dimatikan.** Modul membuat konteks SSL dengan `check_hostname = False` dan `verify_mode = CERT_NONE`, sehingga sertifikat HTTPS tidak divalidasi. Ini memudahkan pengujian, tetapi **tidak aman** untuk data sensitif di produksi.
- **Tidak ada cookie jar.** Cookie tidak disimpan otomatis antar-permintaan; kirim header `Cookie` bila perlu.
- **Tidak ada streaming.** Seluruh body dibaca ke memori sebelum dikembalikan, jadi hindari mengunduh berkas yang sangat besar lewat modul ini.
- **Redirect diikuti otomatis** oleh `urllib`; `r.url` menunjukkan URL akhir.
- **Keyword argument diabaikan.** Selalu gunakan argumen posisional; `params=`, `json=`, `timeout=` tidak akan berpengaruh.
- **Nama `get`, `post`, `put`, `delete` tidak bisa diimpor langsung** karena merupakan keyword bahasa; gunakan alias modul atau alias Indonesia.

## Ringkasan Nama

| Inggris | Indonesia | Keterangan |
|---|---|---|
| `get` | `ambil` | Ambil data |
| `post` | `kirim` | Kirim data baru |
| `put` | `perbarui` | Ganti resource |
| `patch` | `tambal` | Perbarui sebagian |
| `delete` | `hapus` | Hapus resource |
| `head` | `kepala` | Ambil header saja |
| `options` | `opsi` | Tanya metode yang didukung |
| `HTTPResponse` | `respon` | Objek respons |
| `HTTPSession` | `sesi` | Objek sesi |
| `HTTPError` | `error_http` | Exception jaringan |
| `set_default_header` | `atur_header_default` | Header default |
| `set_default_timeout` | `atur_timeout_default` | Timeout default |
| `create_session` | `buat_sesi` | Buat sesi |
