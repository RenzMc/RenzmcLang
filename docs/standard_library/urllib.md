# Modul `urllib` — URL & Query String

Modul `urllib` mem-parsing, membangun, dan meng-encode URL serta query string. Modul ini juga dapat mengunduh konten dari URL.

## Impor

```renzmc
impor renzmc.library.urllib sebagai ur
dari renzmc.library.urllib impor parse_url, encode_url, buat_query
```

## Parsing URL

| Fungsi | Deskripsi |
|--------|-----------|
| `parse_url(url)` | Pecah URL menjadi dict komponen |
| `dapatkan_scheme(url)` | Skema (`https`) |
| `dapatkan_domain(url)` | Domain/host |
| `dapatkan_path(url)` | Path |
| `dapatkan_query(url)` | Query string |
| `parse_query(query_string)` | Query → dict |
| `dapatkan_extension(path)` | Ekstensi dari path |
| `dapatkan_filename(url)` | Nama berkas dari URL |

```renzmc
impor renzmc.library.urllib sebagai ur

tampilkan ur.parse_url("https://contoh.com/path?x=1&y=2")
// {'scheme': 'https', 'netloc': 'contoh.com', 'path': '/path',
//  'params': '', 'query': 'x=1&y=2', 'fragment': '',
//  'username': None, 'password': None, 'hostname': 'contoh.com', 'port': None}

tampilkan ur.dapatkan_scheme("https://contoh.com/a")   // https
tampilkan ur.dapatkan_domain("https://contoh.com/a")   // contoh.com
tampilkan ur.dapatkan_path("https://contoh.com/a/b")   // /a/b
tampilkan ur.dapatkan_query("https://contoh.com/a?x=1") // x=1
```

## Query String

| Fungsi | Deskripsi |
|--------|-----------|
| `parse_query(qs)` | Query → dict |
| `buat_query(params)` | Dict → query string |
| `encode_url(params)` | Encode dict menjadi query |
| `decode_url(s)` | Decode query menjadi dict |

```renzmc
impor renzmc.library.urllib sebagai ur

tampilkan ur.parse_query("x=1&y=2")        // {'x': '1', 'y': '2'}
tampilkan ur.buat_query({"x": 1, "y": 2})  // x=1&y=2
tampilkan ur.encode_url({"a": "b c"})      // a=b+c
tampilkan ur.decode_url("a=b+c")           // {'a': 'b c'}
```

## Encoding Komponen

| Fungsi | Deskripsi |
|--------|-----------|
| `encode_component(component)` | Encode satu komponen (spasi → `%20`) |
| `decode_component(s)` | Decode komponen |
| `escape_url(url)` | Escape karakter berbahaya |

```renzmc
impor renzmc.library.urllib sebagai ur
tampilkan ur.encode_component("a b/c")   // a%20b%2Fc
tampilkan ur.decode_component("a%20b")   // a b
```

## Membangun URL

| Fungsi | Deskripsi |
|--------|-----------|
| `buat_url(scheme, netloc, path='', params='', query='', fragment='')` | Susun URL |
| `gabung_url(base_url, *paths)` | Gabung dengan semantik `urljoin` |

```renzmc
impor renzmc.library.urllib sebagai ur

tampilkan ur.buat_url("https", "contoh.com", "/a", "", "x=1")
// https://contoh.com/a?x=1

tampilkan ur.gabung_url("https://contoh.com", "a")
// https://contoh.com/a

tampilkan ur.gabung_url("https://contoh.com/a/", "b")
// https://contoh.com/a/b
```

> **Perhatian:** `gabung_url` memakai `urljoin` berulang. Segmen relatif tanpa garis miring akhir akan **menggantikan** segmen terakhir. Contoh: `gabung_url("https://contoh.com", "a", "b")` → `https://contoh.com/b`. Tambahkan `/` pada base bila ingin menambahkan path.

## Validasi

```renzmc
impor renzmc.library.urllib sebagai ur
tampilkan ur.url_valid("https://contoh.com")   // True
tampilkan ur.url_valid("bukan url")            // False
```

## Mengunduh

`download_url(url, destination=None)`:

- Jika `destination` diisi → menyimpan ke berkas dan mengembalikan path.
- Jika `destination` kosong → mengembalikan konten sebagai string.

```renzmc
impor renzmc.library.urllib sebagai ur

konten itu ur.download_url("https://contoh.com/data.txt")
tampilkan panjang(konten)

ur.download_url("https://contoh.com/gambar.png", "/tmp/gambar.png")
```

> Mengunduh memerlukan koneksi internet. Tangani kegagalan dengan `coba`/`tangkap`.

## Contoh Lengkap: Bangun URL Pencarian

```renzmc
impor renzmc.library.urllib sebagai ur

params itu {"q": "bahasa renzmc", "halaman": 1}
query itu ur.buat_query(params)
url itu ur.buat_url("https", "contoh.com", "/cari", "", query)
tampilkan url
// https://contoh.com/cari?q=bahasa+renzmc&halaman=1
```

## Catatan

- `parse_url` mengembalikan `dict` dengan kunci `scheme`, `netloc`, `path`, `params`, `query`, `fragment`, `username`, `password`, `hostname`, `port`.
- `parse_query` mengembalikan nilai berupa **string**, bukan angka.
- `encode_url` memakai encoding form (`+` untuk spasi); `encode_component` memakai `%20`.
- `download_url` memblokir hingga selesai; untuk unduhan besar pertimbangkan streaming via Python.
- Selalu validasi URL sebelum mengunduh dari sumber yang tidak dipercaya.
