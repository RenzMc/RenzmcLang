# Instalasi RenzMcLang

Dokumen ini menjelaskan cara memasang RenzMcLang di Linux, macOS, dan Windows, serta cara memverifikasi bahwa instalasi berjalan dengan benar.

## Ringkasan

| Item | Keterangan |
|------|------------|
| Versi | 1.0.0 |
| Lisensi | MIT |
| Python minimum | 3.8 |
| Ekstensi berkas | `.rmc` |
| Perintah CLI | `renzmc` dan `rmc` (keduanya identik) |
| Entry point | `renzmc.__main__:main` |

## Prasyarat

- Python **3.8 atau lebih baru**. Versi lebih lama tidak didukung.
- `pip` (biasanya sudah ikut terpasang bersama Python).
- Git (hanya diperlukan jika memasang dari source).

Periksa versi Python Anda:

```bash
python --version
# atau
python3 --version
```

Jika hasilnya di bawah 3.8, perbarui Python terlebih dahulu.

## Instalasi dari PyPI

```bash
pip install renzmc
```

Setelah selesai, perintah `renzmc` dan alias `rmc` akan tersedia di `PATH`.

## Instalasi dari Source

Cara ini direkomendasikan untuk pengembangan, karena perubahan kode langsung berlaku tanpa perlu memasang ulang.

```bash
git clone https://github.com/RenzMc/RenzmcLang.git
cd RenzmcLang
pip install -e .
```

Tanda `-e` berarti *editable install*: paket dipasang dengan menautkan ke direktori source, sehingga Anda bisa mengubah kode interpreter dan langsung mengujinya.

Jika ingin memasang dependensi pengembangan (pytest, black, isort, mypy, flake8, pylint), gunakan:

```bash
pip install -e ".[dev]"
```

> Catatan: nama proyek pada `pyproject.toml` adalah `renzmc`, sedangkan nama repositori adalah `RenzmcLang`. Perintah CLI-nya tetap `renzmc`/`rmc`.

## Dependensi

Dependensi inti yang dideklarasikan pada `pyproject.toml`:

| Paket | Kegunaan |
|-------|----------|
| `aiohttp` | HTTP asinkron |
| `requests` | HTTP sinkron |
| `cryptography` | Enkripsi/dekripsi |
| `python-dateutil` | Manipulasi tanggal |
| `pytz` | Zona waktu |
| `pyyaml` | YAML |
| `ujson` | JSON cepat |
| `regex` | Regex lanjutan |
| `numba` | JIT compiler (opsional saat runtime) |

`numba` dideklarasikan sebagai dependensi, tetapi JIT hanya aktif jika modul tersebut berhasil diimpor. Jika `numba` tidak tersedia, RenzMcLang tetap berjalan normal dan fungsi JIT akan jatuh ke mode interpretasi biasa.

## Verifikasi Instalasi

### 1. Cek versi

```bash
renzmc --version
```

Keluaran yang diharapkan:

```
RenzmcLang 1.0.0
```

Alias `rmc` memberikan hasil yang sama:

```bash
rmc --version
```

### 2. Jalankan program pertama

Buat berkas `halo.rmc`:

```text
tampilkan "Halo, Dunia!"
```

Jalankan:

```bash
renzmc halo.rmc
```

Keluaran:

```
Halo, Dunia!
```

### 3. Menjalankan kode langsung dari command line

Gunakan opsi `-c` (atau `--code`/`--kode`):

```bash
renzmc -c 'tampilkan "Halo dari CLI"'
```

### 4. Menjalankan sebagai modul Python

Jika perintah `renzmc` tidak ada di `PATH`, gunakan:

```bash
python -m renzmc halo.rmc
```

## Opsi CLI

Keluaran `renzmc --help`:

```
usage: rmc [-h] [-v] [-c CODE] [-b] [--hapussampaherror] [--no-cache]
           [--hapuscache] [--lint] [--format] [--fix]
           [file]

RenzmcLang - Bahasa pemrograman berbasis Bahasa Indonesia

positional arguments:
  file                  File RenzmcLang (.rmc) untuk dijalankan

options:
  -h, --help            Tampilkan pesan bantuan ini dan keluar
  -v, --version         Tampilkan versi RenzMcLang
  -c, --code CODE       Jalankan kode RenzMcLang langsung dari command line
  -b, --bantuan         Tampilkan pesan bantuan ini dan keluar
  --hapussampaherror    Hapus semua error log dari direktori error_logs
  --no-cache            Nonaktifkan AST caching untuk eksekusi ini
  --hapuscache          Hapus semua cache AST dari direktori .rmc_cache
  --lint                Periksa kode dengan linter
  --format              Format kode sesuai standar
  --fix                 Simpan hasil format ke file (harus dengan --format)
```

Contoh penggunaan:

```bash
# Menjalankan berkas
renzmc program.rmc

# Menjalankan kode inline
renzmc -c 'tampilkan 1 + 2'

# Lint tanpa menjalankan
renzmc --lint program.rmc

# Format dan tulis ulang berkas
renzmc --format --fix program.rmc

# Menjalankan tanpa cache (berguna saat debugging)
renzmc --no-cache program.rmc
```

## Struktur Instalasi

Setelah terpasang, paket `renzmc` berisi:

```
renzmc/
├── __main__.py          # entry point CLI
├── core/                # lexer, parser, interpreter, AST
├── builtins/            # 143 fungsi bawaan
├── library/             # 17 modul standard library
├── jit/                 # JIT compiler berbasis Numba
├── runtime/             # scope manager, module system
└── utils/               # logging, error handling
```

## Virtual Environment

Sangat disarankan menggunakan virtual environment agar dependensi tidak bercampur dengan sistem.

```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1

# Windows (cmd)
venv\Scripts\activate.bat

pip install renzmc
```

## Troubleshooting

### `command not found: renzmc`

Penyebab umum: direktori `Scripts`/`bin` milik Python tidak ada di `PATH`.

Solusi:

```bash
# Jalankan sebagai modul
python -m renzmc program.rmc

# Atau pasang ulang
pip install --force-reinstall renzmc
```

### `ModuleNotFoundError` saat menjalankan

Pastikan Anda menjalankan dari environment yang sama tempat paket dipasang:

```bash
which python
which pip
pip show renzmc
```

Jika berbeda, aktifkan kembali virtual environment.

### `numba` gagal diimpor

Ini bukan error fatal. RenzMcLang tetap berjalan tanpa JIT. Jika Anda memang membutuhkan JIT:

```bash
pip install "numba>=0.57.0"
```

### Error saat mengimpor modul standard library

Modul bawaan RenzMcLang harus diimpor dengan path lengkap, misalnya:

```text
impor renzmc.library.math
dari renzmc.library.fileio impor baca_teks
```

Menulis `impor math` akan mengimpor modul `math` milik **Python**, bukan modul RenzMcLang. Lihat [python-integration.md](python-integration.md) dan [standard_library/](standard_library/) untuk detail.

### Melihat dan menghapus log error

RenzMcLang menyimpan log error di `~/.renzmc/logs/error_logs/`. Untuk menghapusnya:

```bash
renzmc --hapussampaherror
```

## Langkah Selanjutnya

- [Dasar Sintaks](syntax-basics.md)
- [Sistem Tipe](type-system.md)
- [Fitur Lanjutan](advanced-features.md)
- [Referensi Cepat](quick-reference.md)
- [Contoh Program](examples.md)
