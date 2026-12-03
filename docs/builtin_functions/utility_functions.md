# Fungsi Utilitas

Fungsi bawaan untuk hashing, encoding URL, Base64, dan ekspresi reguler (regex). Semua fungsi ini **selalu tersedia** tanpa `impor`.

---

## Ringkasan Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `hash_teks(teks, algoritma)` | Hash teks (default `sha256`) |
| `url_encode(teks)` | Encode teks untuk URL |
| `url_decode(teks)` | Decode teks dari URL |
| `base64_encode(teks)` | Encode teks ke Base64 |
| `base64_decode(teks)` | Decode Base64 ke teks |
| `regex_match(pola, teks)` | Cari kecocokan regex pertama |
| `regex_replace(pola, ganti, teks)` | Ganti semua kecocokan regex |

---

## hash_teks

Menghasilkan hash kriptografis dari teks. Algoritma default `sha256`; algoritma lain yang didukung antara lain `md5`, `sha1`, `sha512`, dan seterusnya (mengikuti `hashlib` Python).

```rmc
tampilkan hash_teks("abc")            # sha256 default
tampilkan hash_teks("abc", "md5")     # 900150983cd24fb0d6963f7d28e17f72
tampilkan hash_teks("abc", "sha1")
```

Contoh memverifikasi kata sandi sederhana:

```rmc
sandi itu "rahasia123"
hash_sandi itu hash_teks(sandi, "sha256")
tampilkan hash_sandi
```

> Untuk fungsi hashing lengkap (SHA-3, BLAKE2, HMAC, salt), lihat modul [hashlib](../standard_library/hashlib.md).

---

## url_encode dan url_decode

Mengubah teks agar aman dipakai dalam URL (meng-encode karakter khusus), dan sebaliknya.

```rmc
tampilkan url_encode("a b")        # a%20b
tampilkan url_decode("a%20b")      # a b
```

Contoh membangun query string:

```rmc
kata_kunci itu "belajar pemrograman"
url itu "https://contoh.com/cari?q=" + url_encode(kata_kunci)
tampilkan url
```

> Untuk parsing URL lengkap (komponen, query, domain), lihat modul [urllib](../standard_library/urllib.md).

---

## base64_encode dan base64_decode

Mengubah teks menjadi representasi Base64 dan sebaliknya.

```rmc
tampilkan base64_encode("hi")     # aGk=
tampilkan base64_decode("aGk=")   # hi
```

Contoh mengirim data biner sebagai teks:

```rmc
pesan itu "Data penting"
terenkode itu base64_encode(pesan)
tampilkan terenkode

asli itu base64_decode(terenkode)
tampilkan asli   # Data penting
```

> Modul [base64](../standard_library/base64.md) menyediakan varian URL-safe, bytes, dan operasi berkas.

---

## regex_match

Mencari kecocokan pertama dari pola regex dalam teks. Mengembalikan teks yang cocok, atau `kosong`/`None` jika tidak ada.

```rmc
tampilkan regex_match("\\d+", "abc123def")   # 123
tampilkan regex_match("[a-z]+", "123abc")    # abc
tampilkan regex_match("\\d+", "tanpa angka") # None
```

> `regex_match` mencari di seluruh teks (seperti *search*), bukan hanya di awal.

---

## regex_replace

Mengganti **semua** kecocokan pola dengan teks pengganti.

```rmc
tampilkan regex_replace("\\d+", "#", "abc123def456")   # abc#def#
tampilkan regex_replace("a", "x", "banana")            # bxnxnx
```

Contoh menyensor nomor telepon:

```rmc
teks itu "Hubungi 081234567890 sekarang"
sensor itu regex_replace("\\d", "*", teks)
tampilkan sensor   # Hubungi ********** sekarang
```

---

## Contoh: Token Sederhana

```rmc
data itu "user=andi&pass=rahasia"
hash itu hash_teks(data, "sha256")
token itu base64_encode(hash)
tampilkan token
```

---

## Lihat Juga

- [standard_library/hashlib.md](../standard_library/hashlib.md) — hashing lengkap
- [standard_library/base64.md](../standard_library/base64.md) — Base64 lengkap
- [standard_library/re.md](../standard_library/re.md) — regex lengkap
- [standard_library/urllib.md](../standard_library/urllib.md) — URL lengkap
