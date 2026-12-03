# Modul `os` — Sistem Operasi

Modul `os` menyediakan akses ke variabel lingkungan, informasi sistem, operasi berkas/direktori, dan utilitas path. Tersedia nama Inggris dan Indonesia.

> **Keamanan:** `system`/`jalankan_sistem` menjalankan perintah shell. Jangan pernah meneruskan input pengguna yang tidak divalidasi ke fungsi ini.

## Impor

```renzmc
impor renzmc.library.os sebagai os
dari renzmc.library.os impor dapatkan_env, daftar_dir, gabung_path
```

## Variabel Lingkungan

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `getenv(key, default=None)` | `dapatkan_env` | Ambil variabel |
| `setenv(key, value)` | `atur_env` | Set variabel |
| `unsetenv(key)` | `hapus_env` | Hapus variabel |
| `environ()` | `lingkungan()` | Semua variabel (dict) |

```renzmc
impor renzmc.library.os sebagai os

os.atur_env("APP_MODE", "produksi")
tampilkan os.dapatkan_env("APP_MODE")        // produksi
tampilkan os.dapatkan_env("TIDAK_ADA", "default")  // default
os.hapus_env("APP_MODE")
```

## Informasi Sistem

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `getpid()` | `id_proses()` | PID proses |
| `getppid()` | `id_proses_orang_tua()` | PID induk |
| `uname()` | `info_sistem()` | Info sistem |
| `platform()` | `platform_sistem()` | Nama platform |
| `architecture()` | `arsitektur()` | Arsitektur CPU |
| `getcwd()` | `dapatkan_dir_sekarang()` | Direktori kerja |

```renzmc
impor renzmc.library.os sebagai os

tampilkan os.platform_sistem()        // linux
tampilkan os.arsitektur()             // x86_64
tampilkan os.dapatkan_dir_sekarang()  // /workspace/RenzmcLang
tampilkan os.id_proses()
```

## Direktori & Berkas

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `listdir(path='.')` | `daftar_dir` | Daftar isi direktori |
| `mkdir(path)` | `buat_dir` | Buat satu direktori |
| `makedirs(path, exist_ok=False)` | `buat_dir_banyak` | Buat beserta induk |
| `rmdir(path)` | `hapus_dir` | Hapus direktori kosong |
| `remove(path)` | `hapus_file` | Hapus berkas |
| `rename(src, dst)` | `ganti_nama` | Rename/pindah |
| `chdir(path)` | `ubah_dir` | Ubah direktori kerja |
| `exists(path)` | `ada` | Cek keberadaan |
| `isfile(path)` | `adalah_file` | Cek berkas |
| `isdir(path)` | `adalah_dir` | Cek direktori |
| `islink(path)` | `adalah_link` | Cek symlink |
| `stat(path)` | `info_file` | Info statistik |
| `chmod(path, mode)` | `ubah_mode` | Ubah izin |

```renzmc
impor renzmc.library.os sebagai os

tampilkan os.ada("/tmp")             // True
tampilkan os.adalah_dir("/tmp")      // True
tampilkan os.adalah_file("/tmp/x.txt") // True
```

## Path

| Fungsi Inggris | Nama Indonesia | Deskripsi |
|----------------|----------------|-----------|
| `join(*paths)` | `gabung_path` | Gabung path |
| `split(path)` | `pisah_path` | Pisah `(dir, file)` |
| `basename(path)` | `nama_file` | Nama berkas |
| `dirname(path)` | `nama_dir` | Direktori |
| `abspath(path)` | `path_absolut` | Path absolut |

```renzmc
impor renzmc.library.os sebagai os

tampilkan os.gabung_path("a", "b", "c")   // a/b/c
tampilkan os.nama_file("/tmp/x.txt")      // x.txt
tampilkan os.nama_dir("/tmp/x.txt")       // /tmp
tampilkan os.pisah_path("/tmp/x.txt")     // ('/tmp', 'x.txt')
```

## Menjalankan Perintah

`system(command)` / `jalankan_sistem(command)` menjalankan perintah shell dan mengembalikan kode keluar (`0` = sukses).

```renzmc
impor renzmc.library.os sebagai os

kode itu os.jalankan_sistem("echo halo")
tampilkan kode   // 0
```

## Konstanta Akses

`F_OK`, `R_OK`, `W_OK`, `X_OK` digunakan dengan `access`/`akses`.

```renzmc
impor renzmc.library.os sebagai os
tampilkan os.akses("/tmp", os.R_OK)   // True
```

## Contoh Lengkap: Daftar Berkas `.rmc`

```renzmc
impor renzmc.library.os sebagai os

fungsi cari_rmc(folder):
    hasil itu []
    untuk setiap nama dari os.daftar_dir(folder)
        jika akhir_dengan(nama, ".rmc")
            tambah(hasil, nama)
        selesai
    selesai
    hasil hasil
selesai

tampilkan cari_rmc(".")
```

## Catatan

- `buat_dir` hanya membuat satu level; gunakan `buat_dir_banyak` untuk membuat induk sekaligus.
- `hapus_dir` hanya menghapus direktori **kosong**.
- `jalankan_sistem` mengembalikan kode keluar, bukan output perintah. Untuk menangkap output, gunakan `panggil_python subprocess...`.
- Path mengikuti konvensi OS (Unix `/`, Windows `\`).
- `environ()` mengembalikan salinan; perubahan pada dict tidak memengaruhi lingkungan proses.
