# Integrasi Python di RenzMcLang

RenzMcLang dibangun di atas Python dan menyediakan beberapa cara untuk memanfaatkan ekosistem Python: mengimpor modul, memanggil fungsi, membuat objek, menginspeksi atribut, dan menjalankan kode Python langsung.

Dokumen ini menjelaskan setiap mekanisme beserta sintaks yang benar.

## 1. Ringkasan Cara Integrasi

| Cara | Sintaks | Kegunaan |
|------|---------|----------|
| Impor modul biasa | `impor os` | Modul Python standar |
| Impor dari modul | `dari math impor sqrt` | Ambil nama tertentu |
| Impor eksplisit | `impor_python math` | Daftarkan modul Python |
| Panggil eksplisit | `panggil_python math.sqrt(16)` | Panggil fungsi Python |
| Impor via fungsi | `impor_dari_python("math", "sqrt")` | Impor dinamis |
| Buat objek | `buat_objek_python("datetime", "datetime", ...)` | Instansiasi kelas |
| Jalankan kode | `jalankan_python("...")` | Eksekusi string Python |
| Inspeksi | `daftar_atribut_python("math")` | Lihat atribut modul |
| Konversi | `konversi_ke_python`, `konversi_dari_python` | Jembatan tipe |

## 2. Impor Modul Python

Modul Python standar dapat diimpor langsung:

```text
impor os
tampilkan os.getcwd()

impor math
tampilkan math.sqrt(16)   // 4.0
tampilkan math.pi         // 3.141592653589793
```

Ambil nama tertentu:

```text
dari math impor sqrt, pi
tampilkan sqrt(25)        // 5.0
tampilkan pi              // 3.141592653589793
```

> Perhatikan: `impor math` mengimpor modul **math milik Python**. Modul math RenzMcLang berada di `renzmc.library.math` dan memiliki fungsi berbahasa Indonesia seperti `akar`, `pangkat`, dan `sinus`. Lihat [standard_library/math.md](standard_library/math.md).

## 3. `impor_python` dan `panggil_python`

`impor_python` mendaftarkan modul Python ke lingkungan RenzMcLang. `panggil_python` memanggil fungsi dari modul tersebut dengan sintaks khusus (tanpa tanda kurung setelah nama fungsi di level statement, tetapi argumen tetap dalam tanda kurung).

```text
impor_python math
tampilkan panggil_python math.sqrt(16)     // 4.0
tampilkan panggil_python math.pow(2, 8)    // 256.0
```

Bentuk ini setara dengan memanggil fungsi Python secara langsung, tetapi melewati resolusi nama RenzMcLang.

## 4. `impor_dari_python`

Fungsi ini mengimpor nama tertentu dari modul Python dan mendaftarkannya sebagai variabel:

```text
impor_dari_python("math", "sqrt")
tampilkan sqrt(25)    // 5.0
```

Keluaran tambahan:

```
✓ Berhasil mengimpor 1 item dari modul 'math'
```

## 5. `buat_objek_python`

Membuat instance kelas Python:

```text
impor_dari_python("datetime", "datetime")
obj itu buat_objek_python("datetime", "datetime", 2025, 1, 15)
tampilkan obj
// 2025-01-15 00:00:00
```

Argumen setelah nama modul dan nama kelas diteruskan ke konstruktor.

## 6. `jalankan_python`

Menjalankan string kode Python di dalam interpreter:

```text
jalankan_python("print('Halo dari Python')")
// Halo dari Python
```

Fungsi ini mengembalikan `kosong` (None). Gunakan untuk efek samping, bukan untuk mengambil nilai.

## 7. Inspeksi Modul

`daftar_atribut_python` mengembalikan daftar atribut publik sebuah modul:

```text
tampilkan daftar_atribut_python("math")
// ['acos', 'acosh', ..., 'sqrt', 'tan', 'tanh', 'tau', 'trunc', ...]
```

`daftar_modul_python` menampilkan modul Python yang tersedia/terdaftar:

```text
tampilkan daftar_modul_python()
```

`bantuan_python` menampilkan dokumentasi:

```text
bantuan_python("math")
```

## 8. Cek dan Muat Ulang Modul

```text
tampilkan cek_modul_tersedia("json")   // True
tampilkan cek_modul_tersedia("tidak_ada_modul_ini")  // False

muat_ulang_modul("json")
reload_python("json")
```

## 9. Konversi Tipe

```text
tampilkan konversi_ke_python([1, 2, 3])     // [1, 2, 3]
tampilkan konversi_dari_python([1, 2, 3])   // [1, 2, 3]
```

Karena RenzMcLang menggunakan tipe Python di balik layar, konversi umumnya identitas. Fungsi ini berguna untuk kejelasan dan kompatibilitas.

## 10. Instalasi Paket

`instal_paket_python` memungkinkan pemasangan paket dari dalam program:

```text
instal_paket_python("requests")
```

> Gunakan dengan hati-hati. Pemasangan paket membutuhkan koneksi internet dan izin menulis ke environment Python. Untuk produksi, pasang dependensi melalui `pip` di luar program.

## 11. Contoh: Membaca JSON dengan Python

```text
impor json
data itu json.loads('{"nama": "Budi", "umur": 20}')
tampilkan data["nama"]    // Budi
tampilkan data["umur"]    // 20
```

Atau menggunakan modul RenzMcLang:

```text
dari renzmc.library.json impor baca_json
data itu baca_json('{"nama": "Budi"}')
tampilkan data["nama"]
```

## 12. Contoh: HTTP dengan Python

```text
impor urllib.request
respon itu urllib.request.urlopen("https://example.com")
tampilkan respon.status
```

Atau gunakan modul RenzMcLang `renzmc.library.http` yang lebih ringkas. Lihat [standard_library/http.md](standard_library/http.md).

## 13. Perbedaan Penting: Modul Python vs Modul RenzMcLang

| Kebutuhan | Impor yang benar |
|-----------|------------------|
| `math.sqrt` (Python) | `impor math` |
| `akar`, `pangkat`, `sinus` (RenzMcLang) | `impor renzmc.library.math` |
| `fileio` (RenzMcLang) | `impor renzmc.library.fileio` |
| `json` (Python) | `impor json` |
| `json` (RenzMcLang, `baca_json`) | `dari renzmc.library.json impor baca_json` |

Menulis `impor fileio` akan gagal karena `fileio` bukan modul Python standar. Gunakan path lengkap.

## 14. Batasan

- `panggil_python` memakai sintaks khusus, bukan pemanggilan fungsi biasa.
- `jalankan_python` tidak mengembalikan nilai.
- Objek Python yang dikembalikan tetap berupa objek Python; gunakan method Python untuk mengaksesnya.
- Beberapa modul Python mungkin tidak tersedia tergantung environment.

## Langkah Selanjutnya

- [Standard Library](standard_library/)
- [Fitur Lanjutan](advanced-features.md)
- [Referensi Cepat](quick-reference.md)
