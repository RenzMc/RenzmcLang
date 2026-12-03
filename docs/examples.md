# Contoh Program RenzMcLang

Halaman ini berisi kumpulan contoh program yang **sudah diuji dan dijalankan** pada interpreter RenzMcLang 1.0.0. Setiap contoh menggunakan sintaks yang benar sesuai implementasi. Anda dapat menyalin contoh ke berkas `.rmc` lalu menjalankannya dengan:

```bash
rmc nama_file.rmc
```

> **Catatan penting sebelum menyalin contoh:** jangan memberi nama fungsi atau variabel sama persis dengan nama *builtin* (misalnya `tambah`, `panjang`, `urutkan`). Jika bentrok, nama *builtin* yang dipakai. Gunakan nama yang khas seperti `jumlahkan`, `hitung_total`, dan sebagainya.

---

## 1. Halo Dunia

Program paling sederhana. `tampilkan` adalah **kata kunci pernyataan cetak**, bukan fungsi — tulis nilainya langsung tanpa tanda kurung.

```rmc
tampilkan "Halo, Dunia!"
tampilkan "Selamat datang di RenzMcLang"
```

Keluaran:

```
Halo, Dunia!
Selamat datang di RenzMcLang
```

---

## 2. Variabel dan Tipe Data

Deklarasi variabel memakai pola **`nama itu nilai`** — kata kunci `itu` ditulis **setelah** nama variabel. Untuk menetapkan ulang nilai, gunakan `=` biasa.

```rmc
nama itu "Andi"
umur itu 20
tinggi itu 170.5
menikah itu salah
hobi itu ["membaca", "koding", "musik"]
profil itu {"kota": "Jakarta", "pekerjaan": "mahasiswa"}

tampilkan nama
tampilkan umur
tampilkan tinggi
tampilkan menikah
tampilkan hobi
tampilkan profil

# Menetapkan ulang nilai
umur = 21
tampilkan umur
```

Anda juga dapat memakai bentuk alternatif `buat x sebagai nilai`:

```rmc
buat skor sebagai 100
tampilkan skor
```

---

## 3. Operasi Aritmetika dan Perbandingan

```rmc
a itu 10
b itu 3

tampilkan a + b        # 13
tampilkan a - b        # 7
tampilkan a * b        # 30
tampilkan a / b        # 3.3333333333333335
tampilkan a % b        # 1  (sisa bagi)
tampilkan a ** b       # 1000 (pangkat)

tampilkan a > b        # benar
tampilkan a == b       # salah
tampilkan a != b       # benar
```

Operator logika memakai `dan`, `atau`, `tidak`:

```rmc
x itu 5
jika x > 0 dan x < 10
    tampilkan "x di antara 0 dan 10"
selesai
```

---

## 4. Percabangan

Blok `jika` **tidak memakai titik dua** setelah kondisi, dan ditutup dengan `selesai`. Gunakan `lainnya jika` untuk cabang tambahan dan `kalau tidak` (atau `lainnya`) untuk cabang terakhir.

```rmc
nilai itu 85

jika nilai >= 90
    tampilkan "Grade A"
lainnya jika nilai >= 80
    tampilkan "Grade B"
lainnya jika nilai >= 70
    tampilkan "Grade C"
kalau tidak
    tampilkan "Grade D"
selesai
```

Keluaran:

```
Grade B
```

---

## 5. Perulangan

### Perulangan dengan rentang (batas atas inklusif)

```rmc
untuk i dari 1 sampai 5
    tampilkan i
selesai
```

Keluaran: `1 2 3 4 5` (angka 5 **ikut** karena batas atas inklusif).

### Perulangan atas koleksi

```rmc
buah itu ["apel", "jeruk", "mangga"]

untuk setiap b dari buah
    tampilkan b
selesai
```

### Perulangan while

```rmc
n itu 3
selama n > 0
    tampilkan n
    n = n - 1
selesai
```

### Menghentikan dan melanjutkan

`berhenti` setara `break`, `lanjut` setara `continue`.

```rmc
untuk i dari 1 sampai 10
    jika i == 3
        lanjut
    selesai
    jika i == 7
        berhenti
    selesai
    tampilkan i
selesai
```

Keluaran: `1 2 4 5 6`.

---

## 6. Fungsi

Deklarasi fungsi dengan parameter memakai titik dua dan ditutup `selesai`. Nilai dikembalikan dengan `hasil` (atau `kembalikan`).

```rmc
fungsi jumlahkan(a, b):
    hasil a + b
selesai

fungsi sapa(nama):
    hasil "Halo, " + nama + "!"
selesai

tampilkan jumlahkan(2, 3)      # 5
tampilkan sapa("Budi")         # Halo, Budi!
```

Fungsi tanpa parameter boleh memakai bentuk tanpa titik dua:

```rmc
fungsi halo
    tampilkan "Halo!"
selesai

halo()
```

### Fungsi rekursif

```rmc
fungsi faktorial(n):
    jika n <= 1
        hasil 1
    selesai
    hasil n * faktorial(n - 1)
selesai

tampilkan faktorial(5)   # 120
```

---

## 7. Lambda (Fungsi Anonim)

```rmc
kali_dua itu lambda x: x * 2
tampilkan kali_dua(5)          # 10

tambah_tiga itu lambda a, b, c: a + b + c
tampilkan tambah_tiga(1, 2, 3) # 6
```

Bentuk satu parameter alternatif:

```rmc
kuadrat itu lambda dengan x -> x * x
tampilkan kuadrat(4)   # 16
```

---

## 8. List, Kamus, dan Himpunan

```rmc
# List
angka itu [3, 1, 4, 1, 5]
tambah(angka, 9)
tampilkan angka                 # [3, 1, 4, 1, 5, 9]
tampilkan panjang(angka)        # 6
tampilkan angka[0]              # 3

# Kamus (dictionary)
siswa itu {"nama": "Siti", "kelas": "XI"}
tampilkan siswa["nama"]         # Siti
tampilkan kunci(siswa)          # ['nama', 'kelas']
tampilkan nilai(siswa)          # ['Siti', 'XI']

# Himpunan (set) memakai kurung kurawal bergaris
unik itu {|1, 2, 2, 3, 3, 3|}
tampilkan unik                  # {1, 2, 3}
```

> `{1, 2, 3}` **selalu** dibaca sebagai kamus, bukan himpunan. Gunakan `{|...|}` untuk literal himpunan, atau `set([1, 2, 3])`.

---

## 9. Kelas dan Objek

```rmc
kelas Hewan:
    konstruktor(nama, suara):
        diri.nama = nama
        diri.suara = suara
    selesai

    metode perkenalan():
        hasil diri.nama + " bersuara " + diri.suara
    selesai
selesai

kucing itu Hewan("Kucing", "meong")
tampilkan kucing.perkenalan()   # Kucing bersuara meong
tampilkan kucing.nama           # Kucing
```

> Kata kunci `diri` setara `self`. Kata kunci `warisi` dikenali parser tetapi **belum** mewariskan metode/atribut secara runtime — lihat [syntax-basics.md](syntax-basics.md) bagian kelas.

---

## 10. Penanganan Error

```rmc
coba
    hasil_bagi itu 10 / 0
    tampilkan hasil_bagi
tangkap sebagai e
    tampilkan "Terjadi kesalahan: pembagian dengan nol"
akhirnya
    tampilkan "Blok coba selesai"
selesai
```

Menangkap tipe error tertentu:

```rmc
coba
    angka itu ke_angka("bukan angka")
tangkap ValueError sebagai e
    tampilkan "Konversi gagal"
selesai
```

---

## 11. Switch (cocok)

```rmc
hari itu "Senin"

cocok hari
    kasus "Senin"
        tampilkan "Awal minggu"
    kasus "Sabtu"
        tampilkan "Akhir pekan"
    kasus "Minggu"
        tampilkan "Akhir pekan"
    bawaan
        tampilkan "Hari biasa"
selesai
```

---

## 12. List Comprehension

Comprehension **wajib** memakai kata `setiap`.

```rmc
angka itu [1, 2, 3, 4, 5]

kuadrat itu [x * x untuk setiap x dari angka]
tampilkan kuadrat            # [1, 4, 9, 16, 25]

genap itu [x untuk setiap x dari angka jika x % 2 == 0]
tampilkan genap              # [2, 4]
```

---

## 13. Mengimpor Modul Standar

Fungsi matematika, JSON, file, dan lain-lain berada di pustaka standar `renzmc.library.*`.

```rmc
dari renzmc.library.math impor akar, pi
dari renzmc.library.random impor acak_bulat

tampilkan akar(144)          # 12.0
tampilkan pi                 # 3.141592653589793
tampilkan acak_bulat(1, 100) # bilangan acak 1..100
```

Mengimpor seluruh modul (gunakan `sebagai` agar nama modul terikat):

```rmc
impor renzmc.library.json sebagai json

teks itu json.dumps({"nama": "Andi", "umur": 20})
tampilkan teks
```

> Untuk **membaca** JSON dari string, modul `json` bawaan memiliki keterbatasan pada Python 3.11 (argumen `encoding`). Gunakan `fileio.baca_json` untuk membaca dari berkas, atau integrasi Python `panggil_python json.loads(...)`. Lihat [standard_library/json.md](standard_library/json.md).

---

## 14. Membaca dan Menulis Berkas

```rmc
dari renzmc.library.fileio impor tulis_teks, baca_teks, ada

tulis_teks("catatan.txt", "Halo dari RenzMcLang!")
jika ada("catatan.txt")
    isi itu baca_teks("catatan.txt")
    tampilkan isi
selesai
```

---

## 15. Program Lengkap: Kalkulator Nilai

Menggabungkan fungsi, perulangan, list, dan percabangan.

```rmc
fungsi rata_rata(daftar):
    total itu 0
    untuk setiap n dari daftar
        total = total + n
    selesai
    hasil total / panjang(daftar)
selesai

fungsi grade(rata):
    jika rata >= 90
        hasil "A"
    lainnya jika rata >= 80
        hasil "B"
    lainnya jika rata >= 70
        hasil "C"
    kalau tidak
        hasil "D"
    selesai
selesai

nilai_siswa itu [85, 90, 78, 92, 88]
rata itu rata_rata(nilai_siswa)

tampilkan "Rata-rata: " + ke_teks(rata)
tampilkan "Grade: " + grade(rata)
```

Keluaran:

```
Rata-rata: 86.6
Grade: B
```

---

## 16. Program Lengkap: Menghitung Frekuensi Kata

```rmc
teks itu "apel jeruk apel mangga jeruk apel"
kata itu pisah(teks, " ")

frekuensi itu {}
untuk setiap k dari kata
    jika k dalam kunci(frekuensi)
        frekuensi[k] itu frekuensi[k] + 1
    kalau tidak
        frekuensi[k] itu 1
    selesai
selesai

tampilkan frekuensi
```

Keluaran:

```
{'apel': 3, 'jeruk': 2, 'mangga': 1}
```

---

## 17. Integrasi Python

```rmc
impor_python math
tampilkan panggil_python math.sqrt(256)   # 16.0

# Atau impor fungsi Python secara langsung
impor_dari_python("math", "factorial")
tampilkan panggil_python factorial(5)     # 120
```

Lihat [python-integration.md](python-integration.md) untuk detail lengkap.

---

## Langkah Selanjutnya

- [syntax-basics.md](syntax-basics.md) — dasar sintaks bahasa
- [type-system.md](type-system.md) — sistem tipe
- [advanced-features.md](advanced-features.md) — fitur lanjutan
- [quick-reference.md](quick-reference.md) — referensi cepat
- [standard_library/](standard_library/) — dokumentasi pustaka standar
