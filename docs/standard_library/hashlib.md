# Modul `hashlib` — Fungsi Hash & Checksum

Modul `hashlib` menyediakan fungsi hash kriptografis (MD5, SHA-1, SHA-2, SHA-3, BLAKE2), hashing berkas, serta utilitas salt untuk menyimpan kata sandi.

## Impor

```renzmc
dari renzmc.library.hashlib impor hash_md5, hash_sha256
dari renzmc.library.hashlib impor *
```

## Fungsi Hash Teks

| Fungsi | Panjang Hex | Deskripsi |
|--------|-------------|-----------|
| `hash_md5(data)` | 32 | MD5 |
| `hash_sha1(data)` | 40 | SHA-1 |
| `hash_sha224(data)` | 56 | SHA-224 |
| `hash_sha256(data)` | 64 | SHA-256 |
| `hash_sha384(data)` | 96 | SHA-384 |
| `hash_sha512(data)` | 128 | SHA-512 |
| `hash_sha3_224(data)` | 56 | SHA3-224 |
| `hash_sha3_256(data)` | 64 | SHA3-256 |
| `hash_sha3_384(data)` | 96 | SHA3-384 |
| `hash_sha3_512(data)` | 128 | SHA3-512 |
| `hash_blake2b(data, digest_size=64)` | bervariasi | BLAKE2b |
| `hash_blake2s(data, digest_size=32)` | bervariasi | BLAKE2s |

```renzmc
dari renzmc.library.hashlib impor hash_md5, hash_sha256

tampilkan hash_md5("abc")
// 900150983cd24fb0d6963f7d28e17f72

tampilkan hash_sha256("abc")
// ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

## Hash Berkas

| Fungsi | Deskripsi |
|--------|-----------|
| `hash_file_md5(file_path)` | MD5 isi berkas |
| `hash_file_sha256(file_path)` | SHA-256 isi berkas |
| `hash_file_chunked(file_path, algorithm='sha256', chunk_size=8192)` | Hash berkas besar per potongan |

```renzmc
dari renzmc.library.fileio impor tulis_teks
dari renzmc.library.hashlib impor hash_file_sha256

tulis_teks("/tmp/data.bin", "isi berkas contoh")
tampilkan hash_file_sha256("/tmp/data.bin")
```

## Salt & Kata Sandi

`buat_salt(length=32)` menghasilkan salt acak sebagai string hex (panjang `length` byte → `2*length` karakter).

`hash_with_salt(data, salt=None, algorithm='sha256')` mengembalikan **tuple** `(hash, salt)`. Jika `salt` bernilai `kosong`, salt acak dibuat otomatis.

`verify_hash_with_salt(data, hash_value, salt, algorithm='sha256')` mengembalikan `True`/`False`.

```renzmc
dari renzmc.library.hashlib impor buat_salt, hash_with_salt, verify_hash_with_salt

salt itu buat_salt(16)          // 32 karakter hex
hasil itu hash_with_salt("password", salt, "sha256")
hash itu hasil[0]
salt_baru itu hasil[1]

tampilkan verify_hash_with_salt("password", hash, salt_baru, "sha256")  // True
tampilkan verify_hash_with_salt("salah", hash, salt_baru, "sha256")     // False
```

> **Penting:** `hash_with_salt` mengembalikan tuple, bukan string. Ambil elemen `[0]` untuk hash dan `[1]` untuk salt sebelum memverifikasi.

## HMAC

`hmac_hash(data, key, algorithm='sha256')` seharusnya menghasilkan HMAC.

> ⚠️ **Bug:** Pada versi ini `hmac_hash` gagal dengan pesan `Algoritma tidak didukung: sha256` karena implementasi memanggil `hashlib.hmac` yang tidak ada. Sebagai gantinya gunakan modul `hmac` Python melalui integrasi:

```renzmc
impor_python builtins
impor_python hmac
impor_python hashlib

kunci itu panggil_python builtins.bytes("key", "utf-8")
pesan itu panggil_python builtins.bytes("data", "utf-8")
hasil itu panggil_python hmac.new(kunci, pesan, hashlib.sha256).hexdigest()
tampilkan hasil
```

## Contoh Lengkap: Menyimpan Kata Sandi

```renzmc
dari renzmc.library.hashlib impor buat_salt, hash_with_salt, verify_hash_with_salt

fungsi buat_kata_sandi(rahasia):
    salt itu buat_salt(16)
    hasil itu hash_with_salt(rahasia, salt, "sha256")
    hasil {"hash": hasil[0], "salt": hasil[1]}
selesai

fungsi cek_kata_sandi(rahasia, tersimpan):
    hasil verify_hash_with_salt(rahasia, tersimpan["hash"], tersimpan["salt"], "sha256")
selesai

akun itu buat_kata_sandi("rahasia123")
tampilkan cek_kata_sandi("rahasia123", akun)   // True
tampilkan cek_kata_sandi("salah", akun)        // False
```

## Catatan Keamanan

- **MD5 dan SHA-1 sudah tidak aman** untuk keperluan kriptografis. Gunakan SHA-256/SHA-3/BLAKE2 untuk integritas data, dan algoritma khusus kata sandi (bcrypt/argon2 via Python) untuk menyimpan kredensial.
- Hash bersifat satu arah; tidak dapat "di-decrypt".
- Selalu gunakan salt unik per kata sandi untuk mencegah rainbow-table attack.
- `buat_salt` memakai `os.urandom`, sehingga cocok untuk keperluan kriptografis.
