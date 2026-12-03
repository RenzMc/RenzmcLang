# Modul `uuid` — Identifier Unik

Modul `uuid` menghasilkan dan memvalidasi UUID (Universally Unique Identifier) versi 1, 3, 4, dan 5.

## Impor

```renzmc
dari renzmc.library.uuid impor buat_uuid4, uuid_valid
dari renzmc.library.uuid impor *
```

## Fungsi

| Fungsi | Deskripsi |
|--------|-----------|
| `buat_uuid1(node=None, clock_seq=None)` | UUID berbasis waktu & MAC |
| `buat_uuid3(namespace, name)` | UUID berbasis MD5 (deterministik) |
| `buat_uuid4()` | UUID acak |
| `buat_uuid5(namespace, name)` | UUID berbasis SHA-1 (deterministik) |
| `parse_uuid(uuid_string)` | Parse string menjadi objek UUID |
| `uuid_valid(uuid_string)` | Cek validitas string UUID |
| `dapatkan_namespace_dns()` | Namespace DNS |
| `dapatkan_namespace_url()` | Namespace URL |
| `dapatkan_namespace_oid()` | Namespace OID |
| `dapatkan_namespace_x500()` | Namespace X.500 |

## UUID Acak (v4)

```renzmc
dari renzmc.library.uuid impor buat_uuid4

id itu buat_uuid4()
tampilkan id
// contoh: baa12787-26a1-4ab5-a8d0-eb2070632df9
```

## UUID Deterministik (v3 & v5)

UUID v3/v5 selalu menghasilkan nilai yang sama untuk `namespace` + `name` yang sama. Cocok untuk ID yang dapat direproduksi.

```renzmc
dari renzmc.library.uuid impor buat_uuid3, buat_uuid5, dapatkan_namespace_dns

u5 itu buat_uuid5(dapatkan_namespace_dns(), "contoh.com")
tampilkan u5
// e5b4f093-3247-51d9-a5c7-e65d5feebbcd

u3 itu buat_uuid3(dapatkan_namespace_dns(), "contoh.com")
tampilkan u3
// 7385b58d-e4d1-318d-9ae1-c2f2d5a29f65
```

> v5 (SHA-1) lebih disarankan daripada v3 (MD5) karena lebih aman.

## Validasi & Parsing

```renzmc
dari renzmc.library.uuid impor uuid_valid, parse_uuid

tampilkan uuid_valid("baa12787-26a1-4ab5-a8d0-eb2070632df9")  // True
tampilkan uuid_valid("bukan-uuid")                            // False

objek itu parse_uuid("baa12787-26a1-4ab5-a8d0-eb2070632df9")
tampilkan objek
```

## Namespace

```renzmc
dari renzmc.library.uuid impor dapatkan_namespace_dns, dapatkan_namespace_url
tampilkan dapatkan_namespace_dns()   // 6ba7b810-9dad-11d1-80b4-00c04fd430c8
tampilkan dapatkan_namespace_url()   // 6ba7b811-9dad-11d1-80b4-00c04fd430c8
```

## Contoh Lengkap: ID Unik untuk Data

```renzmc
dari renzmc.library.uuid impor buat_uuid4
dari renzmc.library.fileio impor tulis_json

fungsi buat_pengguna(nama):
    hasil {"id": buat_uuid4(), "nama": nama}
selesai

pengguna itu buat_pengguna("Budi")
tulis_json("/tmp/pengguna.json", pengguna, 2)
tampilkan pengguna["id"]
```

## Catatan

- UUID v4 hampir pasti unik, tetapi bukan jaminan matematis.
- UUID v1 menyertakan alamat MAC dan waktu; kurang privat dibanding v4.
- `parse_uuid` mengembalikan objek UUID; gunakan `ke_teks(...)` untuk mendapat string kembali.
- `uuid_valid` mengembalikan `False` (bukan error) untuk input yang tidak valid.
