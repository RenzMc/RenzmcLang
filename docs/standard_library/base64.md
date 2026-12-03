# Modul `base64` — Encoding Base64

Modul `base64` mengubah data biner/teks menjadi representasi Base64 dan sebaliknya. Berguna untuk menyematkan data biner ke dalam teks (JSON, HTML, URL) atau mengirim data melalui protokol berbasis teks.

## Impor

```renzmc
dari renzmc.library.base64 impor encode_base64, decode_base64
dari renzmc.library.base64 impor *
```

## Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `encode_base64(data)` | Encode string menjadi Base64 (string) |
| `decode_base64(encoded_data)` | Decode Base64 menjadi string |
| `encode_base64_bytes(data)` | Encode `bytes` menjadi Base64 (`bytes`) |
| `decode_base64_bytes(encoded_data)` | Decode Base64 menjadi `bytes` |
| `encode_base64_urlsafe(data)` | Encode varian URL-safe (`-` dan `_`) |
| `decode_base64_urlsafe(encoded_data)` | Decode varian URL-safe |
| `encode_base64_file(file_path)` | Encode isi berkas |
| `decode_base64_ke_file(encoded_data, file_path)` | Decode ke berkas |
| `base64_valid(encoded_data)` | Cek apakah string Base64 valid |

## Contoh Dasar

```renzmc
dari renzmc.library.base64 impor encode_base64, decode_base64

terenkode itu encode_base64("halo")
tampilkan terenkode          // aGFsbw==
tampilkan decode_base64(terenkode)   // halo
```

## Varian URL-safe

Base64 standar memakai `+` dan `/`, yang bermasalah di URL. Varian URL-safe memakai `-` dan `_`.

```renzmc
dari renzmc.library.base64 impor encode_base64_urlsafe, decode_base64_urlsafe

token itu encode_base64_urlsafe("data?dengan&simbol")
tampilkan token
tampilkan decode_base64_urlsafe(token)   // data?dengan&simbol
```

## Data Biner

RenzMcLang **tidak memiliki literal `bytes`** seperti `b"ABC"` di Python. Untuk memakai fungsi `*_bytes`, buat objek `bytes` lewat integrasi Python:

```renzmc
impor_python builtins
dari renzmc.library.base64 impor encode_base64_bytes, decode_base64_bytes

asli itu panggil_python builtins.bytes("ABC", "utf-8")
terenkode itu encode_base64_bytes(asli)
tampilkan ke_teks(terenkode)                        // b'QUJD'
tampilkan ke_teks(decode_base64_bytes(terenkode))   // b'ABC'
```

Untuk data teks biasa, cukup gunakan `encode_base64`/`decode_base64` yang menerima dan mengembalikan string.

## Berkas

```renzmc
dari renzmc.library.fileio impor tulis_teks
dari renzmc.library.base64 impor encode_base64_file, decode_base64_ke_file

tulis_teks("/tmp/foto.png", "isi biner contoh")
isi itu encode_base64_file("/tmp/foto.png")
decode_base64_ke_file(isi, "/tmp/salinan.png")
tampilkan "Selesai: /tmp/salinan.png"
```

## Validasi

```renzmc
dari renzmc.library.base64 impor base64_valid

tampilkan base64_valid("aGFsbw==")   // True
tampilkan base64_valid("!!!")        // False
```

## Contoh Lengkap: Menyimpan Gambar di JSON

```renzmc
dari renzmc.library.base64 impor encode_base64_file
dari renzmc.library.fileio impor tulis_json, tulis_teks

tulis_teks("/tmp/logo.png", "isi gambar contoh")
gambar itu encode_base64_file("/tmp/logo.png")
tulis_json("/tmp/gambar.json", {"nama": "logo", "data": gambar}, 2)
tampilkan "Gambar disimpan sebagai Base64"
```

## Catatan

- `encode_base64` menerima `str` dan mengembalikan `str`; `encode_base64_bytes` menerima/mengembalikan `bytes`.
- Base64 **bukan** enkripsi — siapa pun dapat men-decode-nya. Gunakan hanya untuk encoding, bukan keamanan.
- Ukuran data Base64 sekitar 33% lebih besar dari aslinya.
- Saat men-decode, string yang tidak valid akan memunculkan error; gunakan `base64_valid` lebih dulu bila ragu.
