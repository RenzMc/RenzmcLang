# Modul `pathlib` — Manipulasi Path

Modul `pathlib` menyediakan kelas `Path` dan fungsi bantu untuk memanipulasi path berkas/direktori secara portabel.

> **Penting:** Atribut gaya Python seperti `p.name`, `p.stem`, dan `p.suffix` **tidak tersedia**. Gunakan metode Indonesia: `p.dapatkan_nama()`, `p.dapatkan_stem()`, `p.dapatkan_extension()`.

## Impor

```renzmc
impor renzmc.library.pathlib sebagai pl
dari renzmc.library.pathlib impor Path, gabung_path
```

## Kelas `Path`

```renzmc
impor renzmc.library.pathlib sebagai pl

p itu pl.Path("/tmp/folder/file.txt")
tampilkan p.dapatkan_nama()       // file.txt
tampilkan p.dapatkan_stem()       // file
tampilkan p.dapatkan_extension()  // .txt
tampilkan p.dapatkan_parent()     // /tmp/folder
```

### Metode `Path`

| Metode | Deskripsi |
|--------|-----------|
| `dapatkan_nama()` | Nama berkas |
| `dapatkan_stem()` | Nama tanpa ekstensi |
| `dapatkan_extension()` | Ekstensi |
| `dapatkan_parent()` | Direktori induk |
| `dapatkan_absolute()` | Path absolut |
| `dapatkan_resolve()` | Path absolut ter-resolve |
| `ada()` | Cek keberadaan |
| `adalah_file()` | Cek berkas |
| `adalah_dir()` | Cek direktori |
| `adalah_symlink()` | Cek symlink |
| `buat_dir(parents=False, exist_ok=False)` | Buat direktori |
| `hapus_dir(ignore_errors=False)` | Hapus direktori |
| `hapus_file()` | Hapus berkas |
| `salin_ke(destination)` | Salin ke tujuan |
| `pindah_ke(destination)` | Pindah ke tujuan |
| `rename_ke(nama_baru)` | Rename |
| `gabung(*segments)` | Gabung path |
| `bagi_semua()` | Pisah semua komponen |
| `dapatkan_ukuran()` | Ukuran berkas |
| `baca_teks(encoding='utf-8')` | Baca teks |
| `tulis_teks(content)` | Tulis teks |
| `baca_bytes()` / `tulis_bytes(content)` | Baca/tulis biner |
| `glob(pattern)` / `rglob(pattern)` | Cari berkas |
| `iter_dir()` / `dapatkan_isi_dir()` | Isi direktori |
| `sama_dengan(other)` | Bandingkan path |

```renzmc
impor renzmc.library.pathlib sebagai pl

p itu pl.Path("/tmp/data.txt")
p.tulis_teks("halo")
tampilkan p.baca_teks()     // halo
tampilkan p.dapatkan_ukuran() // 4
p.hapus_file()
```

## Fungsi Modul

| Fungsi | Deskripsi |
|--------|-----------|
| `path_current()` | Direktori kerja saat ini |
| `path_home()` | Direktori home |
| `path_temp()` | Direktori sementara |
| `gabung_path(*paths)` | Gabung path |
| `path_absolute(path)` | Path absolut |
| `path_relatif(path, start='.')` | Path relatif |
| `expand_user(path)` | Ganti `~` dengan home |
| `expand_vars(path)` | Ganti variabel lingkungan |
| `path_normal(path)` | Normalisasi path |
| `split_path(path)` | Pisah `(dir, file)` |
| `split_ext(path)` | Pisah `(stem, ext)` |
| `get_extension(path)` | Ekstensi |
| `get_filename(path)` | Nama berkas |
| `get_basename(path)` | Nama dasar |
| `get_directory(path)` | Direktori |

```renzmc
impor renzmc.library.pathlib sebagai pl

tampilkan pl.path_current()          // /workspace/RenzmcLang
tampilkan pl.path_home()             // /root
tampilkan pl.gabung_path("a", "b")   // a/b
tampilkan pl.path_absolute(".")      // /workspace/RenzmcLang
tampilkan pl.split_ext("file.tar.gz") // ('file.tar', '.gz')
tampilkan pl.get_extension("file.txt") // .txt
tampilkan pl.get_filename("/tmp/file.txt") // file.txt
tampilkan pl.get_directory("/tmp/file.txt") // /tmp
tampilkan pl.expand_user("~/x")      // /root/x
```

## Contoh Lengkap: Kelola Folder Proyek

```renzmc
impor renzmc.library.pathlib sebagai pl

folder itu pl.Path("/tmp/proyek")
jika tidak folder.ada()
    folder.buat_dir(parents=benar, exist_ok=benar)
selesai

readme itu folder.gabung("README.md")
readme.tulis_teks("# Proyek Baru\n")
tampilkan readme.dapatkan_nama()   // README.md
tampilkan readme.baca_teks()
```

## Catatan

- Path bersifat immutable; metode seperti `gabung` mengembalikan `Path` baru.
- `path_normal` mengembalikan path absolut ternormalisasi pada versi ini.
- `glob`/`rglob` mengembalikan iterator path; bungkus dengan `list(...)` bila perlu.
- Gunakan `pathlib` untuk manipulasi path dan `fileio` untuk operasi baca/tulis tingkat tinggi.
- `expand_vars` bergantung pada variabel lingkungan yang tersedia.
